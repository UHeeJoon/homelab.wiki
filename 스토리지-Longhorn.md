# 스토리지: Longhorn

> 두 노드의 디스크를 묶어 노드가 하나 죽어도 데이터가 남는 볼륨을 만든다. WiFi 위에서 복제가 무너진 사건이 이 클러스터에서 가장 큰 장애였다.
> Longhorn 1.11.2 · `apps/operators/longhorn.yaml`, `apps/platform/storage-classes.yaml`

## 풀려는 문제

클라우드에는 EBS 같은 블록 스토리지가 있지만, 집 클러스터에는 각 노드의 로컬 디스크밖에 없다. 로컬 디스크를 그대로 쓰면 파드가 다른 노드로 옮겨갈 때 데이터를 못 가져가고, 노드가 고장 나면 데이터도 사라진다.
MinIO, PostgreSQL, Redis 같은 상태 있는 서비스를 돌리려면 노드 사이에 복제되는 볼륨이 필요했다.

## 동작 방식

**Longhorn** 은 각 노드 디스크를 모아 쿠버네티스 볼륨으로 제공하는 분산 블록 스토리지다. 볼륨 하나에 복제본(replica)을 여러 노드에 두고, 쓰기가 일어날 때마다 모든 복제본에 **동시에(동기로)** 기록한다. 모든 복제본이 "썼다" 고 답해야 쓰기가 끝난다.

```mermaid
flowchart LR
  P[파드] -->|쓰기| E[Longhorn 엔진<br/>파드가 있는 노드]
  E -->|로컬 기록| R1[(복제본 1<br/>같은 노드)]
  E -->|네트워크로 기록| R2[(복제본 2<br/>다른 노드)]
  R1 -->|완료| E
  R2 -->|완료, 8초 안에 와야 함| E
```

그래서 노드 사이 네트워크가 느려지면 쓰기 자체가 느려진다.

## 한 일

**StorageClass 두 개.** StorageClass 는 PVC 가 "어떤 종류의 볼륨" 을 받을지 정하는 템플릿이다.

| StorageClass | 설정 | 쓰는 곳 |
|---|---|---|
| `longhorn-prod` (기본) | 삭제 정책 Retain | 일반 데이터. PVC 를 지워도 볼륨은 남는다 |
| `longhorn-single` | 복제본 1, `dataLocality: best-effort` | CNPG 처럼 앱이 스스로 복제하는 DB, 임시 데이터 |

`longhorn-prod` 는 실수로 PVC 를 지워도 데이터를 잃지 않도록 Retain 으로 했다. 대신 정리할 때 PV 와 Longhorn 볼륨을 따로 지워야 한다.
`longhorn-single` 은 CloudNativePG 처럼 앱이 이미 인스턴스끼리 복제하는 경우를 위한 것이다. 거기에 Longhorn 복제까지 겹치면 같은 데이터를 이중으로 복제하게 된다.

## 결과

- 2026-11-26 기준, 아래 WiFi 장애의 임시 조치(`engine-replica-timeout` 30, `concurrent-replica-rebuild-per-node-limit` 1)가 적용돼 있고, 붙어 있는(attached) 볼륨 17개가 모두 healthy 다.
- 대신 지금은 복제본 1개짜리 볼륨이 많아서 노드 하나가 고장 나면 그 볼륨 데이터는 보호받지 못한다. 직결선 작업이 끝나야 원래 의도한 구성이 된다.

## 겪은 문제

### WiFi 위에서 볼륨 복제가 연쇄로 무너짐 (2026-11)

**증상.** MinIO, PostgreSQL, Redis 볼륨이 반복해서 faulted 상태가 됐다. 파드는 재시작 횟수가 올라가지 않은 채 새로 만들어졌고, PostgreSQL 은 상태 확인(probe)에서 500 을 냈다.

**원인.** 두 노드 모두 유선(`eno1`)은 꺼져 있고 WiFi(`wlp1s0`)로만 연결돼 있었다. 노드 간 왕복 시간이 12ms 에서 600ms 까지 튀었다. 그러다 다른 노드의 복제본 응답이 제한 시간 8초를 넘기면 Longhorn 은 그 복제본을 faulted 로 보고 새로 재구축한다. 재구축은 볼륨 전체를 WiFi 로 복사하니 WiFi 가 가득 차고, 그 때문에 다른 볼륨까지 시간 초과가 나는 연쇄가 일어났다.
볼륨이 예기치 않게 떨어지면 Longhorn 이 파드를 지우는 설정(`auto-delete-pod-when-volume-detached-unexpectedly=true`)이 켜져 있어서, 파드가 재시작이 아니라 삭제 후 재생성된 것이다.

```mermaid
flowchart TB
  W[WiFi 지연이 튐<br/>RTT 12~600ms] --> T[복제본 응답이<br/>8초 초과]
  T --> F[복제본 faulted]
  F --> RB[복제본 재구축<br/>볼륨 전체 복사]
  RB --> S[WiFi 대역폭 포화]
  S --> T
  F --> D[볼륨 detach]
  D --> X[Longhorn 이 파드 삭제<br/>재생성]
```

**임시 조치 (11-25).**
- 복제본 응답 제한 시간 `engineReplicaTimeout` 을 8초에서 30초로 늘렸다.
- 노드당 동시 재구축 수 `concurrentReplicaRebuildPerNodeLimit` 을 1 로 줄여, 재구축이 WiFi 를 한꺼번에 채우지 않게 했다.
- 볼륨 11개의 복제본을 2 에서 1 로 줄였다. 네트워크 복제가 아예 없어지니 시간 초과도 없다. 원래 값은 파일로 백업해 뒀다.

두 설정은 Git(`apps/operators/longhorn.yaml`)과 실행 중인 Longhorn Setting 리소스 양쪽에 반영했다.

**근본 해결 (예정).** 두 노드의 `eno1` 을 랜선으로 직접 연결하고, 노드끼리 오가는 트래픽만 그 선으로 보내는 계획을 런북으로 만들어 뒀다. 인터넷 쪽은 지금처럼 WiFi 를 쓴다. Cilium 의 VXLAN 터널 패킷도 리눅스 라우팅 테이블을 따르므로 상대 노드 IP 로 가는 /32 경로 하나만 추가하면 된다. 쿠버네티스, Cilium, Longhorn 설정은 바꾸지 않는다.

```mermaid
flowchart LR
  subgraph now["지금"]
    M1[kube-master] <-->|WiFi<br/>복제 + 인터넷| W1((공유기)) <--> K1[kube-worker]
  end
  subgraph next["직결선 후"]
    M2[kube-master] <-->|랜선 eno1<br/>노드 간 트래픽| K2[kube-worker]
    M2 -.-|WiFi<br/>인터넷| W2((공유기))
    K2 -.- W2
  end
```

직결선을 연결하면 임시 조치를 되돌린다. 제한 시간 8초, 동시 재구축 5, 복제본 2.

**배운 점.** 동기 복제 스토리지는 노드 사이 네트워크 품질에 그대로 묶인다. 장애가 스토리지에서 보였지만 원인은 네트워크였다.

## 기술 선택

- **복제본 1 로 버티기 vs 유선 직결.** 복제본을 1 로 두면 당장 안정되지만 Longhorn 을 쓰는 이유인 복제를 포기하는 셈이다. 그래서 임시 조치로만 두고, 근본 해결은 노드 간 전용 선으로 잡았다.
