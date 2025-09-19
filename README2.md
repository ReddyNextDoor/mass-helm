# Mass Calculator Application - Launch Guide

This document provides a detailed step-by-step guide for launching the Mass Calculator application on a macOS system using Docker, Minikube, and Helm.

## Prerequisites

Before starting, ensure you have the following installed:
- macOS (tested on Darwin 25.0.0)
- Docker Desktop
- Homebrew package manager
- Terminal access

## Step-by-Step Launch Process

### Step 1: Install Required Tools

#### 1.1 Install Helm
```bash
brew install helm
```
**Explanation:** Helm is required to deploy the Kubernetes application using the provided Helm chart. Homebrew is the preferred package manager on macOS.

#### 1.2 Install Minikube
```bash
brew install minikube
```
**Explanation:** Minikube provides a local Kubernetes cluster for development and testing. It's lightweight and perfect for local development.

### Step 2: Start Docker Desktop

#### 2.1 Launch Docker Desktop
```bash
open -a Docker
```
**Explanation:** Docker Desktop must be running before we can build images or start Minikube. The `open -a Docker` command launches Docker Desktop application.

#### 2.2 Verify Docker is Running
```bash
sleep 10 && docker ps
```
**Explanation:** Wait 10 seconds for Docker to fully start, then verify it's running by listing containers. Empty output indicates Docker is running but no containers are active.

### Step 3: Build the Docker Image

#### 3.1 Navigate to Project Directory
```bash
cd /Users/fleshheap/Documents/GitHub/mass-calculator-helm-chart
```
**Explanation:** Change to the project root directory where the Dockerfile is located.

#### 3.2 Build the Application Image
```bash
docker build -t mass-calculator:latest .
```
**Explanation:** 
- Builds a Docker image using the multi-stage Dockerfile
- Tags it as `mass-calculator:latest`
- Uses the current directory (`.`) as build context
- The build process:
  1. Uses `golang:1.19-alpine` as builder stage
  2. Downloads Go dependencies
  3. Compiles the Go application
  4. Uses `alpine:latest` as final stage for minimal size
  5. Creates non-root user for security
  6. Copies compiled binary to final image

### Step 4: Set Up Kubernetes Cluster

#### 4.1 Start Minikube
```bash
minikube start
```
**Explanation:** 
- Creates and starts a local Kubernetes cluster
- Automatically selects Docker driver
- Downloads necessary Kubernetes components
- Sets up networking and storage

#### 4.2 Load Image into Minikube
```bash
minikube image load mass-calculator:latest
```
**Explanation:** Makes the locally built Docker image available to the Minikube cluster. Minikube has its own Docker daemon, so images need to be explicitly loaded.

### Step 5: Deploy Application with Helm

#### 5.1 Deploy the Helm Chart
```bash
helm install my-release ./helm/mass-calculator --set service.port=9090 --set env.port=9090 -f ./helm/mass-calculator/values-dev.yaml
```
**Explanation:**
- `helm install my-release`: Creates a Helm release named "my-release"
- `./helm/mass-calculator`: Path to the Helm chart directory
- `--set service.port=9090`: Override service port to 9090
- `--set env.port=9090`: Override application port to 9090
- `-f ./helm/mass-calculator/values-dev.yaml`: Use development values file
- This creates:
  - 2 replica pods running the application
  - NodePort service on port 30009
  - Health check endpoints configured

### Step 6: Verify Deployment

#### 6.1 Check Pod Status
```bash
kubectl get pods
```
**Expected Output:**
```
NAME                                         READY   STATUS    RESTARTS   AGE
my-release-mass-calculator-5bcb4b95c-f427f   1/1     Running   0          18s
my-release-mass-calculator-5bcb4b95c-hg5sr   1/1     Running   0          18s
```
**Explanation:** Shows 2 pods running successfully, indicating the application is deployed and healthy.

#### 6.2 Check Service Status
```bash
kubectl get services
```
**Expected Output:**
```
NAME                         TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)          AGE
kubernetes                   ClusterIP   10.96.0.1        <none>        443/TCP          77s
my-release-mass-calculator   NodePort    10.105.111.102   <none>        9090:30009/TCP   4s
```
**Explanation:** Shows the service is running as NodePort, exposing port 9090 internally and 30009 externally.

#### 6.3 Get Minikube IP
```bash
minikube ip
```
**Expected Output:**
```
192.168.49.2
```
**Explanation:** Minikube assigns a specific IP address for external access to services.

### Step 7: Set Up Port Forwarding

#### 7.1 Create Port Forward
```bash
kubectl port-forward service/my-release-mass-calculator 8080:9090
```
**Explanation:**
- Forwards local port 8080 to service port 9090
- Allows access to the application via `localhost:8080`
- Runs in background to maintain connection
- Alternative to using Minikube IP + NodePort

If port 8080 is already in use on your machine, you can forward an alternative port (e.g. 8000):

```bash
kubectl port-forward --address 127.0.0.1 service/my-release-mass-calculator 8000:9090
```
Then access the app at `http://localhost:8000`.

### Step 8: Test Application Endpoints

#### 8.1 Test Health Check Endpoints
```bash
curl "http://localhost:8080/healthz"
curl "http://localhost:8080/readyz"
```
**Expected Output:** Empty response with HTTP 200 status
**Explanation:** Health check endpoints return empty body with success status - this is correct behavior for Kubernetes health probes.

