# MinIO와 백업

> 클러스터 안의 S3 저장소. 로그·트레이스, PostgreSQL 백업과 WAL, 모델 학습 데이터가 여기에 쌓인다. 쓰는 쪽마다 버킷과 사용자를 따로 두고, 12-14 에는 거의 빈 WAL 이 볼륨을 채운 것을 압축과 확장으로 막았다.
> MinIO operator + tenant 차트 7.1.1 (ns `storage`) · CloudNativePG Barman Cloud 플러그인 · `apps/data/minio.yaml`, `components/data/minio/values.yaml`, `components/data/minio-provision/job.yaml`, `components/data/postgresql/postgres-cluster.yaml`

## 풀려는 문제

Loki, Tempo, PostgreSQL 백업은 모두 S3 같은 객체 저장소를 원한다. 집 클러스터에는 클라우드 S3 가 없다.
쓰는 쪽이 늘면서 두 가지가 더 필요해졌다. 테넌트가 플랫폼의 버킷을 읽거나 지울 수 없어야 하고, 볼륨이 차오르면 먼저 알아야 한다.

## 동작 방식

```mermaid
flowchart LR
  subgraph storage["storage ns"]
    PC[(postgres-cluster<br/>CNPG 인스턴스 2)]
    M[("MinIO myminio<br/>서버 2 × 볼륨 2<br/>longhorn-prod")]
    JOB[minio-provision Job<br/>버킷·사용자·정책]
  end
  subgraph monitoring["monitoring ns"]
    LK[Loki]
    TP[Tempo]
  end
  subgraph aiops["aiops ns"]
    APG[(aiops-pg)]
  end
  subgraph mlops["mlops ns"]
    ML[학습 파이프라인 · MLflow]
  end
  PC -->|"Barman 플러그인<br/>매일 02:00 전체 + WAL, gzip"| M
  APG -->|"Barman 플러그인<br/>버킷 aiops-pg-backup"| M
  LK --> M
  TP --> M
  ML -->|"버킷 mlops"| M
  JOB -.->|mc admin| M
```

| 쓰는 곳 | 버킷 | 자격 증명 |
|---|---|---|
| 플랫폼 PostgreSQL `postgres-cluster` | `postgres-backup` (보존 7일) | Vault → ESO Secret `minio-credentials` |
| Loki, Tempo | 각자 버킷 | Vault → ESO (`loki-minio`, `tempo-minio`) |
| kube-chatops `mlops` | `mlops` | 전용 사용자, 정책 `mlops-rw` (이 버킷만) |
| kube-chatops `aiops-pg` | `aiops-pg-backup` | 전용 사용자, 정책 `aiops-pg-backup-rw` (이 버킷만) |

- **서버 2개가 노드마다 하나씩.** `podAntiAffinity` 와 `topologySpreadConstraints` 로 같은 노드에 두 서버가 뜨지 않게 했다. 서버마다 Longhorn 볼륨 2개다.
- **버킷과 사용자는 Job 이 맞춘다.** `minio-provision` Job 이 Argo CD 동기화 때마다 돌아 버킷, 사용자, 정책을 만든다. 여러 번 돌아도 결과가 같다. 테넌트 사용자의 키는 Vault 의 테넌트 경로에 있고, 테넌트는 같은 값을 자기 SecretStore 로 읽는다.
- **테넌트는 MinIO 파드에만 닿는다.** `storage` 에는 MongoDB, Redis 도 있어서 네임스페이스 전체가 아니라 MinIO 파드의 9000 포트만 연다(`minio-from-mlops`: `mlops` 네임스페이스, `aiops` 의 `aiops-pg` 파드).

## 한 일

**백업을 Barman Cloud 플러그인으로 (12-03).** CloudNativePG 1.30 에서 Cluster 안의 백업 설정(`backup.barmanObjectStore`)이 없어졌다. 1.30.2 로 올리기 전에 백업과 WAL 보관을 플러그인으로 옮겼다. 저장 위치는 `ObjectStore postgres-backup` 리소스에 두고, `ScheduledBackup` 이 매일 02:00 에 `method: plugin` 으로 전체 백업을 받는다. 같은 날 `aiops-pg` 용 전용 버킷과 사용자를 만들어, 테넌트 DB 백업이 플랫폼 MinIO 전체 권한을 갖지 않게 했다.

