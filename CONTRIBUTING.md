# Contributing to MarinerOS — Linux Interface Explorer

Terima kasih sudah tertarik berkontribusi ke **MarinerOS**! Proyek ini bersifat open source (MIT License) dan sangat terbuka untuk kontribusi distro baru, perbaikan UI/DE, aplikasi simulasi, mini-game, maupun terjemahan.

## Cara Berkontribusi

1. **Fork** repositori ini ke akun GitHub kamu.
2. **Clone** hasil fork dan buat branch baru:
   ```bash
   git clone https://github.com/<username>/linux.git
   cd linux
   npm install
   git checkout -b feat/nama-fitur-kamu
   ```
3. Jalankan dev server lokal:
   ```bash
   npm run dev
   ```
4. Pastikan build produksi & TypeScript lulus tanpa error sebelum commit:
   ```bash
   npm run build
   ```
5. Push branch kamu dan buat **Pull Request** dengan deskripsi jelas (sertakan screenshot jika mengubah UI).

---

## Panduan Menambah Distro Linux Baru

Arsitektur MarinerOS dirancang *data-driven* agar mudah diperluas:

1. **Tambahkan ID Distro** di `src/types/distro.ts` (`DistroId`).
2. **Tambahkan Logo SVG** di `src/distros/icons.tsx` (`DistroLogo`) dan favicon SVG di `src/core/useDocumentHead.ts`.
3. **Tambahkan Wallpaper** ke `public/assets/wallpapers/<distro>.jpg` (pastikan aset berlisensi bebas / original).
4. **Daftarkan Konfigurasi Distro** di `src/distros/registry.ts` (tema, layout, neofetch ASCII art, info edukasi RAM/sejarah).
5. *(Opsional)* Buat shell khusus di `src/shell/<Distro>Shell.tsx` jika distro memiliki gaya panel/launcher unik, dan daftarkan di `src/shell/ShellChrome.tsx`.
6. *(Opsional)* Buat mini-game bertema distro di `src/core/apps/games/` dan daftarkan di `src/core/apps/GameApp.tsx`.

## Pedoman Kualitas

- Gunakan TypeScript strict tanpa error (`npm run build`).
- Jaga agar aplikasi tetap **100% statis di sisi browser** tanpa ketergantungan backend.
- Pastikan desain tetap responsif untuk desktop, tablet, dan mobile.
- Hormati pedoman merek dagang distro Linux terkait dan gunakan aset bebas lisensi.
