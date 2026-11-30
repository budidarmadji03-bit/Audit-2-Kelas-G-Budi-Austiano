# Penjelasan Bagan: Siklus Akuntansi vs. Siklus Audit
**Mata Kuliah:** Auditing 2 (Pengujian Substantif & Metodologi Audit)

---

## 1. Pendahuluan
Gambar tersebut memperlihatkan **arah alur kerja (direction of testing)** yang saling berlawanan antara proses akuntansi yang dilakukan oleh pihak manajemen (*Client*) dengan proses pemeriksaan yang dilakukan oleh Auditor Independen (*Auditor*).

---

## 2. Analisis Siklus Akuntansi (Accounting Cycle)
Siklus Akuntansi berjalan dari **kiri ke kanan** (*Forward / Top-down direction*). Proses ini merupakan alur pencatatan keuangan secara sistematis dari transaksi mentah menjadi informasi keuangan yang siap disajikan.

```
[Dokumen Sumber] ➔ [Jurnal] ➔ [Buku Besar & Sub-Ledger] ➔ [Laporan Keuangan]
```

### Tahapan Proses:
1. **Dokumen (Source Documents):**
   * Transaksi bisnis awal dicatat dalam bukti/dokumen transaksi (seperti *Purchase Order*, *Bill of Lading*, *Sales Invoice*, Bukti Kas Masuk, dll).
2. **Jurnal (Journals):**
   * Dokumen mentah diposting ke dalam jurnal umum/khusus (*Sales Journal*, *Cash Receipt Journal*) berdasarkan prinsip *double-entry* (Debit & Kredit).
3. **Buku Besar (Ledger) & Buku Pembantu (Sub-Ledger):**
   * Rincian dari jurnal dikelompokkan ke dalam akun-akun Buku Besar (*General Ledger*).
   * Rincian saldo individual (seperti rincian piutang per pelanggan atau utang per supplier) dicatat dalam Buku Pembantu (*Sub-Ledger*).
4. **Laporan Keuangan (Financial Statements):**
   * Akumulasi saldo Buku Besar yang telah disesuaikan dirangkum menjadi Laporan Keuangan (Laporan Laba Rugi, Neraca/Laporan Posisi Keuangan, Laporan Arus Kas).

---

## 3. Analisis Siklus Audit (Audit Cycle)
Siklus Audit berjalan dari **kanan ke kiri** (*Backward / Bottom-up direction*). Auditor membalikkan alur pencatatan akuntansi untuk memverifikasi keabsahan angka-angka yang disajikan oleh manajemen.

```
[Laporan Keuangan] ➔ [Buku Besar] ➔ [Sub-Ledger] ➔ [Jurnal] ➔ [Dokumen Pendukung]
```

### Tahapan Proses Pemeriksaan Auditor:
1. **Pemeriksaan Laporan Keuangan (Financial Statement Analysis):**
   * Auditor memulai dari saldo akhir yang disajikan dalam Laporan Keuangan (contoh: Saldo Piutang Usaha sebesar Rp 500.000.000).
2. **Vouching ke Buku Besar & Buku Pembantu:**
   * Auditor menelusuri (*vouching*) angka di Laporan Keuangan ke rincian saldo di Buku Besar (*General Ledger*) dan Buku Pembantu (*Sub-Ledger*) untuk memastikan akumulasi penjumlahan matematika (*footing/cross-footing*) sudah benar.
3. **Penelusuran ke Jurnal:**
   * Angka dalam sub-ledger ditelusuri kembali ke entri pencatatan di Jurnal untuk memeriksa tanggal, akun yang di-debit/kredit, serta periodisasinya (*cutoff*).
4. **Pengujian ke Dokumen Pendukung (Substantive Tests of Details):**
   * Auditor memeriksa dokumen transaksi fisik/elektronik asli (seperti *Faktur Penjualan*, *Surat Jalan*, *PO*) untuk menguji keberadaan (*Existence/Occurrence*), hak & kewajiban (*Rights & Obligations*), serta akurasi nilai (*Accuracy*).

---

## 4. Konsep Kunci Auditing 2 yang Relevan

### A. Arah Pengujian (Directional Testing)
* **Tracing (Penelusuran Maju):** 
  * Dari **Dokumen $\rightarrow$ Laporan Keuangan**.
  * **Tujuan Audit:** Menguji Asersi **Kelengkapan (*Completeness*)**. Auditor memastikan bahwa tidak ada transaksi nyata yang terlewat atau tidak dicatat.
* **Vouching (Penelusuran Mundur):** 
  * Dari **Laporan Keuangan $\rightarrow$ Dokumen**.
  * **Tujuan Audit:** Menguji Asersi **Keberadaan/Keterjadian (*Existence/Occurrence*)**. Auditor memastikan bahwa angka di laporan keuangan benar-benar ada dan tidak fiktif (*overstatement*).

### B. Hubungan Asersi Manajemen & Bukti Audit
| Parameter | Siklus Akuntansi | Siklus Audit |
| :--- | :--- | :--- |
| **Pelaku Utama** | Manajemen / Bagian Akuntansi | Auditor Eksternal / Internal |
| **Tujuan Utama** | Menyusun & menyajikan Laporan Keuangan | Memberikan opini atas kewajaran Laporan Keuangan |
| **Fokus Asersi** | Pencatatan transaksi secara rutin | Pengujian Keberadaan (*Existence*) & Kelengkapan (*Completeness*) |
| **Metode Kerja** | Akumulasi data (Sintesis) | Analisis & Pembuktian (Analisis) |

---

## 5. Kesimpulan
Diagram ini menegaskan filosofi dasar audit: **"Auditor tidak menyusun laporan keuangan, melainkan menelusuri kembali alur pembentukan laporan keuangan tersebut hingga ke bukti paling dasar."** 

Dengan memahami perbedaan arah ini, auditor dapat menentukan teknik sampling dan prosedur audit yang tepat (apakah harus melakukan *vouching* untuk menguji penggelembungan angka/overstatement, atau *tracing* untuk menguji kelalaian pencatatan/understatement).