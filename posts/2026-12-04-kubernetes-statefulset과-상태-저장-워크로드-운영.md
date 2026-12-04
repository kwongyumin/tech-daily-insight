# Kubernetes StatefulSet과 상태 저장 워크로드 운영

## 개요

Kubernetes를 처음 접하는 개발자들은 대부분 Deployment와 ReplicaSet으로 무상태(Stateless) 애플리케이션을 운영하는 것부터 시작한다. 그러나 실제 프로덕션 환경에서는 데이터베이스, 메시지 큐, 분산 캐시처럼 상태를 유지해야 하는 워크로드를 Kubernetes 위에서 운영해야 하는 순간이 반드시 찾아온다.

이때 등장하는 것이 **StatefulSet**이다. StatefulSet은 단순히 "Deployment에 볼륨을 붙인 것"이 아니다. Pod의 고유 정체성(Identity), 순서 보장, 안정적인 네트워크 주소, 그리고 영속적인 스토리지를 함께 제공하는 워크로드 오브젝트다.

이 글에서는 StatefulSet의 핵심 개념을 짚고, 실제 운영에서 마주치는 문제들과 그 해결 방법을 예제 코드 중심으로 살펴본다.

---

## 핵심 개념

### StatefulSet이 Deployment와 다른 이유

Deployment로 생성된 Pod는 이름이 무작위로 생성되고(`app-7d4f9b-xkqpz`), 재시작 시 다른 이름을 가지며, 볼륨을 공유하거나 아예 갖지 않을 수 있다. Pod가 어느 노드에서 실행되든 로직은 동일하고, 클라이언트는 Pod를 구별할 필요가 없다.

반면 StatefulSet은 다음 세 가지를 보장한다.

1. **안정적인 Pod 식별자**: `app-0`, `app-1`, `app-2`처럼 순서 있는 고정 이름을 가진다.
2. **순서 보장**: Pod 생성은 `0 → 1 → 2` 순서로, 삭제는 `2 → 1 → 0` 역순으로 진행된다.
3. **고유 PersistentVolumeClaim**: 각 Pod는 자신만의 PVC를 가지며, Pod가 재시작되거나 다른 노드로 이동해도 동일한 볼륨에 연결된다.

### Headless Service와 안정적인 네트워크 ID

StatefulSet은 반드시 **Headless Service**와 함께 사용된다. `clusterIP: None`으로 설정된 Headless Service는 Pod 각각에 DNS 레코드를 부여한다.

```
<pod-name>.<service-name>.<namespace>.svc.cluster.local
```

예를 들어 `mysql-0.mysql.default.svc.cluster.local`처럼 Pod를 직접 주소 지정할 수 있어, MySQL Replica나 Kafka Broker처럼 클러스터 멤버 간 직접 통신이 필요한 경우에 필수적이다.

### VolumeClaimTemplate

Deployment의 `volumes` 섹션과 달리, StatefulSet은 `volumeClaimTemplates`를 사용한다. 이 템플릿을 기반으로 각 Pod마다 독립적인 PVC가 자동 생성된다.

```yaml
volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: "gp3"
      resources:
        requests:
          storage: 10Gi
```

Pod `mysql-0`은 `data-mysql-0`, Pod `mysql-1`은 `data-mysql-1` PVC를 소유한다.

---

## 실전 예제

### 예제 1: PostgreSQL StatefulSet 구성

단일 PostgreSQL 인스턴스를 StatefulSet으로 운영하는 기본 구성이다.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: production
spec:
  clusterIP: None
  selector:
    app: postgres
  ports:
    - port: 5432
      name: postgres
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: production
spec:
  serviceName: "postgres"
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      terminationGracePeriodSeconds: 60
      containers:
        - name: postgres
          image: postgres:16
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: postgres-secret
                  key: password
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata
          resources:
            requests:
              cpu: "500m"
              memory: "1Gi"
            limits:
              cpu: "2"
              memory: "4Gi"
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
          livenessProbe:
            exec:
              command: ["pg_isready", "-U", "postgres"]
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            exec:
              command: ["pg_isready", "-U", "postgres"]
            initialDelaySeconds: 5
            periodSeconds: 5
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: "gp3"
        resources:
          requests:
            storage: 50Gi
```

### 예제 2: PodDisruptionBudget으로 가용성 보장

StatefulSet 운영 시 노드 유지보수나 클러스터 업그레이드 중에 Pod가 동시에 과도하게 종료되는 것을 막아야 한다. PodDisruptionBudget(PDB)이 그 역할을 한다.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: postgres-pdb
  namespace: production
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: postgres
```

3개 레플리카 Redis 클러스터라면 `minAvailable: 2` 혹은 `maxUnavailable: 1`로 설정하여 항상 과반수 이상이 살아있도록 강제할 수 있다.

### 예제 3: Init Container를 활용한 순서 의존성 처리

분산 시스템에서 각 노드가 클러스터에 조인하기 전에 선행 Pod가 준비됐는지 확인해야 하는 경우가 있다. Init Container로 이를 처리할 수 있다.

```yaml
initContainers:
  - name: wait-for-previous
    image: busybox:1.35
    command:
      - sh
      - -c
      - |
        # 현재 Pod의 ordinal 추출
        ORDINAL=${HOSTNAME##*-}
        if [ "$ORDINAL" -eq "0" ]; then
          echo "First pod, no need to wait"
          exit 0
        fi
        PREV=$((ORDINAL - 1))
        until nslookup ${STATEFULSET_NAME}-${PREV}.${SERVICE_NAME}.${NAMESPACE}.svc.cluster.local; do
          echo "Waiting for pod ${PREV} to be ready..."
          sleep 2
        done
    env:
      - name: STATEFULSET_NAME
        value: "myapp"
      - name: SERVICE_NAME
        value: "myapp"
      - name: NAMESPACE
        valueFrom:
          fieldRef:
            fieldPath: metadata.namespace
```

