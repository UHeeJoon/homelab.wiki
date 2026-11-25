# 네트워크: Cilium, Gateway API, NetworkPolicy

## Cilium

- v1.19.4. **VXLAN 터널 모드** (실제 동작). `bootstrap/cilium-values.yaml`에는 `native`로 적혀 있어 **불일치** → 다음 `helm upgrade` 전에 맞출 것.
- kube-proxy 대체, Hubble UI (`hubble.ascode.click`).
- LB-IPAM: LoadBalancer IP 풀 192.168.123.200-210.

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
