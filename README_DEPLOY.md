# Movie project — deployment guide

Project ini memiliki dua bagian: `frontend/` (Vite) dan `backend/` (Express + Puppeteer). Deploy keduanya sebagai dua layanan terpisah.

## 1. Upload project ke GitHub

1. Ekstrak ZIP ini.
2. Buat repository GitHub baru.
3. Upload isi folder hasil ekstrak sehingga `frontend/` dan `backend/` berada langsung di root repository.
4. Jangan upload file `.env` lokal atau rahasia apa pun. File `backend/.env.example` hanya contoh konfigurasi.

## 2. Deploy backend ke Render (Docker)

1. Buka https://dashboard.render.com/ lalu pilih **New → Web Service** dan hubungkan repository GitHub.
2. Pada pengaturan service, pilih **Docker** sebagai runtime/language.
3. Isi **Root Directory** dengan `backend`. Dockerfile sudah tersedia di folder tersebut.
4. Pilih region dan plan yang tersedia, lalu deploy.
5. Pada **Environment**, tambahkan (opsional, jika domain sumber perlu diubah):
   - `KITANONTON_BASE_URL` = URL sumber yang memang boleh Anda akses/gunakan
   - `REBAHIN_BASE_URL` = URL sumber yang memang boleh Anda akses/gunakan
   - `USER_AGENT` = user-agent browser umum
6. Setelah deploy selesai, salin URL service Render, misalnya `https://nama-api.onrender.com`.
7. Buka URL tersebut di browser. Respons JSON dari API root menandakan server hidup. Endpoint API diawali `/api/`.

Dockerfile memasang Chromium sistem dan mengarahkan Puppeteer ke sana. Proses scraping yang memakai browser dapat memerlukan resource server lebih besar dan tidak selalu berhasil bila situs sumber membatasi request atau mengubah struktur halaman.

## 3. Deploy frontend ke Cloudflare Pages

1. Buka https://dash.cloudflare.com/ → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Pilih repository yang sama.
3. Isi konfigurasi build:
   - **Root directory**: `frontend`
   - **Build command**: `npm run build`
   - **Build output directory**: `dist`
4. Pada **Environment variables** untuk Production (dan Preview bila diperlukan), tambahkan:
   - **Name**: `VITE_API_BASE`
   - **Value**: `https://NAMA-API.onrender.com/api`
     Ganti dengan URL backend Render Anda dan pastikan ada `/api` di bagian akhir.
5. Klik **Save and Deploy**.

Cloudflare Pages membaca `VITE_API_BASE` pada saat build, jadi setelah mengubah nilainya, jalankan redeploy.

## 4. Tes website

1. Buka domain `*.pages.dev` milik frontend.
2. Pastikan tidak ada lagi request ke `localhost:3000` di browser.
3. Pastikan URL `https://NAMA-API.onrender.com/` dapat dibuka dan mengembalikan JSON.
4. Jika halaman tampil tetapi daftar film gagal dimuat, periksa log backend Render dan apakah sumber data masih tersedia.

## Menjalankan lokal

Backend:
```bash
cd backend
npm install
# Salin .env.example menjadi .env bila ingin mengubah konfigurasi
npm start
```

Frontend (terminal kedua):
```bash
cd frontend
npm install
# Buat frontend/.env dengan VITE_API_BASE=http://localhost:3000/api
npm run dev
```

## Catatan penting

- Frontend dan backend harus sama-sama online; deploy frontend saja tidak cukup.
- Jangan menaruh private key, token, atau password di `VITE_*`, karena nilainya dikirim ke browser.
- Gunakan hanya katalog, video, dan sumber yang Anda punya hak atau izin untuk akses dan tampilkan.
- Gratisan pada penyedia hosting dapat memiliki batas resource, waktu tidur, atau cold start. Puppeteer/Chromium bisa lebih berat daripada API Node biasa.