### 예제 4: StatefulSet 롤링 업데이트 제어

StatefulSet의 기본 업데이트 전략은 `RollingUpdate`이며, `partition` 필드를 통해 카나리 배포가 가능하다.

```yaml
spec:
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      partition: 2  # ordinal >= 2 인 Pod만 업데이트
```

3개의 레플리카(`app-0`, `app-1`, `app-2`)가 있다면 `partition: 2`로 설정하면 `app-2`만 먼저 업데이트된다. 검증 후 `partition: 0`으로 낮추면 나머지도 순차 업데이트된다. 이는 Canary 없이 단계적 롤아웃이 필요한 상황에서 유용하다.

---

## 주의사항 및 트레이드오프

### 1. StatefulSet Pod 삭제 시 PVC는 자동 삭제되지 않는다

StatefulSet을 삭제해도 PVC는 남아있다. 이는 의도적인 설계(데이터 보호)지만, 실수로 고아 PVC를 대량 생성하는 원인이 되기도 한다.

Kubernetes 1.27부터는 `persistentVolumeClaimRetentionPolicy`를 통해 이 동작을 제어할 수 있다.

```yaml
spec:
  persistentVolumeClaimRetentionPolicy:
    whenDeleted: Delete    # StatefulSet 삭제 시 PVC도 삭제
    whenScaled: Retain     # 스케일 다운 시에는 PVC 유지
```

프로덕션에서는 `whenDeleted: Retain`을 기본으로 유지하고, 불필요한 PVC는 명시적으로 삭제하는 운영 절차를 수립하는 것이 안전하다.

### 2. 강제 삭제(Force Delete)의 위험성

StatefulSet Pod가 `Terminating` 상태에서 멈추면 `kubectl delete pod --grace-period=0 --force` 명령으로 강제 삭제하고 싶어진다. 그러나 이는 동일한 볼륨을 두 Pod가 동시에 마운트하려는 **Split Brain** 상황을 유발할 수 있다. 특히 `ReadWriteOnce` 볼륨은 단일 노드 마운트만 허용하므로 새 Pod가 기동 실패할 수 있다.

강제 삭제 전에 반드시 해당 노드가 실제로 다운된 상태인지, Kubelet이 정상 종료를 완료했는지 확인해야 한다.

### 3. 스케일 다운은 신중하게

Deployment는 레플리카 수를 자유롭게 조절할 수 있지만, StatefulSet은 그렇지 않다. 예를 들어 Kafka나 Zookeeper처럼 쿼럼(quorum) 기반 시스템에서 갑작스러운 스케일 다운은 클러스터 불안정으로 이어진다.

스케일 아웃/인 시에는 반드시 해당 소프트웨어의 클러스터 멤버십 관리 절차를 먼저 수행한 뒤 Kubernetes 오브젝트를 변경해야 한다.

### 4. StorageClass 선택과 성능

`ReadWriteOnce`는 단일 노드에서만 마운트 가능하다. 이는 대부분의 데이터베이스 워크로드에 적합하지만, 노드 장애 시 Pod가 새 노드로 이동할 때 EBS 볼륨 디태치/어태치 시간이 소요된다(보통 수십 초~수 분). `volumeBindingMode: WaitForFirstConsumer`로 설정된 StorageClass를 사용하면 Pod가 스케줄링된 노드와 동일한 가용 영역에 볼륨이 생성되어 이 지연을 최소화할 수 있다.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  iops: "3000"
  throughput: "125"
volumeBindingMode: WaitForFirstConsumer
reclaimPolicy: Retain
```

### 5. Operator 패턴과의 역할 분리

복잡한 상태 저장 시스템(PostgreSQL HA, Kafka, Elasticsearch 등)은 StatefulSet만으로 운영하기 어렵다. 이런 경우 **Operator 패턴**이 더 적합하다. CloudNativePG, Strimzi, ECK처럼 도메인 지식을 Custom Controller에 녹인 Operator들은 페일오버, 백업, 스케일링, 버전 업그레이드 등을 자동화해준다.

단순한 단일 인스턴스 혹은 직접 관리 가능한 소규모 클러스터라면 StatefulSet을 직접 운영하는 것이 더 단순하다. 복잡도와 운영 부담 사이의 트레이드오프를 팀 역량과 함께 고려해야 한다.

---

## 정리

StatefulSet은 Kubernetes에서 상태 저장 워크로드를 운영하기 위한 핵심 프리미티브다. 하지만 "쓸 수 있다"와 "잘 쓴다"는 다르다. 핵심을 정리하면 다음과 같다.

| 항목 | 권장 사항 |
|------|-----------|
| Headless Service | 반드시 함께 구성, DNS 기반 멤버 디스커버리 활용 |
| PDB | 클러스터 운영 시 minAvailable 또는 maxUnavailable 필수 설정 |
| PVC 관리 | retentionPolicy 명시, 고아 PVC 정리 프로세스 수립 |
| 업데이트 전략 | partition을 활용한 단계적 롤아웃 |
| 강제 삭제 | 노드 상태 확인 후에만 수행 |
| StorageClass | WaitForFirstConsumer, Retain 정책 적극 활용 |
| 복잡한 클러스터 | Operator 패턴 도입 검토 |

Kubernetes 위에서 데이터베이스나 분산 스토리지를 운영하는 것은 여전히 높은 운영 복잡도를 요구한다. StatefulSet의 동작 원리를 깊이 이해하고 PVC 생명주기, 네트워크 정체성, 업데이트 전략을 세심하게 설계할 때 비로소 안정적인 상태 저장 워크로드 운영이 가능해진다.
