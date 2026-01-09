# Kubernetes Namespace Redirect Demo (Docker → Kubernetes → Redirect)

This document explains **everything we have done step by step** so far.
You can use this as:

* README.md for GitHub
* Study notes
* Interview revision

---

## 1. Goal of This Project

To understand and implement:

* Dockerizing a simple app
* Running it on Kubernetes
* Using namespaces
* What happens when a namespace is deleted
* How to redirect traffic to another namespace **without Service Mesh**
* Difference between internal traffic (Service DNS) and external traffic (Ingress)

---

## 2. Simple Flask Application

### Project Structure

```
simple-app/
├── app.py
├── requirements.txt
└── Dockerfile
```

### app.py

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "Hello from Kubernetes 🚀"

@app.route("/health")
def health():
    return "OK", 200

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

### requirements.txt

```
flask==2.3.3
```

Local test:

```bash
python app.py
```

---

## 3. Dockerization

### Dockerfile

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
EXPOSE 5000
CMD ["python", "app.py"]
```

Build and run locally:

```bash
docker build -t simple-flask:v1 .
docker run -p 5000:5000 simple-flask:v1
```

---

## 4. Kubernetes Setup (Minikube)

### Start Minikube

```bash
minikube start
```

### Verify

```bash
kubectl get nodes
```

---

## 5. Deploy App to Kubernetes (Namespace: demo)

### Create Namespace

```bash
kubectl create namespace demo
```

### Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: simple-flask
  namespace: demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: simple-flask
  template:
    metadata:
      labels:
        app: simple-flask
    spec:
      containers:
      - name: flask
        image: simple-flask:v1
        ports:
        - containerPort: 5000
```

### Service (NodePort)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: simple-flask-svc
  namespace: demo
spec:
  type: NodePort
  selector:
    app: simple-flask
  ports:
  - port: 80
    targetPort: 5000
```

Access:

```bash
minikube service simple-flask-svc -n demo
```

---

## 6. Deploy Same App to New Namespace (demo-v2)

```bash
kubectl create namespace demo-v2
```

Same Deployment and Service YAML, only namespace changed to `demo-v2`.

---

## 7. Delete Old Namespace

```bash
kubectl delete namespace demo
```

Result:

* Old service and pods deleted
* Traffic breaks

Kubernetes **does NOT auto-redirect traffic**.

---

## 8. Traffic Redirect Using ExternalName (NO MESH)

### Recreate Old Namespace

```bash
kubectl create namespace demo
```

### ExternalName Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: simple-flask-svc
  namespace: demo
spec:
  type: ExternalName
  externalName: simple-flask-svc.demo-v2.svc.cluster.local
```

This creates a **DNS CNAME redirect**.

---

## 9. Why `minikube service` Does NOT Work Here

ExternalName service:

* Has **no NodePort**
* Has **no ClusterIP**
* Is **DNS-only**

So this command fails:

```bash
minikube service simple-flask-svc -n demo
```

This is EXPECTED behavior.

---

## 10. Correct Way to Test ExternalName (Internal)

```bash
kubectl run test --rm -it \
  --image=busybox \
  -n demo \
  -- sh
```

Inside pod:

```sh
wget -qO- http://simple-flask-svc
```

Output:

```
Hello from Kubernetes 🚀
```

This proves **redirect is working**.

---

## 11. Browser Access Using Ingress

External traffic requires **Ingress**.

### Enable Ingress

```bash
minikube addons enable ingress
```

### Ingress YAML (demo-v2 namespace)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: simple-flask-ingress
  namespace: demo-v2
spec:
  rules:
  - host: flask.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: simple-flask-svc
            port:
              number: 80
```

### /etc/hosts entry

```
<minikube-ip> flask.local
```

Browser:

```
http://flask.local
```

---

## 12. Final Architecture Summary

Internal Traffic:

```
Pod → ExternalName → Service (demo-v2) → Pods
```

External Traffic:

```
Browser → Ingress → Service (demo-v2) → Pods
```

---

## 13. Key Learnings

* Docker container ≠ Kubernetes Pod
* Namespace deletion breaks traffic
* Kubernetes does NOT auto-redirect
* ExternalName = internal DNS redirect
* Ingress = external/browser traffic
* Service Mesh is NOT mandatory for redirects

---

## 14. Interview One-Liners

* "ExternalName service provides DNS-level redirection, not load balancing."
* "Ingress is required for browser/external traffic."
* "Namespace deletion removes all services and breaks routing by design."

---

END OF DOCUMENT
