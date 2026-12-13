[English](README.md) | **Bahasa Indonesia**

# Scedulein

Scedulein adalah aplikasi jadwal harian bertema kucing untuk mencatat rutinitas mingguan. Dasbor menampilkan daftar centang hari ini dan menyorot kegiatan yang sedang berlangsung, yang berikutnya, dan yang terlewat. Pengguna dapat membuat jadwal rutin untuk beberapa hari sekaligus, menambah tugas sekali jalan bertanggal, dan mendapat pengingat. Aplikasi ini dikemas sebagai PWA yang dapat dipasang. Aplikasi ini berupa web satu halaman (single-page), dan teks antarmukanya berbahasa Indonesia.

Aplikasi dapat dipakai tanpa akun dalam mode tamu, dengan data tersimpan di `localStorage` browser. Setelah mendaftar, data mode tamu dapat dipindahkan ke akun cloud di Supabase dan disinkronkan antar perangkat. Jika Supabase tidak dikonfigurasi, aplikasi kembali ke mode tamu.

**Demo langsung:** https://scedulin.vercel.app

## Tampilan

<p align="center">
  <img src="docs/screenshots/scedulein-1.webp" width="100%" alt="Scedulein" />
</p>
<p align="center">
  <img src="docs/screenshots/scedulein-2.webp" width="49%" alt="Scedulein" />
</p>

## Fitur

- Daftar centang harian yang menyorot kegiatan yang sedang berlangsung, berikutnya, dan terlewat.
- Jadwal rutin mingguan (beberapa hari sekaligus) dan tugas sekali jalan bertanggal, dengan jam selesai dan catatan opsional.
- Mengedit jadwal, dan menghapus dengan opsi Urungkan.
- Menyalin jadwal satu hari ke hari lain, serta kategori dan preset kustom.
- Statistik: grafik 7 hari, heatmap 12 minggu, penyelesaian per kategori, dan streak.
- Maskot kucing yang bereaksi terhadap kemajuan (mahkota untuk streak 7 hari atau lebih).
- Pengingat: notifikasi browser saat aplikasi terbuka, dan notifikasi Web Push bahkan saat aplikasi tertutup (hanya untuk pengguna yang login).
- Ekspor dan impor cadangan JSON, serta pemindahan data mode tamu ke akun cloud.
- Tema terang dan gelap, serta PWA yang dapat dipasang.

## Teknologi

| Bagian | Teknologi |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 3, React Router, Zustand, lucide-react |
| PWA | `vite-plugin-pwa` dan Workbox, dengan service worker kustom (`src/sw.ts`) |
| Backend (opsional) | Supabase: PostgreSQL, autentikasi, Edge Function (Deno), `pg_cron` dan `pg_net` |
| Push | Web Push dengan kunci VAPID, dikirim oleh Edge Function `send-reminders` |
| Perkakas | Bun, oxlint |
| Hosting | Vercel |

## Cara kerja

| Mode | Kapan | Penyimpanan |
|---|---|---|
| Tamu | Tombol "Coba Mode Tamu", atau Supabase tidak dikonfigurasi | `localStorage` di perangkat ini |
| Cloud | Login dengan akun | Supabase (tersinkron antar perangkat) |

Untuk pengingat push, browser mendaftarkan langganan push ke tabel `push_subscriptions`, `pg_cron` memanggil Edge Function `send-reminders` setiap menit, fungsi tersebut mengirim Web Push untuk jadwal yang akan segera dimulai, dan service worker menampilkan notifikasinya. Di iPhone dan iPad, push memerlukan iOS 16.4 atau lebih baru dan aplikasi yang dipasang lewat Add to Home Screen.

## Struktur proyek

```
scedulein/
├── frontend/                  # Aplikasi React
│   └── src/
│       ├── pages/             # Dashboard, ManageSchedule, Stats, Settings, Login, Register
│       ├── components/        # Layout, ScheduleForm, MascotCat, modal, dan lainnya
│       ├── store/             # Store Zustand (auth, data, theme, toast)
│       ├── lib/               # dataService, stats, reminders, push, guestMigration, transfer
│       └── sw.ts              # Service worker
├── backend/
│   ├── schema.sql             # Skema basis data baru
│   ├── migrations/            # 002_v2.sql, 003_push.sql
│   └── push-cron.template.sql # Templat jadwal cron
└── supabase/functions/send-reminders/   # Edge Function pengirim notifikasi push
```

## Memulai

Prasyarat: [Bun](https://bun.sh).

```bash
cd frontend
bun install
cp .env.example .env     # opsional: isi dua variabel di bawah
bun run dev              # http://localhost:5173
```

Variabel lingkungan (keduanya opsional; tanpa keduanya aplikasi berjalan dalam mode tamu): `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`.

Skrip lain: `bun run build` (pengecekan tipe dan build produksi), `bun run lint` (oxlint), `bun run preview`.

### Menyiapkan Supabase (opsional)

- Basis data baru: jalankan `backend/schema.sql` di SQL Editor Supabase. Untuk basis data dari sebelum v2, jalankan `backend/migrations/002_v2.sql` sekali.
- Pengingat push: jalankan `backend/migrations/003_push.sql`, aktifkan ekstensi `pg_cron` dan `pg_net`, deploy Edge Function `send-reminders` dengan "Verify JWT" dimatikan (fungsi ini diamankan dengan header `x-cron-secret`), atur secret `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, dan `CRON_SECRET` (serta `VAPID_SUBJECT` secara opsional), lalu jalankan `backend/push-cron.template.sql` setelah mengisi placeholder-nya. Kunci publik VAPID juga tertanam di `frontend/src/lib/push.ts`, jadi perbarui kedua tempat jika kunci diganti.

## Konteks

Proyek pribadi: pencatat rutinitas bertema kucing, dengan backend cloud opsional dan pengingat.
