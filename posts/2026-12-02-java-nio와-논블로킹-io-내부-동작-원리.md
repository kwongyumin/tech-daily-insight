# Java NIO와 논블로킹 I/O 내부 동작 원리

## 개요

전통적인 Java I/O(java.io 패키지)는 블로킹 방식으로 동작한다. `InputStream.read()`를 호출하면 데이터가 도착할 때까지 해당 스레드는 멈춰 있다. 연결 하나에 스레드 하나를 할당하는 Thread-per-Connection 모델에서는 동시 접속자 수가 늘어날수록 스레드가 선형적으로 증가하고, 결국 메모리 고갈과 컨텍스트 스위칭 오버헤드로 이어진다.

Java NIO(New I/O, JSR-51)는 Java 1.4에서 도입되어 이 문제를 근본적으로 해결한다. 단일 스레드(혹은 소수의 스레드)로 수천 개의 연결을 처리할 수 있는 **멀티플렉싱(Multiplexing)** 모델을 제공하며, Netty, Spring WebFlux, Tomcat의 NIO Connector 등 현대적인 고성능 프레임워크들이 이 위에서 동작한다.

이 글에서는 Java NIO의 핵심 구성 요소가 OS 레벨에서 어떻게 연결되는지, 그리고 실무에서 어떻게 적용할 수 있는지를 다룬다.

---

## 핵심 개념

### 1. Channel과 Buffer

기존 I/O가 Stream 기반이라면, NIO는 **Channel + Buffer** 조합을 사용한다.

- **Channel**: 양방향 데이터 통로. `FileChannel`, `SocketChannel`, `ServerSocketChannel`, `DatagramChannel` 등이 있다.
- **Buffer**: 데이터를 담는 컨테이너. `ByteBuffer`, `CharBuffer` 등이 있으며, `position`, `limit`, `capacity` 세 가지 포인터로 상태를 관리한다.

Stream은 단방향이지만, Channel은 Read와 Write를 모두 지원한다. 또한 Channel은 항상 Buffer를 통해 데이터를 읽고 쓴다는 점이 중요하다.

```java
// ByteBuffer 기본 사용 패턴
ByteBuffer buffer = ByteBuffer.allocate(1024);

// Channel에서 Buffer로 데이터 읽기 (write mode)
int bytesRead = channel.read(buffer);

// Buffer를 읽기 모드로 전환 (position=0, limit=이전 position)
buffer.flip();

// Buffer에서 데이터 소비
while (buffer.hasRemaining()) {
    byte b = buffer.get();
}

// Buffer 초기화 후 재사용
buffer.clear();
```

`flip()` 호출을 잊으면 쓰레기 값을 읽게 되는 흔한 실수이므로 주의해야 한다.

### 2. Selector와 SelectionKey — 핵심 멀티플렉서

**Selector**는 NIO의 핵심이다. 하나의 Selector에 여러 Channel을 등록하고, 어떤 Channel이 I/O 작업 준비 상태인지를 단일 스레드에서 감시할 수 있다.

내부적으로 Selector는 OS가 제공하는 I/O 멀티플렉싱 시스템 콜을 추상화한다:

| OS | 사용 메커니즘 |
|---|---|
| Linux | `epoll` |
| macOS / BSD | `kqueue` |
| Windows | `IOCP` (부분적) / `select` |
| 구형 Unix | `poll` / `select` |

Linux 기준으로 `Selector.open()`을 호출하면 JVM 내부에서 `epoll_create()`가 호출되고, `channel.register(selector, ops)`는 `epoll_ctl()`로 파일 디스크립터를 등록한다. `selector.select()`는 `epoll_wait()`를 호출하여 준비된 이벤트가 생길 때까지 블로킹(또는 타임아웃)된다.

```java
// SelectionKey 관심 연산 종류
SelectionKey.OP_ACCEPT  // 새 연결 수락 준비
SelectionKey.OP_CONNECT // 연결 완료
SelectionKey.OP_READ    // 읽기 준비
SelectionKey.OP_WRITE   // 쓰기 준비
```

