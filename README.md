# CAFps

Kumpulan game web Rexx dalam satu repo, dilayani sebagai situs statis di
`game.rexxhayanasi.cv`. Setiap game menempati subpath sendiri, jadi game
berikutnya tinggal ditambah sebagai folder baru tanpa mengganggu yang lama.

## Struktur

```text
CAFps/
├── index.html          Hub daftar game (game.rexxhayanasi.cv/)
├── vercel.json         Konfigurasi static Vercel (cleanUrls)
└── shotfps/
    └── index.html      Motion Shooter (game.rexxhayanasi.cv/shotfps/)
```

Menambah game baru: buat folder `<nama-game>/index.html`, lalu tambahkan
kartu tautan relatif `<nama-game>/` di `index.html` root. Semua aset dan
tautan di dalam game harus relatif/subpath-safe, jangan mengasumsikan root
domain.

## Deploy ke Vercel

1. Push repo ini ke GitHub sebagai repo `CAFps`.
2. Di Vercel: **Add New → Project → Import** repo `CAFps`.
3. Framework Preset: **Other**. Build Command kosong, Output Directory
   kosong (root repo), karena ini situs statis murni.
4. Deploy. Vercel memberi domain bawaan `*.vercel.app`; catat targetnya,
   misalnya `caf-ps.vercel.app` (nama persisnya terlihat di dashboard).
5. Di project Vercel: **Settings → Domains → Add** `game.rexxhayanasi.cv`.
   Vercel akan menampilkan target CNAME yang harus dipasang.

## DNS Cloudflare

Di Cloudflare untuk zona `rexxhayanasi.cv`, tambah record:

| Type  | Name | Target                          | Proxy        |
|-------|------|---------------------------------|--------------|
| CNAME | game | `cname.vercel-dns.com`          | DNS only     |

Catatan:

- Target persisnya ikuti yang ditampilkan Vercel saat menambahkan domain
  (umumnya `cname.vercel-dns.com`). Jangan menebak target lain.
- Proxy Cloudflare harus **DNS only** (awan abu-abu) supaya Vercel bisa
  menerbitkan sertifikat HTTPS untuk subdomain ini. Proxy oranye bisa
  menyebabkan verifikasi domain/SSL di Vercel gagal atau loop redirect.
- Kamera (getUserMedia) hanya jalan di HTTPS, jadi pastikan status domain
  di Vercel sudah **Valid Configuration** dan sertifikat terbit sebelum
  mengetes kontrol kamera di `https://game.rexxhayanasi.cv/shotfps/`.

## Game

### Motion Shooter — `/shotfps/`

FPS satu file HTML. Bidik dan tembak pakai gerakan tangan lewat kamera
(MediaPipe Pose Landmarker), atau mouse + keyboard sebagai fallback penuh.
Pilih senjata, 5 misi cerita, mode Training dan Lawan Bot. Online belum
aktif. Progres tersimpan di `localStorage` browser.
