# Task Manager FastAPI

## Local TLS Certificates (Traefik)

When running with `docker-compose.traefik.yaml`, generate a local self-signed certificate before starting the stack:

```bash
mkdir -p certs
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout certs/local.key -out certs/local.crt \
  -subj "/CN=*.docker.localhost" \
  -addext "subjectAltName=DNS:*.docker.localhost,DNS:localhost"
```
