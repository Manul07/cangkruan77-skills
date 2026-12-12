---
name: burp-manual-testing
description: Pengujian keamanan web manual dengan Burp Suite Community (Proxy + Repeater) untuk program bug bounty resmi dalam scope tertulis. Rate rendah, satu perubahan per request, berhenti di PoC minimum.
author: Cangkruan77
license: MIT
---

# Burp Manual Testing

Skill pengujian web manual untuk bug bounty yang sah. Ditulis dari
pengalaman berburu di program resmi (Bugcrowd) dengan Burp Suite
Community Edition — tanpa scanner berbayar, tanpa otomatisasi massal.

> AUTHORIZED USE ONLY: hanya untuk program bug bounty resmi dalam
> scope tertulis, lab latihan (mis. PortSwigger Web Security Academy),
> atau sistem milik sendiri dengan izin tertulis.

## Prinsip

1. **Scope adalah hukum.** Baca brief program, simpan daftar target,
   cek ulang sebelum tiap sesi. Di luar daftar = tidak disentuh.
2. **Manual, rate manusiawi.** Proxy + Repeater saja. Tanpa scanner
   otomatis, tanpa Intruder massal/brute force, tanpa fuzzing besar.
3. **Satu perubahan per request.** Baseline dulu, lalu ubah satu nilai,
   bandingkan respons. Catat yang ditolak (403/404) sebagai cakupan.
4. **Berhenti di PoC minimum.** Bukti cukup untuk triager, bukan
   eksploitasi lanjut. Data pihak lain selalu disamarkan.
5. **Objek sendiri saja.** Uji hanya pada akun/objek uji program.
   Jangan pernah mengubah data, DNS, atau layanan milik orang lain.

## Persiapan

- Burp Suite Community, proyek bernama per program.
- Browser bawaan Burp (Proxy > Intercept > Open Browser) agar tidak
  perlu atur sertifikat CA manual.
- Target > Site map: tambahkan host in-scope ke scope, nyalakan
  filter "Show only in-scope items" di HTTP history.
- Catatan sesi: tanggal, target, endpoint, yang diubah, hasil.

## Alur sesi

### 1. Pemetaan pasif
Jelajahi aplikasi seperti pengguna biasa dengan Intercept OFF.
Dari HTTP history petakan: endpoint, parameter, ID objek
(domain, invoice, tiket, record DNS), token CSRF, field JSON
yang dikembalikan API.

### 2. Uji akses kontrol (IDOR) — prioritas pertama
- Catat ID objek milik akun uji sendiri.
- Di Repeater, ubah ID satu langkah (tetangga) SEKALI.
- Ditolak 403/404 = kontrol bekerja, catat.
- Data lain muncul = BERHENTI. Screenshot seperlunya dengan data
  disamarkan, simpan request/response, jangan baca lebih jauh.
- ID acak/GUID bukan pengganti cek kepemilikan; yang diuji adalah
  apakah server memeriksa pemilik objek.

### 3. Uji logika bisnis (order/pembayaran)
- Hanya dengan kredit/akun uji program, nilai kecil, bisa dibatalkan.
- Ubah satu nilai di Repeater: harga, kuantitas, diskon, kupon.
- Server menghitung ulang total = aman. Total mengikuti nilai klien
  = temuan kandidat. Jangan selesaikan pembelian yang merugikan.

### 4. XSS
- Masukkan penanda unik tak berbahaya dulu, lihat di mana muncul
  dan bagaimana di-encode.
- Payload jinak hanya di halaman/objek sendiri, lalu hapus.
- Jangan tanam stored XSS yang bisa mengenai pengguna/staf lain.

### 5. CSRF
- Periksa form aksi penting (ubah email, transfer, hapus layanan):
  ada token? terikat sesi? aksi via GET?
- Kirim ulang request akun sendiri tanpa token/dengan token salah
  dari Repeater, satu kali, aksi yang bisa dibatalkan.

### 6. SSRF
- Fitur impor dari URL/migrasi/webhook: arahkan ke server penangkap
  milik sendiri untuk membuktikan request keluar.
- Jangan arahkan ke IP internal/metadata produksi.

### 7. Kebocoran informasi
- Baca respons API akun sendiri: field berlebih, token, data lain.
- Picu error ringan dengan ID tidak valid milik sendiri, baca pesannya.
- File terekspos (.env/.git/backup): catat keberadaan, jangan unduh isi.

## Bukti & laporan

Satu celah per laporan:
- Summary: jenis celah + dampak + aset terdampak.
- Severity: P1-P4 beserta alasan (siapa terdampak, prasyarat).
- Steps to Reproduce: persis, bisa diulang triager.
- Supporting Material: request/response mentah, screenshot/video
  pendek, data pihak lain disamarkan.
- Impact: konkret — data/aksi apa, milik siapa.
- Recommendations: perbaikan yang bisa ditindaklanjuti.
- References: CWE/OWASP terkait.

Temuan harus menyebut batas kepercayaan yang dilanggar: siapa
penyerangnya, kontrol apa yang gagal, data/aksi siapa terdampak.
"Kurang best practice" bukan temuan.

## Dilarang

- Menguji di luar scope tertulis, termasuk subdomain lain target.
- DoS/load testing, brute force, credential stuffing.
- Scanner otomatis & fuzzing massal.
- Mengakses/mengunduh/mengubah data orang lain melebihi PoC minimum.
- SSRF ke metadata/internal, ekstraksi database, backdoor/persistence.
- Disclosure publik sebelum program mengizinkan.
- Submit tanpa persetujuan pemilik akun peneliti.

## Latihan

PortSwigger Web Security Academy (gratis): Access control, XSS,
CSRF, SSRF, Business logic, Information disclosure, SQL injection.
Kerjakan lab Apprentice dulu sebelum menyentuh target sungguhan.
