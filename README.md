# SVG Interior Studio

> Status: Private Core / Public Showcase
> Source code: not public

**Dari satu paragraf brief ruang jadi denah interior SVG yang siap diedit — tanpa software CAD.** Enam ruang, 31 simbol furnitur top-down, dan cek kualitas otomatis: dibuat untuk alur kerja AI yang teliti, bukan gambar acak.

![Denah apartemen dalam format SVG](assets/hero-floorplan.png)

*Denah apartemen enam ruang yang dihasilkan dan dirapikan lewat alur spec-first.*

## Kenapa ini menarik

Software denah interior biasanya berat, berbayar, dan susah diotomasi. Sistem ini memilih jalan lain: denah disimpan sebagai **SVG vektor**, jadi setiap garis, dinding, pintu, jendela, dan furnitur bisa dibaca dan diedit sebagai teks. AI bisa bekerja per bagian kecil, manusia tetap bisa mengoreksi, dan hasilnya siap dipakai ulang.

## Yang sudah jalan

- **Denah apartemen lengkap**: 6 ruang — kamar tidur, walk-in closet, kamar mandi, dapur, ruang tamu, dan foyer.
- **Library 31 simbol furnitur top-down**: sofa, kasur, lemari, meja makan, kitchen set, bathtub, shower, kulkas, meja kerja, tanaman, karpet, dan lain-lain.
- **Spec-first**: angka furnitur dan ruang ditulis di tabel spesifikasi lebih dulu; SVG dan config JSON dibuat sebagai turunan, bukan sumber kedua.
- **Quality gate otomatis**: posisi furnitur, batas ruang, pintu/jendela, dan kelengkapan data dicek sebelum gambar dianggap final.
- **Alur AI yang hemat konteks**: pekerjaan dipecah per ruang dan per furnitur, sehingga model kecil tetap bisa mengeksekusi dengan teliti.

![Library 31 simbol furnitur top-down](assets/furniture-library.png)

*Library simbol furnitur top-down yang dipakai untuk menyusun denah.*

## Cara kerja (ringkas)

```text
Brief ruang
   -> tabel spesifikasi ruang + furnitur
   -> config JSON turunan
   -> render SVG vektor
   -> cek kualitas otomatis
   -> denah final siap diedit / diekspor
```

Semua berjalan lokal di mesin sendiri. Tidak ada software CAD eksternal yang dibutuhkan untuk membaca atau mengedit hasil SVG.

## Batas yang jujur

- **Produksi butuh banyak token.** Membuat satu denah lengkap berarti AI membaca spesifikasi, menurunkan data, merender, lalu memeriksa hasil. Ini bukan generator instan gratis.
- **AI lokal butuh resource.** Alur ini dirancang agar bisa jalan dengan model lokal di GPU kelas menengah (8 GB VRAM), dengan konteks dan pembagian tugas yang diatur ketat.
- **Repo ini adalah showcase.** Yang dipublikasikan hanya cerita, arsitektur tingkat tinggi, dan demo visual. Generator lengkapnya tidak disertakan.

## Yang sengaja tidak dipublikasikan

- source code engine, server, dan tool internal;
- prompt, template, dan aturan pembagian kerja AI;
- aturan detail quality gate;
- dokumen pemetaan internal, prosedur kerja, dan konstitusi sistem;
- path lokal, nama modul, kode ruang/furnitur internal, dan konfigurasi mesin;
- gambar referensi mentah dan data proyek.

## Catatan

Repo ini adalah etalase portofolio. Untuk diskusi teknis tingkat tinggi, silakan buka issue.

## Lisensi

Konten dan gambar demo: CC BY-NC-ND 4.0. Lihat `LICENSE`.
