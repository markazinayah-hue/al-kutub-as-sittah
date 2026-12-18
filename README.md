# Al-Kutub as-Sittah — Portal Hadis Markaz Inayah

> **الكتب الستة — بوابة الحديث لمركز العناية**
> بيانات مفتوحة لنصوص الكتب الستة بالعربية مع ترجمة إندونيسية مراجَعة، وقاموس لغريب الحديث، بترقيم الطبعات المعتمدة. يجوز لكل أحد الانتفاع بها في غير التجارة بشرط نسبتها إلى «مركز العناية (markazinayah.com)»، ولا يجوز بيعها إلا بإذن.
>
> **The Six Books — Markaz Inayah Hadith Portal.** Open data of the six canonical hadith collections: Arabic text, a reviewed Indonesian translation and a gharib (rare-word) glossary, keyed to the standard printed numbering. Free for non-commercial use (CC BY-NC 4.0), provided "Markaz Inayah (markazinayah.com)" is credited.

Repositori ini memuat data hadis Kutubus Sittah yang disusun dan dimurajaah oleh **Markaz Inayah** untuk Maktabah di [markazinayah.com](https://markazinayah.com). Tujuannya agar kaum muslimin, pengembang aplikasi, dan peneliti bisa memakai data yang sama dengan yang tampil di situs.

- **Untuk pembaca:** silakan baca di situs Maktabah markazinayah.com. Di sana ada pembaca per kitab dan bab, pencarian, catatan gharib, serta tombol salin dan bagikan.
- **Untuk pengembang:** ambil JSON di folder `data/`. Teks Arab dan nomor tersedia untuk seluruh kitab yang sudah masuk. Terjemahan hanya dimuat bila sudah berstatus **final** (`terjemah_status: "final"`); selain itu `terjemah` bernilai `null` dan menyusul di versi berikutnya.

## Isi dan status

| Kitab | Penomoran baku | Status di repositori |
|---|---|---|
| Shahih al-Bukhari | Dar Thauq an-Najah (= Fath al-Bari), 1–7563 | teks Arab, nomor, kitab dan bab lengkap; 211 terjemahan final, sisanya menyusul |
| Shahih Muslim | Muhammad Fu'ad 'Abdul Baqi (`866.01` = riwayat pertama di bawah no. 866) | teks Arab, nomor, kitab dan bab; terjemahan menyusul |
| Sunan Abi Dawud | Muhyiddin 'Abdul Hamid | teks Arab, nomor, kitab dan bab, derajat; terjemahan menyusul |
| Jami' at-Tirmidzi | Ahmad Syakir dkk. | teks Arab, nomor, kitab dan bab, derajat; terjemahan menyusul |
| Sunan an-Nasa'i | 'Abdul Fattah Abu Ghuddah | teks Arab, nomor, kitab dan bab, derajat; terjemahan menyusul |
| Sunan Ibnu Majah | Muhammad Fu'ad 'Abdul Baqi | teks Arab, nomor, kitab dan bab, derajat; terjemahan menyusul |

Lihat [CHANGELOG.md](CHANGELOG.md) untuk isi tiap versi.

## Susunan folder

```
al-kutub-as-sittah/
├── README.md                 berkas ini
├── SUMBER-DAN-PERUBAHAN.md   rincian sumber asal tiap bagian dan perubahan yang dilakukan
├── CHANGELOG.md              catatan perubahan per versi
├── CITATION.cff              cara mengutip (dibaca otomatis oleh GitHub)
├── LICENSE                   lisensi skrip (MIT)
├── LICENSE-DATA.md           lisensi data (CC BY-NC 4.0)
├── skema/
│   └── hadis.schema.json     skema JSON satu hadis
├── data/
│   ├── bukhari/
│   │   ├── indeks.json       daftar paket: nomor awal, nomor akhir, berkas, versi
│   │   ├── bab.json          daftar kitab dan bab (Arab dan Indonesia) beserta hadis pertamanya
│   │   └── paket-0001.json   50 hadis per berkas, urut cetakan
│   ├── muslim/ …
│   └── …
├── kamus/
│   └── gharib.json           kamus gharib dan istilah (Arab, padanan, penjelasan, rujukan)
└── skrip/                    skrip penyusun (tanpa AI), menyusul
```

Satu berkas memuat 50 hadis agar tiap berkas kecil dan cepat dimuat.

## Cara memakai

Unduh seluruh repositori (tombol *Code → Download ZIP* atau `git clone`), atau ambil satu berkas langsung:

```
https://raw.githubusercontent.com/markazinayah-hue/al-kutub-as-sittah/<versi>/data/bukhari/indeks.json
https://raw.githubusercontent.com/markazinayah-hue/al-kutub-as-sittah/<versi>/data/bukhari/paket-0001.json
```

Ganti `<versi>` dengan tag rilis (mis. `v1.1.0`) agar data Anda tidak berubah tanpa diketahui. Pakai `main` hanya bila ingin selalu terbaru.

Repositori ini lebih besar dari batas jsDelivr (50 MB per repositori GitHub), jadi tidak bisa dimuat lewat jsDelivr. Data ringkas yang dipakai pembaca Maktabah ada di repositori terpisah, [maktabah-hadis-pembaca](https://github.com/markazinayah-hue/maktabah-hadis-pembaca).

Satu hadis (ringkas; skema lengkap di [skema/hadis.schema.json](skema/hadis.schema.json)):

```json
{
  "id": "bukhari:1",
  "kitab": "bukhari",
  "nomor": 1,
  "nomor_kutip": 1,
  "penomoran": "Dar Thauq an-Najah",
  "kitab_ke": 1,
  "bab": null,
  "arab": "حَدَّثَنَا الْحُمَيْدِيُّ عَبْدُ اللَّهِ بْنُ الزُّبَيْرِ ...",
  "terjemah": "Telah menceritakan kepada kami al-Humaidi 'Abdullah bin az-Zubair, ...",
  "catatan_kaki": [
    { "no": 1, "kata": "hijrah", "isi": "…", "kamus_id": "g0123" }
  ],
  "asal_terjemah": "baru",
  "terjemah_status": "final",
  "versi": "1.0.0",
  "url": null
}
```

`asal_terjemah` berisi `baru` (diterjemahkan langsung dari Arab), `koreksi` (terjemahan dasar yang dikoreksi terhadap teks Arab), atau `null` bila terjemahannya belum dirilis. `bab` berisi judul bab berbahasa Arab; daftar kitab dan bab lengkap ada di `bab.json` tiap kitab. `derajat` memuat hukum ulama yang disebut namanya (lihat di bawah).

## Sumber dan perubahan (ringkas)

Rinciannya di [SUMBER-DAN-PERUBAHAN.md](SUMBER-DAN-PERUBAHAN.md).

- **Teks Arab dan nomor:** [fawazahmed0/hadith-api](https://github.com/fawazahmed0/hadith-api) (Unlicense, domain publik), dicocokkan dengan nomor cetakan baku. Shahih al-Bukhari juga dibandingkan dengan cetakan as-Sulthaniyah.
- **Terjemahan Indonesia:** terjemahan dasar dari edisi `ind-*` di hadith-api, lalu dimurajaah tiga lapis terhadap teks Arab. Hadis yang terjemahan dasarnya kosong diterjemahkan langsung dari Arab.
- **Ayat Al-Qur'an** di dalam hadis memakai redaksi terjemah Kementerian Agama RI.
- **Makna gharib** diambil dari kitab gharib dan syarah yang benar-benar dibuka (an-Nihayah, syarah hadis, Al-Jami' hadith.dev), dengan rujukannya di kamus.
- **Asma dan sifat Allah** diterjemahkan sesuai lafaznya menurut manhaj Ahlus Sunnah wal Jama'ah: tanpa tahrif, ta'thil, takyif, dan tamtsil.
- **Derajat hadis:** Markaz Inayah tidak menilai derajat sendiri. Yang dicantumkan hanya hukum ulama yang disebut namanya beserta kitabnya, mis. al-Albani (Shahih wa Dha'if as-Sunan), Syu'aib al-Arna'uth dan Zubair 'Ali Za'i (tahqiq Sunan), serta komentar at-Tirmidzi sendiri.

## Lisensi

- **Data** (`data/`, `kamus/`, teks dokumentasi): [Creative Commons Attribution-NonCommercial 4.0 (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/deed.id). Boleh disalin, disebarkan, diubah, dan dimanfaatkan untuk dakwah, **asal mencantumkan sumber**. **Tidak boleh dijual atau dipakai secara komersial tanpa izin** Markaz Inayah. Lihat [LICENSE-DATA.md](LICENSE-DATA.md).
- **Skrip** (`skrip/`): [MIT](LICENSE).
- Teks Arab hadis sendiri adalah warisan umat yang tidak dimiliki siapa pun. Lisensi di atas berlaku untuk susunan, penomoran yang sudah dicocokkan, terjemahan, catatan, dan kamus yang dikerjakan Markaz Inayah.

## Cara mengutip

Cantumkan minimal:

> Sumber: Markaz Inayah (markazinayah.com), *Al-Kutub as-Sittah — Portal Hadis Markaz Inayah*, versi 1.1.0.

Untuk satu hadis:

> HR. al-Bukhari no. 1. Terjemah: Markaz Inayah (markazinayah.com).

Bila Anda mengubah terjemahannya, sebutkan bahwa teks itu sudah diubah dari versi Markaz Inayah. Format BibTeX/APA tersedia lewat tombol *Cite this repository* di GitHub (dari [CITATION.cff](CITATION.cff)).

## Melapor kesalahan

Kesalahan ketik, makna, nomor, atau harakat bisa dilaporkan lewat *Issues* di repositori ini. Sebutkan kitab, nomor hadis, dan rujukan cetakan bila ada. Perbaikan dicatat di CHANGELOG pada versi berikutnya.

---

Disusun oleh Markaz Inayah. Semoga Allah menjadikannya bermanfaat dan ikhlas karena-Nya.
