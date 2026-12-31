# ROLE & OBJECTIVE
Bertindaklah sebagai Senior Android Engineer (Java Native) dan DevOps Engineer.
Rancang dan bangunkan aplikasi Android "Pro File Manager" berbasis Java murni yang ringan, stabil, dan siap rilis melalui GitHub Actions (Release APK bertanda tangan tetap).

# CONSTRAINTS & NON-FUNCTIONAL REQUIREMENTS
- Bahasa: Java murni (hindari Kotlin di kode aplikasi agar APK kecil dan bebas konflik stdlib).
- Min SDK: 24 (Android 7.0), Target/Compile SDK: 34.
- Ukuran APK target: seringan mungkin (< 8 MB), R8/ProGuard disiapkan untuk release.
- Arsitektur: Modular & clean tanpa framework berat (tanpa Hilt/Dagger/Room jika tidak perlu; gunakan Repository + ExecutorService + Handler).
- Semua operasi I/O (scan file, copy/move/delete, unzip/unrar, generate thumbnail) WAJIB berjalan di background thread dengan progress/cancellation dan error handling.
- Wajib menyertakan Gradle Wrapper (`gradlew` + `gradle/wrapper/*`) agar build dapat direproduksi tanpa ketergantungan sistem.

# CORE FEATURES (WINDOWS EXPLORER-LIKE)
1. Navigasi Penyimpanan:
   - Internal Storage, External SD Card, Root storage, folder favorit/cepat akses.
   - Breadcrumb path bar + tombol Up + tombol Back yang sinkron dengan system back.
   - Opsi tampilkan/sembunyikan file tersembunyi (hidden files).
   - Dukungan Scoped Storage Android 11+:
     * Minta MANAGE_EXTERNAL_STORAGE via ACTION_MANAGE_APP_ALL_FILES_ACCESS_PERMISSION (dengan fallback ACTION_MANAGE_ALL_FILES_ACCESS_PERMISSION).
     * Fallback aman ke Environment.getExternalStorageDirectory() atau direktori Download jika izin belum diberikan.
     * Cek `canRead()` dan tangani `listFiles() == null` agar TIDAK pernah blank screen.
2. Operasi File & Folder:
   - Buat folder/berkas baru, rename tunggal, copy, cut, paste (dengan penanganan konflik nama), hapus (dengan konfirmasi), share, dan dialog Properties (nama, path, ukuran, tanggal modifikasi).
   - Mode seleksi banyak (long-press → multi-select) dengan action bar menampilkan jumlah item terpilih.
   - Pencarian file berdasarkan nama di dalam folder saat ini (dan opsi rekursif).
   - Pengurutan: Nama (A-Z/Z-A), Ukuran, Tanggal Modifikasi, Jenis file. Folder selalu di atas.
3. Tampilan (View Modes):
   - List View detail (ikon/thumbnail, nama, ukuran, tanggal).
   - Grid View (3 kolom) dengan thumbnail.
   - Mode "Media/Thumbnail Gallery" yang dapat digeser kiri-kanan (horizontal swipe via RecyclerView horizontal / ViewPager2 grid) khusus gambar & PDF.

# ADVANCED FEATURES (WAJIB)
1. Rename Massal (Batch Rename Engine):
   - Pilih banyak file → dialog rename massal dengan opsi:
     * Posisi angka: di depan (FRONT) atau di belakang (BACK).
     * Prefix dan/atau suffix teks.
     * Nomor berurutan: startNumber, step, padding digit (misal 3 → 001).
     * Pemisah: `_`, `-`, spasi, atau kosong.
     * Opsi pertahankan nama asli atau ganti total dengan pola nomor.
     * Live preview nama baru sebelum dieksekusi.
   - Keamanan operasi:
     * Hindari bentrok nama (collision handling).
     * Gunakan two-phase rename (rename ke nama sementara dulu jika diperlukan) agar rename berantai seperti `1.jpg → 2.jpg` tidak saling menimpa.
     * Gunakan `java.nio.file.Files.move` dengan fallback `File.renameTo` dan laporkan kegagalan per file.
     * Sediakan fitur Undo rename (simpan mapping nama lama → baru di memori/file sementara).
2. Built-in Archive Explorer (ZIP & RAR tanpa pindah aplikasi):
   - Klik file `.zip` / `.rar` → buka tampilan daftar isi arsip layaknya folder biasa (navigasi masuk/keluar subfolder di dalam arsip).
   - Dukungan ekstrak: single item atau extract all ke direktori pilihan pengguna (atau folder saat ini).
   - Progres ekstraksi di background thread dengan notifikasi/dialog progres.
   - Keamanan: Proteksi Zip Slip (validasi canonical path agar entri `../` tidak bisa keluar dari target direktori).
   - Library: gunakan `java.util.zip.ZipFile` untuk ZIP dan `com.github.junrar:junrar` untuk RAR.
   - Tangani konflik Kotlin stdlib: exclude `org.jetbrains.kotlin` atau force `kotlin-stdlib:1.8.22` (jdk7/jdk8) di `build.gradle`.
