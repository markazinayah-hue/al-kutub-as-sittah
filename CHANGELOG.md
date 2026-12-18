# Catatan perubahan

Format mengikuti [Keep a Changelog](https://keepachangelog.com/id-ID/1.1.0/). Nomor versi:
- **mayor** (2.0.0): skema JSON berubah, atau penomoran diganti;
- **minor** (1.1.0): hadis atau kitab baru berstatus final ditambahkan;
- **patch** (1.0.1): perbaikan terjemahan, harakat, catatan kaki, atau kamus.

Setiap perbaikan menyebut kitab dan nomor hadis, mis. "bukhari:27 — makna terbalik diperbaiki".

## [1.1.1] — 2026-12-18
### Diperbaiki
- Judul kitab dan bab (`bab.json` dan field `bab` tiap hadis): tanda catatan kaki "(١)" dan tanda bintang yang terselip dihapus di Bukhari, Muslim, dan Nasa'i, mis. "nasai:1101 — (١) di judul bab dihapus".
- bukhari kitab 16: teks hadis 1061 yang ikut masuk ke judul bab "خطبة الكسوف" dipotong; hadis 1061 tetap ada.
- Satu tanda pemenggal tersembunyi di terjemah judul bab Bukhari kitab 83 dihapus.
- Teks hadis, nomor, dan derajat tidak berubah.

## [1.1.0] — (tanggal rilis)
### Ditambahkan
- Lima kitab lain: Shahih Muslim (7.324 entri), Sunan Abi Dawud (5.274), Jami' at-Tirmidzi (3.998), Sunan an-Nasa'i (5.765), Sunan Ibnu Majah (4.343): teks Arab, nomor cetakan baku, kitab dan bab. Terjemahan menyusul.
- `bab.json` untuk tiap kitab: daftar kitab dan bab (Arab dan Indonesia) beserta hadis pertamanya. Kolom `bab` kini terisi.
- Kolom `derajat` untuk Sunan yang empat: hukum ulama yang disebut namanya beserta kitabnya.

### Diubah
- Shahih al-Bukhari: harakat dan penulisan teks Arab dirapikan (mis. «رضي الله عنه»); judul kitab dan bab ditambahkan. 211 terjemahan final tetap.
- Jami' at-Tirmidzi: derajat 32 hadis disesuaikan dengan hasil pengecekan ulang; derajat no. 3172 dan 3488 dikosongkan sampai rujukannya pasti.
- Data dipindah ke repositori ini tanpa berkas kerja internal.

## [1.0.0] — (tanggal rilis)
### Ditambahkan
- Susunan repositori, README, sumber dan perubahan, lisensi (data CC BY-NC 4.0, skrip MIT), skema JSON.
- Shahih al-Bukhari: teks Arab dan nomor Dar Thauq an-Najah untuk 7.589 entri (154 berkas, 9 entri teks Arabnya kosong di sumber).
- Shahih al-Bukhari: 211 terjemahan final yang dikerjakan langsung dari teks Arab (dari rentang no. 2491–3740), dengan catatan kaki.
- Kamus: 955 istilah gharib dengan penjelasan dan daftar hadis tempat munculnya, serta 66 padanan baku.