**epoll의 두 가지 동작 모드**도 이해해야 한다:
- **Level-Triggered (LT)**: 데이터가 남아 있는 한 계속 이벤트를 발생시킨다. Java NIO 기본값.
- **Edge-Triggered (ET)**: 상태 변화 시점에만 이벤트가 발생한다. Netty 등에서 성능 최적화 목적으로 사용.

---

## 실전 예제

### Non-Blocking Echo 서버

다음은 Selector를 활용한 단일 스레드 Non-Blocking Echo 서버의 핵심 구현이다.

```java
public class NioEchoServer {

    public static void main(String[] args) throws IOException {
        Selector selector = Selector.open();

        ServerSocketChannel serverChannel = ServerSocketChannel.open();
        serverChannel.bind(new InetSocketAddress(8080));
        serverChannel.configureBlocking(false); // 논블로킹 모드 필수
        serverChannel.register(selector, SelectionKey.OP_ACCEPT);

        System.out.println("NIO Echo Server started on port 8080");

        ByteBuffer buffer = ByteBuffer.allocateDirect(4096); // Direct Buffer 사용

        while (true) {
            // 준비된 이벤트가 있을 때까지 대기 (내부적으로 epoll_wait)
            int readyCount = selector.select(1000);
            if (readyCount == 0) continue;

            Set<SelectionKey> selectedKeys = selector.selectedKeys();
            Iterator<SelectionKey> iter = selectedKeys.iterator();

            while (iter.hasNext()) {
                SelectionKey key = iter.next();
                iter.remove(); // 반드시 직접 제거해야 함

                try {
                    if (key.isAcceptable()) {
                        handleAccept(key, selector);
                    } else if (key.isReadable()) {
                        handleRead(key, buffer);
                    }
                } catch (IOException e) {
                    key.cancel();
                    key.channel().close();
                }
            }
        }
    }

    private static void handleAccept(SelectionKey key, Selector selector) throws IOException {
        ServerSocketChannel server = (ServerSocketChannel) key.channel();
        SocketChannel client = server.accept();
        if (client != null) {
            client.configureBlocking(false);
            client.register(selector, SelectionKey.OP_READ);
            System.out.println("New connection: " + client.getRemoteAddress());
        }
    }

    private static void handleRead(SelectionKey key, ByteBuffer buffer) throws IOException {
        SocketChannel client = (SocketChannel) key.channel();
        buffer.clear();
        int bytesRead = client.read(buffer);

        if (bytesRead == -1) {
            // 연결 종료
            key.cancel();
            client.close();
            return;
        }

        // Echo: 받은 데이터를 그대로 전송
        buffer.flip();
        while (buffer.hasRemaining()) {
            client.write(buffer); // 쓰기도 논블로킹이므로 반복 필요
        }
    }
}
```

### Direct Buffer vs Heap Buffer

```java
// Heap Buffer: JVM 힙 메모리에 할당
ByteBuffer heapBuffer = ByteBuffer.allocate(4096);

// Direct Buffer: OS 네이티브 메모리에 직접 할당
ByteBuffer directBuffer = ByteBuffer.allocateDirect(4096);
```

네트워크 I/O에는 **Direct Buffer**가 유리하다. Heap Buffer를 사용하면 JVM이 내부적으로 임시 Direct Buffer로 복사한 뒤 시스템 콜을 호출하지만, Direct Buffer를 사용하면 이 중간 복사(copy) 과정이 생략된다. 단, Direct Buffer는 GC 관리 대상이 아니라서 메모리 누수에 주의해야 한다.

### Scatter/Gather I/O

NIO는 여러 Buffer를 한 번의 시스템 콜로 처리하는 Scatter/Gather를 지원한다. 프로토콜 헤더와 바디를 분리해서 관리할 때 유용하다.

```java
// Scatter Read: 하나의 Channel에서 여러 Buffer로 읽기
ByteBuffer header = ByteBuffer.allocate(128);
ByteBuffer body = ByteBuffer.allocate(4096);
ByteBuffer[] buffers = {header, body};

channel.read(buffers); // readv() 시스템 콜 사용

// Gather Write: 여러 Buffer의 내용을 하나의 Channel로 쓰기
header.flip();
body.flip();
channel.write(buffers); // writev() 시스템 콜 사용
```

