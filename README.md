# Kop Surat Generator

Alat sederhana berbasis web untuk membuat **surat resmi** maupun **surat lamaran kerja** berbahasa Indonesia, lengkap dengan template, nomor surat otomatis, dan unduh PDF. Satu file HTML, tanpa instalasi, tanpa server.

**Demo:** https://inkrova.github.io/kop-surat-generator/

## Fitur

- **Kop surat**: logo (upload gambar), nama instansi, tagline, alamat, dan kontak. Tersedia dua tata letak: logo di kiri atau semua rata tengah.
- **Template surat siap pakai**: Surat Penawaran, Pemberitahuan, Undangan, Permohonan, Kuasa, Keterangan, dan Pengingat Pembayaran. Tinggal ganti teks di dalam `[kurung siku]`.
- **Template buatan sendiri**: simpan surat yang sudah jadi sebagai template, lalu pakai lagi kapan saja.
- **Nomor surat otomatis**: format `No. urut/Kode/Kode instansi/Bulan romawi/Tahun`, contoh `001/SK/PT/XII/2026`. Bulan dan tahun mengikuti tanggal surat.
- **Nomor urut naik sendiri**: setelah PDF diunduh, nomor urut bertambah otomatis (001 menjadi 002). Bisa dimatikan lewat kotak centang.
- **Isi surat**: kota dan tanggal, sifat, lampiran, perihal, tujuan (Yth.), pembuka, isi per paragraf, dan penutup.
- **Tanda tangan**: jabatan, nama, NIP atau keterangan, serta upload gambar tanda tangan atau stempel.
- **Tembusan**: daftar bernomor otomatis.
- **Pratinjau langsung**: kertas A4 berubah seketika saat kamu mengetik.
- **Unduh PDF**: satu klik menjadi file A4 dengan margin rapi. Surat panjang otomatis lanjut ke halaman berikutnya.
- **Simpan dan muat data (JSON)**: cadangkan seluruh isi form, atau pindahkan ke perangkat lain.
- **Tersimpan otomatis**: isi form dan template buatanmu disimpan di browser (localStorage).
- **Mode gelap dan terang**: untuk panel formulir. Kertas pratinjau tetap putih.

## Cara pakai

1. Buka halaman demo, atau unduh `index.html` lalu buka langsung di browser.
2. Pilih template di bagian **0. Template surat**, lalu klik **Pakai template**. Lewati langkah ini jika ingin menulis dari nol.
3. Isi kop surat, nomor dan tanggal, tujuan, serta isi surat.
4. Periksa hasilnya di pratinjau A4.
5. Klik **Unduh PDF**. Nomor urut akan naik otomatis untuk surat berikutnya.

Kamu juga bisa mencetak langsung lewat `Ctrl + P` (atau `Cmd + P` di Mac). Pilih ukuran **A4** dan atur margin ke **None** jika hasil bergeser.

### Membuat template sendiri

1. Tulis surat seperti biasa (perihal, tujuan, pembuka, isi, dan penutup).
2. Ketik nama di kolom **Simpan surat ini sebagai template**, lalu klik **Simpan template**.
3. Template muncul di grup **Template saya**. Menyimpan dengan nama yang sama akan memperbarui template lama.
4. Untuk menghapus, pilih template-nya lalu klik **Hapus template saya**.

Template menyimpan kode surat, perihal, tujuan, pembuka, isi, dan penutup. Template buatanmu tersimpan per browser, jadi tidak ikut pindah ke perangkat lain.

### Format penulisan isi surat

Pisahkan paragraf dengan **satu baris kosong**. Baris biasa di dalam satu paragraf akan menjadi baris baru, cocok untuk daftar bernomor atau rincian.

## Menjalankan secara lokal

Tidak perlu build. Cukup:

```bash
git clone https://github.com/USERNAME/kop-surat-generator.git
cd kop-surat-generator
# buka index.html di browser
```

Fitur Unduh PDF memuat library `html2pdf.js` dari CDN, jadi butuh koneksi internet saat pertama dipakai.

## Deploy ke GitHub Pages

1. Buka **Settings → Pages**.
2. Pada **Source**, pilih **Deploy from a branch**.
3. Pilih branch `main` dan folder `/ (root)`, lalu simpan.
4. Situs akan aktif di `https://USERNAME.github.io/kop-surat-generator/`.

## Privasi

Semua data diproses di browser kamu. Tidak ada data surat, logo, atau tanda tangan yang dikirim ke server mana pun. Data hanya tersimpan di localStorage perangkat yang kamu pakai.

File JSON hasil **Simpan data** bisa berisi logo, alamat, dan nama asli. Jangan ikut di-commit ke repo.

## Teknologi

- HTML, CSS, dan JavaScript murni (vanilla), tanpa framework
- [html2pdf.js](https://github.com/eKoopmans/html2pdf.js) 0.10.1 (via cdnjs) untuk ekspor PDF

## Rencana pengembangan

- [ ] Profil kop surat untuk beberapa usaha atau cabang
- [ ] Nomor urut terpisah untuk tiap jenis surat
- [ ] Ekspor ke Word (.docx)
- [ ] Pilihan ukuran kertas (F4, Letter)

## Kontribusi

Saran dan pull request dipersilakan. Buka *issue* terlebih dahulu jika ingin mengusulkan perubahan besar.

## Lisensi

[MIT](LICENSE)
