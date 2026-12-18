# Kop Surat Generator

Alat sederhana berbasis web untuk membuat **kop surat** dan **surat resmi** berbahasa Indonesia, lengkap dengan nomor surat otomatis dan pratinjau kertas A4. Satu file HTML, tanpa instalasi, tanpa server.

**Demo:** https://inkrova.github.io/kop-surat-generator/

## Fitur

- **Kop surat**: logo (upload gambar), nama instansi, tagline, alamat, dan kontak. Tersedia dua tata letak: logo di kiri atau semua rata tengah.
- **Nomor surat otomatis**: format `No. urut/Kode/Kode instansi/Bulan romawi/Tahun`, contoh `001/SK/PT/XII/2026`. Bulan dan tahun mengikuti tanggal surat.
- **Isi surat**: kota dan tanggal, sifat, lampiran, perihal, tujuan (Yth.), pembuka, isi per paragraf, dan penutup.
- **Tanda tangan**: jabatan, nama, NIP atau keterangan, serta upload gambar tanda tangan atau stempel.
- **Tembusan**: daftar bernomor otomatis.
- **Pratinjau langsung**: kertas A4 berubah seketika saat kamu mengetik.
- **Tersimpan otomatis**: data disimpan di browser (localStorage), jadi tidak hilang saat halaman dimuat ulang.
- **Mode gelap dan terang**: untuk panel formulir. Kertas pratinjau tetap putih.

## Cara pakai

1. Buka halaman demo, atau unduh `index.html` lalu buka langsung di browser.
2. Isi kop surat, nomor dan tanggal, tujuan, serta isi surat.
3. Periksa hasilnya di pratinjau A4.
4. Cetak atau simpan sebagai PDF lewat `Ctrl + P` (atau `Cmd + P` di Mac). Pilih ukuran **A4** dan atur margin ke **None** atau **Default** jika hasil bergeser.

## Format penulisan isi surat

Pisahkan paragraf dengan **satu baris kosong**. Baris biasa di dalam satu paragraf akan menjadi baris baru.

## Menjalankan secara lokal

Tidak perlu build. Cukup:

```bash
git clone https://github.com/USERNAME/kop-surat-generator.git
cd kop-surat-generator
# buka index.html di browser
```

## Deploy ke GitHub Pages

1. Buka **Settings → Pages**.
2. Pada **Source**, pilih **Deploy from a branch**.
3. Pilih branch `main` dan folder `/ (root)`, lalu simpan.
4. Situs akan aktif di `https://USERNAME.github.io/kop-surat-generator/`.

## Privasi

Semua data diproses di browser kamu. Tidak ada data surat, logo, atau tanda tangan yang dikirim ke server mana pun. Data hanya tersimpan di localStorage perangkat yang kamu pakai.

## Teknologi

HTML, CSS, dan JavaScript murni (vanilla), tanpa framework dan tanpa dependency.

## Rencana pengembangan

- [ ] Template siap pakai (surat penawaran, undangan, surat kuasa)
- [ ] Beberapa profil kop surat sekaligus
- [ ] Ekspor dan impor data dalam format JSON
- [ ] Pilihan ukuran kertas (F4, Letter)

## Kontribusi

Saran dan pull request dipersilakan. Buka *issue* terlebih dahulu jika ingin mengusulkan perubahan besar.

## Lisensi

[MIT](LICENSE)
