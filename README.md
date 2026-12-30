# xxcardo-fisch v1.2.1 🎣

Macro Roblox Fisch versi **Native Rust** — jauh lebih ringan, lebih cepat, dan tetap lengkap!

## Kelebihan dibanding versi sebelumnya
- **92.6% lebih kecil (13.5×):** Ukuran file turun drastis dari **118.56 MB → 8.76 MB**
- **RAM jauh lebih hemat:** Tanpa beban Python/OpenCV/NumPy (**~38 MB** saat GUI aktif)
- **Lebih cepat & responsif:** Screen capture dan input jalan native via **Win32 GDI + SendInput**
- **22 / 22 Rod lengkap:** Semua rod standar & rod mekanik khusus didukung penuh
- **Auto Shake & Auto Appraise:** Engine OCR dipisah jadi addon opsional (**0 MB RAM** saat tidak dipakai, nggak perlu install Python)
- **Soft Pastel Neo-Brutalist UI:** Tampilan segar & nyaman di mata, plus **License Lock Overlay** yang rapi
- **Mini HUD & Bar Overlay stabil:** Mini HUD di kiri bawah dekat hotbar, Bar Overlay di bawah area capture dengan double-buffer tanpa flicker
- **Activity Log hemat memori:** Otomatis dibatasi 60 baris terakhir + tombol **Clear**
- **Auto-login License Key + auto-lock HWID** (masukin sekali, kelar)
- **Auto-update langsung dari GitHub Releases** (verifikasi **SHA-256** otomatis)

## Cara pakai
1. Download **`xxcardo-fisch.exe`** (`8.76 MB`) di halaman [Releases (Latest)](https://github.com/Cardhoo/xxcardo-fisch/releases/latest)
2. Buka aplikasinya, lalu masukkan **License Key** kamu
3. Langsung gas! Tekan **`F5`** untuk Start/Pause dan **`F6`** untuk Exit  
   *(File `xxcardo_license.json` bakal kebuat otomatis buat auto-login — **jangan di-share** ke orang lain ya! Ini secret key kalian, kalau pun di-share tetap nggak bisa dipakai di device lain. Malah key kamu bisa kena ban dan nggak bisa digunakan, dan admin tidak bertanggung jawab atas hal itu.)*
4. **Mau pakai Auto Appraise?** Masuk ke tab **Auto Appraise**, lalu klik tombol **`Download OCR Addon`** langsung dari dalam aplikasi (otomatis download `xxcf-ocr-sidecar.exe`, tanpa perlu install Python).

## Catatan soal VirusTotal / Antivirus
Kalau pas di-scan ada 1–2 AV yang bunyi (biasanya **Bkav Pro** / heuristik ML **Microsoft Defender** `Wacatac.B!ml`), itu **false positive** klasik gara-gara file `.exe` macro belum pakai *code signing* berbayar *(mahal boi, rupiah lagi melemah, apalah daya dompet aku niii!)*:
- **68 / 70 AV lainnya bersih** (BitDefender, Avast, AVG, AhnLab-V3, CrowdStrike Falcon, ClamAV, dll.)
- Aplikasi ini cuma membaca pixel layar (`BitBlt`), kirim input user (`SendInput`), dan cek hotkey `F5`/`F6` (`GetAsyncKeyState`)
- **Tidak membaca, menyuntik, atau memodifikasi memori game Roblox sama sekali**

- **SHA-256 (`xxcardo-fisch.exe`):** `886cd15fc30354ba47abf2e9e1cb438d331e9a0aa3b21b9dbdc19cdb2cf64800`
- **SHA-256 (`xxcf-ocr-sidecar.exe`):** `4a3d45dee7cd20566e537d30b98006aaed68b0f74f38a1cd8282a0f497386c81`
- **VirusTotal (`xxcardo-fisch.exe`):** https://www.virustotal.com/gui/file/886cd15fc30354ba47abf2e9e1cb438d331e9a0aa3b21b9dbdc19cdb2cf64800?nocache=1
