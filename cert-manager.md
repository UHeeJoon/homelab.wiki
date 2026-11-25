# cert-manager

## 구성

- jetstack 차트 **v1.21.3**, ns `cert-manager` (`apps/operators/cert-manager.yaml`, 2026-11-25 설치).
- Pod 3개: `cert-manager`(발급), `cainjector`(웹훅 설정에 CA 주입), `webhook`(Certificate 리소스 검증).

## 용도

- **KServe 가 필수로 요구**한다. KServe 컨트롤러의 admission 웹훅은 TLS 인증서가 필요하고, KServe 차트는 그 인증서를 cert-manager 리소스(`Issuer selfsigned-issuer` + `Certificate serving-cert` → Secret `kserve-webhook-server-cert`)로 만든다.
- 나중에 내부 TLS 가 필요해지면 같은 도구로 발급한다. 외부 TLS 는 지금 Cloudflare 가 담당하므로 공개 인증서(ACME) 발급은 아직 설정하지 않았다.

## 주요 설정

| 값 | 설정 | 이유 |
|---|---|---|
| `crds.enabled: true`, `crds.keep: true` | 차트가 CRD 설치, App 삭제 시에도 CRD 유지 | CRD 가 지워지면 모든 Certificate 가 같이 지워진다 |
| requests 10m, limit 128~256Mi | 작게 | 발급량이 적은 홈랩 |
| `prometheus.servicemonitor.enabled` | 메트릭 수집 | 인증서 만료 알림에 사용 가능 (`certmanager_certificate_expiration_timestamp_seconds`) |

## 확인

```bash
kubectl -n kserve get certificate,issuer       # READY True 여야 KServe 웹훅이 동작
```

KServe 컨트롤러 Pod 는 인증서 Secret 이 생길 때까지 잠깐 `FailedMount`가 나는데, 발급되면 스스로 뜬다 (설치 직후 정상 현상).
