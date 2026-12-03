<div align="center">

# 🏴‍☠️ MarinerOS — Linux Interface Explorer

**“Coba tampilan Linux apa pun langsung dari browser, sebelum memutuskan memakainya.”**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

<br />

<img src="docs/screenshots/01-marineros-home.png" alt="MarinerOS Home Desktop" width="100%" />

</div>

---

## Tentang Proyek

**MarinerOS** adalah proyek open source berbasis web statis yang memungkinkan siapa saja menjelajahi dan merasakan antarmuka berbagai distro Linux populer langsung dari browser — **tanpa Live USB, tanpa instalasi, dan tanpa Virtual Machine**.

Pengguna pertama kali masuk ke desktop netral **MarinerOS** lengkap dengan pencarian cepat, panduan *bubble spotlight tour*, dan panel edukasi spesifikasi distro. Saat ikon distro diklik, antarmuka distro terkait langsung tampil lengkap dengan tata letak panel/dock asli, tema ikon, aplikasi inti, terminal simulasi (`neofetch`, `ls`, `cd`, `cat`, dll.), serta mini-game bertema masing-masing distro.

---

## Screenshots

<table>
  <tr>
    <td width="50%">
      <img src="docs/screenshots/02-ubuntu-gnome.png" alt="Ubuntu GNOME" />
      <p align="center"><strong>Ubuntu — GNOME (Yaru)</strong><br /><sub>Left Dock, Activities, &amp; Terminal <code>neofetch</code></sub></p>
    </td>
    <td width="50%">
      <img src="docs/screenshots/03-mint-cinnamon.png" alt="Linux Mint Cinnamon" />
      <p align="center"><strong>Linux Mint — Cinnamon</strong><br /><sub>Panel bawah &amp; 3-column Cinnamon Menu</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="docs/screenshots/04-kali-xfce.png" alt="Kali Linux Xfce" />
      <p align="center"><strong>Kali Linux — Xfce</strong><br /><sub>Whisker Security Tools Menu &amp; Kali 2-line Prompt</sub></p>
    </td>
    <td width="50%">
      <img src="docs/screenshots/05-elementary-pantheon.png" alt="elementary OS Pantheon" />
      <p align="center"><strong>elementary OS — Pantheon</strong><br /><sub>Wingpanel, Plank Dock ala macOS, &amp; Pantheon Zen Memory</sub></p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <p align="center">
        <img src="docs/screenshots/06-arch-i3.png" alt="Arch Linux i3wm" width="80%" />
        <br />
        <strong>Arch Linux — i3 Tiling WM</strong><br />
        <sub>Polybar, Workspace 1–4, Rofi Launcher, &amp; Auto-Tiling Windows</sub>
      </p>
    </td>
  </tr>
</table>

---

## Fitur Utama

### 1. Halaman Utama MarinerOS
- **Desain Desktop Netral**: Wallpaper Tux gelap kebiruan, jam real-time, 3 ikon status interaktif, search bar pill, grid ikon ala macOS Launchpad, dan dock bawah (`#50585A`).
- **Panduan Bubble Interaktif (First-Visit Tour)**: Spotlight tour 5 langkah khusus pada halaman MarinerOS saat kunjungan pertama (bisa **Lewati**, **Kembali**, **Lanjut**, atau diulang dari menu status).
- **Dynamic `<head>` Title & Favicon**: Favicon bajak laut untuk MarinerOS, serta title dan favicon SVG yang otomatis berubah mengikuti distro yang sedang dibuka.
- **Edukasi & Perbandingan Distro**: Ikon **Info Distro** menampilkan sejarah singkat, kebutuhan RAM & penyimpanan minimum, package manager, basis distro, serta rekomendasi kecocokan pengguna.
- **Responsif**: Mendukung layar desktop, tablet, dan mobile.

### 2. 7 Simulasi Distro Linux & Mini-Game Eksklusif

| Distro | Desktop Environment | Tampilan & Perilaku Khas | Mini-Game Eksklusif |
| --- | --- | --- | --- |
| **Ubuntu** | GNOME (Yaru) | Top bar `#1d1d1d`, dock vertikal kiri + Trash + 9-dot Show Applications, Activities overview, folder `Home` kanan bawah | **Jellyfish Dash** (Arcade Canvas) |
| **Linux Mint** | Cinnamon (Mint-Y) | Panel bawah `#262626`, Update Shield, ikon desktop kiri atas, dan **Menu Cinnamon 3 kolom** | **Mint Leaf Snake** (Classic Snake) |
| **Kubuntu** | KDE Plasma 6 (Breeze) | Floating panel bawah, **Kickoff Launcher** (`Applications` & `Places`), widget jam transparan | **Plasma Circuit** (5×5 Lights-Out Puzzle) |
| **Kali Linux** | Xfce (Flat-Remix-Blue) | Top panel dengan switcher workspace `1–4`, mini bar CPU, `eth0`, **Whisker Menu** security tools, prompt 2-baris | **Cyber Breach** (4-Digit Firewall PIN Cracker) |
| **Zorin OS** | Zorin Desktop | Taskbar bawah ala Windows + **Start Menu 2 kolom** dengan search, Places, dan Zorin Appearance | **Zorin Tiles 2048** (Sliding 2048) |
| **elementary OS** | Pantheon | Top Wingpanel transparan, **Slingshot Applications**, dan **Plank Dock** frosted glass ala macOS | **Pantheon Zen Memory** (4×4 Memory Card) |
| **Arch Linux** | i3 (Tiling WM) | **Polybar** atas dengan workspace bernama (`1:term`–`4:sys`), **Rofi** launcher (`Alt+D`), dan jendela **auto-tiling** | **Pacman Speed Typer** (30s Terminal Typing Challenge) |

