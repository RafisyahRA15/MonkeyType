# Monkeytype Clone

Versi clone statis dari Monkeytype yang siap dijalankan secara lokal, di-upload ke GitHub, dan di-deploy ke Vercel.

## Menjalankan Secara Lokal

- Klik dua kali `start-server.bat`, atau jalankan:
  ```bash
  node server.js
  ```
- Buka `http://127.0.0.1:8080` di browser.

## Upload ke GitHub

Jalankan perintah berikut di dalam folder `clone`:

```bash
git init
git add .
git commit -m "Initial commit: Monkeytype clone"
git branch -M main
git remote add origin https://github.com/<USERNAME>/<NAMA-REPO>.git
git push -u origin main
```

## Deploy ke Vercel

1. Buka [vercel.com](https://vercel.com) dan login dengan akun GitHub.
2. Klik **Add New... -> Project** lalu pilih repository GitHub yang sudah di-push.
3. Pada pengaturan project:
   - **Framework Preset**: `Other`
   - **Root Directory**: `./`
   - **Build Command**: kosongkan (tidak perlu build)
   - **Output Directory**: `.` (atau biarkan default)
4. Klik **Deploy**.

Atau melalui CLI:

```bash
npx vercel --prod
```
