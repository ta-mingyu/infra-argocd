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
   helm install argocd . -n argocd -f values.yaml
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

## 제거 방법 (Uninstallation)

```bash
helm uninstall argocd -n argocd
kubectl delete namespace argocd
```
