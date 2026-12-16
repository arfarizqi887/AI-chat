# AI Chat Gemini untuk GitHub Pages

Isi folder ini:
- `index.html` : seluruh tampilan (upload ke GitHub)
- `supabase/schema.sql` : tabel database dan aturan keamanan
- `supabase/functions/chat/index.ts` : Edge Function yang memegang API key Gemini

**Kenapa ada Edge Function?** GitHub Pages hanya hosting statis. Kalau API key Gemini ditaruh di `index.html`, semua orang bisa melihat dan mencurinya. Jadi key disimpan di Supabase, dan `index.html` hanya memanggil fungsi itu.

## Langkah

### 1. API key Gemini
https://aistudio.google.com/apikey lalu buat key. Cek juga nama model yang tersedia.

### 2. Supabase
1. Buat project di supabase.com.
2. **SQL Editor** > tempel isi `supabase/schema.sql` > Run.
3. **Edge Functions** > buat function baru bernama `chat` > tempel isi `supabase/functions/chat/index.ts` > Deploy.
   (Atau pakai CLI: `supabase functions deploy chat`.)
4. **Edge Functions > Secrets**, tambahkan:
   - `GEMINI_API_KEY` = key dari langkah 1
   - `GEMINI_MODELS` = `gemini-2.5-flash,gemini-2.5-pro` (opsional)
   - `ALLOWED_ORIGIN` = `https://USERNAME.github.io` (opsional tapi disarankan)
5. **Project Settings > API**: salin Project URL dan anon public key.

### 3. Isi index.html
Di bagian `CONFIG` paling atas script, ganti `SUPABASE_URL` dan `SUPABASE_ANON_KEY`. Jika nama model berbeda, ubah juga `MODELS`.
Anon key memang boleh publik. Jangan pernah menaruh `service_role` key atau key Gemini di file ini.

### 4. Upload ke GitHub Pages
1. Buat repository baru di GitHub (Public).
2. Upload `index.html` (folder `supabase` boleh ikut diupload, tidak masalah).
3. **Settings > Pages** > Source: `Deploy from a branch`, Branch: `main` / `(root)` > Save.
4. Tunggu 1-2 menit. Alamatnya: `https://USERNAME.github.io/NAMA-REPO/`

### 5. Izinkan alamat itu di Supabase
**Authentication > URL Configuration**:
- Site URL: `https://USERNAME.github.io/NAMA-REPO/`
- Redirect URLs: tambahkan alamat yang sama (dan `http://localhost:5500/` kalau mau tes lokal).

### 6. Aktifkan login
- **Email**: aktif secara default.
- **Google**: buat OAuth Client di Google Cloud Console, isi Client ID dan Secret di Supabase > Authentication > Providers > Google, lalu tambahkan URL callback dari Supabase ke Google.
- **WhatsApp**: Supabase > Authentication > Providers > Phone > Twilio (berbayar, butuh setup WhatsApp di Twilio).

### 7. Jadikan akunmu OWNER
Login sekali, lalu di SQL Editor (ganti emailnya):
```
update public.profiles set role = 'owner' where email = 'emailkamu@gmail.com';
```
Owner tanpa limit dan punya tombol Panel Admin.

## Catatan
- "Tanpa limit" hanya di aplikasimu. Kuota dan biaya Gemini API tetap dari Google.
- User biasa dapat 20 pesan per hari (bisa diubah di Panel Admin).
- Belum diuji jalan. Kalau ada error, kirim pesannya ke Claude.
