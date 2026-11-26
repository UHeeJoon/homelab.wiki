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

**LoadBalancer IP 를 집 네트워크에서.** 클라우드가 아니라 LoadBalancer 타입 서비스에 IP 를 줄 곳이 없다. Cilium 의 LB-IPAM 으로 공유기 대역의 192.168.123.200-210 을 풀로 잡고, Gateway 두 개에 고정 IP 를 줬다.

**입구를 둘로 나눔.**

| Gateway | IP | 붙을 수 있는 네임스페이스 | 용도 |
|---|---|---|---|
| `public-gateway` | .201 | frontend, storage, keycloak | 서비스, 로그인, S3 |
| `admin-gateway` | .202 | cicd, monitoring, security, storage, kube-system, aiops, mlops, argo | 관리 화면 |

Gateway 마다 `allowedRoutes` 로 HTTPRoute 를 붙일 수 있는 네임스페이스를 정해 뒀다. 목록에 없는 네임스페이스가 HTTPRoute 를 만들면 연결되지 않는다.

**네트워크 정책은 기본 차단.** 플랫폼 네임스페이스마다 모든 트래픽을 막는 `default-deny` 를 깔고, 필요한 통신만 `<ns>-netpol` 로 열었다. 오퍼레이터 네임스페이스(cnpg-system, cert-manager, kserve, argo 등)에는 아직 차단을 걸지 않았다.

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
  subgraph mon["monitoring ns: default-deny"]
    P[Prometheus :9090]
    L[Loki :3100]
    T[Tempo :4317 / 4318]
  end
  M --> P
  M --> L
  A --> T
```

포트를 목적지 파드 기준으로 열었기 때문에 mcp 네임스페이스는 Prometheus 와 Loki 에만, aiops 네임스페이스는 Tempo 에만 닿는다.

## 결과

- `public-gateway` 192.168.123.201, `admin-gateway` 192.168.123.202 가 모두 Programmed 상태.
- argocd, grafana, kibana, vault, minio, hubble 은 admin, sapari, auth, storage 는 public Gateway 를 거쳐 터널로 공개돼 있다.
- kube-chatops agent 는 외부로 `api.anthropic.com` 에만 나갈 수 있다.

## 겪은 문제

**worker 노드가 NotReady, 파드 통신이 끊김.** 공유기 DHCP 가 worker 노드 IP 를 .106 에서 .100 으로 바꿨는데, Cilium 은 옛 IP 로 가는 경로를 계속 쓰고 있었다. worker 의 Cilium 파드를 재시작해 복구하고, 두 노드 IP 를 공유기에서 고정 할당했다.

**argo 의 HTTPRoute 가 `NotAllowedByListeners`.** Argo Workflows UI 용 HTTPRoute 를 만들었는데 Gateway 에 붙지 않았다. admin-gateway 의 `allowedRoutes` 에 argo 네임스페이스를 넣지 않았기 때문이다. 추가해서 해결했다.

**설정 파일과 실제 Cilium 이 달랐다 (11-27 해결).** 클러스터의 Cilium 은 VXLAN 터널(MTU 1350)로 돌고 있는데 `bootstrap/cilium-values.yaml` 에는 `native` 로 적혀 있었다. 이 파일로 `helm upgrade` 하면 라우팅 모드가 바뀐다. 파일을 실제에 맞추고(`routingMode: tunnel`, `MTU: 1350`, `bpf.masquerade`), `helm upgrade --dry-run=server` 의 렌더링을 현재 매니페스트와 비교해 지워지는 줄이 0 인 것을 확인한 뒤 Hubble 흐름 지표와 함께 올렸다(revision 13).

**VXLAN 터널에서 native routing 으로 (11-27).** 노드 2대가 직결선으로 같은 L2 라서 파드 트래픽을 감쌀 이유가 없었다. 전환 전후를 iperf3 로 쟀다.

| 항목 | 터널 (VXLAN) | native |
|---|---|---|
| 노드 간 파드 처리량 (10초, 2회) | 1.55, 1.56 Gbps | 2.22, 2.35 Gbps |
| TCP MSS | 1248 | 1448 |
| 파드 MTU | 1350 | 1500 |

처리량이 약 47% 올랐다. 2.5G 링크를 거의 다 쓴다. 예상(5~15%)보다 컸던 이유는 캡슐화 50바이트보다 MTU 를 1350 으로 낮춰 둔 영향이 컸기 때문으로 보인다.

전환 자체는 값 3개(`routingMode`, `autoDirectNodeRoutes`, `MTU` 삭제)였다. `helm upgrade` 는 ConfigMap 만 바꾸고 agent 를 재시작하지 않아서, `kubectl rollout restart ds/cilium` 을 따로 해야 적용됐다. agent 두 개가 동시에 재시작해 13초 걸렸고, 재시작한 워크로드는 없었다. 기존 파드의 MTU 도 Cilium 이 바로 갱신했다. 절차와 되돌리기는 langGraph `docs/cilium-native-routing-runbook.md`.

native 는 노드가 같은 L2 에 있어야 한다. 다른 네트워크의 노드를 붙이면 터널로 되돌려야 한다.

## 기술 선택

- **포트 포워딩 대신 Cloudflare Tunnel.** 공인 IP 나 포트 개방 없이 HTTPS 공개가 된다. 대신 새 호스트를 열 때마다 터널 파일에 직접 추가해야 한다.
- **Ingress 대신 Gateway API.** 입구 설정(플랫폼)과 경로 설정(테넌트)이 리소스 단위로 나뉘어, 테넌트는 HTTPRoute 만 만들고 Gateway 는 플랫폼이 관리할 수 있다.
