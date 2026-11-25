# homelab 위키

홈랩 쿠버네티스 플랫폼에서 **무엇을, 어떻게, 왜** 구성했는지 기록한다.
매니페스트 자체는 저장소에 있고, 여기에는 설계 이유와 운영 방법, 겪은 문제를 남긴다.

## 클러스터 한눈에

| 항목 | 값 |
|---|---|
| 노드 | `kube-master` 192.168.123.105, `kube-worker` 192.168.123.100 (kubeadm, Kubernetes v1.35.2) |
| 노드 네트워크 | 둘 다 **WiFi만** 사용 (`wlp1s0`). 유선(`eno1`)은 꺼져 있음 → [스토리지 Longhorn](스토리지-Longhorn) 참고 |
| CNI | Cilium v1.19.4, VXLAN 터널 모드, kube-proxy 대체 |
| 배포 | Argo CD v3.4.3 (ns `cicd`), 이 저장소의 `release` 브랜치를 읽음 |
| 외부 진입 | Cilium Gateway → Cloudflare Tunnel → `*.ascode.click` |

## 문서

| 문서 | 내용 |
|---|---|
| [GitOps 배포 흐름](GitOps-배포-흐름) | Argo CD app-of-apps, AppProject, CI 승격, 동기화 옵션 |
| [테넌트 구조](테넌트-구조) | 플랫폼과 애플리케이션 저장소 분리, sapari, kube-chatops |
| [비밀 값 Vault와 ESO](비밀-값-Vault-ESO) | Vault, External Secrets, 테넌트 격리 |
| [네트워크](네트워크-Cilium-Gateway) | Cilium, Gateway API, LB-IPAM, NetworkPolicy, Cloudflare Tunnel |
| [스토리지 Longhorn](스토리지-Longhorn) | StorageClass, WiFi 복제 문제와 임시 조치 |
| [cert-manager](cert-manager) | 인증서 발급 (KServe 웹훅) |
| [KServe](KServe) | 모델 서빙 (Standard 모드) |
| [Argo Workflows](Argo-Workflows) | 학습 파이프라인 실행 |
| [운영 기록](운영-기록) | 장애와 원인, 해결 |

## 관련 저장소

- [kube-chatops](https://github.com/UHeeJoon/kube-chatops) (소스), [kube-chatops-deploy](https://github.com/UHeeJoon/kube-chatops-deploy) (배포 매니페스트)
- GitLab `sagopanda/sapari-helm-manifest` (sapari 앱)
