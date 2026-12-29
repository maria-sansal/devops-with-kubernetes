# Todo App

## Exercise 1.2 – The project, step 1

DevOps with Kubernetes – University of Helsinki.

### Description

A simple web server implemented in Python using Flask. This application will be progressively extended throughout the course to provide todo management functionality.

The application:

- Starts an HTTP web server.
- Outputs `Server started in port NNNN` on startup.
- Supports port configuration through the `PORT` environment variable.
- Uses port 8080 by default.
- Returns `Todo App` when accessing the root endpoint.

### Technologies

- Python
- Flask
- Docker
- Kubernetes (k3d / k3s)

### Local execution

From the `todo-app` directory:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

To use a custom port:

```bash
PORT=9090 python app.py
```

### Docker

Build the image from the repository root:

```bash
docker build -t todo-app:1.0 ./todo-app
```

Run the container:

```bash
docker run --rm -p 8080:8080 todo-app:1.0
```

Run with a custom port:

```bash
docker run --rm -e PORT=9090 -p 9090:9090 todo-app:1.0
```

### Kubernetes deployment

Import the Docker image into the local k3d cluster:

```bash
k3d image import todo-app:1.0 -c k3s-default
```

Create the deployment:

```bash
kubectl create deployment todo-app --image=todo-app:1.0
kubectl rollout status deployment/todo-app
```

Verify the deployment:

```bash
kubectl get pods -l app=todo-app
kubectl logs deployment/todo-app
```

Expected output:

```text
Server started in port 8080
```

### Environment variable configuration

Update the port through the Kubernetes deployment:

```bash
kubectl set env deployment/todo-app PORT=9090
kubectl rollout status deployment/todo-app
kubectl get pods -l app=todo-app
```

Once the previous pod has terminated, verify the configuration:

```bash
kubectl logs deployment/todo-app
kubectl exec deployment/todo-app -- printenv PORT
```

Expected output:

```text
Server started in port 9090
```

### Additional Kubernetes validation

```bash
kubectl get replicasets
kubectl set env deployment/todo-app --list
kubectl rollout history deployment/todo-app
```

Changing the environment variable triggers a rolling update without rebuilding the Docker image.

### Current limitations

- The application uses the Flask development server for educational purposes.
- No Kubernetes Service or Ingress has been configured yet.
- External access from Kubernetes will be implemented in subsequent exercises.

### Status

Exercise 1.2 completed and successfully validated in a local Kubernetes cluster.