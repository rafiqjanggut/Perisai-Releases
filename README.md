## 🛡️ Perisai Antivirus v1.3.2 Pro (Keluaran Rasmi)

Keluaran rasmi versi **v1.3.2 Pro** membawakan pengoptimuman kemas kini pangkalan data ancaman, pengukuhan keselamatan TLS & Win32 API, sokongan menyeluruh Windows 7 SP1 hingga Windows 11, serta pilihan pemasang grafik **64-bit natif** dan **32-bit universal**.

---

### 📦 Muat Turun Pemasang (Windows Installer)

Pilih pemasang yang sesuai dengan sistem operasi Windows anda:

| Fail Pemasang | Seni Bina | Saiz | Keserasian OS | Pautan Muat Turun |
| :--- | :--- | :--- | :--- | :--- |
| **`Perisai_Setup.exe`** *(Disyorkan)* | 64-bit Natif (`x64`) | ~26.1 MB | **Windows 10 & Windows 11 (64-bit)** | [Muat Turun (64-bit)](https://github.com/rafiqjanggut/Perisai-Releases/releases/download/v1.3.2/Perisai_Setup.exe) |
| **`Perisai_Setup_x86_Universal.exe`** | 32-bit Universal (`x86`) | ~16.1 MB | **Windows 7 SP1, 8 / 8.1, 10 & 11 (32-bit & 64-bit)** | [Muat Turun (32-bit Universal)](https://github.com/rafiqjanggut/Perisai-Releases/releases/download/v1.3.2/Perisai_Setup_x86_Universal.exe) |

> **Nota:** Binaan 32-bit universal disertakan dengan DLL UCRT terbenam (`ucrtbase.dll` & `api-ms-win-crt-*.dll`), sijil CA root `cacert.pem` (TLS 1.2), laluan WOW64 `Sysnative`, dan penyesuaian simbol BMP untuk Tcl/Tk 8.6.9 agar boleh dijalankan terus pada Windows 7 SP1 tanpa perlu memasang VC++ Redistributable luaran.

---

### ✨ Apa Yang Baharu dalam v1.3.2 Pro:
* ⚡ **Kemas Kini Pantas & Smart Interval Caching**: Prob dinamik suapan ancaman yang jauh lebih pantas bersama cache pintar 4 jam bagi mengelakkan muat turun berulang.
* 📢 **Live Status Banner & Semakan Versi Automatik**: Papan pemuka memaparkan status kemas kini masa nyata dan menyemak keluaran terkini terus daripada GitHub Releases.
* 🔒 **Pengukuhan Keselamatan & Keserasian Windows**: Pengesahan TLS ketat dengan `cacert.pem`, pengesanan laluan OneDrive (*KnownFolders*), penskalaan DPI tinggi, serta sokongan penuh Windows 7 SP1–11 (32-bit & 64-bit).
* 🚀 **Pemasang Wizard Grafik (Installer GUI)**: Pemasangan mudah satu klik ke `%LOCALAPPDATA%\Programs\Perisai` tanpa memerlukan hak Pentadbir (UAC), sambil mengekalkan pangkalan data pengguna sedia ada.
* 📥 **Perlindungan Muat Turun Masa Nyata (Download RTP)**: Mengesan dan mengimbas fail baharu yang dimuat turun dari Google Chrome, Microsoft Edge, dan Firefox secara automatik.
* 🔄 **Kemas Kini Automatik Pangkalan Data**: Menyemak dan mengemas kini definisi tandatangan ancaman (OSINT, VirusShare, dan MalwareBazaar) secara berkala di latar belakang.
* 🔌 **Pemantau Pemacu USB (USB Watcher)**: Imbasan automatik sebaik pemacu USB disambungkan ke komputer.
* 🗄️ **Peti Kuarantin Selamat**: Fail berbahaya dineutralkan dengan *byte-masking* supaya selamat dan tidak boleh dieksekusi secara tidak sengaja.
* 🛠️ **System Tools & Registry Repair**:
  * **Win-Force**: Buka paksa Task Manager, Regedit, dan CMD yang disekat virus.
  * **USB Virus Unhide**: Kembalikan fail & folder yang disorokkan oleh *shortcut worm*.
  * **Perisai-Lock**: Imunisasi pemacu USB daripada jangkitan fail `autorun.inf`.

---

### 📥 Cara Pemasangan:
1. Muat turun **`Perisai_Setup.exe`** (untuk Windows 10/11 64-bit) atau **`Perisai_Setup_x86_Universal.exe`** (untuk Windows 7/8/10/11 32-bit & 64-bit).
2. Klik dua kali pada fail pemasang tersebut dan ikuti langkah pada skrin.
3. *(Nota Windows SmartScreen)*: Jika keluar amaran biru *"Windows protected your PC"*, klik **More info** ➔ **Run anyway**.

---

### ⚖️ Penafian (Disclaimer) — rafiqjanggut
Perisian ini dibekalkan atas dasar *"sebagaimana adanya"* (*as-is*) tanpa sebarang jaminan tersurat atau tersirat. Segala tindakan kuarantin, pemulihan, atau pemadaman fail adalah atas tanggungjawab pengguna sendiri.
