# 스토리지: Longhorn

> 두 노드의 디스크를 묶어 노드가 하나 죽어도 데이터가 남는 볼륨을 만든다. WiFi 위에서 복제가 무너진 사건이 이 클러스터에서 가장 큰 장애였다. 노드 사이는 11-26 에 랜선 직결로 바꿨고, 그때 줄여 둔 복제본을 되돌리는 일이 남아 있다.
> Longhorn 1.11.2 · `apps/operators/longhorn.yaml`, `apps/platform/storage-classes.yaml`, `components/platform/storage-classes/`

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
| `longhorn-prod` (기본) | 복제본 2, 삭제 정책 Retain | 일반 데이터. PVC 를 지워도 볼륨은 남는다 |
| `longhorn-single` | 복제본 1, 삭제 정책 Delete | CNPG, Kafka 처럼 앱이 스스로 복제하는 것, 임시 데이터 |

둘 다 `dataLocality: best-effort` 라서 복제본 하나는 되도록 파드와 같은 노드에 둔다.

`longhorn-prod` 는 실수로 PVC 를 지워도 데이터를 잃지 않도록 Retain 으로 했다. 대신 정리할 때 PV 와 Longhorn 볼륨을 따로 지워야 한다.
`longhorn-single` 은 CloudNativePG 처럼 앱이 이미 인스턴스끼리 복제하는 경우를 위한 것이다. 거기에 Longhorn 복제까지 겹치면 같은 데이터를 이중으로 복제하게 된다.

