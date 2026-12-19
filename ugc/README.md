# Ulasin — situs ulasan buatan pengguna (UGC)

Pengunjung menulis ulasan produk (nama, produk, nilai 1–5, cerita, foto opsional, tag),
lalu orang lain bisa menyukai, berkomentar, mencari, dan memfilter per tag.

## Sumber data

| Sumber | Fungsi | Terlihat oleh |
|---|---|---|
| [DummyJSON API](https://dummyjson.com) | Contoh ulasan + komentar awal (hanya-baca) | Semua orang |
| `localStorage` | Tempat simpan ulasan baru kalau database belum dihubungkan | Hanya browser itu |
| Supabase (opsional) | Database bersama lewat REST API | Semua pengunjung |

Tanpa Supabase, situs ini **bukan** UGC sungguhan: kiriman orang lain tidak akan saling terlihat.

## Menghubungkan Supabase

1. Buat proyek gratis di supabase.com, buka **SQL Editor**, jalankan:

```sql
create table posts (
  id uuid primary key default gen_random_uuid(),
  created_at timestamptz default now(),
  author text not null check (char_length(author) between 1 and 40),
  product text not null check (char_length(product) between 1 and 80),
  rating int not null check (rating between 1 and 5),
  body text not null check (char_length(body) between 20 and 1500),
  image text default '',
  tags text[] default '{}',
  likes int default 0
);
create table comments (
  id uuid primary key default gen_random_uuid(),
  created_at timestamptz default now(),
  post_id uuid references posts(id) on delete cascade,
  author text not null check (char_length(author) <= 40),
  body text not null check (char_length(body) between 1 and 400)
);
alter table posts enable row level security;
alter table comments enable row level security;
create policy "baca" on posts for select using (true);
create policy "kirim" on posts for insert with check (likes = 0);
create policy "baca" on comments for select using (true);
create policy "kirim" on comments for insert with check (true);

create function like_post(pid uuid, delta int) returns void
language sql security definer as $$
  update posts set likes = greatest(0, likes + sign(delta)::int) where id = pid;
$$;
```

2. Ambil **Project URL** dan **anon public key** (Settings → API).
3. Isi `CONFIG.SUPABASE_URL` dan `CONFIG.SUPABASE_ANON_KEY` di bagian atas `<script>` pada
   `index.html`, lalu commit. (Tombol ⚙ di situs hanya mengubah pengaturan di browser sendiri.)

### Risiko yang perlu disadari

- Anon key memang publik. Siapa pun bisa mengirim data lewat REST tanpa membuka situs —
  tidak ada login, captcha, atau moderasi. Untuk dipakai publik, tambahkan Supabase Auth atau
  antrean moderasi (kolom `approved` + policy select `approved = true`).
- Hapus ulasan sengaja tidak diizinkan oleh policy di atas (tanpa login, tidak ada cara
  membuktikan pemiliknya). Tombol "Hapus" untuk ulasan di database akan gagal sampai ada auth.
- Suka bisa diklik berulang dari browser berbeda; ini penghitung kasar, bukan suara unik.
