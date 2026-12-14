# 네트워크: Cilium, Gateway API, NetworkPolicy

> 공유기 포트를 하나도 열지 않고 Cloudflare Tunnel 로 서비스를 공개하고, 클러스터 안 통신은 기본 차단 후 필요한 것만 연다.
> Cilium v1.19.4 · Gateway API · `bootstrap/cilium-values.yaml`, `apps/networking/`, `components/platform/network-policies/`

## 풀려는 문제

집 네트워크라서 고정 공인 IP 도 없고, 공유기 포트를 열어 클러스터를 인터넷에 직접 노출하고 싶지도 않았다.
또 테넌트가 들어오면서, 한 네임스페이스의 파드가 다른 네임스페이스(특히 플랫폼의 DB 나 Vault)에 마음대로 접속할 수 없어야 했다.

## 동작 방식

```mermaid
flowchart LR
  B([브라우저]) -->|https *.ascode.click| CF[Cloudflare]
  CF -->|Tunnel| T[kube-master PC<br/>cloudflared 설정 파일]
  T -->|http :80| PG[public-gateway .201]
  T -->|http :80| AG[admin-gateway .202]
  PG --> R1[HTTPRoute → Service]
  AG --> R2[HTTPRoute → Service]
```

1. 브라우저가 `https://<이름>.ascode.click` 으로 접속하면 Cloudflare 가 받는다. HTTPS 는 Cloudflare 에서 끝난다.
2. **Cloudflare Tunnel** 은 집 안의 `cloudflared` 가 Cloudflare 쪽으로 먼저 연결을 열어 두는 방식이다. 그래서 공유기 포트를 열 필요가 없다. kube-master PC 의 터널 설정 파일에 "이 호스트는 이 Gateway IP 로" 가 적혀 있다.
3. 요청은 클러스터의 **Gateway** 로 들어간다. Gateway API 는 Ingress 의 후속 표준으로, 입구(Gateway)와 경로 규칙(HTTPRoute)을 나눠 관리한다. Cilium 이 이 Gateway 를 구현한다.
4. HTTPRoute 가 호스트 이름을 보고 해당 Service 로 보낸다.

그래서 HTTPRoute 만 만들면 클러스터 안에서만 보이고, 터널 파일에 호스트를 추가해야 밖에서 열린다.

## 한 일

**Cilium 을 CNI 로.** CNI 는 파드끼리 통신하게 해 주는 네트워크 플러그인이다. Cilium 을 native routing 으로 쓰고(11-27 VXLAN 터널에서 전환), kube-proxy 를 대신해 서비스 부하 분산도 맡겼다. 트래픽 흐름은 Hubble UI(`hubble.ascode.click`)로 본다. 11-27 부터 Hubble 이 흐름 지표(정책 차단, 외부 목적지, 포트, TCP, DNS, HTTP)를 네임스페이스·워크로드 라벨로 Prometheus 에 낸다(cilium-agent 9965, 약 1,600 시계열). 테넌트는 `source_namespace` 로 자기 흐름만 골라 알림을 만든다.

**지난 흐름을 Loki 에 (12-06).** Hubble UI 와 Relay 는 노드마다 최근 흐름 4,095개만 메모리에 둔다. 이 클러스터에서는 몇 초 분량이라, 격리된 파드가 몇 분 전에 어디와 통신했는지는 볼 수 없었다. Cilium 의 **동적 흐름 내보내기**를 켜서 흐름을 cilium-agent 의 표준 출력으로 내보내고, 이미 돌고 있던 Alloy 가 다른 로그처럼 Loki 로 보낸다(`{namespace="kube-system", container="cilium-agent"}`). KubeScope 가 이것을 읽어 격리 경과에 "이 파드가 누구와 몇 번 통신했나" 를 넣는다.

```mermaid
flowchart LR
  CA[cilium-agent<br/>노드마다] -->|동적 내보내기<br/>1분 집계, stdout| AL[Alloy]
  AL --> LK[(Loki)]
  LK --> KS[KubeScope<br/>격리 경과의 통신]
```

그대로 내보내면 노드당 분당 600줄·1.5MB 였다. 양을 줄이려고 세 가지를 걸었다.