**볼륨은 온라인으로 늘린다.** Longhorn 볼륨은 파드를 멈추지 않고 늘릴 수 있다. 줄이는 것은 안 된다. Prometheus(12-02, 5Gi → 20Gi)와 MinIO(12-14, 볼륨 4개 10Gi → 20Gi)를 이렇게 늘렸다. MinIO 처럼 StatefulSet 이 만든 PVC 는 `volumeClaimTemplates` 를 바꿀 수 없어서 PVC 를 직접 patch 하고, Git 의 값에는 주석으로 실제 크기를 남긴다([MinIO와 백업](MinIO와-백업)). 확장 전에 볼륨의 `Scheduled` 가 True 인지 본다. False 면 확장이 거부된다([운영 기록](운영-기록#prometheus-볼륨이-가득-차고-확장도-거부됨)).

## 결과

- 2026-11-26 기준, 아래 WiFi 장애의 임시 조치(`engine-replica-timeout` 30, `concurrent-replica-rebuild-per-node-limit` 1)가 적용돼 있고, 붙어 있는(attached) 볼륨 17개가 모두 healthy 였다.
- 2026-12-04 기준, 직결선은 연결됐지만 임시 조치는 Git 과 클러스터 양쪽에 그대로다. 붙어 있는 볼륨 18개 중 17개가 healthy, 1개가 degraded 이고, 전체 27개 볼륨 중 13개가 복제본 1개다.
- 그래서 지금도 복제본 1개짜리 볼륨은 노드 하나가 고장 나면 데이터가 보호받지 못한다. 복제본 수와 두 설정을 되돌려야 원래 의도한 구성이 된다.

## 겪은 문제

### WiFi 위에서 볼륨 복제가 연쇄로 무너짐 (2026-11)

MinIO, PostgreSQL, Redis 볼륨이 반복해서 faulted 상태가 됐다. 파드는 재시작 횟수가 올라가지 않은 채 새로 만들어졌고, PostgreSQL 은 상태 확인(probe)에서 500 을 냈다.

두 노드 모두 유선(`eno1`)은 꺼져 있고 WiFi(`wlp1s0`)로만 연결돼 있었다. 노드 간 왕복 시간이 12ms 에서 600ms 까지 튀었다. 그러다 다른 노드의 복제본 응답이 제한 시간 8초를 넘기면 Longhorn 은 그 복제본을 faulted 로 보고 새로 재구축한다. 재구축은 볼륨 전체를 WiFi 로 복사하니 WiFi 가 가득 차고, 그 때문에 다른 볼륨까지 시간 초과가 나는 연쇄가 일어났다.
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

**근본 해결: 노드 간 랜선 직결 (11-26).** 구성과 절차는 [노드 직결선](노드-직결선). 두 노드의 `eno1`(2.5G)을 랜선으로 직접 연결하고, 노드끼리 오가는 트래픽을 그 선으로 보내게 했다. 인터넷 쪽은 그대로 WiFi 를 쓴다. 처음 계획은 상대 노드 IP 로 가는 경로 하나만 추가하고 쿠버네티스 설정은 건드리지 않는 것이었는데, 실제로는 노드 IP 와 API 서버 주소까지 직결선 대역(`10.10.10.1` master, `10.10.10.2` worker)으로 옮겼다. WiFi 주소는 인터넷과 노트북의 kubectl 용으로만 남았다. 다음 날에는 같은 L2 가 된 김에 Cilium 을 VXLAN 터널에서 native routing 으로 바꿨다([네트워크](네트워크-Cilium-Gateway) 참고).

```mermaid
flowchart LR
  subgraph now["전"]
    M1[kube-master] <-->|WiFi<br/>복제 + 인터넷| W1((공유기)) <--> K1[kube-worker]
  end
  subgraph next["직결선 후 (지금)"]
    M2[kube-master] <-->|랜선 eno1<br/>노드 간 트래픽| K2[kube-worker]
    M2 -.-|WiFi<br/>인터넷| W2((공유기))
    K2 -.- W2
  end
```

**남은 일: 임시 조치 되돌리기.** 직결선을 연결하면 임시 조치를 되돌리기로 했다(제한 시간 8초, 동시 재구축 5, 복제본 2). 12-14 현재 아직 되돌리지 않았다(`apps/operators/longhorn.yaml` 에 30초·1 그대로). 12-02 에는 이 상태가 다른 문제로 이어졌다. 복제본 재구축이 끝나지 않은 볼륨이 남아 있었고 동시 재구축 한도 1 때문에 다른 볼륨까지 막혀서, Prometheus 볼륨 확장이 거부됐다([운영 기록](운영-기록#prometheus-볼륨이-가득-차고-확장도-거부됨)).

**배운 점.** 동기 복제 스토리지는 노드 사이 네트워크 품질에 그대로 묶인다. 장애가 스토리지에서 보였지만 원인은 네트워크였다.

### 재부팅 뒤 복제본 1개짜리 볼륨을 살리지 못함 (12-10)

두 노드를 껐다 켠 뒤 Redis 볼륨(복제본 1개)이 faulted 가 됐고, 자동 살리기가 거절됐다. `kube-worker` 의 루트 디스크(`/var/lib/longhorn` 과 같은 파일 시스템)에 컨테이너 이미지가 13GB 쌓여 여유가 Longhorn 의 최소 기준 25% 아래로 내려갔기 때문이다. 이미지를 정리하자 저절로 살아났다. 그 뒤 두 노드 모두 루트 디스크에는 새 복제본을 놓지 않게 하고 `/home/longhorn` 디스크만 쓰게 했다. 자세한 경과는 [운영 기록](운영-기록#장비-재부팅-뒤-redis-볼륨이-살아나지-않음-12-10).

**배운 점.** 볼륨 디스크와 컨테이너 이미지가 같은 파일 시스템을 쓰면, 이미지가 쌓이는 것만으로 볼륨 복구가 막힌다. 복제본 1개짜리 볼륨이 있으면 노드를 끄기 전에 그 워크로드를 0 으로 줄인다.

## 기술 선택

- **복제본 1 로 버티기 vs 유선 직결.** 복제본을 1 로 두면 당장 안정되지만 Longhorn 을 쓰는 이유인 복제를 포기하는 셈이다. 그래서 임시 조치로만 두고, 근본 해결은 노드 간 전용 선으로 잡았다.
