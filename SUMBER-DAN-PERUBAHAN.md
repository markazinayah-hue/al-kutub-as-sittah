# Sumber asal dan perubahan

Berkas ini merinci dari mana tiap bagian data berasal dan apa saja yang diubah oleh Markaz Inayah.

## 1. Teks Arab

| Kitab | Sumber teks | Pembanding |
|---|---|---|
| Shahih al-Bukhari | `ara-bukhari` di [fawazahmed0/hadith-api](https://github.com/fawazahmed0/hadith-api) (versi `@1`) | cetakan as-Sulthaniyah (Bulaq 1311 H, dasar cetakan Dar Thauq an-Najah) |
| Shahih Muslim | `ara-muslim` di hadith-api | nomor 'Abdul Baqi dari kolom `arabicnumber` |
| Abu Dawud, at-Tirmidzi, an-Nasa'i, Ibnu Majah | `ara-*` di hadith-api | menyusul |

hadith-api dirilis dengan lisensi [Unlicense](https://github.com/fawazahmed0/hadith-api/blob/1/LICENSE) (domain publik). Pembuatnya mencantumkan rujukan antara lain sunnah.com dan al-maktaba.org.

Perubahan pada teks Arab:
- Teks Arab **tidak diubah** isinya. Perbaikan harakat hanya bila jelas salah dan ada cetakan yang dibuka sebagai rujukan; setiap perbaikan dicatat di CHANGELOG.
- Teks yang kosong di sumber tidak dikarang. Hadis seperti itu ditandai dan tidak diterbitkan sampai lafaznya diambil dari cetakan.

## 2. Penomoran

| Kitab | Nomor yang dipakai | Catatan |
|---|---|---|
| al-Bukhari | Dar Thauq an-Najah (sama dengan Fath al-Bari), 1–7563 | nomor pecahan `.2` di sumber = lanjutan hadis yang sama |
| Muslim | Muhammad Fu'ad 'Abdul Baqi | `866.01`, `866.02` = riwayat pertama, kedua di bawah no. 866. Kutipan ke pembaca tetap "HR. Muslim no. 866". Urutan berkas mengikuti urutan cetak. |
| Abu Dawud | Muhyiddin 'Abdul Hamid (al-Maktabah al-'Ashriyyah) | |
| at-Tirmidzi | Ahmad Syakir dkk. | |
| an-Nasa'i | 'Abdul Fattah Abu Ghuddah | berbeda dengan sebagian cetakan lain (mis. Dar al-Ma'rifah) |
| Ibnu Majah | Muhammad Fu'ad 'Abdul Baqi | |

Nomor sudah dicocokkan dengan sampel dari cetakan dan basis data hadis lain sebelum dipakai.

## 3. Terjemahan Indonesia

**Terjemahan dasar:** edisi `ind-bukhari`, `ind-muslim`, dan seterusnya di hadith-api. hadith-api tidak mencantumkan penerjemahnya (tertulis "Unknown"). Data Indonesia itu dikumpulkan dari internet oleh proyek lain sebelum masuk ke hadith-api.

Karena penerjemah dan pemegang hak terjemahan dasar itu belum diketahui, Markaz Inayah merilis terjemahan secara bertahap:
- **Versi 1.0.0** hanya memuat terjemahan yang dikerjakan langsung dari teks Arab (`asal_terjemah: "baru"`), yaitu hadis yang terjemahan dasarnya kosong.
- Terjemahan hasil koreksi atas terjemahan dasar (`asal_terjemah: "koreksi"`) dirilis setelah status haknya jelas, atau setelah bunyinya diperiksa cukup berbeda dari terjemahan dasar.
- Bila Anda pemegang hak terjemahan dasar tersebut, mohon hubungi Markaz Inayah melalui markazinayah.com.

**Perubahan yang dilakukan Markaz Inayah (murajaah tiga lapis):**
1. **Pemeriksaan mekanis dengan skrip** (tanpa AI): terjemahan kosong, terpotong atau tercampur hadis lain, tanda kutip, ejaan nama, nomor ayat, harakat janggal, dan calon kata gharib.
2. **Koreksi makna terhadap teks Arab**, kalimat demi kalimat. Contoh jenis kesalahan yang diperbaiki: makna terbalik, kata tambahan yang tidak ada di lafaz Arab, nasab atau nama perawi yang ditambahkan, istilah yang salah diterjemahkan, dan "kepada saya" untuk حدّثنا.
3. **Murajaah akhir** oleh peninjau kedua, termasuk harakat dan gharib, lalu persetujuan Markaz Inayah sebelum berstatus final.

Hadis yang terjemahan dasarnya kosong atau tidak bisa diperbaiki diterjemahkan **langsung dari teks Arab** (`asal_terjemah: "baru"`).

**Gaya baku** yang diseragamkan:
- Sanad dipisah koma: حدّثنا = telah menceritakan kepada kami; حدّثني = telah menceritakan kepadaku; أخبرنا = telah mengabarkan kepada kami.
- Kata sandang huruf kecil dengan tanda hubung (al-Laits, az-Zuhri); ejaan nama seragam ('Abdullah, 'Umar, Aisyah).
- ﷺ dan radhiyallahu 'anhu ditulis seragam; tahwil (ح) ditulis "(Tahwil)".
- Lafaz yang sama dalam satu bab diterjemahkan sama. Riwayat mutaba'ah (بمثله، بنحوه) diterjemahkan apa adanya tanpa menyalin matan hadis sebelumnya.

**Asma dan sifat Allah** diterjemahkan sesuai lafaznya menurut manhaj Ahlus Sunnah wal Jama'ah (salaf), tanpa tahrif, ta'thil, takyif, dan tamtsil. Contoh: يد الله = tangan Allah (bukan "kekuasaan-Nya"); ينزل ربنا = Rabb kita turun (bukan "rahmat-Nya turun"); وجهه = wajah-Nya. Takwil yang ada di terjemahan dasar dibuang.

## 4. Ayat Al-Qur'an di dalam hadis

Ayat yang dikutip di dalam hadis memakai redaksi **Terjemah Al-Qur'an Kementerian Agama RI** (Lajnah Pentashihan Mushaf Al-Qur'an), dicek ayat per ayat, ditulis dalam kurung kurawal dengan nama surah dan nomor ayat, mis. {Bacalah dengan (menyebut) nama Tuhanmu yang menciptakan} (QS Al-'Alaq: 1).

## 5. Gharib dan catatan kaki

- Kata gharib ditulis dalam bentuk latin dengan padanan singkat di teks, lalu dijelaskan di catatan kaki pada penyebutan pertama dalam satu bab.
- Makna diambil dari rujukan yang benar-benar dibuka: an-Nihayah fi Gharib al-Hadits (Ibnu al-Atsir), kitab syarah hadis, dan kamus gharib Al-Jami' ([hadith.dev](https://hadith.dev)). Rujukannya dicatat di `kamus/gharib.json`.
- Penjelasan di kamus ditulis dengan kata-kata Markaz Inayah sendiri, bukan salinan teks sumber.

## 6. Derajat hadis

Markaz Inayah tidak menilai derajat hadis sendiri. Kolom `derajat` hanya memuat hukum ulama yang disebut namanya dan kitabnya:
- Versi 1.0.0 belum memuat kolom `derajat`. Sejak versi 1.1.0, kolom ini terisi untuk Sunan yang empat.
- Isinya hukum ringkas dari ulama yang disebut namanya, dengan nama kitabnya: al-Albani (Shahih wa Dha'if Sunan ...), Syu'aib al-Arna'uth (tahqiq Sunan), Zubair 'Ali Za'i (tahqiq Sunan), komentar at-Tirmidzi sendiri di Jami'-nya, dan sebagian kecil ulama lain.
- Sebagian hukum dicek ulang terhadap halaman [ad-Durar as-Saniyyah](https://dorar.net/hadith); tautannya dicantumkan di `sumber`. Isi ensiklopedia Dorar (syarah dan penjelasan) tidak disalin.
- Hukum yang rujukannya belum pasti dikosongkan, tidak ditebak.