- **연결마다 한 번 나오는 것만.** 정책 판정(새 연결마다 한 번), 막힘(drop), L7(HTTP·DNS) 이벤트만 내보낸다. 패킷마다 나오는 추적 이벤트는 뺀다.
- **기반 시설끼리는 뺀다.** 양 끝이 모두 `longhorn-system`, `storage`, `kube-system`, `monitoring` 인 흐름은 내보내지 않는다.
- **1분 집계.** 출발·도착 파드, 포트, 판정, 막은 정책, HTTP 메서드·경로·코드, DNS 질의가 같은 흐름은 1분에 한 줄로 합친다. 상대가 파드가 아닐 때(노드, 클러스터 바깥)를 가르려고 상대 identity 도 집계 키에 넣었다.

결과는 두 노드 합쳐 분당 160줄·85KB, 하루 약 120MB(압축 전)다.

![Hubble 흐름 내보내기 양: 분당 1,200줄·3,000KB 에서 160줄·85KB 로](images/hubble-export-volume.png)
 설정은 `bootstrap/cilium-values.yaml` 의 `hubble.export.dynamic` 이고, 처음 켤 때만 agent 를 한 번 재시작했다. 그 뒤 거르개를 바꿀 때는 ConfigMap `cilium-flowlog-config` 만 바뀌고 재시작하지 않는다.

**LoadBalancer IP 를 집 네트워크에서.** 클라우드가 아니라 LoadBalancer 타입 서비스에 IP 를 줄 곳이 없다. Cilium 의 LB-IPAM 으로 공유기 대역의 192.168.123.200-210 을 풀로 잡고, Gateway 두 개에 고정 IP 를 줬다.

**입구를 둘로 나눔.**

| Gateway | IP | 붙을 수 있는 네임스페이스 | 용도 |
|---|---|---|---|
| `public-gateway` | .201 | frontend, storage, keycloak, demo | 서비스, 로그인, S3, kube-chatops 보안 실습용 데모 앱 |
| `admin-gateway` | .202 | cicd, monitoring, security, storage, kube-system, aiops, mlops, argo, kubescope | 관리 화면 |

Gateway 마다 `allowedRoutes` 로 HTTPRoute 를 붙일 수 있는 네임스페이스를 정해 뒀다. 목록에 없는 네임스페이스가 HTTPRoute 를 만들면 연결되지 않는다.

**네트워크 정책은 기본 차단.** 플랫폼 네임스페이스(storage, monitoring, security, cicd, external-secrets, keycloak)마다 모든 트래픽을 막는 `default-deny` 를 깔고, 필요한 통신만 `<ns>-netpol` 로 열었다. 테넌트 네임스페이스에도 같은 기본 차단이 깔려 있다([테넌트 구조](테넌트-구조)). 오퍼레이터 네임스페이스(cnpg-system, cert-manager, kserve, argo 등)에는 아직 차단을 걸지 않았다.

**일반 NetworkPolicy 로 안 되는 것은 CiliumNetworkPolicy 로.** Gateway 로 들어오는 트래픽, API 서버, 노드 자체는 네임스페이스가 아니라서 일반 NetworkPolicy 의 네임스페이스 선택자로 잡히지 않는다. Cilium 은 이런 대상을 "엔티티" 라는 이름으로 지정할 수 있다.

| 상황 | 쓴 규칙 |
|---|---|
| Gateway 에서 들어오는 요청 허용 | `fromEntities: [ingress]` |
| 오퍼레이터가 API 서버를 호출 | `toEntities: [kube-apiserver]` |
| Prometheus 가 kubelet, node-exporter 수집 | `toEntities: [host, remote-node]` |
| kube-chatops agent 가 Claude API 만 호출 | `toFQDNs: api.anthropic.com` |

마지막 항목은 외부 도메인 하나만 허용하는 규칙이다. Cilium 의 DNS 프록시가 DNS 응답을 보고 그 도메인의 IP 만 열어 준다. 그래서 같은 정책에 kube-dns 로 가는 DNS 규칙도 함께 넣었다.

