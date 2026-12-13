# Deployment Workflow - hello-platform
 
## 1. Prasyarat
- Docker Desktop (atau Docker Engine) terpasang
- Akun Docker Hub dengan akses push ke repositori hello-platform
- Akses server target (pada praktik: mesin lokal Windows)
 
## 2. Build image
docker build -t <username>/hello-platform:<versi> .
 
## 3. Push ke registry
docker login -u <username>
docker push <username>/hello-platform:<versi>
docker tag <username>/hello-platform:<versi> <username>/hello-platform:latest
docker push <username>/hello-platform:latest
 
## 4. Deploy (jalankan container)
docker pull <username>/hello-platform:<versi>
docker run -d -p 3000:3000 --name hello-platform <username>/hello-platform:<versi>
 
## 5. Verifikasi (health check)
curl http://localhost:3000/health   # harus mengembalikan OK
curl http://localhost:3000          # harus mengembalikan JSON
 
## 6. Rollback (jika bermasalah)
docker stop hello-platform && docker rm hello-platform
docker run -d -p 3000:3000 --name hello-platform <username>/hello-platform:<versi-sebelumnya>
 
## 7. Otomasi (CI/CD)
Setiap push ke branch main memicu GitHub Actions (.github/workflows/ci.yml)
yang otomatis build dan push image dengan tag = commit SHA dan latest.
