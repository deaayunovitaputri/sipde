# Konsep Dashboard SIPDe

## Latar Belakang
Dashboard ini dirancang untuk Sistem Informasi Pembiayaan Dana Bergulir e-Financing (SIPDe) yang bertujuan memberikan kemudahan bagi pemohon dalam mengajukan kredit atau pinjaman melalui Bank. Dashboard ini akan menampilkan data realisasi pengajuan dana, distribusi wilayah, sektor usaha, dan pertumbuhan ekonomi di Jawa Timur berdasarkan data dummy dari situs sipde.jatimprov.go.id.

## Tujuan
- Menyediakan visualisasi data pengajuan dan realisasi dana secara interaktif.
- Memfasilitasi filter data berdasarkan bank, wilayah, dan periode.
- Menampilkan informasi spasial melalui peta dan analisis sektoral melalui diagram.

## Spesifikasi Utama

### Filter Data
- **Bank**: Hanya 2 bank sementara: Bank Jatim, Bank UMKM Jatim.
- **Wilayah**: Semua 38 kabupaten/kota di Jawa Timur.
- **Periode**: Tahun 2022 hingga 2025.

### Fitur Visualisasi
1. **Peta Interaktif (OpenStreetMap)**:
   - Menampilkan titik lokasi pengajuan berdasarkan kabupaten.
   - Warna titik: Merah tua (>100 pengajuan), Hijau muda (<20 pengajuan), interpolasi di antaranya.
   - Pop-up pada titik: Nama pemohon, nominal pengajuan, status realisasi, sektor usaha (ringkas), tombol aksi "Detail".
   - Fitur: Zoomable, berdasarkan koordinat kabupaten (tanpa kecamatan).

2. **Diagram Kategori Debitur**:
   - Tipe: Pie chart.
   - Kategori tetap: a. 0-50 juta, b. >50-100 juta, c. >100-300 juta.
   - Menampilkan presentase berdasarkan jumlah debitur.
   - Tooltip pada hover untuk detail.

3. **Pertumbuhan Ekonomi dan Kontribusi**:
   - Tampilan statis menyerupai gambar yang disediakan (contoh: pertumbuhan 4.93%, kontribusi sektor prioritas 10%).
   - Metrik: Pertumbuhan ekonomi, kontribusi sektor terhadap perekonomian Jatim.

4. **Sektor yang Dibiayai**:
   - Tipe: Pie chart dengan 10 sektor (dummy: Pertanian, Perikanan, dll., berdasarkan situs SIPDe).
   - Interaksi: Klik sektor membuka pop-up dengan timeline nominal dan presentase per bulan keseluruhan.

5. **Komparasi Data Realisasi**:
   - **Pengajuan per Kabupaten/Kota**: Diagram batang tergrup (pengajuan total vs terealisasi, warna berbeda: biru vs hijau).
   - **Realisasi per Kantor Cabang**: Diagram batang horizontal (sorted tertinggi ke terendah), efisien untuk perbandingan.

### Teknologi
- **Frontend**: HTML dan CSS (tanpa framework), JavaScript untuk interaktivitas.
- **Peta**: Leaflet.js dengan OpenStreetMap.
- **Diagram**: Chart.js.
- **Responsivitas**: Layout fleksibel (stack pada mobile).
- **Tema**: Warna dominan biru (#007bff), latar putih, bayangan pada kartu.

### Data
- **Sumber**: Data dummy sementara (50 entri pengajuan acak).
- **Atribut**: ID, nama pemohon, nominal, status, sektor, wilayah, bank, tahun, cabang, koordinat (jitter untuk overlap).
- **Skalabilitas**: Gantikan dengan API/data real dari SIPDe nanti.

### Keamanan
- Data sensitif (nama pemohon, nominal) memerlukan autentikasi di masa depan.
- Prototype tanpa login, fokus pada tampilan.

### Prioritas Pengembangan
- **Fase 1**: Desain wireframe dan prototipe tampilan dashboard (sekarang).
- **Fase 2**: Integrasi data real dan fungsi interaktif lengkap.

## Wireframe Deskripsi
- **Header**: Judul "Dashboard Internal" dengan logo SIPDe.
- **Filter**: Baris horizontal dengan dropdown bank, wilayah, periode.
- **Konten Utama**: 
  - Kolom kiri (50%): Peta interaktif.
  - Kolom kanan (50%): Kartu untuk pie chart kategori, pertumbuhan ekonomi, pie chart sektor, diagram batang pengajuan/realisasi.
- **Footer**: Kontak Biro Perekonomian Jawa Timur.
- **Responsivitas**: Stack vertikal pada layar kecil.

## Catatan Tambahan
- Wireframe ini fokus pada tampilan saja, tanpa backend.
- Koordinat wilayah terbatas pada 10 kabupaten/kota dummy (ekspansi nanti).
- Interaksi: Filter memperbarui semua elemen, klik sektor membuka modal timeline.