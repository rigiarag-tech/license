# Panduan Deploy ke GitHub & Vercel

## 1. Masukkan ke GitHub

### A. Install Git (jika belum)
- Download: https://git-scm.com/download/win  
- Install, lalu buka **PowerShell** atau **Command Prompt**.

### B. Inisialisasi repo & push ke GitHub

1. **Buka terminal di folder project** (`f:\web`):

   ```powershell
   cd f:\web
   ```

2. **Inisialisasi Git** (sekali saja):

   ```powershell
   git init
   ```

3. **Konfigurasi nama & email** (jika belum pernah):

   ```powershell
   git config --global user.name "Nama Anda"
   git config --global user.email "email@anda.com"
   ```

4. **Tambahkan semua file**:

   ```powershell
   git add .
   ```

5. **Commit pertama**:

   ```powershell
   git commit -m "Initial commit: Payment License Activator"
   ```

6. **Buat repo baru di GitHub**:
   - Buka https://github.com/new
   - Repository name: misalnya `payment-license-activator`
   - Jangan centang "Add a README" (folder sudah ada isinya)
   - Klik **Create repository**

7. **Hubungkan & push** (ganti `USERNAME` dan `REPO` dengan punya Anda):

   ```powershell
   git remote add origin https://github.com/USERNAME/REPO.git
   git branch -M main
   git push -u origin main
   ```

   Jika diminta login, pakai **Personal Access Token** (bukan password):
   - GitHub → Settings → Developer settings → Personal access tokens
   - Generate new token, centang `repo`, lalu pakai token sebagai password saat push.

---

## 2. Deploy ke Vercel

### A. Daftar / login Vercel
- Buka https://vercel.com  
- Login dengan **GitHub** (recommended).

### B. Import project dari GitHub

1. Klik **Add New** → **Project**.
2. Pilih **Import Git Repository**.
3. Pilih repo **payment-license-activator** (atau nama repo Anda).
4. **Configure Project**:
   - **Framework Preset:** pilih **Other** (atau **Vite** jika nanti pakai Vite).
   - **Root Directory:** kosongkan (atau `./`).
   - **Build Command:** kosongkan (static HTML).
   - **Output Directory:** kosongkan.
   - **Install Command:** kosongkan.
5. Klik **Deploy**.

### C. Selesai
- Vercel akan build & deploy. Dalam ~1 menit dapat **URL live** (misalnya `https://payment-license-activator.vercel.app`).
- Setiap **push ke branch `main`** akan otomatis deploy ulang.

---

## Perintah ringkas (setelah repo GitHub ada)

```powershell
cd f:\web
git add .
git commit -m "Update: deskripsi singkat perubahan"
git push
```

Setelah push, Vercel akan otomatis deploy versi terbaru.
