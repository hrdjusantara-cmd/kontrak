# Halaman Sistem Kontrak – HR Jus Antara

Halaman statis untuk sistem perpanjangan kontrak karyawan. **Tidak berisi data karyawan.**
Semua data tersimpan di Google Sheet milik HR dan diambil langsung oleh browser dari Google Apps Script.

- `uji/keputusan/` dan `uji/admin/` – versi SANDBOX (data dummy) untuk pengujian.
- Halaman dibuka lewat link dari HRD. Halaman keputusan butuh token pribadi di link (`?k=...`);
  aplikasi admin butuh username & password.

File di repo ini dihasilkan otomatis dari kode sumber sistem (`bangun_statis.py`). Jangan diedit manual.
