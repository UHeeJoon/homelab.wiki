# 네트워크: Cilium, Gateway API, NetworkPolicy

## Cilium

- v1.19.4. **VXLAN 터널 모드** (실제 동작). `bootstrap/cilium-values.yaml`에는 `native`로 적혀 있어 **불일치** → 다음 `helm upgrade` 전에 맞출 것.
- kube-proxy 대체, Hubble UI (`hubble.ascode.click`).
- LB-IPAM: LoadBalancer IP 풀 192.168.123.200-210.

## 외부에서 들어오는 길

```mermaid
flowchart LR
  B([브라우저]) -->|https *.ascode.click| CF[Cloudflare]
  CF -->|Tunnel| T[kube-master PC<br/>cloudflared 설정 파일]
  T -->|http :80| PG[public-gateway .201]
  T -->|http :80| AG[admin-gateway .202]
  PG --> R1[HTTPRoute → Service]
  AG --> R2[HTTPRoute → Service]
```

HTTPRoute 만 만들면 클러스터 안에서만 보인다. 터널 파일에 호스트를 넣어야 밖에서 열린다.

## Gateway API

| Gateway | IP | 허용 네임스페이스 | 용도 |
|---|---|---|---|
| `public-gateway` | .201 | frontend, storage, keycloak | 서비스, 로그인, S3 |
| `admin-gateway` | .202 | cicd, monitoring, security, storage, kube-system, aiops, mlops, argo | 관리 화면 |

- 둘 다 HTTP 80. TLS 는 Cloudflare 에서 끝난다.
- 새 네임스페이스의 HTTPRoute 는 Gateway 의 `allowedRoutes`에 그 ns 를 넣어야 붙는다. 안 넣으면 Route 상태가 `NotAllowedByListeners`.

## Cloudflare Tunnel (외부 공개)

- `*.ascode.click`은 kube-master PC 의 **Cloudflare Tunnel 설정 파일**을 거쳐 외부에 나간다.
- HTTPRoute 를 만드는 것만으로는 외부에서 안 보인다. 터널 파일에 `hostname → http://<gateway IP>:80`을 직접 추가해야 한다.

| 호스트 | Gateway | 터널 등록 |
|---|---|---|
| argocd, grafana, kibana, vault, minio, hubble | admin .202 | 기존 |
| sapari, auth, storage | public .201 | 기존 |
| `n8n.ascode.click` (aiops) | admin .202 | 필요 시 추가 |
| `workflows.ascode.click` (argo) | admin .202 | 필요 시 추가 |

## NetworkPolicy 패턴

- 플랫폼 ns: `default-deny` + `<ns>-netpol`. 오퍼레이터 ns(cnpg-system, cert-manager, kserve, argo 등)에는 아직 deny 를 걸지 않았다.
- Cilium 특수 신원: 아래는 일반 NetworkPolicy 의 namespaceSelector 로 잡히지 않아 **CiliumNetworkPolicy** 로 연다.
  - Gateway 로 들어오는 트래픽: `fromEntities: [ingress]`
  - API 서버로 나가는 트래픽: `toEntities: [kube-apiserver]` (오퍼레이터, CNPG 인스턴스 매니저)
  - 노드(kubelet 10250, node-exporter 9100): `toEntities: [host, remote-node]`
  - 외부 도메인 하나만 허용: `toFQDNs: [{matchName: api.anthropic.com}]` + 같은 정책에 kube-dns 로 가는 DNS 규칙(`rules.dns`). Cilium DNS 프록시(`enable-l7-proxy: true`)가 응답을 보고 그 IP 만 연다. (kube-chatops agent)

## 테넌트 → 플랫폼 서비스 허용

플랫폼 ns 는 `default-deny` 라서 테넌트가 플랫폼 서비스를 쓰려면 **플랫폼 쪽 진입 허용**이 필요하다 (테넌트 저장소는 플랫폼 ns 정책을 만들 수 없음).

| 정책 (homelab) | 대상 파드 | 허용 | 이유 |
|---|---|---|---|
| `monitoring/tenant-kube-chatops-ingress` | prometheus, loki, tempo | mcp ns → 9090, 3100 / aiops ns → 4317, 4318 | MCP 서버의 메트릭·로그 조회, agent 의 트레이스 전송 (2026-11-26) |

포트는 목적지 파드 기준이라 mcp ns 는 9090/3100 을 여는 Prometheus, Loki 에만, aiops ns 는 Tempo 에만 닿는다.
