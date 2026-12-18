# Latihan tanya jawab juri (15 menit, bobot 30%)

Jawaban hanya memakai angka yang sudah ada di deck. Isi kolom **Penjawab** sebelum hari H, dan lengkapi baris bertanda ⚠ dari notebook kalian.
Slide cadangan: tekan **B**, lalu **O** untuk ikhtisar.

| # | Pertanyaan juri | Jawaban singkat | Slide cadangan | Penjawab |
|---|---|---|---|---|
| 1 | Apa kontribusi terbesar solusi ini? | Relabel dengan aturan waktu: VideoMAE yang sama naik dari ≈0.68 ke 0.828 (+0.15). Pergantian arsitektur dan blend jauh lebih kecil. | Kontribusi komponen | |
| 2 | Apakah aturan waktu 6,5 dan 7,5 detik tidak curang? | Diturunkan hanya dari data latih (gerak pose, titik perubahan, kesalahan model pada peserta yang ditahan). Label panitia tidak dibalik, semua video tetap dipakai, dan sesuai cara klip uji dilabel (FAQ #11, #33, #40, #41, #55, #57, #97). | Aturan waktu sah? | |
| 3 | Apakah aturan itu berlaku untuk semua video? | Tidak sempurna. Median titik perubahan 8,1 d, separuh video antara 7,5 dan 9,1 d, jadi video yang mulai lambat masih menyisakan sedikit noise. Tetapi aturan hanya mengubah label latih, dan CV per peserta serta leaderboard sama-sama naik. | Batas aturan waktu | |
| 4 | Mengapa batasnya 6,5 dan 7,5? | 6,5 d tepat di bawah persentil ke-10 (6,62 d), 7,5 d adalah kuartil bawah (7,53 d). Pita di antaranya dibuang. | Batas aturan waktu | |
| 5 | Mengapa tiga skor berbeda (0.864, 0.9037, 0.89177)? | CV paling konservatif (peserta utuh ditahan). Ambang 0.45 dipilih di split publik, jadi 0.9037 paling optimistis. Skor akhir di antara keduanya. | Tiga skor | |
| 6 | Apakah ambang 0.45 overfit ke leaderboard? | Diizinkan FAQ #85 dan #95, dan dikonfirmasi di data latih. Antara 0.40 dan 0.55, F1 OOF hanya bergerak 0.858 sampai 0.866. | Ambang | |
| 7 | Mengapa V-JEPA 2, bukan hanya VideoMAE? | Memprediksi di ruang fitur (bukan piksel) dan dilatih pada Something-Something v2 yang kelasnya hanya beda arah gerak. CV 0.859 lawan 0.828. | Mengapa V-JEPA 2 (utama) | |
| 8 | Mengapa ensemble dan mengapa bobot 0.7 / 0.3? | Menggabungkan model dengan kesalahan berbeda mengecilkan varians. V-JEPA 2 terkuat, jadi bobotnya terbesar. Pose tetap 0.3 karena kesalahannya paling tidak berkorelasi. Blend memberi +0.005 di atas V-JEPA 2 tunggal. | Ensemble, Kontribusi komponen | |
| 9 | Mengapa video transformer, bukan model per frame? | Frame mengintip dan melihat sekeliling bisa identik. Yang membedakan adalah lintasan kepala. Baseline per frame (DINOv2) hanya 0.57 CV. | Model video | |
| 10 | Mengapa crop peserta dan model pose? | Semua kelas di ruangan yang sama, jadi latar hanya noise. Crop memberi lebih banyak piksel pada kepala dan tangan. Pose memberi sinyal geometris, +0.013 CV di atas VideoMAE. | Crop dan pose | |
| 11 | Mengapa 8 kelas, bukan 2? | Kelas curang terdiri dari empat gerakan berbeda. Tiap gerakan mendapat target sendiri, lalu peluang empat kelas curang dijumlahkan (diizinkan FAQ #34). | 8 kelas | |
| 12 | Apakah memakai semua 30 frame? | Ya. Frame genap saja mendapat 0.905 di LB publik tetapi melewatkan separuh klip (FAQ #66, #70). Kami kirim versi patuh: genap dan ganjil dirata-rata, 0.9037 publik. | 30 frame | |
| 13 | Ada percobaan lain yang gagal? | Menyambung klip uji (LB 0.705, dilarang FAQ #28), anotasi manual (dibuang, FAQ #45), stacking dan fitur arah kepala tidak menaikkan CV. | Ide yang dibuang, Anotasi | |
| 14 | Model apa yang dipakai dan apakah izinnya jelas? | Bobot publik: VideoMAE Kinetics-400, V-JEPA 2 ViT-L SSv2, YOLO11-pose COCO. Tanpa VLM, classifier hanya dilatih di data latih, tanpa dataset baru. | Model dan aturan | |
| 15 | Bagaimana pengembangan ke depan? | Model yang melokalisasi kapan perilaku dimulai (mengatasi sisa noise aturan waktu), dan backbone lebih ringan untuk pengawasan real time. | Batas aturan waktu | |

## Yang belum ada di deck, siapkan dari notebook ⚠

- ⚠ **Analisis error setelah relabel:** confusion matrix, kelas yang masih paling sering salah, dan 2 sampai 3 contoh klip yang gagal. Grafik yang sudah ada hanya akurasi per perilaku pada baseline (menulis jawaban 0.442).
- ⚠ **Biaya komputasi:** waktu inferensi per klip, jumlah GPU, total waktu latih. Deck baru menyebut 11 notebook Kaggle di dua akun.
- ⚠ **Reproduksibilitas:** seed, versi library, dan urutan notebook untuk menjalankan ulang.
- ⚠ **Ablation per seed dan per crop:** tabel kontribusi saat ini memisahkan keluarga model, bukan tiap seed atau crop.
- ⚠ **Pembagian peran anggota tim** saat presentasi dan tanya jawab.