### 3. Kerangka Bersama & Aplikasi Inti
- **Window Manager**: Buka, tutup, minimize, maximize, drag (mouse & sentuh), fokus z-index, serta layout **auto-tiling** khusus Arch i3.
- **Terminal Emulator**: Mendukung `help`, `ls`, `cd`, `pwd`, `cat`, `mkdir`, `touch`, `whoami`, `uname -a`, `neofetch` (dengan ASCII art per distro), `date`, `echo`, `clear`, `exit`, plus riwayat perintah (`↑`/`↓`).
- **File Manager Virtual**: Navigasi folder (`Home`, `Desktop`, `Documents`, `Downloads`, `Pictures`), breadcrumb, dan pratinjau file.
- **Pengaturan (Settings)**: Ganti wallpaper, toggle **Mode Terang / Gelap**, dan salin deep link distro.
- **Browser Mock, Catatan (Text Editor), & Info Distro (About System)**.
- **Deep Link Hash URL**: Akses langsung ke tiap distro via `/#ubuntu`, `/#mint`, `/#kubuntu`, `/#kali`, `/#zorin`, `/#elementary`, `/#arch`.

---

## Tech Stack

| Kategori | Teknologi | Peran |
| --- | --- | --- |
| **UI Framework** | React 19 + TypeScript 5.8 | Komponen UI modular & type safety |
| **Build Tool** | Vite 6 | Dev server HMR super cepat & production bundle ringan |
| **Styling** | Tailwind CSS v4 | Responsive layout, glassmorphism, dan animasi halus |
| **State Management** | Zustand | State ringan untuk window manager, distro aktif, tema, workspace, & toast |
| **Ikon** | Lucide React + Custom SVG | Ikon antarmuka sistem + logo & favicon SVG 7 distro |
| **Deployment** | Vercel (Static SPA) | Tanpa backend, berjalan penuh di browser |

---

## Struktur Proyek

```text
linux-interface/
├── docs/screenshots/               # Screenshot resmi untuk dokumentasi
├── public/
│   ├── favicon.svg                 # Favicon bajak laut (MarinerOS)
│   └── assets/                     # Wallpaper MarinerOS, ikon status, & 7 wallpaper distro
├── src/
│   ├── App.tsx                     # Root app, hash URL deep link, dynamic head & boot splash
│   ├── types/distro.ts             # Definisi tipe TypeScript
│   ├── store/useOSStore.ts         # Zustand global store
│   ├── distros/                    # Data-driven registry & SVG logo 7 distro
│   ├── home/                       # MarinerHome, MarinerTour (bubble guide), DistroInfoModal
│   ├── shell/                      # 7 shell autentik (Ubuntu, Mint, Kubuntu, Kali, Zorin, elementary, Arch)
│   └── core/                       # WindowManager, VFS, AppIcon, dynamic head, apps & 7 mini-games
├── CONTRIBUTING.md                 # Panduan kontribusi & cara menambah distro baru
├── CODE_OF_CONDUCT.md              # Kode etik komunitas open source
├── LICENSE                         # Lisensi MIT
└── vercel.json                     # Konfigurasi SPA rewrite & caching untuk Vercel
```

---

## Pintasan Keyboard

- **Di MarinerOS Home**:
  - `Enter` di Search Bar: Boot ke distro hasil pencarian teratas
  - `→` / `Enter` / `←` / `Esc` saat Bubble Tour aktif: Navigasi atau lewati tur
- **Di Dalam Distro**:
  - `Esc`: Tutup launcher yang terbuka, atau kembali ke MarinerOS
- **Khusus Arch Linux (i3wm)**:
  - `Alt + Enter`: Buka Terminal baru (otomatis ter-tile)
  - `Alt + D`: Buka / tutup Rofi Launcher
  - `Alt + 1` s/d `Alt + 4`: Pindah Workspace `1–4`
  - `Alt + Q`: Tutup jendela yang sedang fokus

---

## Menjalankan Secara Lokal

Pastikan Node.js (v18+) sudah terinstal:

```bash
# 1. Clone repositori
git clone https://github.com/kiicodee/linux.git
cd linux

# 2. Instal dependensi
npm install

# 3. Jalankan dev server
npm run dev

# 4. Build produksi
npm run build
```

---

## Deploy ke Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fkiicodee%2Flinux)

Atau jalankan via CLI:
```bash
npx vercel --prod
```

---

## Berkontribusi

Kontribusi sangat diterima! Baik menambahkan distro Linux baru (seperti Fedora, Pop!_OS, Debian, Manjaro), memperbaiki detail tampilan DE, maupun menambahkan aplikasi & mini-game baru. Silakan baca [CONTRIBUTING.md](CONTRIBUTING.md) untuk panduan lengkap.

---

## Lisensi & Disclaimer

Dirilis di bawah lisensi **MIT** — lihat file [LICENSE](LICENSE) untuk detailnya.

> **Disclaimer Merek Dagang**: Semua nama dan logo distro Linux adalah merek dagang milik masing-masing pemegang haknya. MarinerOS adalah proyek simulasi edukasi open source dan tidak berafiliasi secara resmi dengan pemilik distro mana pun.
