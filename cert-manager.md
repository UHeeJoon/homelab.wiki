# cert-manager

> 쿠버네티스 안에서 TLS 인증서를 자동으로 발급하고 갱신하는 도구. 지금은 KServe 웹훅 인증서를 만드는 데 쓴다.
> cert-manager v1.21.3 (jetstack 차트, ns `cert-manager`) · `apps/operators/cert-manager.yaml` · 2026-11-25 설치

## 풀려는 문제

모델 서빙 도구인 [KServe](KServe) 를 설치하려면 cert-manager 가 먼저 있어야 했다.

KServe 컨트롤러에는 **admission 웹훅**이 있다. 사용자가 `InferenceService` 를 만들 때 API 서버가 그 내용을 KServe 에 보내 검사받는 장치인데, API 서버는 웹훅을 HTTPS 로만 호출한다. 그래서 KServe 에 TLS 인증서가 필요하고, KServe 차트는 그 인증서를 cert-manager 리소스로 요청하도록 만들어져 있다.

외부 HTTPS 는 Cloudflare 가 이미 처리하고 있어서, 공개 인증서 발급(Let's Encrypt 같은 ACME)은 설정하지 않았다.

## 동작 방식

```mermaid
flowchart LR
  subgraph kserve["kserve ns: KServe 차트가 만듦"]
    I[Issuer<br/>selfsigned-issuer]
    C[Certificate<br/>serving-cert]
    S[Secret<br/>kserve-webhook-server-cert]
    K[KServe 컨트롤러 파드]
    W[웹훅 설정]
  end
  CM[cert-manager] -->|Certificate 를 보고 발급| S
  I --> C
  C --> CM
  S -->|마운트| K
  CJ[cainjector] -->|CA 주입| W
  API[kube-apiserver] -->|HTTPS 로 검사 요청| K
```

cert-manager 는 파드 세 개로 돈다.

- `cert-manager`: Certificate 리소스를 보고 실제로 인증서를 발급해 Secret 으로 저장한다.
- `cainjector`: 웹훅 설정에 CA 를 넣어 준다. 그래야 API 서버가 KServe 의 인증서를 믿는다.
- `webhook`: cert-manager 자신의 리소스(Certificate 등)가 올바른지 검사한다.

## 한 일

**CRD 를 남기도록.** cert-manager 의 CRD 를 차트가 설치하게 하고(`crds.enabled`), App 을 지워도 CRD 는 남게(`crds.keep`) 했다. CRD 가 지워지면 그 종류의 리소스, 즉 모든 Certificate 가 함께 지워지기 때문이다.

**작게.** 홈랩이라 발급량이 적다. CPU request 10m, 메모리 limit 128~256Mi 로 잡았다.

**메트릭 수집.** ServiceMonitor 를 켜서 Prometheus 가 수집한다. 인증서 만료 시각 메트릭(`certmanager_certificate_expiration_timestamp_seconds`)이 있어서 나중에 만료 알림을 걸 수 있다.

## 결과

```bash
kubectl -n kserve get certificate,issuer
```

```
certificate.cert-manager.io/serving-cert   True    kserve-webhook-server-cert
issuer.cert-manager.io/selfsigned-issuer   True
```

둘 다 READY 가 True 이고, KServe 컨트롤러가 정상으로 떠 있다.

## 겪은 문제

**설치 직후 KServe 컨트롤러가 `FailedMount`.** 인증서 Secret 이 아직 발급되지 않아 컨트롤러 파드가 볼륨을 붙이지 못한 것이다. cert-manager 가 인증서를 발급하자 파드가 스스로 떴다. 설치 순서상 생기는 정상적인 지연이라 따로 손대지 않았다.
