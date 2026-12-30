# React Vite DevOps

Latihan menjalankan React Vite di dalam Docker (mode development).

## Tools
React, Vite, Docker, Git, GitHub

## Cara menjalankan
```bash
git clone https://github.com/haimmaaallll/react-vite-devops.git
cd react-vite-devops
docker build -t react-gua:1.0.0 .
docker run -d --name react-gua -p 5173:5173 react-gua:1.0.0
```
Buka http://localhost:5173

## Yang dipelajari
- Bikin Dockerfile untuk React Vite
- Build image dan jalanin container
- Port mapping
- Akses dev server dari luar container (`--host`)
