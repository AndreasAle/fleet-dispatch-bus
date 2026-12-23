# Fleet Dispatch Bus

Dashboard dispatch bus yang berjalan 100% offline, dalam satu file HTML: tanpa API key dan tanpa map tiles.

## Isi

| File | Keterangan |
|---|---|
| `jakarta.html` | Versi Jakarta, bahasa Indonesia (6 koridor, 27 halte) |
| `index.html` | Versi San Francisco, bahasa Inggris |
| `reel-id.html` | Halaman untuk merekam video portrait versi Indonesia |
| `reel.html` | Halaman untuk merekam video portrait versi San Francisco |
| `fleet-reel-jakarta.mp4` | Video portrait 1080×1920, 30 detik |
| `fleet-reel.mp4` | Video portrait 1080×1920, 23 detik |

## Fitur

- Peta SVG offline, bus bergerak real-time di koridornya
- Bus berhenti di halte, penumpang naik dan turun
- Daftar sopir, okupansi, dan kursi kosong
- Ubah perjalanan: tukar sopir, jenis layanan, lama berhenti di halte
- Tahan dan lanjutkan bus

## Cara pakai

Buka `jakarta.html` atau `index.html` langsung di browser.

Halaman `reel*.html` memuat website-nya lewat iframe, jadi harus dibuka lewat server lokal:

```bash
python3 -m http.server 8000
```

Lalu buka http://localhost:8000/reel-id.html

Nama sopir, pelat nomor, dan jumlah penumpang adalah data contoh.
