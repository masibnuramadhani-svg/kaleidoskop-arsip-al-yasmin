# Arsip Digital AL YASMIN Pesantren Digipreneur

Website arsip kegiatan berbasis Next.js dan Supabase. Antarmuka responsif untuk desktop dan ponsel.

## Fitur

- Login dan pendaftaran akun pelihat menggunakan Supabase Auth.
- Role `admin` dan `viewer` (pelihat).
- Admin dapat tambah, edit, hapus kegiatan.
- Pelihat hanya dapat melihat arsip.
- Data kegiatan: nama, tanggal dokumentasi, status foto/video, link opsional, catatan opsional.
- Dashboard statistik, pencarian, dan filter.
- RLS Supabase membatasi akses tulis hanya untuk admin.
- Satu akun admin dapat login di beberapa perangkat/browser. Jangan membagikan password; setiap perangkat memakai login akun yang sama.

## Menjalankan di komputer / VS Code

1. Install Node.js versi LTS.
2. Ekstrak folder proyek dan buka folder ini di VS Code.
3. Buka terminal VS Code, jalankan:

   ```bash
   npm install
   ```

4. Buat project di https://supabase.com.
5. Buka Supabase **SQL Editor**, tempel dan jalankan seluruh isi `supabase/schema.sql`.
6. Di Supabase, buka **Project Settings > API**. Salin Project URL dan `anon` / publishable key.
7. Buat file `.env.local` di folder utama (sejajar dengan `package.json`):

   ```env
   NEXT_PUBLIC_SUPABASE_URL=https://PROJECT-ANDA.supabase.co
   NEXT_PUBLIC_SUPABASE_ANON_KEY=ANON_KEY_ANDA
   ```

8. Jalankan:

   ```bash
   npm run dev
   ```

9. Buka http://localhost:3000.

## Membuat akun admin dan pelihat

1. Daftarkan akun melalui halaman login website (atau buat user melalui Supabase Authentication).
2. Akun baru otomatis mendapat role `viewer` (pelihat).
3. Untuk menetapkan admin, buka Supabase **SQL Editor** dan jalankan:

   ```sql
   update public.profiles
   set role = 'admin'
   where email = 'email-admin-anda@domain.com';
   ```

4. Logout lalu login kembali agar role terbaru terbaca.
5. Tambahkan admin lain dengan mendaftarkan email mereka dan menjalankan query yang sama. Satu akun yang sama juga dapat digunakan untuk login di beberapa perangkat secara bersamaan.

**Keamanan:** jangan pernah menaruh `service_role key` di kode frontend, GitHub, atau Vercel. Gunakan hanya URL project dan anon/publishable key. RLS pada database tetap menjadi pengaman utama.

## Memasang logo

Logo yang Anda unggah sudah disalin ke `public/logo-alyasmin.png`. Website menggunakannya pada halaman login dan sidebar.

## Deploy ke GitHub dan Vercel

1. Buat repository GitHub baru.
2. Commit dan push seluruh isi folder proyek (jangan unggah `.env.local`).
3. Login ke https://vercel.com, pilih **Add New > Project**, lalu import repository GitHub.
4. Di Vercel > Project > **Settings > Environment Variables**, tambahkan:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
5. Klik Deploy.
6. Di Supabase > Authentication > URL Configuration, masukkan domain Vercel ke **Site URL** dan tambahkan domain tersebut ke **Redirect URLs**.

## Catatan pengembangan berikutnya

- Saat ini foto/video disimpan melalui link eksternal (misalnya Google Drive). Kolom status dan link sudah tersedia.
- Jika ingin unggah file langsung ke website, langkah lanjutan adalah menambahkan Supabase Storage, batas ukuran file, validasi tipe file, serta kebijakan Storage RLS.
- Pendaftaran akun saat ini terbuka untuk pelihat. Untuk lingkungan produksi, Anda dapat mematikan sign-up publik dari Supabase Auth dan membuat akun pelihat/admin melalui undangan atau dashboard admin.
- Multi-login dengan satu akun didukung oleh Supabase Auth, tetapi pengaturan keamanan/session policy di Supabase tetap perlu diperiksa sesuai kebijakan lembaga.
