
PT Kedap Sayaaq Dua - Dura Tenera Final

Isi:
- index.html
- styles.css
- app.js

Sudah ada:
- Login Firebase Auth (grading / staff)
- Realtime onSnapshot collection transactions
- Dashboard total/persentase/kesimpulan
- Input transaksi validasi 100
- Data transaksi + filter + pagination
- Rekap harian/mingguan/bulanan
- Spreadsheet + export Excel + hapus untuk staff
- Laporan WA dengan header PT Kedap Sayaaq Dua
- Supplier add/hapus untuk staff
- UI responsif untuk GitHub Pages / Vercel

Agar langsung jalan:
1. Firebase Auth Email/Password aktif
2. User tersedia:
   - grading@dura.local
   - staff@dura.local
3. Firestore rules mengizinkan user login baca/tulis transactions
4. Bila deploy ke domain baru, tambahkan domain itu ke Authorized Domains Firebase Auth
5. Collection supplier:
   - script akan mencoba "suppliers" lalu "supplier"
   - field nama yang didukung: name / nama / nama_supplier / supplier / title
