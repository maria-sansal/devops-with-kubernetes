# Log Output — Exercise 1.1

## Objective

Develop a containerized application that generates a random string at startup and prints it every five seconds, together with a UTC timestamp.

## Technologies

- Python 3.13
- Docker
- Kubernetes (k3s)
- k3d
- ARM64 architecture

## Build the Docker image

```bash
docker build -t log-output:1.0 ./log-output
```

## Run locally

```bash
docker run --rm log-output:1.0
```

## Import the image into k3d

```bash
k3d image import log-output:1.0 -c k3s-default
```

## Deploy to Kubernetes

```bash
kubectl create deployment log-output --image=log-output:1.0
```

## Verify the deployment

```bash
kubectl get deployments
kubectl get pods -o wide
kubectl logs -f deployment/log-output
```

## Example output

```text
2026-12-28T17:57:43.512Z: 9a545e71-fd6d-4e97-a297-b8a6fe036593
2026-12-28T17:57:48.513Z: 9a545e71-fd6d-4e97-a297-b8a6fe036593
2026-12-28T17:57:53.514Z: 9a545e71-fd6d-4e97-a297-b8a6fe036593
```

## Results

The application was successfully deployed to a local Kubernetes cluster consisting of one control plane node and two worker nodes.

The pod was running with zero restarts. The application generated a unique UUID at startup and printed it every five seconds, as required.