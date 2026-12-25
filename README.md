# Arteva · Studio Desain AI Desktop (ChatGPT, Gemini & AI Lokal)

**Dari satu brief menjadi satu carousel siap tayang — lengkap dengan ChatGPT & Gemini, AI lokal offline (Remove BG, Upscale 4×, Magic Eraser), hingga ekspor PSD berlayer & video MP4.** Gratis untuk Windows dan macOS.

[**Unduh Rilis Terbaru (v2.3.22)**](https://github.com/Myudi422/arteva-desktop/releases/latest) · [Syarat Pemakaian](#syarat-pemakaian) · [Cara Mulai](#cara-mulai) · [Lapor Bug / Issue](https://github.com/Myudi422/arteva-desktop/issues) · [♡ Dukung Arteva](https://sociabuzz.com/arteva/support)

![Arteva untuk Windows dan macOS](media/Arteva-Banner.png)

## Kenapa Arteva?

Biasanya harus bolak-balik antara ChatGPT/Gemini, Canva, lalu Photoshop untuk bikin satu carousel? Di Arteva semuanya jadi satu alur lokal di desktop:

- **Multi-Engine AI (ChatGPT & Gemini):** pilih engine langsung di Generate, Revisi, AI Expand, Chat, Brand Kit AI, serta Brief/Slide AI di Beranda — cukup 1 profil browser bersama per akun.
- **AI Lokal 100% Offline (Tanpa Kuota):** **Remove BG** (ORMBG), **Upscale 2× / 4×** (Real-ESRGAN + pembanding slider Before/After), dan **Magic Eraser** (MI-GAN kuas hapus objek).
- **Editor Layer & Ekspor Profesional:** kelola layer, grup, teks, mask, video MP4, hingga ekspor seluruh carousel ke **PNG, JPG, video MP4 H.264, atau 1 file PSD berlayer**.
- **Welcome Screen & Tour Interaktif:** panduan perdana bergaya bento di Beranda & Editor yang langsung menjelaskan setiap tab dan fitur utama.
- **Data Tetap di Komputermu:** proyek, brand kit, dan aset tersimpan lokal (dengan opsi sinkronisasi via Google Drive Desktop).

---

## Syarat Pemakaian

### 1. Spesifikasi Perangkat (Wajib)
- **Windows:** Windows 10/11 (x64 atau ARM64) + **[Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)** (umumnya sudah terpasang bawaan di Windows 11).
- **macOS:** macOS 14 (Sonoma) atau lebih baru (Intel & Apple Silicon dalam satu DMG universal).
- **RAM:** minimal **8 GB** (disarankan **16 GB** jika sering memakai Upscale 4×, multi-artboard, atau ekspor video MP4).
- **Ruang disk:** minimal **1 GB** kosong untuk aplikasi, cache model AI lokal, dan workspace desain.

### 2. Syarat Fitur AI Cloud (ChatGPT & Gemini)
- **Wajib koneksi internet** dan akun **ChatGPT** dan/atau **Gemini** milik pribadi.
- Login dilakukan langsung di dalam browser internal Arteva (**Pengaturan** atau popup login saat memakai fitur AI).
- Satu profil browser di Arteva menyimpan sesi ChatGPT dan Gemini sekaligus — tidak perlu buat profil ganda.
- Kecepatan, akses model, dan batas pemakaian mengikuti **kuota serta kebijakan konten** dari akun ChatGPT / Gemini milikmu.
- **Catatan:** Arteva gratis dan **tidak** menyertakan langganan ChatGPT Plus maupun Gemini Advanced.

### 3. Syarat Fitur AI Lokal (Remove BG, Upscale 2×/4×, Magic Eraser)
- **Tidak wajib login** akun AI dan **tidak memakan kuota** ChatGPT/Gemini.
- Memerlukan koneksi internet **hanya sekali saat pertama dipakai** untuk mengunduh model AI lokal (~5–27 MB per model), setelah itu berjalan **100% offline** di perangkatmu.
- **GPU (opsional tapi disarankan):** GPU yang mendukung WebGPU (NVIDIA/AMD/Intel modern) membuat proses jauh lebih cepat. PC/laptop tanpa GPU khusus tetap bisa menjalankannya melalui **fallback CPU otomatis**.

---

## Alur Kerja Singkat: Dari Brief ke Carousel

1. **Tulis brief & atur ukuran.** Pilih *Single post* atau *Carousel*, lalu tulis ide singkat atau klik **Buat Brief AI / Susun Slide AI** (mendukung **ChatGPT** & **Gemini**).
2. **Pasang identitas brand & referensi.** Pilih **Brand Kit** (palet warna, font, logo, watermark, aturan visual), atur warna latar per slide, dan lampirkan file atau **Aset Brand**.
3. **Generate & Revisi langsung di artboard.** Buat gambar lewat **ChatGPT** atau **Gemini** (popup pilihan engine muncul ringkas saat kirim jika keduanya login). Revisi objek atau seluruh kanvas lewat composer melayang di bawah artboard.
4. **Rapikan dengan AI Lokal & Editor.** Pisahkan elemen dengan **Magic Layers**, hapus latar (**Remove BG**), pertajam gambar (**Upscale 2×/4×**), bersihkan noda (**Magic Eraser**), atau perluas bidang (**AI Expand**).
5. **Ekspor.** Simpan sebagai **PNG, JPG, video MP4 (H.264)**, atau **1 PSD berlayer** untuk seluruh carousel.

> **Contoh brief Carousel 3 slide:**  
> **Slide 1** — Es kopi kelapa, menu baru minggu ini. Foto gelas besar dengan latar krem.  
> **Slide 2** — Tampilkan tiga bahan utama. Espresso, air kelapa, dan susu oat.  
> **Slide 3** — Ajak pembaca mampir hari Sabtu. Sisakan ruang untuk alamat kedai.

![Beranda Arteva dengan kolom brief dan proyek](media/arteva-home.png)

---

## Ringkasan Fitur Utama

| Kategori | Kemampuan Utama |
| --- | --- |
| **Multi-Engine AI (ChatGPT & Gemini)** | Generate Artboard, Multi-Slide, Revisi, AI Expand, Chat, Brand Kit AI, dan Brief/Slide AI. Dilengkapi deteksi login otomatis, unggah multi-lampiran, batal sinkron, dan hapus riwayat otomatis. |
| **AI Lokal Offline** | **Remove BG** (ORMBG 1024×1024), **Upscale 2× / 4×** (Real-ESRGAN + slider Before/After + salin layer baru), dan **Magic Eraser** (MI-GAN kuas hapus objek) dengan WebGPU + fallback CPU. |
| **Magic Layers & Seleksi AI** | Pisahkan teks, ikon, objek, dan latar gambar menjadi layer terpisah; Seleksi & Lasso AI (`M` / `L`) untuk objek transparan, hapus area, atau ganti latar. |
| **Chat Kontekstual & Brand Kit** | Mode **Brand**, **Artboard**, dan **Bebas** dengan tag lampiran `@1, @2…`, rencana carousel otomatis, dan penyimpanan Brand Kit per klien. |
| **Browser Bawaan & Smart Replace** | Jelajahi referensi dengan sesi persisten & 3 aksi cepat: sisipkan ke kanvas, **Smart Replace** (ganti isi frame tanpa merusak layering), atau lampirkan ke Brief. |
| **Editor & Video MP4** | Layer & grup, clipping mask, brush mask, Pen Tool, Poster Text FX (gradasi, glow, stroke), Command Palette (`Ctrl+K`), Welcome Tour interaktif, serta layer & ekspor video MP4 H.264. |

![Editor Arteva dengan artboard, panel properti, dan layer](media/arteva-editor.png)

![Pilihan ekspor Arteva](media/arteva-export.png)

---

## Cara Mulai & Instalasi

1. Unduh installer dari [halaman Releases terbaru](https://github.com/Myudi422/arteva-desktop/releases/latest):
   - **Windows (x64 & ARM64):** `Arteva-Setup-2.3.22.exe` — arsitektur terdeteksi otomatis. Pembaruan berikutnya bisa langsung dari **Pengaturan → Cek pembaruan**.
   - **macOS 14+ (Intel & Apple Silicon):** `Arteva-2.3.22-universal.dmg` — seret Arteva ke *Applications*. Karena memakai tanda tangan ad-hoc (belum dinotarisasi Apple), izinkan sekali lewat *System Settings → Privacy & Security* ([panduan Apple](https://support.apple.com/en-us/102445)) dan cek SHA-256 di halaman rilis.
2. Saat pertama buka, ikuti **Welcome Tour** singkat untuk mengenal Beranda, Editor, dan tombol login akun AI.
3. Untuk sinkronisasi lintas perangkat (opsional), tautkan folder dari **Google Drive Desktop** di **Pengaturan**. Hindari mengedit proyek yang sama di dua perangkat secara bersamaan.

---

## Catatan Penting & Batasan yang Diketahui

- **Ketergantungan antarmuka web AI:** fitur ChatGPT & Gemini berinteraksi dengan halaman web resminya. Jika ChatGPT/Gemini mengubah tampilan web mereka, otomasi bisa terdampak — segera perbarui ke rilis Arteva terbaru atau laporkan di Issues.
- **Ekspor PSD:** layer teks dan bentuk dasar tetap bisa diedit di Photoshop (pastikan font yang sama terpasang). Gambar hasil AI dan efek kompleks diekspor sebagai layer piksel.
- **Pembaruan macOS:** auto-updater saat ini tersedia untuk Windows versi terpasang; pengguna macOS memperbarui secara manual lewat DMG terbaru di Releases.
- **Versi Portabel vs Terpasang:** keduanya memakai lokasi folder workspace berbeda (`Workspace/` di samping `.exe` untuk portabel, `%LOCALAPPDATA%\ArtevaData` untuk terpasang). Cadangkan workspace sebelum berpindah.
- **Privasi data:** proyek tetap lokal di perangkatmu. Hanya brief, panduan brand, dan lampiran yang kamu pilih saat menjalankan fitur AI cloud yang dikirim ke ChatGPT atau Gemini.

---

## Lapor Bug, Kendala & Saran Fitur (Issues)

Menemukan error, proses AI macet, tampilan aneh, atau punya ide fitur baru? Silakan buka tab **[Issues](https://github.com/Myudi422/arteva-desktop/issues)**!

Agar kendala bisa cepat direproduksi dan diperbaiki, sertakan poin berikut saat membuat **[Issue baru](https://github.com/Myudi422/arteva-desktop/issues/new)**:

1. **Versi Arteva & OS:** misalnya `v2.3.22 · Windows 11 x64` atau `macOS 15 Apple Silicon`.
2. **Fitur & Engine yang dipakai:** misalnya `Generate / Revisi / Chat / Upscale Lokal` dan engine `ChatGPT` atau `Gemini`.
3. **Langkah kejadian:** apa yang diklik, pakai lampiran atau tidak, dan hasil yang diharapkan vs yang terjadi.
4. **Screenshot atau log error:** klik **Lihat log error** di Arteva lalu tempelkan isinya *(hapus info pribadi/email jika ada)*.

---

## ♡ Dukung Arteva

Jika Arteva membantu pekerjaan desainmu jadi lebih cepat, kamu bisa [mendukung pengembangannya lewat SociaBuzz](https://sociabuzz.com/arteva/support). Donasi bersifat sukarela — seluruh fitur Arteva tetap gratis digunakan.

*Repositori ini berisi panduan, halaman rilis, dan pelacakan Issue untuk pengguna Arteva. Installer tersedia di halaman [Releases](https://github.com/Myudi422/arteva-desktop/releases/latest).*
