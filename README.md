<div align="center">

# JARVIS BOT

**Bot WhatsApp otomatis berbasis Baileys untuk chat, media, plugin, dan pengelolaan komunitas.**

[![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Baileys](https://img.shields.io/badge/Baileys-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://github.com/WhiskeySockets/Baileys)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://postgresql.org/)

</div>

---

## Tentang proyek

Jarvis adalah bot WhatsApp yang dirancang untuk membantu otomatisasi percakapan, pengelolaan media, penggunaan plugin, dan integrasi layanan. Konfigurasi mendukung deployment cloud maupun self-hosted melalui VPS atau Termux.

## Fitur

- Otomasi percakapan dan perintah bot.
- Pengelolaan plugin yang dapat diperluas.
- Fitur media dan utilitas chat.
- Konfigurasi database untuk penyimpanan permanen.
- Dukungan deployment cloud maupun server pribadi.
- Manajemen proses dengan PM2.

## Persyaratan

- Node.js 18 atau lebih baru.
- Git.
- FFmpeg.
- PM2 untuk pengelolaan proses.
- PostgreSQL untuk deployment cloud, atau database sesuai konfigurasi project.

## Instalasi

```bash
git clone https://github.com/perintisXAMPP/jarvis.git
cd jarvis
npm install
```

Buat dan isi berkas environment sesuai kebutuhan bot, misalnya koneksi database, session, dan API eksternal.

Untuk menjalankan dengan PM2:

```bash
npm start
# atau
pm2 start ecosystem.config.js
```

## Deployment

Untuk deployment cloud:

- Gunakan koneksi PostgreSQL melalui `DATABASE_URL`.
- Pasang semua variabel rahasia pada environment provider.
- Pastikan build dan start command sesuai konfigurasi repository.
- Atur penyimpanan session agar tidak hilang saat instance restart.

Untuk pengelolaan sumber daya server:

```bash
pm2 status
pm2 logs
pm2 restart all
```

## Konfigurasi database

Deployment cloud sebaiknya menggunakan PostgreSQL. Untuk self-hosted, sesuaikan koneksi database pada konfigurasi aplikasi dan pastikan service database sudah aktif.

## Keamanan

- Jangan menaruh token, API key, atau session secret pada source code.
- Gunakan environment variable atau secret manager.
- Batasi akses panel, database, dan endpoint administrasi.
- Perbarui dependency secara berkala.
- Gunakan akun WhatsApp cadangan untuk pengujian.

## Peringatan penggunaan

> Bot ini menggunakan metode WhatsApp Web yang tidak resmi. Akun dapat dibatasi atau diblokir oleh WhatsApp. Gunakan secara bertanggung jawab dan jangan mengirim spam atau melanggar syarat layanan.

## Tautan proyek

- [Website Jarvis](https://jarvis-md.vercel.app/)
- [Menu deployment](https://jarvis-md.vercel.app/deploy)
- [Plugin](https://jarvis-md.vercel.app/plugins)
- [Wiki](https://jarvis-md.vercel.app/wiki)

## Kontribusi

Kontribusi dapat berupa:

- Perbaikan fitur dan penanganan error.
- Plugin baru yang aman dan terdokumentasi.
- Penyempurnaan konfigurasi deployment.
- Pengujian dan perbaikan kompatibilitas Node.js.

---

<div align="center">

**Dibangun untuk otomasi WhatsApp yang terstruktur dan mudah dikembangkan.**

</div>
