# Studio UGC Afiliasi

Alat satu halaman untuk afiliator. Kamu masukkan produk, lalu alat ini membuat:

- hook untuk 2 detik pertama
- naskah per detik: yang terlihat dan ucapan kreator
- caption dan hashtag untuk TikTok Shop, Shopee Video, Reels, atau Shorts
- prompt video (8 detik) dalam bahasa Inggris dengan dialog berbahasa Indonesia
- video, dibuat langsung di halaman lewat Google Veo

## API

Semua panggilan dikirim langsung dari browser ke `generativelanguage.googleapis.com`
memakai satu API key Google AI Studio (aistudio.google.com → Get API key):

| Langkah | Endpoint |
|---|---|
| Naskah (JSON terstruktur, bisa membaca foto produk) | `models/{gemini}:generateContent` |
| Video (teks atau foto → video) | `models/{veo}:predictLongRunning`, lalu cek status operasi tiap 10 detik |
| Daftar model yang tersedia untuk key | `models` |

Tanpa key, naskah dan prompt dibuat dari template. Hasilnya bisa disalin ke aplikasi video lain.

## Yang perlu diketahui

- **Veo berbayar.** Butuh billing aktif di proyek Google Cloud milik key tersebut, dan biayanya
  per detik video. Cek harga terbaru di halaman harga Gemini API sebelum membuat banyak video.
- **Key disimpan di `localStorage` browser kamu.** Jangan memasukkan key di komputer orang lain.
  Saat video diunduh, key ditempel di URL file video. Jangan bagikan URL itu.
- **Label AI.** TikTok dan Shopee mewajibkan label untuk konten buatan AI yang realistis. Video
  yang menampilkan orang buatan AI seolah-olah pembeli asli bisa melanggar aturan platform dan
  perlindungan konsumen. Biarkan opsi "Cantumkan label konten AI" menyala, dan aktifkan juga
  label AI bawaan di aplikasinya saat mengunggah.
- **Teks di video.** Veo sering salah mengeja tulisan, jadi prompt sengaja meminta video tanpa
  teks. Tambahkan teks dan subtitle di CapCut.
- Nama model berganti-ganti. Klik **Cek key dan muat daftar model** di Pengaturan API untuk
  memakai model yang benar-benar tersedia untuk key kamu.
