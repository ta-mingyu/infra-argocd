# ArgoCD Helm Chart (Wrapper)

이 차트는 공식 [ArgoCD Helm Chart](https://github.com/argoproj/argo-helm/tree/main/charts/argo-cd)를 감싸는(Wrapper) 차트입니다.
Kubernetes 환경에 ArgoCD를 배포하기 위해 사용됩니다.

## 전제 조건 (Prerequisites)

- Kubernetes 1.19+
- Helm 3.2.0+

## 설치 방법 (Installation)

1. **저장소 의존성 업데이트**
   차트를 설치하기 전에 의존성을 다운로드해야 합니다.
   ```bash
   helm dependency update
   ```

2. **차트 설치**
   `argocd` 네임스페이스를 생성하고 차트를 설치합니다.
   ```bash
   kubectl create namespace argocd
   helm upgrade --install argocd . -n argocd -f values.yaml
   ```

## 초기 접속 정보 (Initial Login)

- **Username**: `admin`
- **Password**: 아래 명령어로 초기 비밀번호를 확인할 수 있습니다.
  ```bash
  kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
  ```

## 설정 (Configuration)

`values.yaml` 파일을 수정하여 ArgoCD 설정을 변경할 수 있습니다.
주요 설정 항목은 다음과 같습니다.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `argo-cd.server.service.type` | ArgoCD Server 서비스 타입 | `NodePort` |
| `argo-cd.server.service.nodePortHttps` | ArgoCD Server NodePort 포트 | `31020` |
| `argo-cd.server.ingress.enabled` | Ingress 활성화 여부 | `false` |
| `argo-cd.redis.enabled` | 내장 Redis 사용 여부 | `true` |

더 자세한 설정은 공식 [ArgoCD Helm Chart values](https://github.com/argoproj/argo-helm/blob/main/charts/argo-cd/values.yaml)를 참고하세요.

## ArgoCD Image Updater 통합 (Integration)

이 차트는 `argocd-image-updater`를 포함하여 Harbor 레지스트리와의 연동을 통한 자동 이미지 업데이트를 지원합니다.

### 1. 전제 조건 (Prerequisites)
- Harbor 레지스트리 계정 (Robot Account 권장)
- Git 저장소 접근 토큰 (Write-Back 기능을 위해 필요)

### 2. Secret 생성 (Secret Creation)
Image Updater가 Harbor 및 Git에 접근하기 위해 필요한 Secret을 생성해야 합니다.

```bash
# 네임스페이스 변수 설정
ARGOCD_NAMESPACE="argocd"

# Secret 생성
kubectl create secret generic argocd-image-updater-secret \
  --namespace $ARGOCD_NAMESPACE \
  --from-literal=harbor-creds='username=<HARBOR_USERNAME>,password=<HARBOR_PASSWORD>' \
  --from-literal='<GIT_ACCESS_TOKEN>' \
  --dry-run=client -o yaml | kubectl apply -f -
```
> **주의**: `<HARBOR_USERNAME>`, `<HARBOR_PASSWORD>`, `<GIT_ACCESS_TOKEN>` 부분은 실제 값으로 변경해서 실행해야 합니다.

### 3. 사용 방법 (Usage)
ArgoCD Application 리소스에 다음 주석(Annotation)을 추가하여 자동 업데이트를 활성화합니다.

```yaml
metadata:
  annotations:
    argocd-image-updater.argoproj.io/image-list: <APP_NAME>=<HARBOR_URL>/<IMAGE_NAME>
    argocd-image-updater.argoproj.io/write-back-method: git
```

## 제거 방법 (Uninstallation)

```bash
helm uninstall argocd -n argocd
kubectl delete namespace argocd
```
