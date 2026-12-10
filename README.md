# Face Liveness Simulator (8 Perintah) — Proyek Android Studio

Proyek Android Java siap *build* menjadi **APK** menggunakan **Android Studio** dengan **MediaPipe Face Landmarker SDK** untuk validasi gerakan wajah nyata pada 8 perintah terpisah (`1 Video = 1 Perintah`).

## Cara Build Menjadi File `.apk`
1. Ekstrak seluruh isi file `.zip` ini ke satu folder.
2. Unduh file model resmi Google MediaPipe **`face_landmarker.task`** dari:
   `https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task`
3. Letakkan file `face_landmarker.task` ke dalam folder:
   `app/src/main/assets/face_landmarker.task`
4. Buka folder proyek di **Android Studio**, tunggu proses *Gradle Sync* selesai.
5. Klik menu **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
6. File `app-debug.apk` siap dipasang di HP Android kamu.
