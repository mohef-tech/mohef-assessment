# Mohef Assessment

Computer-Based Test (CBT) / Assessment Platform — sistem ujian digital yang bisa berjalan secara **offline-tolerant** di lokasi ujian (Node) dan menyinkronkan data ke server pusat (Hub) saat koneksi tersedia. Terinspirasi dari konsep CAT BKN, dengan skala dan kompleksitas yang disederhanakan.

## Status

🚧 MVP — dalam pengembangan aktif. Lihat [docs/PRD.md](docs/PRD.md) untuk spesifikasi lengkap.

## Fitur MVP

- Manajemen bank soal (multiple choice, dengan versioning)
- Manajemen peserta & assessment
- Sesi ujian dengan randomisasi soal & opsi jawaban
- Autosave jawaban otomatis
- Penilaian otomatis & pelaporan hasil
- **Hub & Node**: ujian tetap bisa berjalan tanpa koneksi internet stabil, sinkron ke pusat setelahnya

## Arsitektur

- **Pattern**: Modular Monolith + Hub & Node (offline-tolerant)
- **Backend**: Golang (Gin)
- **Frontend**: Next.js (Static Export) + TypeScript + Tailwind CSS
- **Database**: PostgreSQL
- **Cache**: Redis
- **Auth**: JWT + Refresh Token + HTTP-only Cookie

## Struktur Project

apps/
backend/ → Go modular monolith
frontend/ → Next.js app
deployments/ → Docker Compose
docs/ → PRD & dokumentasi teknis

## Getting Started

```bash
cd deployments
docker compose up --build
curl http://localhost:8080/health
```

## Untuk Siapa

Mohef Assessment dibangun untuk lembaga pendidikan, penyelenggara ujian, dan perusahaan yang mengadakan seleksi: ujian tetap berjalan meski internet di lokasi tidak stabil, lalu tersinkron ke pusat saat koneksi kembali.

## Butuh Platform Ujian Serupa?

Mohef Tech membangun platform ujian digital (CBT/assessment) yang tahan terhadap koneksi tidak stabil, lengkap dengan bank soal, penilaian otomatis, dan pelaporan hasil. Konsultasikan kebutuhan ujian Anda lewat WhatsApp: [Hubungi Mohef Tech](https://wa.me/6282336744354).

## Roadmap

Lihat bagian Roadmap di [docs/PRD.md](docs/PRD.md) untuk Phase 2–4.
