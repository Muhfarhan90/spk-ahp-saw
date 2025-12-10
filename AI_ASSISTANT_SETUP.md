# 🤖 Setup AI Assistant dengan Google Gemini

Fitur AI Assistant memungkinkan Anda mengisi matriks perbandingan AHP menggunakan bahasa natural (bahasa Indonesia).

## 📋 Langkah Setup

### 1. Dapatkan API Key Gemini (GRATIS)

1. Buka: [https://makersuite.google.com/app/apikey](https://makersuite.google.com/app/apikey)
2. Login dengan akun Google Anda
3. Klik **"Create API Key"**
4. Pilih project atau buat project baru
5. **Copy API Key** yang dihasilkan

> 💡 **Tips**: Gemini API memiliki free tier yang sangat generous:
> - 60 requests per menit
> - 1500 requests per hari
> - Gratis selamanya untuk usage ringan

### 2. Tambahkan API Key ke Project

1. Buka file `.env.local` di root project
2. Ganti `your_api_key_here` dengan API key Anda:

```env
NEXT_PUBLIC_GEMINI_API_KEY=AIzaSyC...YourActualAPIKey...
```

3. Save file
4. **Restart development server** (`npm run dev`)

### 3. Cara Menggunakan

1. Buka halaman **Manajemen Kriteria**
2. Klik header **"AI Assistant"** untuk expand panel
3. Ketik preferensi Anda dalam bahasa natural, contoh:

```
Kemudahan penggunaan lebih penting dari biaya
```

```
Prioritaskan kolaborasi daripada manajemen bug
```

```
Sangat lebih pentingkan integrasi dari penggunaan
```

4. Klik **"Proses dengan AI"**
5. Sistem akan otomatis mengisi matriks perbandingan!

## 🎯 Format Input yang Didukung

### Tingkat Kepentingan:
- **"lebih penting"** → Skala 3 (sedikit lebih penting)
- **"sangat lebih penting"** / **"prioritaskan"** → Skala 5 (lebih penting)
- **"paling penting"** / **"prioritas utama"** → Skala 7 (sangat penting)
- **"mutlak"** / **"ekstrim"** → Skala 9 (mutlak lebih penting)

### Kata Pembanding:
- "dari", "daripada", "dibanding", "ketimbang"

### 🚀 Mode: Auto-Generate Seluruh Matriks

**AI akan generate SEMUA perbandingan sekaligus** (bukan satu-satu), sehingga CR tetap konsisten (hijau)!

### Contoh Input Yang Optimal:

✅ **"Prioritaskan [nama kriteria]"** 
   → AI akan buat kriteria tersebut paling tinggi, lengkapi perbandingan lainnya
   
✅ **"Urutan prioritas: C1 > C2 > C3 > C4"**
   → AI akan generate matriks konsisten berdasarkan ranking

✅ **"Semua kriteria sama penting"**
   → Generate matrix identity (semua nilai 1)

✅ **"Kemudahan penggunaan paling penting, lainnya moderat"**
   → Satu kriteria dominan, sisanya seimbang

✅ **"C1 dan C2 paling penting, C3 moderat, C4 rendah"**
   → Multi-tier priority dengan lengkap

## 🤖 Model yang Digunakan

Aplikasi ini menggunakan **gemini-2.5-flash** (gratis dan terbaru, dirilis Juni 2025):
- ✅ Support 1M tokens context
- ✅ Cepat dan akurat
- ✅ 100% gratis untuk usage normal
- ✅ Mendukung bahasa Indonesia

## ⚠️ Troubleshooting

### Error: "API Key Gemini belum diatur"
- Pastikan file `.env.local` sudah dibuat
- Pastikan API key sudah di-copy dengan benar (tidak ada spasi)
- Restart development server setelah mengedit `.env.local`

### Error: "Terjadi kesalahan saat berkomunikasi dengan AI"
- Pastikan ada koneksi internet
- Cek apakah API key valid (bisa test di [Google AI Studio](https://makersuite.google.com))
- Pastikan belum exceed quota (60 req/min atau 1500 req/hari)
- Model yang digunakan: `gemini-2.5-flash` (sudah diupdate ke versi terbaru)

### AI tidak memahami input
- Gunakan format yang lebih eksplisit, sebutkan nama kriteria lengkap
- Gunakan kata pembanding yang jelas ("lebih penting dari", "daripada")
- Lihat contoh input di panel AI Assistant

## 🔒 Keamanan

- API key disimpan di `.env.local` yang sudah ada di `.gitignore`
- API key TIDAK akan ter-commit ke Git
- Jangan share API key Anda ke orang lain
- Jika API key bocor, segera regenerate di [Google AI Studio](https://makersuite.google.com)

## 💰 Biaya

**100% GRATIS** untuk usage normal:
- Free tier: 60 requests/menit, 1500 requests/hari
- Tidak ada credit card required
- Tidak ada expired date

## 🎯 Keunggulan Fitur

✨ **Auto-Generate Complete Matrix**: AI mengisi SELURUH matriks perbandingan sekaligus (bukan satu-satu)

✅ **Konsistensi Terjamin**: Hasil perhitungan CR ≤ 0.1 (indikator hijau/konsisten)

⚡ **Cepat & Efisien**: Cukup 1x input, matriks langsung lengkap

🧠 **Smart Inference**: Jika hanya sebutkan beberapa kriteria, AI akan melengkapi perbandingan lainnya dengan nilai reasonable

📊 **Coverage Report**: Menampilkan berapa % perbandingan yang berhasil di-generate

Untuk aplikasi SPK seperti ini, free tier lebih dari cukup!

## 📚 Dokumentasi Lebih Lanjut

- [Google Gemini API Docs](https://ai.google.dev/docs)
- [Pricing & Quotas](https://ai.google.dev/pricing)
- [API Reference](https://ai.google.dev/api/rest)
