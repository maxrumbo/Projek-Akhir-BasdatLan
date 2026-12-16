# Local Build DragonflyDB v2.2.0

Folder ini digunakan hanya jika akses ke registry resmi `docker.dragonflydb.io` mengalami kendala jaringan dan Anda ingin membangun image DragonflyDB v2.2.0 secara lokal lewat `docker-compose.local-build.yml`.

## Berkas yang Perlu Disiapkan (Di-ignore Git)

Sesuai [.gitignore](../.gitignore) dan [Dockerfile](./Dockerfile), siapkan tiga berkas berikut di dalam direktori `dragonfly-build/` sebelum menjalankan build lokal:

1. `dragonfly-x86_64` — binary resmi DragonflyDB v2.2.0 Linux `x86_64` dari halaman GitHub Releases (`dragonflydb/dragonfly` tag `v2.2.0`).
2. `data-libc6.tar.xz` — arsip runtime `libc6` (Debian Bookworm `amd64`) yang diekstrak dari paket `.deb` resmi Debian (`ar x libc6_*.deb data.tar.xz`).
3. `data-zlib1g.tar.xz` — arsip runtime `zlib1g` (Debian Bookworm `amd64`) yang diekstrak dari paket `.deb` resmi Debian (`ar x zlib1g_*.deb data.tar.xz`).

## Menjalankan Build Lokal

```powershell
docker compose -f docker-compose.yml -f docker-compose.local-build.yml up -d --build
```
