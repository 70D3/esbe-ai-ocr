# Layanan AI & OCR — Pencatatan Pendapatan Fotocopy Esbe Lampu Merah

Repositori ini berisi komponen **AI & Computer Vision (OCR)** untuk proyek Capstone Asah 2026 (**Tim A26-CS191**). Modul ini bertugas memproses gambar bukti pembayaran non-tunai (QRIS dan transfer bank) serta mengekstrak informasi penting seperti **nominal transaksi**, **waktu**, dan **ID referensi transaksi**.

---

## 1. Struktur Folder Proyek

```text
esbe-ai-ocr/
├── data/
│   ├── raw_csv/               # Dataset CSV mentah dari tim Data Science (Aris & Aditya)
│   ├── sampel_struk/          # Folder sampel gambar/screenshot bukti pembayaran asli
│   └── output/                # Hasil penggabungan CSV bersih & gambar hasil preprocessing
├── src/
│   ├── prepare_ground_truth.py  # Skrip penggabungan & penyeragaman dataset ground truth
│   └── preprocess_receipt.py    # Pipeline pemrosesan awal gambar (resize, denoise, CLAHE)
├── requirements.txt           # Daftar dependensi library Python
├── .env                       # Konfigurasi API Key (jangan di-push ke GitHub)
└── README.md
```

---

## 2. Persiapan Lingkungan Pengembangan (Local Setup)

Panduan ini disusun untuk pengguna Windows menggunakan **Git Bash** pada IDE (Antigravity / VS Code).

### A. Membuat dan Mengaktifkan Virtual Environment
1. Buka folder proyek `esbe-ai-ocr` di IDE.
2. Buka terminal **Git Bash**, lalu buat *virtual environment*:
   ```bash
   python -m venv venv
   ```
3. Aktifkan *virtual environment*:
   ```bash
   source venv/Scripts/activate
   ```
   *(Pastikan muncul tanda `(venv)` di terminal. Untuk menonaktifkan, jalankan perintah `deactivate`).*

### B. Instalasi Library
Pasang *library* yang dibutuhkan untuk pengolahan data dan gambar:
```bash
pip install pandas numpy opencv-python-headless pillow
```

---

## 3. Tahapan yang Sudah Dikerjakan (Minggu 1)

### A. Penggabungan & Pembersihan Dataset Ground Truth (`src/prepare_ground_truth.py`)
Dua file rekap transaksi QRIS dari tim Data Science (`dataset_pendapatan_esbe_non_tunai` dan `Data qris.csv`, total **298 baris**) telah digabung dan diseragamkan sebagai kunci jawaban (*ground truth*) evaluasi akurasi OCR:
* **Penyeragaman Format:** Menyatukan pemisah CSV (`,` dan `;`), menyamakan format tanggal menjadi `YYYY-MM-DD`, menyeragamkan label shift (`Sore` $\rightarrow$ `Siang`), dan menstandarkan penamaan bank/e-wallet (BRI, BCA, Mandiri, GoPay, DANA, ShopeePay, dll.).
* **Validasi Kualitas ID Referensi:** Menambahkan kolom `status_id_referensi` untuk memisahkan ID yang valid (`VALID`), kosong (`KOSONG`), dan rusak akibat format eksponensial Excel (`RUSAK_SCIENTIFIC`), sehingga evaluasi akurasi ID transaksi tetap objektif.

**Cara menjalankan:**
```bash
python src/prepare_ground_truth.py
```
*Output:* `data/output/ground_truth_qris_clean.csv`

### B. Pipeline Preprocessing Gambar (`src/preprocess_receipt.py`)
Menyiapkan kelas `ReceiptPreprocessor` untuk meningkatkan kualitas foto/screenshot struk sebelum dibaca oleh mesin OCR:
* **Resizing Proporsional:** Menyamakan lebar gambar ke `1000px` agar angka kecil tetap terbaca jelas sekaligus menjaga penggunaan RAM tetap rendah saat *deploy* di *free tier*.
* **Deteksi Keburaman (*Blur Detection*):** Menghitung skor *Laplacian variance* untuk mendeteksi gambar yang terlalu buram (`blur_score < 50.0`) sebagai sinyal peringatan input manual.
* **Mode Pemrosesan Fleksibel:**
  * `llm_ready`: Gambar RGB terukur untuk *Multimodal LLM API* (mempertahankan warna indikator status/bank).
  * `ocr_clean`: Konversi *grayscale*, reduksi *noise* (`fastNlMeansDenoising`), dan pemerataan kontras (`CLAHE`) untuk menangani foto layar HP atau pencahayaan tidak merata.
  * `binary`: *Adaptive thresholding* hitam-putih untuk mesin OCR klasik seperti Tesseract.

---

## 4. Rencana Langkah Berikutnya

- [ ] **Pengumpulan Sampel Gambar:** Menerima minimal 40 sampel foto/screenshot bukti pembayaran berlabel (`QRX-001` dst.) serta perbaikan ekspor kolom `id_referensi_nontunai` dari tim Data Science.
- [ ] **Uji Batch Preprocessing:** Menjalankan `batch_preprocess` pada seluruh sampel gambar asli dan mengecek keterbacaan visual.
- [ ] **Benchmark Metode OCR:** Membandingkan minimal 2 pendekatan pembacaan bukti (misalnya *PaddleOCR/EasyOCR + Regex* vs *Multimodal LLM API*) berdasarkan akurasi nominal (target $\ge 90\%$), akurasi ID transaksi (target $\ge 70\%$), dan waktu proses per gambar.
- [ ] **Integrasi API:** Menghubungkan metode terbaik ke layanan FastAPI bersama tim AI Engineer & Backend.


## 5. Cara Anggota Tim Menginstalnya Nanti
Saat Adam, Hamid, atau Lutfy melakukan git pull, mereka cukup menjalankan satu perintah ini di dalam venv masing-masing:
```bash
pip install -r ai_ocr/requirements.txt
```