**WAL 보관 경로를 새 이름으로 (12-01).** 클러스터를 initdb 로 다시 만든 뒤 WAL 보관이 거부되고 있었다. 기존 경로가 비어 있지 않아서다. `serverName` 을 `postgres-cluster-20261125` 로 바꿔 새 경로에 쓰게 했고, 이전 경로의 파일은 건드리지 않았다.

**WAL·전체 백업 gzip 압축 (12-14).** 아래 볼륨 경고의 원인이 압축 없이 올라가는 거의 빈 WAL 이었다. `postgres-cluster`(이 저장소 PR #15)와 `aiops-pg`(테넌트 저장소) 둘 다 `wal.compression: gzip`, `data.compression: gzip` 을 켰다. 복구할 때는 플러그인이 푼다.

## 결과

### MinIO 볼륨이 차오름 (12-14)

`KubePersistentVolumeFillingUp` 이 MinIO 볼륨 4개(각 10Gi) 모두에서 울렸다. 모두 85% 를 넘었고, 7일 동안 4.9GiB 에서 8.9GiB 로 늘었다.

`aiops-pg` 의 DB 는 130MiB 인데 `archive_timeout` 이 5분이었다. 쓰기가 거의 없어도 5분마다 WAL 파일이 넘어가고, 16MiB 짜리 거의 빈 WAL 이 하루 162개씩 압축 없이 올라갔다. 보존 기간이 14일이고 12-03 에 보관을 시작했으니 12-17 까지는 지워지는 것 없이 쌓이기만 하는 구간이었다.

1. WAL·전체 백업을 gzip 으로 압축했다. 볼륨 증가가 시간당 239MiB 에서 75MiB 로 줄었다.
2. 그래도 이미 91% 라 이틀 안에 찰 상황이었다. MinIO PVC 4개를 10Gi 에서 20Gi 로 온라인 확장했다(Longhorn, 재시작 없음). 사용률은 45% 가 됐다.
3. tenant values 의 `size: 10Gi` 는 그대로 두고 주석으로 실제 크기를 적었다(PR #16). StatefulSet 의 `volumeClaimTemplates` 는 바꿀 수 없어서, 값을 바꾸면 동기화만 실패한다. 다시 넓힐 때도 PVC 를 직접 patch 한다.

![MinIO 볼륨: 시간당 증가 239→75MiB, 사용률 91%→45%](images/minio-volume.png)

### 재부팅 뒤 백업 실패 (12-10)

두 노드를 껐다 켠 직후 MinIO 가 준비되기 전에 정기 백업 두 번(02:00·02:30)이 돌다 실패했다. 수동 Backup 두 개로 다시 받아 `LastBackupSucceeded` 를 되돌렸다. 경과는 [운영 기록](운영-기록#장비-재부팅-뒤-redis-볼륨이-살아나지-않음-12-10).

## 겪은 문제와 남은 것

- **압축 전 WAL 은 보존 기간이 지나야 빠진다.** 12-17 부터 지워지면 사용률이 더 내려가야 한다. 증가가 멈췄는지 다시 볼 일이 남았다.
- **버킷별 크기를 지표로 보지 않는다.** Prometheus 가 MinIO 버킷 지표를 모으지 않아, 이번에도 어느 버킷이 커지는지는 PVC 알림 뒤에 직접 찾았다.
- **클러스터 밖 백업이 없다.** MinIO 도 같은 두 노드의 Longhorn 볼륨이라, 두 노드를 함께 잃으면 백업도 함께 잃는다.
- **Mimir 는 이 문제의 답이 아니다.** 지표를 MinIO 에 더 쌓는 도구라 볼륨 압박을 늘린다.

## 기술 선택

- **클라우드 S3 대신 클러스터 안 MinIO.** 비용과 외부 의존 없이 S3 API 를 쓴다. 대신 같은 하드웨어 위라 장애 대비 백업은 아니다.
- **루트 사용자 하나 대신 쓰는 곳마다 사용자와 버킷.** 테넌트 자격 증명이 새도 그 버킷만 닿는다.
- **WAL 보관 주기를 늘리기 대신 압축.** `archive_timeout` 을 늘리면 장애 때 잃는 데이터 구간이 길어진다. 압축은 복구 시점을 그대로 두고 크기만 줄인다.
