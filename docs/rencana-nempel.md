# Rencana: Nempel berubah bentuk

> **Keadaan 26 Desember 2026:** kelima tahap selesai dan ada di `main` sejak `0.4.0-uji.9`. Hasil ukurnya ada di [Hasil](#hasil). Bentuk baru cukup digambar di [`nempel/bentuk.json`](../nempel/bentuk.json), lalu `npm run nempel`.

Papan ide: https://www.figma.com/design/HBAW5nmfbco1zsTREBqCeO

Tujuannya tiga: Nempel menunjukkan apa yang sedang dikerjakan, bisa dimainkan saat diketuk, dan tidak pernah membuat app atau terminal terasa berat.

## Keputusan utama

**Setiap bentuk hanya kenal satu titik tengah, bukan kenal semua bentuk lain.** Bentuk apa pun meleleh ke genangan yang sama, lalu tumbuh dari sana. Jadi 13 bentuk cukup 13 daftar piksel, bukan 156 pasangan perpindahan. Bentuk baru tinggal digambar, tanpa menyentuh kode gerak.

**Tiap gaya punya satu tugas:**

| Gaya | Dipakai untuk |
|---|---|
| Cair (0,8 dtk) | Pergantian bentuk dan ketukan |
| Pusar (berputar terus) | Menunggu yang lamanya tidak diketahui |
| Magnet (0,6 dtk) | Sekali saat Nempel besar pertama muncul: piksel beterbangan lalu menempel |

**Hanya satu Nempel yang bergerak di satu layar.** Ia tidak dipasang di tombol, baris daftar, atau notifikasi.

## Penempatan di app Android

### Di atas dok (56 × 48), tempat Nempel duduk sekarang

Ukuran dan letaknya tetap, jadi tidak ada tata letak yang bergeser.

| Keadaan | Bentuk |
|---|---|
| Diam | Nempel, berkedip sesekali |
| Baru mengirim, menunggu model di bawah 3 dtk | Nempel menangkap data, seperti sekarang |
| Menunggu model lebih dari 3 dtk | Pusar |
| Berpikir | Awan |
| Mencari (web, isi berkas, nama berkas) | Kaca pembesar |
| Membaca berkas | Kertas |
| Menulis jawaban, menulis atau mengubah berkas | Pensil |
| Perintah, tes, subagent | Gir |
| Antre, router penuh, meringkas chat | Jam pasir |
| Selesai | Centang 1,2 dtk, lalu Nempel |
| Sambungan putus | Colokan, warnanya padam seperti sekarang |
| Menunggu izin atau jawaban | **Tetap Nempel**, kutub oranye |

Yang terakhir disengaja. Saat kamu harus bertindak, tandanya harus selalu sama dan tidak menyamar jadi benda lain.

### Nempel besar (168 × 144)
- **Layar mulai dan beranda kosong:** masuk dengan gaya Magnet, lalu bisa diketuk.
- **Menyambungkan saat pairing:** Pusar. Berhasil: Centang.

### Pengganti tulisan "Memuat…"
Daftar model, pengaturan, isi langkah, tinjau perubahan, dan pilih folder sekarang hanya tulisan diam. Kelimanya mendapat Pusar kecil di atas tulisannya. Muncul setelah 0,2 dtk, supaya layar yang cepat tidak berkedip. "Memuat" saat menggulir chat lama tetap tulisan saja.

### Ketukan
- Bentuknya diacak: hati, hantu, roket, kucing. Tidak pernah sama dua kali berturut-turut.
- Bertahan 1,6 dtk, lalu kembali ke bentuk keadaannya.
- Getar ringan satu kali.
- Saat menunggu izin atau sambungan putus, ia hanya melompat.
- Yang diterima hanya ketukan; usapan tetap menggulir chat di belakangnya.

## Penempatan di CLI

| Tempat | Ukuran | Isi |
|---|---|---|
| Layar pembuka | 14 × 12 | Masuk dengan Magnet satu kali, lalu gerak yang sekarang |
| Baris kerja, 2 baris | 8 × 4 | Awan, kaca pembesar, kertas, gir, dan Pusar saat menunggu lebih dari 10 dtk |
| Baris kerja, 1 baris (keyboard HP terbuka) | 8 × 2 | Tetap Nempel |
| `griphub pair`, `send`, `pull`, pemasang | 1 huruf | Tetap tanda putar yang sekarang |

Contoh "Di terminal" di papan Figma memakai 14 × 12, jadi hanya berlaku untuk layar pembuka. Di baris kerja tempatnya cuma 8 × 4. Sudah saya gambar semua di ukuran itu: pensil, jam pasir, centang, dan colokan tidak cukup jelas, jadi di sana tetap Nempel. Tulisan di sampingnya tetap yang utama.

Ketukan tidak ada di CLI. griphub sengaja tidak mengambil mouse, supaya pilihan teks tetap bekerja.

## Aturan supaya tidak gelisah

Langkah agent sering kurang dari satu detik. Tanpa aturan, Nempel akan meleleh terus.

1. Bentuk baru hanya dipakai bila keadaannya sudah bertahan **0,7 dtk**.
2. Setiap bentuk tampil paling sedikit **1,5 dtk**.
3. Bila keadaan berganti di tengah gerak, tujuannya diganti saat masih jadi genangan. Tidak ada antrean gerak.
4. Selesai, putus, dan menunggu izin melewati aturan 1 dan 2, karena penting.
5. **Gerak dikurangi** (setelan HP atau "Animasi: Mati"): bentuknya langsung berganti, tanpa gerak.
6. App di latar atau layar tertutup halaman lain: semua berhenti.

## Kenapa ini enteng

Sudah diukur di mesin ini dengan 124 piksel, jumlah terbanyak yang dipakai:

| | Nempel sekarang | Berubah bentuk |
|---|---|---|
| App: menyusun satu gambar | 14,5 µs | **8,9 µs**, sudah termasuk hitungannya |
| App: menggambar satu gambar, tanpa GPU | 71 µs | 114 µs |
| App: menyiapkan 13 bentuk, sekali | – | 0,15 ms |
| Terminal: kiriman per gambar 14 × 12 | 845 byte | **756 byte** (Cair) |
| Data semua bentuk | – | 3 KB |

Satu gambar di layar 60 Hz punya waktu 16.700 µs. HP lebih lambat dari mesin ini, jadi angka di HP tetap diukur di tahap 5.

Cara mencapainya:
- **App:** semua piksel digambar dalam satu panggilan (`drawRawAtlas`). Digambar satu per satu butuh 53,9 µs, enam kali lebih lama.
- **App:** gerak hanya menggambar ulang kotak Nempel, tidak membangun ulang widget apa pun.
- **App:** saat diam, dipakai cara gambar yang sekarang. Pikselnya tajam dan tidak ada gambar baru yang diminta.
- **CLI:** semua potongan gerak dibuat saat build. Saat jalan tidak ada hitungan, tinggal mengambil gambar berikutnya.
- **CLI:** lajunya tetap 10 gambar per detik seperti sekarang, jadi kiriman lewat SSH tidak bertambah.

## Tahap pengerjaan

**1. Bentuk dan mesin gerak**
Satu berkas bentuk (`nempel/bentuk.json`) untuk app dan CLI, dengan skrip yang membuat data Dart dan TypeScript darinya.
*Selesai bila:* tes memastikan setiap bentuk muat di 14 × 12, paling banyak 124 piksel, punya dua mata, dan data buatannya sama dengan sumbernya.

**2. App: di atas dok**
Mesin gerak, pemetaan keadaan ke bentuk, dan enam aturan di atas.
*Selesai bila:* 20 langkah dalam 5 detik tidak membuat bentuknya berganti lebih dari 3 kali, dan tidak ada gambar yang diminta saat diam.

**3. App: ketukan, Nempel besar, dan layar memuat**
*Selesai bila:* mengusap di atas Nempel tetap menggulir chat, dan gambar acuan di tema gelap dan terang diperbarui.

**4. CLI: layar pembuka dan baris kerja**
*Selesai bila:* kiriman rata-rata per gambar tidak lebih besar dari Nempel sekarang, di 24 bit dan 256 warna, dan terminal tanpa Unicode tetap memakai tanda lama.

**5. Ukur, rapikan, rilis uji**
Uji emulator mode profil yang sudah ada di CI ditambah skenario Nempel berganti bentuk selagi jawaban mengalir.
*Selesai bila:* di emulator yang sama, waktu kerja per gambar naik paling banyak 1 ms dibanding `main`, dan menggulir chat tidak lebih lambat. Emulator CI lebih lambat dari HP, jadi yang dinilai selisihnya. Setelah itu dicoba di HP-mu.

## Risiko

| Risiko | Penanganan |
|---|---|
| Pusar yang berputar lama memakan baterai | Setelah 20 dtk melambat jadi 8 gambar per detik. Cincinnya bergerigi rata, jadi tetap terlihat berputar |
| `drawRawAtlas` tampil beda di sebagian HP | Diperiksa di emulator. Cadangannya digambar satu per satu, masih jauh di bawah batas |
| Warna terminal 16 warna terlalu sedikit untuk gerak | Di sana bentuknya langsung berganti tanpa meleleh |
| Terasa mengganggu bagi sebagian orang | Setelan "Animasi" yang sudah ada mematikan semuanya |

## Yang diputuskan

1. **Urutan:** app dulu, lalu CLI.
2. **Ketukan saat agent bekerja:** boleh, lalu kembali ke bentuk kerjanya setelah 1,6 dtk.

## Hasil

Kerja app per gambar di emulator CI, 25 Desember 2026. Kerja GPU tidak terukur, karena emulatornya menggambar tanpa GPU:

| | Nilai tengah | 99% gambar di bawah |
|---|---|---|
| Selagi Nempel berubah bentuk, 331 gambar | 0,26 ms | 6,5 ms |
| Seluruh pemakaian | 0,18 ms | 9,3 ms |
| Seluruh pemakaian sebelum perubahan ini, 3 kali jalan | 0,10 sampai 0,34 ms | 5,6 sampai 28,9 ms |

- 20 langkah dalam 5 detik mengganti bentuknya paling banyak 3 kali, dan saat diam tidak ada gambar yang diminta (`app/test/nempel_test.dart`).
- Kiriman CLI per gambar rata-rata tidak lebih besar dari Nempel sebelumnya, di 24 bit dan 256 warna (`test/nempel.test.ts`).
- Skenario "berganti bentuk selagi jawaban mengalir" diganti enam ketukan berturut-turut, yang memicu gerak yang sama.
- Kelancaran di HP sungguhan belum diukur.
