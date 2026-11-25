# KServe

## 무엇을

- KServe **v0.21.0**, ns `kserve` (2026-11-25 설치). OCI Helm 차트 두 개:
  - `kserve-crd` (`apps/operators/kserve-crd.yaml`): CRD 만. `prune: false`.
  - `kserve-resources` (`apps/operators/kserve.yaml`): 컨트롤러, 웹훅, 설정 ConfigMap `inferenceservice-config`.
- 컨트롤러 Pod 1개 (`kserve-controller-manager`, manager + kube-rbac-proxy).

## 왜

- kube-chatops 의 이상 탐지 모델(Day 4)을 **표준 추론 API**로 서빙하기 위해서. 모델 버전 교체를 `InferenceService`의 `storageUri` 변경 하나로 할 수 있고, 이 변경이 Git(kube-chatops-deploy)에 남는다.
- 직접 Flask/FastAPI 서버를 만드는 것보다: 모델 다운로드(storage-initializer), 헬스체크, 표준 프로토콜(v1/v2), 런타임 교체를 KServe 가 맡는다.

## 어떻게: 설정과 이유

| 값 | 설정 | 이유 |
|---|---|---|
| `deploymentMode: Standard` | 예전 이름 RawDeployment | **Knative, Istio 없이** InferenceService → 일반 Deployment + Service (+HPA). 기본값 Serverless 는 Knative/Istio 가 필요해 2노드 홈랩에 과하다. 대신 scale-to-zero, 카나리 트래픽 분할은 없다 |
| `gateway.disableIngressCreation: true` | Ingress/HTTPRoute 를 만들지 않음 | 모델은 클러스터 안에서만 호출한다 (mcp-anomaly → 모델) |
| CRD 를 별도 App 으로 | `kserve-crd` | CRD 가 먼저 설치되고, 컨트롤러 App 을 지워도 CRD(와 모든 InferenceService)가 남게 |
| `SkipDryRunOnMissingResource`, `retry` | 컨트롤러 App | cert-manager CRD 가 아직 없을 때 첫 동기화가 실패해도 재시도로 수렴 |
| 의존성 | [cert-manager](cert-manager) | 웹훅 인증서 |

## 사용 방법 (Day 4 예정)

테넌트 저장소(kube-chatops-deploy `mlops/`)에 `InferenceService`를 둔다.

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

- Standard 모드에서 만들어지는 것: Deployment/Service `<이름>-predictor`.
- 호출: `http://anomaly-predictor.mlops.svc.cluster.local/v1/models/anomaly:predict`
- 아직 할 일: `ServingRuntime`(기본 런타임은 차트가 설치하지 않았다), MinIO 자격(ServiceAccount + S3 Secret), `mlops` 네트워크 정책(storage-initializer → MinIO, mcp → predictor).
