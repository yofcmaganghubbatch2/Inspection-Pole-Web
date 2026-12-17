# Laporan QC Tiang EMR

Web generator laporan QC tiang EMR (PT YOFC International Indonesia).
Satu file `index.html`, tanpa server dan tanpa database. PDF disusun di browser pengguna.

## Deploy ke Vercel
1. Buat repo GitHub baru (misal `qc-emr-report`), isi dengan file di folder ini.
2. Di vercel.com: Add New → Project → pilih repo → Framework Preset: **Other** → Deploy.
3. Selesai, web bisa dibuka di `https://<nama-project>.vercel.app`.

## Catatan
- Butuh internet untuk memuat library jsPDF & pdf.js dari cdnjs.
- Upload tidak tersimpan: refresh halaman = upload hilang.
- Foto HEIC (iPhone) harus diubah ke JPG dulu.