3. Thumbnail Engine (Gambar & PDF):
   - Gambar (`.jpg/.jpeg/.png/.webp/.gif`): gunakan Glide (atau downsampling custom) dengan `override(120,120)`, `centerCrop`, memory+disk cache.
   - PDF (`.pdf`): render halaman pertama menggunakan `android.graphics.pdf.PdfRenderer` di thread terpisah.
     * Wajib downsampling ukuran bitmap (misal target lebar maks 240px) agar tidak OOM.
     * Gunakan cache thumbnail di `getExternalFilesDir(DIRECTORY_PICTURES)` atau LRU cache disk.
     * Sinkronkan callback ke Main Thread via Handler(Looper.getMainLooper()).
   - Cancel/recycle bitmap dengan benar saat ViewHolder di-recycle.

# UI/UX REQUIREMENTS
- Tema: `Theme.AppCompat.DayNight.DarkActionBar` (mendukung Light/Dark mode), ActionBar/Toolbar dengan judul folder aktif dan menu overflow.
- Hindari layar blank: selalu tampilkan empty state ("Folder kosong") atau pesan error jika izin belum diberikan.
- Progress & Feedback: Snackbar/Toast untuk operasi selesai/gagal; AlertDialog dengan input untuk rename/buat folder; konfirmasi sebelum delete.
- Aksesibilitas dasar: contentDescription untuk ikon, ukuran sentuh minimum 48dp.

# PROJECT STRUCTURE & FILES
Hasilkan struktur proyek lengkap yang siap di-commit ke GitHub:
FileManager/
├── .github/workflows/build.yml
├── settings.gradle
├── build.gradle
├── gradle.properties
├── gradlew + gradle/wrapper/gradle-wrapper.properties & jar (atau instruksi pembuatan)
├── .gitignore
└── app/
    ├── build.gradle
    └── src/main/
        ├── AndroidManifest.xml
        ├── java/com/example/filemanager/
        │   ├── MainActivity.java
        │   ├── FileAdapter.java
        │   ├── FileUtils.java
        │   ├── BatchRenamer.java
        │   ├── ArchiveManager.java / ArchiveActivity.java
        │   ├── ThumbnailLoader.java
        │   └── StoragePermissionHelper.java
        └── res/
            ├── layout/...
            ├── menu/...
            ├── values/...
            └── xml/file_paths.xml

# BUILD & RELEASE SIGNING (CI/CD GITHUB ACTIONS)
Workflow `.github/workflows/build.yml` harus:
- Trigger: push ke `main` + `workflow_dispatch`.
- Java 17 (temurin) + Gradle 8.7+ (gunakan `gradle/actions/setup-gradle@v4` atau wrapper).
- Android SDK setup eksplisit:
  `android-actions/setup-android@v3` dengan packages:
  `platform-tools platforms;android-34 build-tools;34.0.0`
  dan terima lisensi: `yes | sdkmanager --licenses || true`.
- Tulis `local.properties` (`sdk.dir=$ANDROID_SDK_ROOT`).
- Decode keystore dari Secret `KEYSTORE_BASE64` (base64 satu baris tanpa newline) ke `FileManager/release.keystore` DAN salin ke `FileManager/app/release.keystore` (atau gunakan path relatif `../release.keystore` secara konsisten di `signingConfigs`).
- Env signing:
  `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`.
- Build: `gradle assembleRelease --stacktrace`.
- Upload artifact: `FileManager/app/build/outputs/apk/release/app-release.apk`.
- signingConfigs release wajib memakai environment variable agar keystore tidak pernah di-commit ke repo publik.
- Sertakan `configurations.all { resolutionStrategy { force ... } }` jika ada konflik Kotlin dari library pihak ketiga.

# DELIVERABLES & OUTPUT FORMAT
1. Tampilkan struktur direktori lengkap.
2. Berikan isi penuh setiap file (tidak boleh placeholder/TODO tanpa implementasi).
3. Sertakan penjelasan singkat bagian krusial (izin Android 11+, two-phase batch rename, Zip Slip protection, PDF thumbnail downsampling, signing path).
4. Sertakan checklist verifikasi build: aplikasi tidak blank, menu rename massal berfungsi, ZIP/RAR bisa dibuka & diekstrak, thumbnail gambar & PDF muncul, dan APK release dapat di-update tanpa uninstall.
5. Pastikan kode Java valid untuk Java 17, tidak ada import hilang, dan semua ID resource konsisten.