**테넌트가 플랫폼 서비스를 쓰게 할 때는 플랫폼 쪽에서 연다.** monitoring 네임스페이스는 기본 차단이라, kube-chatops 의 MCP 서버가 Prometheus·Loki 를 조회하거나 agent 가 Tempo 로 트레이스를 보내려면 monitoring 쪽 진입 허용이 필요하다. 테넌트 저장소는 플랫폼 네임스페이스의 정책을 만들 수 없으니 플랫폼 저장소에 `monitoring/tenant-kube-chatops-ingress` 를 추가했다.

```mermaid
flowchart LR
  subgraph mcp["mcp ns"]
    M[MCP 서버]
  end
  subgraph aiops["aiops ns"]
    A[agent]
  end
  subgraph mlops["mlops ns"]
    TR[학습 파이프라인]
    PLN[policy-learn 파드]
    RJ[runtime-judge 파드]
  end
  subgraph ks["kubescope ns"]
    KB[backend 파드]
  end
  subgraph mon["monitoring ns: default-deny"]
    P[Prometheus :9090]
    L[Loki :3100]
    T[Tempo :4317 / 4318]
  end
  M --> P
  M --> L
  A --> T
  TR --> P
  PLN --> L
  RJ --> L
  KB --> P
  KB --> L
```

포트를 목적지 파드 기준으로 열었기 때문에 mcp 네임스페이스는 Prometheus 와 Loki 에만, aiops 네임스페이스는 Tempo 에만 닿는다.

쓰는 곳이 늘 때마다 같은 방식으로 하나씩 더했다. 뒤로 갈수록 네임스페이스 전체가 아니라 **그 파드만** 고르도록 좁혔다.

