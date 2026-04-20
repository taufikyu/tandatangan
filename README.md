# Digital Signature Pad (jQuery Based)

<img src="preview.jpg" alt="Preview Tanda Tangan" width="400">

Solusi sederhana dan ringan untuk menangkap tanda tangan digital di browser menggunakan [Signature Pad](https://github.com/szimek/signature_pad) dan mengirimkannya ke server dalam format **Base64**.

## ✨ Fitur
- **Responsif:** Berjalan lancar di Desktop maupun perangkat Mobile (Touch support).
- **Format Base64:** Output tanda tangan langsung berupa string Base64 yang siap disimpan ke database.
- **Ringan:** Minimal dependency (hanya jQuery dan Signature Pad JS).
- **Presisi Tinggi:** Dilengkapi dengan script kalibrasi untuk layar Retina/High-DPI.

## 🚀 Cara Penggunaan

### 1. Persiapan Struktur HTML
Buat elemen canvas di dalam form Anda:

```html
<div class="signature-wrapper">
    <canvas id="signature-pad"></canvas>
</div>
<input type="hidden" name="signature_data" id="signature_data">