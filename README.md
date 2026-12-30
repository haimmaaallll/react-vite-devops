# React Vite DevOps

Latihan menjalankan React Vite di dalam Docker (mode development).

## Tools
React, Vite, Docker, Git, NGINX, GitHub

## Cara menjalankan
```bash
git clone https://github.com/haimmaaallll/react-vite-devops.git
cd react-vite-devops
docker build -t react-gua:2.0.0 .
docker run -d --name react-gua -p 8080:8080 react-gua:2.0.0
```
Buka http://localhost:8080

## Yang dipelajari 1
- Bikin Dockerfile untuk React Vite
- Build image dan jalanin container
- Port mapping
- Akses dev server dari luar container (`--host`)

## Yang dipelajari 2
- Beda mode development dan production
- Multi-stage build
- Port mapping
- Menyajikan file statis dengan Nginx