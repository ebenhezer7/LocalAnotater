# Roboflow Dataset Studio

**Roboflow Dataset Studio** adalah aplikasi web *single-file* (`index.html`) yang berjalan **100% di sisi klien (*client-side*)** untuk mengonversi, mengompresi, memvalidasi, dan mengemas dataset gambar secara massal agar siap diunggah dan kompatibel dengan **Roboflow (YOLO Object Detection)**.

---

## Apa Masalah yang Diselesaikan Program Ini?

Saat menyiapkan dataset gambar (seperti objek `cat`, `bowl`, dan `bed`) dari berbagai sumber web atau kamera ke Roboflow, pengguna sering mengalami dua masalah utama:

1. **Kegagalan Unggah Foto (Terutama WebP & Header Korup):**
   File gambar dengan header biner yang rusak, metadata EXIF/ICC bermasalah, atau ekstensi yang tidak sesuai dengan isi aslinya sering ditolak oleh *uploader* Roboflow.
2. **Ukuran File Membengkak & Latar Transparan Menjadi Hitam:**
   Mengonversi WebP/PNG ke JPG secara sembarangan sering membuat ukuran file justru lebih besar dari file asli, atau mengubah latar belakang transparan (*alpha channel*) menjadi hitam pekat.

Program ini menyelesaikan masalah tersebut secara lokal di browser sebelum file diunggah ke Roboflow.

---

## Fitur Utama

- **100% Privasi Client-Side:** Seluruh proses konversi, kompresi, dan validasi berjalan di memori browser lokal (Canvas API + Blob). **Tidak ada gambar yang dikirim ke server mana pun.**
- **Sanitasi Header & Latar Putih Kanvas (`#FFFFFF`):**
  - Default output **JPG (`.jpg`)** yang paling aman untuk Roboflow, serta opsi **WebP (`.webp`)**.
  - Kanvas otomatis diisi warna putih solid (`#FFFFFF`) sebelum menggambar gambar sumber sehingga gambar PNG/WebP transparan tidak berubah menjadi hitam.
  - Metadata EXIF dibersihkan otomatis dan ekstensi file selalu disinkronkan dengan tipe *blob* aktual.
- **Validasi Integritas *Magic Bytes*:**
  Sebelum dimasukkan ke arsip ZIP, setiap gambar hasil diperiksa langsung isi binernya:
  - **JPG:** harus memiliki header `0xFF 0xD8 0xFF`.
  - **WebP:** harus memiliki header `RIFF` + `WEBP`.
  - File yang gagal/korup ditandai di log error dan otomatis dikecualikan dari ZIP.
- **Algoritma Kompresi "Smart Auto" Anti-Bengkak:**
  - **Smart Auto (Default):** Mulai di kualitas `0.85`, lalu turun bertahap (`0.78 → 0.70 → 0.62`) jika ukuran hasil masih `>=` file asli atau penghematan `< 10%`. Jika mode *Ukuran Asli* dipilih dan resolusi `> 1280px`, tersedia batas aman otomatis `1280px` agar file tidak membengkak.
  - **Seimbang (85%):** Kualitas terkunci di `0.85` dengan pembersihan metadata EXIF.
  - **Manual (10%–100%):** Pengaturan kualitas fleksibel dengan peringatan otomatis bila kualitas `> 90%`.
- **Auto-Resize Presisi untuk Training YOLO:**
  Pilihan lebar maksimum (*aspect-ratio preserving*, tanpa *upscaling*): `1024px` (detail tinggi), `800px`, `640px` (standar input YOLO), dan `Ukuran Asli`, dengan `imageSmoothingQuality = 'high'`.
- **Pemrosesan Batch Fleksibel (1–100 Foto) & Ekspor ZIP:**
  Tidak ada batas minimal jumlah foto (bisa mulai dari 1 foto hingga maksimal 100 foto per batch). Seluruh hasil yang lolos validasi dapat diunduh satuan atau dikemas menjadi satu arsip `roboflow-dataset-[timestamp].zip` menggunakan **JSZip**.

---

## Cara Menggunakan Program

1. **Buka Aplikasi:**
   Buka file [`index.html`](index.html) langsung menggunakan browser modern (**Chrome**, **Edge**, atau **Firefox**) dengan cara *double-click* atau seret ke jendela browser.
   > **Catatan:** Pada pembukaan pertama kali, pastikan perangkat terhubung ke internet agar browser dapat memuat library **JSZip**, **Font Awesome**, dan font **Inter** dari CDN. Setelah tersimpan di cache browser, aplikasi tetap bisa digunakan secara offline (fitur *Unduh Satuan* selalu berjalan 100% tanpa CDN).

2. **Pilih atau Seret Gambar:**
   Seret dan lepas (*Drag & Drop*) **1 hingga 100 gambar** (`.webp`, `.png`, `.jpg`, `.jpeg`, `.bmp`, `.avif`, `.gif`) ke area unggah, atau klik **Pilih File Gambar**.
   - Jika memilih lebih dari 100 foto, klik tombol **Ambil 100 Pertama** untuk memangkas antrean secara otomatis.

3. **Atur Pipeline Konversi:**
   - **Format Output:** Pilih **JPG (.jpg)** (direkomendasikan untuk Roboflow) atau **WebP (.webp)**.
   - **Algoritma Kompresi:** Biarkan pada **Smart Auto — Anti-Bengkak** untuk hasil optimal, atau pilih **Seimbang (85%)** / **Manual**.
   - **Auto-Resize YOLO:** Pilih `1024px` untuk objek kecil/detail tinggi (`cat`, `bowl`, `bed`), `640px` untuk standar YOLO, atau `Ukuran Asli`.

4. **Mulai Proses & Validasi:**
   Klik tombol **Mulai Konversi & Validasi Batch**. Aplikasi akan memproses antrean secara asinkron tanpa membuat browser *freeze* serta menampilkan progres, statistik penghematan MB, pratinjau *thumbnail*, dan status *magic bytes* tiap file.

5. **Unduh Hasil:**
   - Klik **Unduh Semua (.ZIP)** untuk mengunduh arsip `roboflow-dataset-[timestamp].zip` berisi seluruh gambar yang lolos validasi.
   - Atau klik **Unduh** pada baris tertentu untuk mengunduh satu gambar saja.
   - Ekstrak file ZIP (atau unggah gambarnya langsung) ke proyek **Object Detection** Anda di **Roboflow**.
