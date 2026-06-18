# demo-app-gitops

Repository GitOps-ready per il deploy dell'applicazione demo-app su OpenShift tramite OpenShift GitOps / Argo CD.

## Contenuto

- `manifests/deployment.yaml`
- `manifests/service.yaml`
- `manifests/kustomization.yaml`

## Target

- Cluster: OpenShift
- Namespace: devops-ci-demo
- ImageStream: demo-app:latest
- Deploy gestito da Argo CD / OpenShift GitOps