---

## 주의사항 및 트레이드오프

### 1. OP_WRITE 등록 시점 관리

가장 흔한 실수 중 하나가 `OP_WRITE`를 처음부터 등록해두는 것이다. `OP_WRITE`는 소켓 송신 버퍼에 여유 공간이 생기면 항상 준비 상태가 되기 때문에, 보낼 데이터가 없는데도 계속 이벤트가 발생해 CPU 100%를 유발한다.

```java
// 잘못된 패턴: 항상 OP_WRITE 등록
channel.register(selector, SelectionKey.OP_READ | SelectionKey.OP_WRITE);

// 올바른 패턴: 쓸 데이터가 있을 때만 OP_WRITE 추가
// 쓰기 완료 후 OP_WRITE 제거
key.interestOps(SelectionKey.OP_READ); // 쓰기 완료 후 다시 READ만 등록
```

### 2. selectedKeys() 직접 제거

`selector.selectedKeys()`로 반환된 Set에서 처리한 키는 반드시 `iterator.remove()`로 직접 제거해야 한다. Selector는 처리 완료된 키를 자동으로 제거하지 않으며, 제거하지 않으면 다음 `select()` 호출 시 동일한 키가 재처리된다.

### 3. 단일 스레드 모델의 한계

Selector 기반 단일 스레드 모델은 I/O 바운드 작업에는 탁월하지만, 이벤트 핸들러에서 CPU 집약적인 작업이나 블로킹 작업을 수행하면 전체 연결이 지연된다. 이를 해결하는 일반적인 패턴은 다음과 같다:

```
[Selector Thread (I/O)] → 이벤트 감지 및 데이터 수신
        ↓
[Worker Thread Pool]    → 비즈니스 로직 처리
        ↓
[Selector Thread (I/O)] → 처리 결과 전송
```

Netty가 채택한 **Reactor 패턴**이 바로 이 구조이며, Boss EventLoop(Accept 전담)와 Worker EventLoop(Read/Write 처리)로 역할을 분리한다.

### 4. 복잡도와 디버깅 난이도

NIO 코드는 블로킹 I/O보다 훨씬 복잡하다. 버퍼 상태 관리, 부분 쓰기 처리, 연결 종료 감지 등 신경 써야 할 엣지 케이스가 많다. 특별한 성능 요구사항이 없다면 **Netty, Vert.x, Spring WebFlux(Reactor Netty)**와 같은 성숙한 프레임워크를 사용하는 것이 현실적이다.

| 선택지 | 적합한 상황 |
|---|---|
| 순수 NIO | NIO 학습, 아주 단순한 커스텀 프로토콜 서버 |
| Netty | 고성능 커스텀 네트워크 서버, 게임 서버, 프록시 |
| Spring WebFlux | Spring 생태계 기반 반응형 웹 애플리케이션 |
| 전통 Servlet (Tomcat NIO) | 일반적인 REST API, 충분한 성능 필요 시 |

---

## 정리

Java NIO의 논블로킹 I/O는 단순한 API 변경이 아니라, OS의 I/O 멀티플렉싱 메커니즘(epoll, kqueue)을 JVM 위에서 활용할 수 있게 해주는 근본적인 패러다임 전환이다.

핵심을 정리하면 다음과 같다:

- **Channel + Buffer**: 양방향 I/O와 명시적 버퍼 관리
- **Selector**: epoll/kqueue 기반의 이벤트 멀티플렉서, 단일 스레드로 다수 연결 처리
- **Non-Blocking 모드**: `configureBlocking(false)` 설정 시 I/O 호출이 즉시 반환
- **Direct Buffer**: OS 네이티브 메모리 활용으로 불필요한 복사 제거

실무에서는 순수 NIO를 직접 구현하기보다는 Netty나 WebFlux 같은 검증된 프레임워크를 사용하되, 그 내부에서 Selector가 어떻게 동작하는지, epoll 이벤트가 어떤 흐름으로 처리되는지를 이해하면 성능 튜닝과 장애 대응에서 훨씬 깊은 통찰을 얻을 수 있다.
