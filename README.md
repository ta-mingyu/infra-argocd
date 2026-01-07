# ArgoCD Helm Chart (Wrapper)

이 차트는 공식 [ArgoCD Helm Chart](https://github.com/argoproj/argo-helm/tree/main/charts/argo-cd)를 감싸는(Wrapper) 차트입니다. 사설 Harbor 레지스트리와 연동하여 **ArgoCD Image Updater(Operator 모드)**를 통한 자동 이미지 업데이트 기능을 제공합니다.

## 1. 전제 조건 (Prerequisites)

- **Kubernetes**: 1.19+
- **Helm**: 3.2.0+
- **Harbor**: 사설 레지스트리 (`10.175.232.21:31030`)
- **Git Repository**: 이미지 업데이트 내역을 기록(Write-Back)할 저장소

## 2. 시크릿 생성 (Essential Secrets)

Image Updater가 Harbor에서 이미지를 조회하고 Git에 커밋하기 위해 필요한 인증 정보를 생성합니다. **반드시 `username`, `password`, `git-token` 키를 각각 분리하여 생성해야 합니다.**

```bash
# 네임스페이스 변수 설정
ARGOCD_NAMESPACE="argocd"

# 기존 시크릿 삭제 (중복 방지)
kubectl delete secret argocd-image-updater-secret -n $ARGOCD_NAMESPACE --ignore-not-found

# 신규 시크릿 생성
kubectl create secret generic argocd-image-updater-secret \
  --namespace $ARGOCD_NAMESPACE \
  --from-literal=username='<HARBOR_USERNAME>' \
  --from-literal=password='<HARBOR_PASSWORD>' \
  --from-literal=git-token='<GIT_ACCESS_TOKEN>'
```

## 3. 설치 및 배포 (Installation)

### 저장소 의존성 업데이트

```bash
helm dependency update
```

차트 설치 argocd 네임스페이스에 통합된 values.yaml 설정을 적용하여 설치합니다.

```bash
kubectl create namespace argocd --dry-run=client -o yaml | kubectl apply -f -
helm upgrade --install argocd . -n argocd -f values.yaml
```

### 자동 이미지 업데이트 설정 (CRD 방식)
현재 시스템은 Operator 모드로 동작하므로, ArgoCD Application 주석(Annotation) 대신 ImageUpdater 커스텀 리소스를 통해 자동화를 관리합니다.

ImageUpdater 리소스 예시 (Umbrella Chart 대응)
latest 태그 환경에서는 이미지의 SHA 값이 변경될 때 업데이트를 감지하는 digest 전략이 필수입니다.

```
apiVersion: argocd-image-updater.argoproj.io/v1alpha1
kind: ImageUpdater
metadata:
  name: edge-client-updater
  namespace: argocd
spec:
  applicationRefs:
    - namePattern: "edge-client" # ArgoCD Application 이름
  namespace: argocd
  writeBackConfig:
    method: git
  images:
    - imageName: "10.175.232.21:31030/edge-client/svc-auth-prod"
      alias: "svc-auth"
      updateStrategy: "digest"
      manifestTargets:
        helm:
          name: "svc-auth.image.repository"
          tag: "svc-auth.image.tag"
    - imageName: "10.175.232.21:31030/edge-client/cm-config-prod"
      alias: "cm-config"
      updateStrategy: "digest"
      manifestTargets:
        helm:
          name: "cm-config.image.repository"
          tag: "cm-config.image.tag"
```

### 주요 설정 (values.yaml)
values.yaml 내 argocd-image-updater 섹션에서 레지스트리 통신 및 인증 방식을 정의합니다.

|Parameter|Description|Default|
|---|---|---|
|config.registries[0].insecure|사설 인증서 검증 무시 여부|true|
|config.registries[0].credentials|인증 시크릿 경로 (secret:argocd/이름)|필수|
|extraArgs|--argocd-namespace=argocd 등 실행 인자|필수|

### 트러블슈팅 (Troubleshooting)
x509: certificate signed by unknown authority
원인: 사설 Harbor의 SSL 인증서를 신뢰하지 못함.

해결: values.yaml의 레지스트리 설정에 insecure: true를 확인하고 Pod를 재시작하십시오.

invalid credential spec
원인: 시크릿 내 데이터 키(username, password)가 분리되어 있지 않음.

해결: 2. 시크릿 생성 섹션 가이드에 따라 키를 분리하여 시크릿을 재생성하십시오.