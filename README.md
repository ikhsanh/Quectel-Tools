<div align="center">

# 📡 Quectel 5G Modem Complete Guide
### Flashing Firmware, Direct M.2 to Ethernet (RGMII), Unlock ADB & Instalasi WebUI

[![Indonesia](https://img.shields.io/badge/Bahasa-Indonesia-red?style=for-the-badge)](README.md)
[![English](https://img.shields.io/badge/Language-English-blue?style=for-the-badge)](README_EN.md)

![Quectel](https://img.shields.io/badge/Modem-Quectel_5G_(RG501Q--EU_%2F_RM520N_%2F_SDX55_%2F_SDX62)-0078D4?style=flat-square)
![Platform](https://img.shields.io/badge/OS-Windows_%7C_Linux_(OpenWrt)-success?style=flat-square)
![License](https://img.shields.io/badge/Guide-Community_Compilation-orange?style=flat-square)

**Panduan lengkap dari nol hingga siap pakai untuk modem 5G Quectel (seri RG501Q-EU, RM50xQ, RM520N, dan modul berbasis SDX55/SDX62 lainnya).**

</div>

---

> [!WARNING]
> **Disclaimer:** Proses flashing firmware dan modifikasi konfigurasi modem (terutama `AT+QCFG="usbcfg"`) memiliki risiko jika dilakukan secara tidak tepat. Pastikan daya listrik stabil, jangan mencabut kabel USB/power saat proses flashing berlangsung, dan ikuti setiap langkah dengan teliti. Segala risiko ditanggung oleh pengguna.

---

## 📑 Daftar Isi

1. [Persiapan (Tools & Driver)](#-1-persiapan-tools--driver)
2. [Daftar Firmware Modem & Changelog](#-2-daftar-firmware-modem--changelog)
3. [Instruksi Flash Firmware](#-3-instruksi-flash-firmware)
   - [Metode Windows (QFlash)](#metode-1-windows-qflash)
   - [Metode Linux / OpenWrt (QFirehose)](#metode-2-linux--openwrt-qfirehose)
4. [Direct Modem to Ethernet Guide (RGMII)](#-4-direct-modem-to-ethernet-guide-rgmii)
   - [Basic Initial Setup (via PuTTY)](#41-basic-initial-setup-via-putty)
   - [Mengaktifkan Port Ethernet (RGMII / PHY Mode)](#42-mengaktifkan-port-ethernet-rgmii--phy-mode)
   - [Unlocking ADB](#43-unlocking-adb)
   - [Using ADB & Fastboot (Platform Tools)](#44-using-adb--fastboot-platform-tools)
5. [Instalasi WebUI](#-5-instalasi-webui)
   - [Perbandingan WebUI](#perbandingan-singkat-webui)
   - [a. SimpleAdmin](#a-simpleadmin)
   - [b. quectool-fork](#b-quectool-fork)
   - [c. QManager (Direkomendasikan)](#c-qmanager-direkomendasikan)
6. [Cheat Sheet AT Command & Troubleshooting](#-6-cheat-sheet-at-command--troubleshooting)
7. [Kredit & Sumber Referensi](#-7-kredit--sumber-referensi)

---

## 🧰 1. Persiapan (Tools & Driver)

Sebelum memulai, unduh dan siapkan seluruh perangkat lunak berikut di PC Windows Anda:

| No | Nama Tool | Fungsi | Link Download |
| :--- | :--- | :--- | :--- |
| 1 | **Quectel Windows USB Driver ECM V1.0** | Driver USB agar port COM (DM Port, AT Port) & ECM terbaca di Windows | [Download (MediaFire)](https://www.mediafire.com/file/jqti5rifopnjlhx/Quectel_Windows_USB_DriverQ_ECM_V1.0_EN.zip/file) |
| 2 | **QFlash V6.9** | Aplikasi resmi Quectel untuk flashing firmware di Windows | [Download (MediaFire)](https://www.mediafire.com/file/8vfvnofp4615385/QFlash_V6.9.7z/file) |
| 3 | **Android SDK Platform Tools** | Berisi `adb` dan `fastboot` untuk akses shell modem & instalasi WebUI | [Download (Android Developer)](https://developer.android.com/tools/releases/platform-tools?hl=id) |
| 4 | **PuTTY** | Terminal serial untuk mengirim AT Command ke modem | [Download (putty.org)](https://putty.org/index.html) |

> [!TIP]
> - Ekstrak **QFlash** di direktori yang pendek (misalnya `C:\QFlash\`) untuk menghindari error akibat *path* folder yang terlalu panjang.
> - Ekstrak **Platform Tools** ke lokasi yang mudah diakses (misalnya `C:\platform-tools\`).
> - Gunakan adaptor **USB to M.2 B-Key** dengan suplai daya tambahan (jika tersedia), karena daya dari port USB saja terkadang tidak mencukupi saat modem bekerja penuh atau saat flashing.

---

## 📦 2. Daftar Firmware Modem & Changelog

### a. Quectel RG501Q-EU (SDX55)

| Versi Firmware | Baseline | Catatan & Perkiraan Perubahan (Changelog) | Link Download |
| :--- | :--- | :--- | :--- |
| `RG501QEUAAR12A11M4G_04.201.04.201` | **R12A11** | • Rilis awal baseline R12A11.<br>• Stabilitas dasar 5G NSA/SA & LTE.<br>• Pelaporan metrik sinyal standar & profil carrier/MBN awal. | [Download (MediaFire)](https://www.mediafire.com/file/s89uj5z8sg9xtet/RG501QEUAAR12A11M4G_04.201.04.201.zip/file) |
| `RG501QEUAAR12A11M4G_04.301.04.301` | **R12A11** | • Pembaruan pemeliharaan (*maintenance update*) pada cabang R12A11.<br>• Perbaikan stabilitas koneksi 5G NSA (mengurangi *drop* ke LTE pada band seperti n78/n28).<br>• Perbaikan pembacaan metrik sinyal (SINR/RSSI) & pembaruan profil MBN operator. | [Download (MediaFire)](https://www.mediafire.com/file/ccsey5nsauby8a5/RG501QEUAAR12A11M4G_04.301.04.301.zip/file) |
| `RG501QEUAAR13A01M4G_04.200.04.200` | **R13A01** | • Peningkatan ke baseline mayor **R13A01** (lebih baru dari R12).<br>• Peningkatan manajemen koneksi & *handover* 5G NSA/SA.<br>• Integrasi patch keamanan baseband (seperti mitigasi kerentanan 5Ghoul) serta pembaruan kompatibilitas operator/CA. | [Download (MediaFire)](https://www.mediafire.com/file/fkib2g02x29ymik/RG501QEUAAR13A01M4G_04.200.04.200.zip/file) |

### b. Quectel RM520N-EU (SDX62 / SDXLEMUR)

| Versi Firmware | Baseline | Catatan & Keterangan | Link Download |
| :--- | :--- | :--- | :--- |
| `RM520NEUDAR03A09M4G_A0.300.A0.300` | **R03** | • Baseline utama **R03** terbaru (direkomendasikan).<br>• Tidak dapat di-downgrade ke versi yang dirilis sebelum `RM520NEUDAR03A02M4G_01.200.01.200`. | [Download (MediaFire)](https://www.mediafire.com/file/liqczoj4ukmhvkf/RM520NEUDAR03A09M4G_A0.300.A0.300.zip.zip/file) |

### c. Quectel RG520N-EU

| Versi Firmware | Baseline | Catatan & Keterangan | Link Download |
| :--- | :--- | :--- | :--- |
| `RG520NEUDCR01A09M4G_01.200.01.200` | **R01** | • Firmware cabang baseline **R01**. | [Download (MediaFire)](https://www.mediafire.com/file/fni5az5e4dliqk4/RG520NEUDCR01A09M4G_01.200.01.200.zip/file) |
| `RG520NEUDCR03A06M4G_A0.300.A0.300` | **R03** | • Pembaruan pada baseline **R03** yang lebih baru. | [Download (MediaFire)](https://www.mediafire.com/file/12bue8wu6j2zip4/RG520NEUDCR03A06M4G_A0.300.A0.300.zip/file) |

> [!NOTE]
> **Tentang Changelog Resmi:** Quectel tidak mempublikasikan *changelog* rinci per sub-versi secara terbuka untuk publik (biasanya hanya tersedia melalui tiket Quectel Technical Support atau vendor router OEM seperti Teltonika). Ringkasan di atas disusun berdasarkan struktur penamaan versi dan catatan komunitas pengguna modul Quectel.

---

## 🔥 3. Instruksi Flash Firmware

### Metode 1: Windows (QFlash)

1. **Instal Driver:** Instal driver USB Quectel (**Quectel_Windows_USB_DriverQ_ECM_V1.0_EN.zip** atau driver NDIS/MBIM yang sesuai) pada Windows.
2. **Hubungkan Modem:** Pasang modem ke komputer menggunakan adaptor USB to M.2 B-Key (pastikan daya tambahan terpasang jika diperlukan).
3. **Cek Device Manager:** Buka **Device Manager** dan periksa bagian **Ports (COM & LPT)** untuk memastikan port COM modem sudah muncul. *(Restart komputer jika port COM belum terdeteksi).*

   ![Device Manager COM Ports](https://github.com/4IceG/Personal_data/blob/master/5G/fwinst/comportz.png?raw=true)

   > Catat nomor **COM Port** yang bertuliskan **"DM Port"**.

4. **Jalankan QFlash:** Buka **QFlash V6.9** (pastikan lokasi folder tidak terlalu panjang). Pilih nomor **COM Port** (DM Port) yang sudah dicatat tadi dan atur **Baud Rate** yang sesuai.

   ![QFlash Select COM Port](https://github.com/4IceG/Personal_data/blob/master/5G/fwinst/qfa.png?raw=true)

5. **Muat File Firmware:** Ekstrak file `.zip` firmware terlebih dahulu, lalu klik **Load FW Files** pada QFlash.

   ![QFlash Load Files](https://github.com/4IceG/Personal_data/blob/master/5G/fwinst/qfb.png?raw=true)

   Pada jendela pemilihan file, masuk ke folder `\update\firehose` di dalam folder firmware yang sudah diekstrak, lalu pilih file **`partition_complete_p4K_b256K.mbn`** dan klik **Open**.

   ![QFlash Select MBN](https://github.com/4IceG/Personal_data/blob/master/5G/fwinst/qf2.png?raw=true)

6. **Mulai Flashing:** Klik tombol **Start** untuk memulai proses flashing firmware dan tunggu hingga status selesai (*PASS*). Jangan cabut kabel selama proses berlangsung.

   ![QFlash Start Flashing](https://github.com/4IceG/Personal_data/blob/master/5G/fwinst/qf3.png?raw=true)

7. **Verifikasi:** Setelah modem reboot, buka PuTTY dan kirim perintah `AT+QGMR` untuk memastikan versi firmware telah berubah.

---

### Metode 2: Linux / OpenWrt (QFirehose)

Jika modem terpasang langsung pada router OpenWrt atau sistem Linux:

1. **Instal `qfirehose`:** Buka terminal/SSH router dan jalankan perintah berikut:
   ```bash
   opkg update
   opkg install qfirehose
   ```
2. **Salin Firmware:** Ekstrak folder firmware di PC Anda, lalu salin folder tersebut ke direktori `/tmp/` pada router menggunakan **WinSCP** atau `scp`.
3. **Jalankan Flashing:** Eksekusi perintah `qfirehose` yang mengarah ke folder firmware di `/tmp`:
   ```bash
   /usr/bin/qfirehose -f /tmp/NAMA_FOLDER_FIRMWARE
   ```
   *(Contoh: `/usr/bin/qfirehose -f /tmp/RG501QEUAAR13A01M4G_04.200.04.200`)*

---

## 🌐 4. Direct Modem to Ethernet Guide (RGMII)

Panduan ini digunakan untuk mengatur modem agar bekerja dalam mode **PCIe Root Complex / RGMII** sehingga dapat langsung terhubung ke chipset Ethernet (seperti **RTL8125** pada enclosure M.2-to-RJ45) dan langsung memberikan akses internet melalui kabel LAN ke router/PC.

### 4.1 Basic Initial Setup (via PuTTY)

> [!IMPORTANT]
> Gunakan **PuTTY** untuk mengirim AT Command (tidak perlu menggunakan QuecDeploy). Pastikan juga daya tambahan terpasang jika adaptor Anda membutuhkannya, karena USB saja sering tidak cukup saat modem beroperasi penuh.

1. Buka **Device Manager** → **Ports (COM & LPT)** dan catat nomor COM untuk **Quectel USB AT Port** (bukan DM Port).
2. Buka aplikasi **PuTTY**.
3. Pada bagian **Connection type**, pilih **Serial**.
4. Masukkan port COM pada kolom **Serial line** (contoh: `COM5`) dan isi **Speed** dengan `115200`.
5. Klik **Open** untuk membuka terminal serial.
6. Ketik `AT` lalu tekan **Enter**. Jika muncul balasan `OK`, koneksi serial sudah siap.
   > **Tips:** Jika huruf yang Anda ketik tidak terlihat di layar PuTTY, ketik `ATE1` lalu tekan Enter untuk mengaktifkan *local echo*.

---

### 4.2 Mengaktifkan Port Ethernet (RGMII / PHY Mode)

#### Langkah 1: Reset Pabrik Modem (Wajib setelah Flash Firmware)
Sebelum memasukkan perintah konfigurasi lainnya, kirimkan perintah reset pabrik berikut di **PuTTY**:

```at
AT+QCFG="resetfactory"
```

> [!IMPORTANT]
> **Mengapa harus reset pabrik?** Perintah ini dilakukan agar konfigurasi modem benar-benar bersih dan ter-reset sempurna setelah proses *flash firmware*. Setelah modem membalas **`OK`**, modem akan **otomatis reboot**. Tunggu hingga modem menyala kembali (buka ulang sesi PuTTY jika port COM sempat terputus), barulah lanjutkan ke perintah AT berikutnya di bawah ini.

#### Langkah 2: Konfigurasi Ethernet (RGMII / PHY Mode)
Setelah modem selesai reboot, kirim perintah AT berikut secara berurutan untuk mengaktifkan mode Ethernet (contoh untuk chipset **RTL8125**) dan auto-connect WAN:

```at
AT+QCFG="data_interface",0,0
AT+QETH="eth_driver","r8125",1
AT+QCFG="pcie/mode",1
AT+QCFG="usbnet",1
AT+QMAPWAC=1
AT+CFUN=1,1
```

> [!NOTE]
> - `AT+QMAPWAC=1` mengaktifkan fitur **Auto Connect** pada modem agar koneksi data WAN otomatis berjalan saat modem menyala.
> - `AT+CFUN=1,1` akan me-reboot modem agar seluruh perubahan diterapkan.

**Pengaturan APN Dasar (jika internet belum aktif):**
Setelah modem menyala kembali, buka PuTTY dan atur APN sesuai operator Anda:
```at
AT+CGDCONT=1,"IPV4V6","nama_apn_anda"
AT+CFUN=1,1
```

---

### 4.3 Unlocking ADB

Secara default, akses **ADB over USB** pada modem Quectel dalam keadaan terkunci. Proses unlock ini **cukup dilakukan sekali saja** karena status unlock akan tetap bertahan meskipun firmware di-flash ulang.

1. **Ambil Lock Code:** Kirim perintah berikut di PuTTY:
   ```at
   AT+QADBKEY?
   ```
   Modem akan membalas dengan kode kunci, misalnya:
   ```text
   +QADBKEY: 12345678
   OK
   ```

2. **Generate Unlock Key:**
   Buka **[Python ADB Unlock Key Generator (OneCompiler)](https://onecompiler.com/python/3znepjcsq)** *(berdasarkan skrip [carp4/qadbkey-unlock](https://github.com/carp4/qadbkey-unlock))*.
   Ganti angka `12345678` pada skrip dengan kode yang Anda dapatkan dari `AT+QADBKEY?`, lalu klik **Run** untuk mendapatkan **Unlock Key**.

3. **Masukkan Unlock Key ke Modem:**
   ```at
   AT+QADBKEY="KODE_UNLOCK_HASIL_GENERATE"
   ```

4. **Aktifkan ADB pada Konfigurasi USB:**
   Cek konfigurasi USB modem Anda saat ini terlebih dahulu:
   ```at
   AT+QCFG="usbcfg"
   ```
   Modem akan membalas seperti contoh berikut:
   ```text
   +QCFG: "usbcfg",0x2C7C,0x0801,1,1,1,1,1,0,0
   ```
   Ubah angka `0` **kedua dari belakang** menjadi `1`, lalu kirimkan kembali:
   ```at
   AT+QCFG="usbcfg",0x2C7C,0x0801,1,1,1,1,1,1,0
   ```

   > [!CAUTION]
   > **JANGAN asal menyalin VID/PID (`0x2C7C,0x0801`) dari contoh di atas!** Gunakan nilai VID/PID dan deretan angka `1` persis seperti yang ditampilkan oleh modem Anda sendiri, dan hanya ubah angka `0` kedua dari belakang menjadi `1`. Kesalahan pada perintah `usbcfg` dapat membuat port USB modem tidak dapat diakses.

5. **Reboot Modem:**
   ```at
   AT+CFUN=1,1
   ```

---

### 4.4 Using ADB & Fastboot (Platform Tools)

Sekarang kita akan menggunakan **Android SDK Platform Tools** yang sudah Anda unduh pada tahap persiapan.

1. Ekstrak file `platform-tools-latest-windows.zip` (misalnya ke `C:\platform-tools`).
2. Buka folder tersebut, klik kanan di area kosong lalu pilih **Open in Terminal** (atau buka **Command Prompt / PowerShell** dan arahkan dengan `cd C:\platform-tools`).
3. **Cek apakah modem terdeteksi ADB:**
   ```powershell
   .\adb.exe devices
   ```
   *(Jika Anda menggunakan Linux/macOS atau sudah menambahkan ke PATH, cukup ketik `adb devices`)*. Pastikan muncul ID perangkat dengan status `device`.
4. **Uji koneksi internet di dalam shell modem:**
   ```powershell
   .\adb.exe shell ping 8.8.8.8
   ```
   Jika muncul balasan ping, tekan **`Ctrl + C`** untuk menghentikannya. Jika gagal, pastikan SIM terpasang, APN benar, dan perintah `AT+QMAPWAC=1` sudah dijalankan.
5. **Masuk ke shell Linux internal modem:**
   ```powershell
   .\adb.exe shell
   ```
6. *(Opsional - Fastboot)* Jika suatu saat Anda perlu memeriksa perangkat dalam mode bootloader/fastboot menggunakan Platform Tools:
   ```powershell
   .\fastboot.exe devices
   ```

---

## 🖥️ 5. Instalasi WebUI

Pilih **salah satu** WebUI berikut sesuai kebutuhan Anda. Pastikan modem sudah terhubung ke internet dan bisa diakses melalui `adb`.

### Perbandingan Singkat WebUI

| WebUI | Basis Teknologi | Status | Keunggulan Utama |
| :--- | :--- | :--- | :--- |
| **SimpleAdmin** | Shell + Lighttpd | Legacy (Discontinued) | Ringan, simpel, cocok untuk setup klasik RGMII Toolkit |
| **quectool-fork** | Go + React (Single Binary) | Aktif | Sangat ringan, tanpa dependensi Entware, grafik histori sinyal real-time + 4x4 MIMO |
| **QManager** | Next.js + Rust AT Broker (`qmanager_atd`) | Aktif **(Direkomendasikan)** | Penerus resmi SimpleAdmin, fitur paling lengkap (Band/Tower Lock, Watchdog, Tailscale, OTA Update) |

---

### a. SimpleAdmin

Repositori: **[iamromulan/quectel-rgmii-toolkit (branch development-SDXLEMUR)](https://github.com/iamromulan/quectel-rgmii-toolkit/tree/development-SDXLEMUR)**

1. Masuk ke shell modem melalui ADB:
   ```bash
   adb shell
   ```
2. Jalankan perintah berikut untuk mengunduh dan menjalankan toolkit:
   ```bash
   cd /tmp && wget -O RMxxx_rgmii_toolkit.sh https://raw.githubusercontent.com/iamromulan/quectel-rgmii-toolkit/development-SDXLEMUR/RMxxx_rgmii_toolkit.sh && chmod +x RMxxx_rgmii_toolkit.sh && ./RMxxx_rgmii_toolkit.sh && cd /
   ```
3. Pada menu **RGMII Toolkit** yang muncul, pilih opsi untuk **Install SimpleAdmin**.
4. Masukkan password untuk **WebUI SimpleAdmin** dan password **root** saat diminta.
5. Setelah selesai, buka browser dan akses alamat gateway modem: `https://192.168.225.1/` *(terima peringatan sertifikat SSL self-signed)*.

---

### b. quectool-fork

Repositori: **[fa0xh1/quectool-fork-release](https://github.com/fa0xh1/quectool-fork-release)**

Pastikan `adb` sudah terhubung ke modem (`adb devices`).

**Via Windows (PowerShell):**
```powershell
Invoke-WebRequest https://raw.githubusercontent.com/fa0xh1/quectool-fork-release/main/deploy.ps1 -OutFile deploy.ps1
.\deploy.ps1
```

**Via Linux / macOS / WSL / Git Bash:**
```bash
curl -L https://raw.githubusercontent.com/fa0xh1/quectool-fork-release/main/deploy.sh -o deploy.sh
chmod +x deploy.sh
./deploy.sh
```

<details>
<summary>Klik untuk melihat cara instalasi manual (tanpa script deploy)</summary>

Unduh file `.tar.gz` dari halaman [Releases](https://github.com/fa0xh1/quectool-fork-release/releases), lalu jalankan:
```bash
adb push quectool-v2.0.0-armv7.tar.gz /tmp/q.tar.gz
adb shell "set -e; cd /tmp && rm -rf q && mkdir q && cd q && tar xzf ../q.tar.gz && sh install.sh"
```

</details>

- **Akses WebUI:** `https://<IP-Modem>` (contoh: `https://192.168.225.1`)
- **Login Default:** Username `admin` | Password `quectool` *(segera ganti di menu Account setelah login)*.

---

### c. QManager (Direkomendasikan)

Repositori: **[dr-dolomite/QManager-RM520N](https://github.com/dr-dolomite/QManager-RM520N)**

> [!NOTE]
> QManager adalah penerus resmi SimpleAdmin dan dapat diinstal secara mandiri (*standalone*) tanpa perlu menginstal SimpleAdmin/RGMII Toolkit terlebih dahulu. Mendukung RG501Q-EU (SDX55) pada tingkat komunitas.

1. Masuk ke shell modem via ADB (`adb shell`) atau SSH, lalu jalankan:
   ```sh
   curl -fsSL -o /tmp/qmanager-installer.sh https://github.com/dr-dolomite/QManager-RM520N/raw/refs/heads/main/qmanager-installer.sh && bash /tmp/qmanager-installer.sh
   ```
2. Jika modem Anda belum memiliki `curl` (umum terjadi pada firmware seri x5x/x6x seperti RG501Q-EU/RM502/RM520):
   - **Menggunakan `wget`:**
     ```sh
     wget -O /tmp/qmanager-installer.sh https://github.com/dr-dolomite/QManager-RM520N/raw/refs/heads/main/qmanager-installer.sh && bash /tmp/qmanager-installer.sh
     ```
   - **Atau push dari Windows PowerShell via ADB:**
     ```powershell
     curl -fsSL -o qmanager-installer.sh https://github.com/dr-dolomite/QManager-RM520N/raw/refs/heads/main/qmanager-installer.sh
     adb push .\qmanager-installer.sh /tmp/
     adb shell bash /tmp/qmanager-installer.sh
     ```
3. Ikuti proses instalasi interaktif hingga selesai (Entware, `lighttpd`, dan layanan `systemd` akan otomatis dikonfigurasi, lalu modem akan reboot).
4. **Akses WebUI:** Buka browser dan kunjungi `https://192.168.225.1/` (atau IP gateway modem Anda), lalu ikuti wizard pengaturan awal untuk membuat password.

---

## 🛠️ 6. Cheat Sheet AT Command & Troubleshooting

### 6.1 Jika `wget` Belum Terinstal (RG501Q-EU)

Beberapa firmware modem Quectel (seperti RG501Q-EU) tidak menyertakan `wget` secara bawaan. Anda dapat menginstalnya langsung dari shell modem (SSH / ADB) menggunakan repositori **[ikhsanh/wget-rg501q](https://github.com/ikhsanh/wget-rg501q)**:

```sh
curl -fsSL https://raw.githubusercontent.com/ikhsanh/wget-rg501q/main/install_wget.sh | bash
```

Verifikasi hasil instalasi:
```sh
wget --version
```

---

### 6.2 Fix TTL Permanen (`TTL=64` / `HL=64`)

Untuk mengunci nilai TTL/Hop Limit paket keluar menjadi `64` secara permanen pada interface `rmnet+` (agar tethering/router tidak terdeteksi atau terbatasi kuota khusus oleh operator), gunakan skrip & systemd service dari **[ikhsanh/fixttl](https://github.com/ikhsanh/fixttl)**:

**Menggunakan `curl`:**
```sh
curl -fsSL https://raw.githubusercontent.com/ikhsanh/fixttl/main/install.sh | sh
```

**Menggunakan `wget`:**
```sh
wget -qO- https://raw.githubusercontent.com/ikhsanh/fixttl/main/install.sh | sh
```

Verifikasi status service & rule `iptables`:
```sh
systemctl status ttl-override.service
iptables -t mangle -L POSTROUTING -v -n
```

---

### 6.3 Daftar Lengkap AT Command Quectel 5G

<details>
<summary>Klik untuk membuka daftar lengkap AT Command (IMEI, Lock PCI, Band Lock, Sinyal, Reset)</summary>

#### 1️⃣ Informasi Perangkat & Suhu
| Perintah AT | Fungsi |
| :--- | :--- |
| `ATI` | Menampilkan model modem dan informasi dasar |
| `AT+QGMR` | Mengecek versi firmware modem saat ini |
| `AT+QTEMP` | Mengecek suhu sensor internal modem (°C) |

#### 2️⃣ Cek & Ganti IMEI
| Perintah AT | Fungsi |
| :--- | :--- |
| `AT+EGMR=0,7` | Membaca IMEI yang aktif saat ini |
| `AT+EGMR=1,7,"<IMEI_15_DIGIT>"` | Mengganti IMEI modem (lanjutkan `AT+CFUN=1,1` agar tersimpan) |

> [!NOTE]
> Gunakan fitur ubah IMEI secara bijak dan patuhi regulasi telekomunikasi yang berlaku di wilayah Anda.

#### 3️⃣ Cek SIM, Sinyal, Carrier Aggregation (CA) & IP
| Perintah AT | Fungsi |
| :--- | :--- |
| `AT+QSIMSTAT?` | Mengecek deteksi kartu SIM (`0,1` = terdeteksi, `0,0` = tidak terdeteksi) |
| `AT+QUIMSLOT?` | Mengecek slot SIM yang sedang aktif |
| `AT+QUIMSLOT=1` | Pindah ke slot SIM 1 (ubah ke `2` untuk slot SIM 2) |
| `AT+QENG="servingcell"` | Melihat info sel utama, EARFCN, PCI, RSRP/RSRQ/SINR (`NOCONN` normal, `LIMSERV` biasanya APN salah) |
| `AT+QENG="neighbourcell"` | Memindai sel tetangga di sekitar untuk referensi Lock PCI |
| `AT+QCAINFO` | Melihat detail Carrier Aggregation (CA) yang sedang aktif |
| `AT+QRSRP` | Melihat nilai RSRP per port antena (4x4 MIMO) |
| `AT+QMAP="WWAN"` | Mengecek status IP WAN yang didapat dari operator |
| `AT+CGPADDR` | Menampilkan alamat IP aktif pada PDP context |

#### 4️⃣ Lock Mode Jaringan & Band (LTE / 5G NR)
| Perintah AT | Fungsi |
| :--- | :--- |
| `AT+QNWPREFCFG="mode_pref"` | Mengecek mode jaringan aktif saat ini |
| `AT+QNWPREFCFG="mode_pref",LTE` | Mengunci jaringan ke **4G LTE saja** |
| `AT+QNWPREFCFG="mode_pref",NR5G` | Mengunci jaringan ke **5G SA saja** |
| `AT+QNWPREFCFG="mode_pref",LTE:NR5G` | Mengizinkan **4G LTE + 5G** (Auto / NSA) |
| `AT+QNWPREFCFG="lte_band"` | Mengecek band LTE yang aktif |
| `AT+QNWPREFCFG="lte_band",1:3:40` | Mengunci band LTE tertentu (contoh: B1, B3, B40) |
| `AT+QNWPREFCFG="nsa_nr5g_band"` | Mengecek band 5G NSA yang aktif |
| `AT+QNWPREFCFG="nr5g_band",78` | Mengunci band 5G SA/NR tertentu (contoh: n78) |

#### 5️⃣ Lock PCI / Cell Lock (4G LTE & 5G SA)
Sebelum melakukan lock, jalankan `AT+QENG="servingcell"` atau `AT+QENG="neighbourcell"` untuk mendapatkan nilai **EARFCN/FREQ** dan **PCI**.

| Perintah AT | Fungsi |
| :--- | :--- |
| `AT+QNWLOCK="common/4g"` | Mengecek status lock sel 4G (`0` = tidak dikunci) |
| `AT+QNWLOCK="common/4g",1,<EARFCN>,<PCI>` | Mengunci sel 4G tertentu (contoh: `AT+QNWLOCK="common/4g",1,1474,251`) |
| `AT+QNWLOCK="common/4g",0` | Membuka kunci (unlock) sel 4G |
| `AT+QNWLOCK="common/5g"` | Mengecek status lock sel 5G SA (`0` = tidak dikunci) |
| `AT+QNWLOCK="common/5g",1,<FREQ>,<PCI>,<SCS>,<BAND>` | Mengunci sel 5G SA (contoh: `AT+QNWLOCK="common/5g",1,634000,546,30,78`) |
| `AT+QNWLOCK="common/5g",0` | Membuka kunci (unlock) sel 5G SA |

#### 6️⃣ APN, Profil MBN & Reboot / Reset
| Perintah AT | Fungsi |
| :--- | :--- |
| `AT+CGDCONT?` | Menampilkan daftar APN pada PDP context |
| `AT+CGDCONT=1,"IPV4V6","nama_apn"` | Mengatur APN pada PDP context 1 |
| `AT+QMAPWAC=1` | Mengaktifkan auto-connect WAN untuk mode Ethernet/RGMII |
| `AT+QMBNCFG="AutoSel",0` | Mematikan pemilihan profil MBN otomatis (mencegah APN tertimpa) |
| `AT+QMBNCFG="list"` | Melihat daftar profil MBN yang tersedia |
| `AT+QMBNCFG="deactivate"` | Menonaktifkan profil MBN yang sedang aktif |
| `AT+CFUN=0` / `AT+CFUN=1` | Mematikan / menyalakan radio seluler tanpa reboot penuh |
| `AT+CFUN=1,1` | Melakukan reboot penuh pada modem |
| `AT+QCFG="resetfactory"` | Reset pabrik konfigurasi modem (otomatis reboot setelah `OK`) |

</details>

---

## 🙏 7. Kredit & Sumber Referensi

Tutorial ini disusun dan dirangkum dari berbagai sumber komunitas, termasuk repositori GitHub berikut:

- **[4IceG/RM520N-EU](https://github.com/4IceG/RM520N-EU)** — Referensi panduan flashing firmware Windows (QFlash), Linux/OpenWrt (QFirehose), serta dokumentasi gambar.
- **[iamromulan/cellular-modem-wiki](https://github.com/iamromulan/cellular-modem-wiki)** — Referensi panduan *Direct M.2 Modem to Ethernet*, unlock ADB, dan konfigurasi awal SDXPRAIRIE/SDXLEMUR.
- **[iamromulan/quectel-rgmii-toolkit](https://github.com/iamromulan/quectel-rgmii-toolkit/tree/development-SDXLEMUR)** — Pengembang *RGMII Toolkit* & *SimpleAdmin*.
- **[fa0xh1/quectool-fork-release](https://github.com/fa0xh1/quectool-fork-release)** — Pengembang *quectool-fork* (fork dari [snowzach/quectool](https://github.com/snowzach/quectool)).
- **[dr-dolomite/QManager-RM520N](https://github.com/dr-dolomite/QManager-RM520N)** — Pengembang *QManager*.
- **[carp4/qadbkey-unlock](https://github.com/carp4/qadbkey-unlock)** — Skrip generator kunci unlock ADB Quectel.

---
<div align="center">
  <sub>Disusun untuk mempermudah pengguna modem 5G Quectel di Indonesia & komunitas global. ⭐ Jangan lupa beri bintang jika tutorial ini membantu!</sub>
</div>
