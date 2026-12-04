# KServe

> 학습한 머신러닝 모델을 표준 추론 API 로 띄워 주는 도구. kube-chatops 의 이상 탐지 모델을 서빙하기 위해 설치했다.
> KServe v0.21.0 (ns `kserve`) · `apps/operators/kserve-crd.yaml`, `apps/operators/kserve.yaml` · 2026-11-25 설치

## 풀려는 문제

kube-chatops 프로젝트에는 메트릭에서 이상을 찾는 모델이 있다(설치 당시에는 예정이었고 11-26 에 첫 모델을 올렸다). 모델을 서빙하려면 보통 Flask 나 FastAPI 로 서버를 직접 만들고, 모델 파일 다운로드, 헬스체크, API 형식을 다 손으로 구현해야 한다.
또 모델을 새 버전으로 바꾼 기록이 Git 에 남았으면 했다.

KServe 는 이 부분을 맡아 준다. `InferenceService` 리소스 하나에 "이 모델 파일을 이 형식으로 띄워라" 라고 쓰면, 모델 다운로드, 헬스체크, 표준 추론 프로토콜(v1/v2)을 KServe 가 처리한다. 모델 교체는 `storageUri` 한 줄 변경이고, 그 변경이 테넌트 저장소에 커밋으로 남는다.

## 동작 방식

```mermaid
flowchart LR
  subgraph platform["플랫폼: homelab"]
    CM[cert-manager] -->|웹훅 인증서| KC[KServe 컨트롤러]
    CRD[kserve-crd App<br/>CRD 만]
  end
  subgraph mlops["테넌트: mlops ns"]
    IS[InferenceService<br/>anomaly]
    D[Deployment + Service<br/>anomaly-predictor]
  end
  MINIO[(MinIO<br/>모델 파일)]
  MCP[mcp-anomaly]
  CRD -.->|먼저 설치| KC
  IS -->|감시| KC
  KC -->|생성| D
  MINIO -->|storage-initializer 가 다운로드| D
  MCP -->|"/v1/models/anomaly:predict"| D
```

1. 테넌트 저장소(kube-chatops-deploy `mlops/`)에 `InferenceService` 를 둔다.
2. KServe 컨트롤러가 이를 보고 일반 Deployment 와 Service `<이름>-predictor` 를 만든다.
3. 파드가 뜰 때 storage-initializer 가 MinIO 에서 모델 파일을 내려받는다.
4. 클러스터 안의 MCP 서버가 `http://anomaly-predictor.mlops.svc.cluster.local/v1/models/anomaly:predict` 로 호출한다.

```yaml
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata: { name: anomaly, namespace: mlops }
spec:
  predictor:
    model:
      modelFormat: { name: sklearn }
      storageUri: s3://mlflow-artifacts/<run>/model   # MinIO
```

## 한 일

**Standard 모드로 설치.** KServe 의 기본값은 Serverless 모드인데, 이 모드는 Knative 와 Istio 가 함께 있어야 한다. 2노드 홈랩에 둘을 더 올리기는 과해서 `deploymentMode: Standard`(예전 이름 RawDeployment)를 골랐다. InferenceService 가 평범한 Deployment + Service(+HPA)로 바뀌는 모드다. 대신 요청이 없을 때 0개로 줄이는 기능과 카나리 트래픽 분할은 쓸 수 없다.

**외부 노출은 하지 않음.** `gateway.disableIngressCreation: true` 로 KServe 가 Ingress 나 HTTPRoute 를 만들지 않게 했다. 모델은 클러스터 안의 MCP 서버만 호출한다.

**CRD 를 별도 App 으로.** 차트를 `kserve-crd`(CRD 만)와 `kserve-resources`(컨트롤러, 웹훅, 설정)로 나눠 App 두 개로 설치했다. CRD 가 먼저 깔리고, 컨트롤러 App 을 지워도 CRD 와 InferenceService 들이 남는다. CRD App 은 `prune: false` 로 Argo CD 가 지우지 않게 했다.

**설치 순서 문제를 재시도로 해결.** KServe 차트는 cert-manager 의 Certificate 리소스를 포함한다. cert-manager CRD 가 아직 없으면 첫 동기화가 실패하므로, `SkipDryRunOnMissingResource` 와 재시도(`retry`)를 걸어 cert-manager 가 준비되면 자연히 맞춰지게 했다.

**storage-initializer 이미지 고정 (12-03).** 모델을 내려받는 init 컨테이너(storage-initializer)는 KServe 가 `mlops` 의 파드에 끼워 넣는다. `mlops` 는 [Kyverno](Kyverno) 가 digest 고정을 강제하므로 차트 값에서 이 이미지를 digest 로 적었다. 차트를 올릴 때 같이 바꿔야 한다.

**OCI 차트 등록.** KServe 차트는 `ghcr.io/kserve/charts` OCI 저장소에 있어서 Argo CD 에 OCI Helm 저장소로 따로 등록했다. [GitOps 배포 흐름](GitOps-배포-흐름) 참고.

## 결과

- `kserve-controller-manager` 파드 1개(manager + kube-rbac-proxy)가 Running.
- 웹훅 인증서 `serving-cert` 가 READY. [cert-manager](cert-manager) 참고.
- 11-26 첫 모델 `demo-anomaly` 를 서빙 중이다. 기본 런타임 대신 kube-chatops CI 가 빌드·서명한 예측 서버 이미지를 쓰고, storage-initializer 는 ServiceAccount 에 붙인 S3 Secret 으로 MinIO 전용 사용자(버킷 `mlops` 만 접근)로 모델을 받는다. 자세한 내용은 [kube-chatops 위키: 이상 탐지 모델](https://github.com/UHeeJoon/kube-chatops/wiki/이상-탐지-모델).

## 겪은 문제

**Argo CD 컨트롤러 OOM.** KServe 를 설치하며 CRD 가 늘자 Argo CD 컨트롤러가 메모리 부족으로 반복해서 죽었다. KServe 자체 문제는 아니지만 계기가 됐다. [운영 기록](운영-기록) 참고.

## 기술 선택

- **직접 만든 Flask/FastAPI 서버 대신 KServe.** 모델 다운로드, 헬스체크, 표준 프로토콜, 런타임 교체를 직접 구현하지 않아도 된다.
- **Serverless 모드 대신 Standard 모드.** Knative, Istio 없이 돌릴 수 있다. scale-to-zero 와 카나리 분할을 포기했다.
