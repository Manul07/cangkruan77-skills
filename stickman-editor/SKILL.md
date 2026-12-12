---
name: stickman-editor
description: Edit video stickman animasi vertikal 9:16 (Shorts/Reels) dari gambar PIL + ffmpeg — pose stickman, teks besar, subtitle bakar, narasi, musik latar, loudnorm -16 LUFS. Cocok untuk cerita motivasi dan edukasi anak.
---

# Stickman Editor

Membuat dan mengedit video stickman animasi prosedural tanpa generator
gambar: semua frame digambar dengan PIL (Pillow), lalu digabung dengan
ffmpeg. Hasilnya video vertikal 1080x1920 siap Shorts/Reels.

## Alur kerja

1. **Naskah pendek dulu.** Satu pesan per video, 30-58 detik. Pecah jadi
   5-8 adegan, tiap adegan satu kalimat narasi dan satu pose stickman.
2. **Gambar frame dengan PIL.** Kanvas 1080x1920, latar polos kontras
   tinggi (putih/krem), stickman garis hitam tebal (lebar garis 14-18 px),
   kepala lingkaran, sendi digambar dari titik koordinat supaya pose
   konsisten antaradegan: berdiri, berjalan, jatuh, bangkit, melompat,
   mengangkat tangan.
3. **Gerakan sederhana.** Interpolasi posisi antarpose (ease in-out),
   24 fps. Gerakan kecil yang berulang (napas, goyang) membuat frame
   tidak terasa mati. Jangan kejar animasi rumit — kejelasan cerita
   lebih penting.
4. **Teks besar di layar.** Kata kunci adegan ditulis besar (font tebal
   90-120 px) di sepertiga atas, muncul bersamaan dengan narasi.
   Satu baris, maksimal 4 kata.
5. **Subtitle bakar.** Gunakan file `.ass` asli + filter `ass` ffmpeg
   (bukan drawtext per baris). Font besar, outline hitam, posisi bawah
   di atas zona aman UI Shorts/Reels.
6. **Audio.** Narasi TTS atau voiceover sendiri, musik latar bebas hak
   cipta di bawah narasi (sekitar -18 dB dari suara), lalu loudnorm
   keseluruhan ke -16 LUFS.
7. **Gabung dengan ffmpeg.** Frame PNG berurutan -> libx264, yuv420p,
   24/30 fps, audio AAC 48 kHz. Periksa ekor video sebelum unggah:
   tidak ada frame hitam atau audio terpotong di akhir.

## Aturan kualitas

- Vertikal 1080x1920 selalu; jangan letterbox.
- Durasi di bawah 60 detik untuk Shorts.
- Hook di 0-3 detik: pose paling dramatis + teks pertanyaan/janji.
- Akhiri dengan pertanyaan atau ajakan komentar.
- Thumbnail 1080x1920 dari frame terkuat, teks 3-4 kata.
- Semua aset orisinal (gambar PIL sendiri, musik bebas lisensi) supaya
  bebas klaim hak cipta.

## Contoh perintah ffmpeg

```bash
ffmpeg -framerate 24 -i frame-%04d.png -i narasi.wav -i musik.mp3 \
  -filter_complex "[1:a][2:a]amix=inputs=2:weights=1 0.15[a];[a]loudnorm=I=-16[aout]" \
  -map 0:v -map "[aout]" -c:v libx264 -pix_fmt yuv420p -c:a aac \
  -shortest stickman.mp4
```

Subtitle dibakar terpisah atau sekalian:

```bash
ffmpeg -i stickman.mp4 -vf "ass=subtitle.ass" -c:a copy stickman-final.mp4
```

## Lisensi

MIT. Bebas dipakai dan dimodifikasi.