- `mlops` 의 학습 파이프라인이 Prometheus 에서 학습 데이터를 읽는다 (11-26).
- KubeScope 의 backend 파드가 Prometheus 에서 사용량 추이를 읽고(`kubescope-backend-ingress`, 12-02), Loki 에서 격리된 파드의 Tetragon 이벤트를 읽는다(`kubescope-backend-loki-ingress`, 12-04).
- `mlops` 의 정책 제안 학습 파드(`policy-learn`, 12-04)와 런타임 이상 판단 파드(`runtime-judge`, 12-05)가 Loki 에서 Tetragon 기록을 읽는다(`policy-learn-loki-ingress`, 앱 이름 두 개). 같은 `mlops` 의 다른 파드는 Loki 에 닿지 못한다. 이 기록이 어떻게 쓰이는지는 [Tetragon](Tetragon#라벨로-고르는-런타임-보호-12-04) 참고.

`cicd` 도 같은 방식이다. kube-chatops 수정안 루프의 agent 가 Argo CD API 로 앱의 소스와 렌더 결과를 읽어야 해서, `aiops` 의 agent 파드만 argocd-server 8080 에 들인다(`argocd-server-from-kube-chatops-agent`, 12-13). 계정과 권한은 [자동화 계정 권한](자동화-계정-권한) 참고.

반대 방향도 플랫폼이 연다. `storage` 의 MinIO 는 `mlops` 네임스페이스와 `aiops` 의 DB 파드(`aiops-pg`, 백업용)에서만 9000 포트로 들어올 수 있다(`minio-from-mlops`). `storage` 전체를 열면 MongoDB, Redis 까지 닿기 때문에 MinIO 파드만 골랐다.

## 결과

- `public-gateway` 192.168.123.201, `admin-gateway` 192.168.123.202 가 모두 Programmed 상태.
- 플랫폼 화면인 argocd, grafana, kibana, vault, minio, hubble, workflows 는 admin, auth, storage 는 public Gateway 에 붙어 있다. 이 HTTPRoute 들은 이 저장소(`components/networking/routes/`)에 있다.
- 테넌트 화면의 HTTPRoute 는 이 저장소에 없고 테넌트 네임스페이스에 있다: sapari, demo 는 public, n8n, mlflow, scope(KubeScope)는 admin. 12-04 기준 HTTPRoute 는 모두 14개다.
- kube-chatops agent 는 외부로 `api.anthropic.com` 에만 나갈 수 있다.

## 겪은 문제

**worker 노드가 NotReady, 파드 통신이 끊김.** 공유기 DHCP 가 worker 노드 IP 를 .106 에서 .100 으로 바꿨는데, Cilium 은 옛 IP 로 가는 경로를 계속 쓰고 있었다. worker 의 Cilium 파드를 재시작해 복구하고, 두 노드 IP 를 공유기에서 고정 할당했다.

**argo 의 HTTPRoute 가 `NotAllowedByListeners`.** Argo Workflows UI 용 HTTPRoute 를 만들었는데 Gateway 에 붙지 않았다. admin-gateway 의 `allowedRoutes` 에 argo 네임스페이스를 넣지 않았기 때문이다. 추가해서 해결했다.

**설정 파일과 실제 Cilium 이 달랐다 (11-27 해결).** 클러스터의 Cilium 은 VXLAN 터널(MTU 1350)로 돌고 있는데 `bootstrap/cilium-values.yaml` 에는 `native` 로 적혀 있었다. 이 파일로 `helm upgrade` 하면 라우팅 모드가 바뀐다. 파일을 실제에 맞추고(`routingMode: tunnel`, `MTU: 1350`, `bpf.masquerade`), `helm upgrade --dry-run=server` 의 렌더링을 현재 매니페스트와 비교해 지워지는 줄이 0 인 것을 확인한 뒤 Hubble 흐름 지표와 함께 올렸다(revision 13).

**VXLAN 터널에서 native routing 으로 (11-27).** 노드 2대가 직결선([노드 직결선](노드-직결선))으로 같은 L2 라서 파드 트래픽을 감쌀 이유가 없었다. 전환 전후를 iperf3 로 쟀다.

| 항목 | 터널 (VXLAN) | native |
|---|---|---|
| 노드 간 파드 처리량 (10초, 2회) | 1.55, 1.56 Gbps | 2.22, 2.35 Gbps |
| TCP MSS | 1248 | 1448 |
| 파드 MTU | 1350 | 1500 |

![노드 간 파드 처리량: VXLAN 1.55·1.56Gbps, native 2.22·2.35Gbps](images/cilium-native-throughput.png)

처리량이 약 47% 올랐다. 2.5G 링크를 거의 다 쓴다. 예상(5~15%)보다 컸던 이유는 캡슐화 50바이트보다 MTU 를 1350 으로 낮춰 둔 영향이 컸기 때문으로 보인다.

전환 자체는 값 3개(`routingMode`, `autoDirectNodeRoutes`, `MTU` 삭제)였다. `helm upgrade` 는 ConfigMap 만 바꾸고 agent 를 재시작하지 않아서, `kubectl rollout restart ds/cilium` 을 따로 해야 적용됐다. agent 두 개가 동시에 재시작해 13초 걸렸고, 재시작한 워크로드는 없었다. 기존 파드의 MTU 도 Cilium 이 바로 갱신했다. 절차와 되돌리기는 langGraph `docs/cilium-native-routing-runbook.md`.

native 는 노드가 같은 L2 에 있어야 한다. 다른 네트워크의 노드를 붙이면 터널로 되돌려야 한다.

**흐름 내보내기가 비어 있어 고장으로 오해했다 (12-06).** 켠 직후 Loki 에 흐름이 한 줄도 없어 설정이 틀린 줄 알았다. 집계를 쓰면 줄이 60초마다 한꺼번에 나오고, 집계 줄에는 흐름의 시각이 없어 Loki 가 받은 시각이 기록 시각이 된다. 1분 넘게 기다리자 나왔다. 그래서 KubeScope 는 내보내기가 비어 있을 때 "켠 직후 1분은 비어 있는 것이 정상" 이라고 안내한다.

## 기술 선택

- **포트 포워딩 대신 Cloudflare Tunnel.** 공인 IP 나 포트 개방 없이 HTTPS 공개가 된다. 대신 새 호스트를 열 때마다 터널 파일에 직접 추가해야 한다.
- **흐름 저장은 Hubble 내보내기 + 기존 로그 길.** 흐름만 따로 저장하는 도구를 더하지 않고, 이미 있는 Alloy → Loki 길에 실었다. 저장소와 보관 기간, 권한이 다른 로그와 같아진다.
- **Ingress 대신 Gateway API.** 입구 설정(플랫폼)과 경로 설정(테넌트)이 리소스 단위로 나뉘어, 테넌트는 HTTPRoute 만 만들고 Gateway 는 플랫폼이 관리할 수 있다.
