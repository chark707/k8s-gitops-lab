# k8s-gitops-lab

Laboratorio de GitOps con Argo CD + Kustomize sobre kind.

- `base/`: Deployment y Service de la app `tienda`, iguales en todos los ambientes.
- `overlays/dev`, `overlays/prod`: diferencias por ambiente (namespace, réplicas, imagen, config).
- `argocd/`: las Applications de Argo CD que sincronizan cada overlay.
