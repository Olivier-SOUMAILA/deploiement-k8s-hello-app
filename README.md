# 🚀 Hello Kubernetes – Déploiement complet (Cloud-Native / DevOps)

Ce projet propose une application minimaliste ("Hello Kubernetes") déployée sur un cluster Kubernetes selon les bonnes pratiques modernes.  
Il a pour objectif de démontrer une architecture cloud-native complète incluant :

- Application conteneurisée (Python Flask)
- Manifests Kubernetes complets
- Liveness & readiness probes
- Autoscaling (HPA)
- ConfigMap & Secret
- Namespace dédié
- CI/CD GitHub Actions : Build → Push → Deploy
- Documentation technique détaillée

L'ensemble du projet constitue une base pédagogique solide pour comprendre un workflow DevOps/Kubernetes professionnel.

---

## 🧱 Structure du projet

```
kubernetes-hello-app/
├── app/                # Application Python containerisée
├── k8s/                # Manifests Kubernetes
├── ci-cd/              # Pipeline GitHub Actions
├── docs/               # Documentation détaillée
└── README.md           # Ce fichier
```

---

# 1) 🌐 L'application – Python (Flask)

L'application est volontairement simple :

- Un seul endpoint : `/`
- Retourne : `"Hello from Kubernetes!"`

Fichier principal : `app/main.py`

---

# 2) 🐳 Dockerisation

Build :

```bash
docker build -t hello-k8s:latest app/
```

Test local :

```bash
docker run -p 8080:8080 hello-k8s:latest
```

Image utilisée dans Kubernetes (modifiable via le Deployment) :

```
your-dockerhub-username/hello-k8s:latest
```

---

# 3) ☸️ Déploiement Kubernetes

Tous les fichiers sont dans `k8s/`.

## Appliquer l'ensemble :

```bash
kubectl apply -f k8s/
```

## Composants inclus :

| Fichier           | Description                   |
| ----------------- | ----------------------------- |
| `namespace.yaml`  | Namespace dédié (`hello-app`) |
| `deployment.yaml` | Pods + probes + env           |
| `service.yaml`    | Service ClusterIP             |
| `ingress.yaml`    | Routing HTTP                  |
| `configmap.yaml`  | Variables non sensibles       |
| `secret.yaml`     | Variables sensibles           |
| `hpa.yaml`        | Autoscaling Horizontal        |

---

# 4) 📈 Autoscaling – HPA

Le HPA ajuste les Pods entre 2 et 5 selon la charge CPU.

---

# 5) 🔁 Pipeline CI/CD – GitHub Actions

Le workflow situé dans `ci-cd/deploy.yml` :

* Build l'image Docker
* Push Docker Hub
* Déploye dans le cluster via `kubectl`

Secrets requis :

* `DOCKERHUB_USERNAME`
* `DOCKERHUB_TOKEN`
* `KUBE_CONFIG`

---

# 6) 📚 Documentation complète

Disponible dans le dossier `docs/` :

* architecture.md
* kubectl-cheatsheet.md
* troubleshooting.md

---

# 7) 🔍 Utilisation locale (Minikube)

```bash
minikube start
kubectl apply -f k8s/
minikube tunnel
```

---

# 8) 🎯 Objectif pédagogique

Ce projet démontre un workflow DevOps → Cloud → Kubernetes complet.

---

# ✔️ Licence MIT
