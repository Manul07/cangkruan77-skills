---
name: drama-china-editor
description: Edit drama China orisinal landscape 1920x1080 yang bergerak dan berbicara — gambar still AI dianimasikan terprogram (gerakan kamera, hujan prosedural, potong close-up), dubbing TTS bahasa Indonesia, subtitle bakar, loudnorm -16 LUFS, dirakit ffmpeg. Tanpa video AI, tanpa lip-sync sempurna.
---

# Drama China Editor

Memproduksi episode drama gaya China (dracin) yang orisinal: cerita,
tokoh, gambar, dan audio dibuat sendiri, lalu diedit jadi video
landscape 1920x1080 yang bergerak dan berbicara — tanpa generator
video AI dan tanpa mengunggah ulang drama berlisensi.

## Batasan jujur

- **Tidak ada lip-sync sejati.** Yang dihasilkan adalah dubbing:
  karakter bergerak, suara dialog bahasa Indonesia, subtitle bakar —
  seperti dracin YouTube yang di-dubbing. Bibir tidak mengikuti kata.
- **Gerakan adalah gerakan kamera + atmosfer**, bukan gerakan tubuh:
  slow push-in/pull-out (Ken Burns), potong wide ke close-up saat
  dialog penting, hujan prosedural, cahaya neon/kabut. Aksi tubuh
  direncanakan lewat pergantian adegan, bukan animasi tokoh.
- **Semua orisinal.** Cerita, nama tokoh, gambar, dan suara dibuat
  sendiri. Drama berlisensi yang di-zoom/di-crop tetap kena klaim
  Content ID dan bisa diblokir global — jangan diunggah ulang.

## Alur kerja

1. **Cerita satu episode tuntas.** Hook 30 detik pertama, konflik
   naik, klimaks, penutup memuaskan. Judul memakai janji konkret:
   tokoh diremehkan ternyata berkuasa, kembali ke masa lalu, sistem
   ajaib, ruang gaib.
2. **Kunci konsistensi tokoh.** Deskripsi visual tetap per tokoh
   (wajah, rambut, pakaian) dipakai kata-per-kata di setiap prompt
   gambar. Simpan gambar referensi patokan dan periksa tiap adegan
   baru terhadapnya sebelum dipakai.
3. **Gambar still per adegan.** 8-15 adegan, landscape 16:9.
   Adegan dialog penting dibuat dua versi: wide dan close-up.
4. **Animasi terprogram.** Remotion atau ffmpeg zoompan: push-in
   pelan 4-8 detik per adegan, potong ke close-up pada kalimat
   kunci, hujan prosedural untuk adegan malam/sedih.
5. **Dubbing TTS.** Satu suara per tokoh utama bila memungkinkan,
   jeda antar kalimat mengikuti pergantian adegan. Musik latar
   bebas hak cipta jauh di bawah dialog.
6. **Subtitle bakar.** File `.ass` asli + filter `ass` ffmpeg,
   font besar outline hitam, tidak menutupi wajah.
7. **Rakit dan normalisasi.** ffmpeg libx264 yuv420p 1920x1080,
   audio AAC, loudnorm -16 LUFS. Periksa ekor video dan beberapa
   frame acak sebelum unggah.
8. **Teaser Shorts.** Potong 40-55 detik momen paling dramatis jadi
   vertikal 1080x1920, tayang 1 jam sebelum episode panjang.
   Episode panjang tanpa teaser hampir tidak ditemukan penonton.

## Aturan unggah

- Jadwalkan, jangan publikasikan langsung: teaser 18.00, episode
  19.00 (jam sibuk penonton Indonesia) atau sesuaikan data channel.
- Label AI di Studio bila gambar/suara dibuat dengan AI.
- Thumbnail: wajah close-up + teks janji 3-5 kata, kontras tinggi.
- Judul, deskripsi, hashtag, kategori, dan playlist diisi lengkap
  sebelum jadwal tayang.

## Lisensi

MIT. Bebas dipakai dan dimodifikasi.
