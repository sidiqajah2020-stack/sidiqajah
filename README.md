# Web Saya - Belajar DevOps dari Nol

Project belajar DevOps end-to-end: Docker, CI/CD, Kubernetes.

## Apa yang dipelajari?
- **Docker:** Bikin image dari Dockerfile, jalanin di port 8080
- **CI/CD:** GitHub Actions otomatis ngecek `docker build` tiap push ke `main`
- **Kubernetes:** Deployment 3 replicas, self-healing, expose via NodePort

## Cara Jalanin
```bash
docker build -t web-saya:v1 .
docker run -d -p 8080:80 --name web-kedua web-saya:v1