#### 8.2 Test Aluminum Sphere Calculation
```bash
curl "http://localhost:8080/aluminium/sphere?dimension=5.0"
```
**Expected Output:** `177.37`
**Explanation:** Calculates mass of aluminum sphere with 5cm diameter using density 2.710 g/cm³.

#### 8.3 Test Iron Cube Calculation
```bash
curl "http://localhost:8080/iron/cube?dimension=3.0"
```
**Expected Output:** `212.60`
**Explanation:** Calculates mass of iron cube with 3cm side length using density 7.874 g/cm³.

#### 8.4 Test Error Handling
```bash
curl "http://localhost:8080/aluminium/sphere"
```
**Expected Output:** HTTP 400 Bad Request
**Explanation:** Missing required `dimension` parameter triggers error handling.

### Step 9: HTML Frontend (Embedded and Served by the Go App)

This project now includes a minimal HTML frontend that is embedded into the Go binary and served by the same HTTP server.

#### 9.1 What was added
- `src/static/index.html` – A simple UI to select material and shape, input the dimension, and call the backend endpoints using `fetch`.
- Go server changes in `src/main.go`:
  - Embed the `static` directory (`//go:embed static`).
  - Serve `index.html` at the root path `/`.
  - Serve static assets under `/static/`.

#### 9.2 Accessing the frontend
- Using port-forward on 8080:
  - `kubectl port-forward --address 127.0.0.1 service/my-release-mass-calculator 8080:9090`
  - Open `http://localhost:8080/`
- If 8080 is busy, use 8000 instead:
  - `kubectl port-forward --address 127.0.0.1 service/my-release-mass-calculator 8000:9090`
  - Open `http://localhost:8000/`
- Using NodePort (Minikube IP):
  - `minikube ip` (e.g., `192.168.49.2`)
  - Open `http://<minikube-ip>:30009/`

#### 9.3 Rebuild and redeploy (if you modify the UI or server)
If you change `index.html` or server routing, rebuild and redeploy:

```bash
docker build -t mass-calculator:latest .
minikube image load mass-calculator:latest
kubectl rollout restart deployment/my-release-mass-calculator
kubectl rollout status deployment/my-release-mass-calculator
```

Alternatively, push with a new tag and upgrade Helm values:

```bash
docker build -t mass-calculator:v2 .
minikube image load mass-calculator:v2
helm upgrade my-release ./helm/mass-calculator --reuse-values --set image.tag=v2
kubectl rollout status deployment/my-release-mass-calculator
```

## Application Architecture

### Components Deployed:
1. **Deployment**: 2 replica pods running the Go application
2. **Service**: NodePort service exposing the application
3. **Health Checks**: Liveness and readiness probes configured
4. **Security**: Non-root user execution in containers

### Application Endpoints:
- `GET /aluminium/sphere?dimension=<diameter>` - Calculate aluminum sphere mass
- `GET /iron/cube?dimension=<side_length>` - Calculate iron cube mass
- `GET /healthz` - Liveness probe (returns 200 OK)
- `GET /readyz` - Readiness probe (returns 200 OK)

### Access Methods:
1. **Port Forwarding**: `http://localhost:8080` (recommended for development)
2. **NodePort**: `http://192.168.49.2:30009` (Minikube IP + NodePort)

## Troubleshooting

### Common Issues:

#### Issue: "Cannot connect to the Docker daemon"
**Solution:** Ensure Docker Desktop is running
```bash
open -a Docker
sleep 10
docker ps
```

#### Issue: "minikube start" fails
**Solution:** Check Docker is running and try again
```bash
docker ps
minikube start
```

#### Issue: "Connection refused" on localhost:8080
**Solution:** Ensure port forwarding is active
```bash
kubectl port-forward service/my-release-mass-calculator 8080:9090
```

#### Issue: Pods not ready
**Solution:** Check pod logs and wait for startup
```bash
kubectl get pods
kubectl logs <pod-name>
```

## Management Commands

### View Application Status:
```bash
kubectl get pods
kubectl get services
kubectl get deployments
```

### View Application Logs:
```bash
kubectl logs -l app=mass-calculator
```

### Scale Application:
```bash
kubectl scale deployment my-release-mass-calculator --replicas=3
```

### Update Application:
```bash
helm upgrade my-release ./helm/mass-calculator
```

### Uninstall Application:
```bash
helm uninstall my-release
```

### Stop Minikube:
```bash
minikube stop
```

## Performance Notes

- **Image Size**: ~100MB compressed (Alpine Linux base)
- **Startup Time**: ~10-15 seconds for pods to be ready
- **Memory Usage**: ~64Mi per pod (as configured in values)
- **CPU Usage**: ~50m per pod (as configured in values)

## Security Features

- **Non-root User**: Application runs as `appuser` instead of root
- **Minimal Base Image**: Alpine Linux for reduced attack surface
- **Multi-stage Build**: Only necessary files in final image
- **Health Probes**: Kubernetes can restart unhealthy pods

## Next Steps

1. **Production Deployment**: Use `values-prod.yaml` for production settings
2. **Ingress Configuration**: Set up ingress for external access
3. **Monitoring**: Add Prometheus metrics and Grafana dashboards
4. **CI/CD**: Integrate with GitHub Actions or similar
5. **Scaling**: Configure horizontal pod autoscaling

---

This guide provides a complete walkthrough of launching the Mass Calculator application from scratch on a macOS system. All commands have been tested and verified to work correctly.
