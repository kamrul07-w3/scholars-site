# Muslim Scientists Site

Static website showcasing top 10 Muslim scientists of all time.

## Files
- `index.html` - Main website
- `Dockerfile` - Docker build file
- `deployment.yaml` - k3s Kubernetes manifest

## Deployment
Deployed on k3s at https://scholars.devtek.uk

## Build & Push
```bash
docker build -t ghcr.io/kamrul07-w3/scholars-site:latest .
docker push ghcr.io/kamrul07-w3/scholars-site:latest
```
