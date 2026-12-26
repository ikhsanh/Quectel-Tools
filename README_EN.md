<div align="center">

# 📡 Quectel 5G Modem Complete Guide
### Firmware Flashing, Direct M.2 to Ethernet (RGMII), ADB Unlock & WebUI Installation

[![Indonesia](https://img.shields.io/badge/Bahasa-Indonesia-red?style=for-the-badge)](README.md)
[![English](https://img.shields.io/badge/Language-English-blue?style=for-the-badge)](README_EN.md)

![Quectel](https://img.shields.io/badge/Modem-Quectel_5G_(RG501Q--EU_%2F_RM520N_%2F_SDX55_%2F_SDX62)-0078D4?style=flat-square)
![Platform](https://img.shields.io/badge/OS-Windows_%7C_Linux_(OpenWrt)-success?style=flat-square)
![License](https://img.shields.io/badge/Guide-Community_Compilation-orange?style=flat-square)

**A complete step-by-step guide for Quectel 5G modems (RG501Q-EU, RM50xQ, RM520N, and other SDX55/SDX62-based modules).**

</div>

---

> [!WARNING]
> **Disclaimer:** Flashing firmware and modifying modem configurations (especially `AT+QCFG="usbcfg"`) carry inherent risks if done incorrectly. Ensure a stable power supply, never disconnect USB or power during flashing, and follow every step carefully. You proceed at your own risk.

---

## 📑 Table of Contents

1. [Prerequisites (Tools & Drivers)](#-1-prerequisites-tools--drivers)
2. [Modem Firmware List & Changelog](#-2-modem-firmware-list--changelog)
3. [Firmware Update Instructions](#-3-firmware-update-instructions)
   - [Windows Method (QFlash)](#method-1-windows-qflash)
   - [Linux / OpenWrt Method (QFirehose)](#method-2-linux--openwrt-qfirehose)
4. [Direct Modem to Ethernet Guide (RGMII)](#-4-direct-modem-to-ethernet-guide-rgmii)
   - [Basic Initial Setup (via PuTTY)](#41-basic-initial-setup-via-putty)
   - [Getting the Ethernet Port Working (RGMII / PHY Mode)](#42-getting-the-ethernet-port-working-rgmii--phy-mode)
   - [Unlocking ADB](#43-unlocking-adb)
   - [Using ADB & Fastboot (Platform Tools)](#44-using-adb--fastboot-platform-tools)
5. [WebUI Installation](#-5-webui-installation)
   - [Quick WebUI Comparison](#quick-webui-comparison)
   - [a. SimpleAdmin](#a-simpleadmin)
   - [b. quectool-fork](#b-quectool-fork)
   - [c. QManager (Recommended)](#c-qmanager-recommended)
6. [AT Commands Cheat Sheet & Troubleshooting](#-6-at-commands-cheat-sheet--troubleshooting)
7. [Credits & References](#-7-credits--references)

---

## 🧰 1. Prerequisites (Tools & Drivers)

Before starting, download and prepare the following tools on your Windows PC:

| No | Tool Name | Purpose | Download Link |
| :--- | :--- | :--- | :--- |
| 1 | **Quectel Windows USB Driver ECM V1.0** | USB drivers for COM ports (DM Port, AT Port) & ECM interface on Windows | [Download (MediaFire)](https://www.mediafire.com/file/jqti5rifopnjlhx/Quectel_Windows_USB_DriverQ_ECM_V1.0_EN.zip/file) |
| 2 | **QFlash V6.9** | Official Quectel tool for flashing firmware on Windows | [Download (MediaFire)](https://www.mediafire.com/file/8vfvnofp4615385/QFlash_V6.9.7z/file) |
| 3 | **Android SDK Platform Tools** | Provides `adb` and `fastboot` for modem shell access & WebUI deployment | [Download (Android Developer)](https://developer.android.com/tools/releases/platform-tools?hl=id) |
| 4 | **PuTTY** | Serial terminal for sending AT commands to the modem | [Download (putty.org)](https://putty.org/index.html) |

> [!TIP]
> - Extract **QFlash** to a short directory path (e.g., `C:\QFlash\`) to avoid errors caused by excessively long folder paths.
> - Extract **Platform Tools** to an easy-to-reach folder (e.g., `C:\platform-tools\`).
> - Use a **USB to M.2 B-Key adapter** with supplemental power if available, as USB power alone can be insufficient under heavy load or during flashing.

---

## 📦 2. Modem Firmware List & Changelog

### a. Quectel RG501Q-EU (SDX55)

| Firmware Version | Baseline | Notes & Expected Changes (Changelog) | Download Link |
| :--- | :--- | :--- | :--- |
| `RG501QEUAAR12A11M4G_04.201.04.201` | **R12A11** | • Initial R12A11 baseline release.<br>• Core 5G NSA/SA & LTE stability.<br>• Standard signal metrics reporting & initial carrier/MBN profiles. | [Download (MediaFire)](https://www.mediafire.com/file/s89uj5z8sg9xtet/RG501QEUAAR12A11M4G_04.201.04.201.zip/file) |
| `RG501QEUAAR12A11M4G_04.301.04.301` | **R12A11** | • Maintenance update on the R12A11 branch.<br>• Improved 5G NSA connection stability (reduces premature fallback to LTE on bands like n78/n28).<br>• Improved signal metric reporting (SINR/RSSI) & updated operator MBN profiles. | [Download (MediaFire)](https://www.mediafire.com/file/ccsey5nsauby8a5/RG501QEUAAR12A11M4G_04.301.04.301.zip/file) |
| `RG501QEUAAR13A01M4G_04.200.04.200` | **R13A01** | • Upgrade to the newer **R13A01** major baseline.<br>• Enhanced 5G NSA/SA connection management & handovers.<br>• Baseband security patches (such as 5Ghoul mitigations) and updated carrier/CA compatibility. | [Download (MediaFire)](https://www.mediafire.com/file/fkib2g02x29ymik/RG501QEUAAR13A01M4G_04.200.04.200.zip/file) |

### b. Quectel RM520N-EU (SDX62 / SDXLEMUR)

| Firmware Version | Baseline | Notes & Details | Download Link |
| :--- | :--- | :--- | :--- |
| `RM520NEUDAR03A09M4G_A0.300.A0.300` | **R03** | • Latest **R03** main baseline (recommended).<br>• Cannot be downgraded to versions released before `RM520NEUDAR03A02M4G_01.200.01.200`. | [Download (MediaFire)](https://www.mediafire.com/file/liqczoj4ukmhvkf/RM520NEUDAR03A09M4G_A0.300.A0.300.zip.zip/file) |

### c. Quectel RG520N-EU

| Firmware Version | Baseline | Notes & Details | Download Link |
| :--- | :--- | :--- | :--- |
| `RG520NEUDCR01A09M4G_01.200.01.200` | **R01** | • **R01** baseline firmware branch. | [Download (MediaFire)](https://www.mediafire.com/file/fni5az5e4dliqk4/RG520NEUDCR01A09M4G_01.200.01.200.zip/file) |
| `RG520NEUDCR03A06M4G_A0.300.A0.300` | **R03** | • Newer **R03** baseline update. | [Download (MediaFire)](https://www.mediafire.com/file/12bue8wu6j2zip4/RG520NEUDCR03A06M4G_A0.300.A0.300.zip/file) |

> [!NOTE]
> **About Official Changelogs:** Quectel does not publish granular per-build release notes publicly (they are typically distributed privately via Quectel Technical Support or OEM router vendors such as Teltonika). The summaries above reflect the version progression and community-tracked improvements for Quectel modules.

---

## 🔥 3. Firmware Update Instructions

### Method 1: Windows (QFlash)

1. **Install Drivers:** Install the Quectel USB drivers (**Quectel_Windows_USB_DriverQ_ECM_V1.0_EN.zip** or compatible NDIS/MBIM drivers) on your system.
2. **Connect Modem:** Connect the modem to your PC using a USB to M.2 B-Key adapter (attach supplemental power if required).
3. **Verify COM Ports:** Open **Device Manager** and check under **Ports (COM & LPT)** to ensure the modem COM ports are visible. *(Restart your computer if the COM ports do not appear).*

   ![Device Manager COM Ports](https://github.com/4IceG/Personal_data/blob/master/5G/fwinst/comportz.png?raw=true)

   > Note down the **COM Port** number labeled **"DM Port"**.

4. **Launch QFlash:** Open **QFlash V6.9** (avoid long folder paths). Select the **COM Port** (DM Port) noted earlier and set the appropriate **Baud Rate**.

   ![QFlash Select COM Port](https://github.com/4IceG/Personal_data/blob/master/5G/fwinst/qfa.png?raw=true)

5. **Load Firmware Files:** Extract the firmware `.zip` archive first, then click **Load FW Files** in QFlash.

   ![QFlash Load Files](https://github.com/4IceG/Personal_data/blob/master/5G/fwinst/qfb.png?raw=true)

   In the file dialog, navigate to the `\update\firehose` subfolder inside your extracted firmware directory, select **`partition_complete_p4K_b256K.mbn`**, and click **Open**.

   ![QFlash Select MBN](https://github.com/4IceG/Personal_data/blob/master/5G/fwinst/qf2.png?raw=true)

6. **Start Flashing:** Click **Start** to begin flashing the firmware and wait until it completes (*PASS*). Do not disconnect power or USB during this process.

   ![QFlash Start Flashing](https://github.com/4IceG/Personal_data/blob/master/5G/fwinst/qf3.png?raw=true)

7. **Verify:** After the modem reboots, open PuTTY and send `AT+QGMR` to confirm the new firmware version.

---

### Method 2: Linux / OpenWrt (QFirehose)

If the modem is installed in an OpenWrt router or Linux host:

1. **Install `qfirehose`:** Open an SSH/console session on the router and run:
   ```bash
   opkg update
   opkg install qfirehose
   ```
2. **Transfer Firmware:** Extract the firmware archive on your PC and copy the extracted folder to `/tmp/` on the router using **WinSCP** or `scp`.
3. **Run Flash Command:** Execute `qfirehose` pointing to the firmware directory in `/tmp`:
   ```bash
   /usr/bin/qfirehose -f /tmp/FIRMWARE_FOLDER_NAME
   ```
   *(Example: `/usr/bin/qfirehose -f /tmp/RG501QEUAAR13A01M4G_04.200.04.200`)*

---

## 🌐 4. Direct Modem to Ethernet Guide (RGMII)

This guide configures the modem into **PCIe Root Complex / RGMII** mode so it can drive an onboard PCIe Ethernet chipset (such as **RTL8125** on M.2-to-RJ45 enclosures) and deliver cellular internet directly over Ethernet to your router or PC.

### 4.1 Basic Initial Setup (via PuTTY)

> [!IMPORTANT]
> Use **PuTTY** to send AT commands (no need to use QuecDeploy). Ensure supplemental power is connected if your adapter supports it, as USB alone is often not enough under load.

1. Open **Device Manager** → **Ports (COM & LPT)** and note the COM port number for **Quectel USB AT Port** (not DM Port).
2. Open **PuTTY**.
3. Under **Connection type**, select **Serial**.
4. Enter the COM port in **Serial line** (e.g., `COM5`) and set **Speed** to `115200`.
5. Click **Open** to start the serial session.
6. Type `AT` and press **Enter**. If the modem replies with `OK`, the connection is working.
   > **Tip:** If your typing is invisible in PuTTY, type `ATE1` and press Enter to enable local echo.

---

### 4.2 Getting the Ethernet Port Working (RGMII / PHY Mode)

#### Step 1: Factory Reset the Modem (Required after Firmware Flash)
Before sending any other configuration commands, run the following factory reset command in **PuTTY**:

```at
AT+QCFG="resetfactory"
```

> [!IMPORTANT]
> **Why perform a factory reset?** This ensures the modem's configuration is completely clean and properly reset after flashing firmware. Once the modem replies with **`OK`**, it will **automatically reboot**. Wait for the modem to finish rebooting (reopen PuTTY if the COM port disconnects), and then proceed to the next AT commands below.

#### Step 2: Configure Ethernet (RGMII / PHY Mode)
After the modem finishes rebooting, send the following AT commands in order to enable Ethernet mode (example for **RTL8125**) and auto-connect WAN:

```at
AT+QCFG="data_interface",0,0
AT+QETH="eth_driver","r8125",1
AT+QCFG="pcie/mode",1
AT+QCFG="usbnet",1
AT+QMAPWAC=1
AT+CFUN=1,1
```

> [!NOTE]
> - `AT+QMAPWAC=1` enables **Auto Connect** so the modem automatically brings up the WAN data connection on boot.
> - `AT+CFUN=1,1` reboots the modem to apply all changes.

**Basic APN Setup (if cellular data is not up yet):**
Once the modem finishes rebooting, open PuTTY and set your carrier's APN:
```at
AT+CGDCONT=1,"IPV4V6","your_apn_here"
AT+CFUN=1,1
```

---

### 4.3 Unlocking ADB

By default, **ADB over USB** is locked on Quectel modems. You only need to perform this unlock **once**, as it persists across firmware flashes.

1. **Query Lock Code:** Send the following command in PuTTY:
   ```at
   AT+QADBKEY?
   ```
   The modem will respond with a lock code, for example:
   ```text
   +QADBKEY: 12345678
   OK
   ```

2. **Generate Unlock Key:**
   Open **[The Python ADB Unlock Key Generator (OneCompiler)](https://onecompiler.com/python/3znepjcsq)** *(powered by [carp4/qadbkey-unlock](https://github.com/carp4/qadbkey-unlock))*.
   Replace `12345678` in the script with the lock code returned by `AT+QADBKEY?`, then click **Run** to generate your **Unlock Key**.

3. **Apply the Unlock Key:**
   ```at
   AT+QADBKEY="YOUR_GENERATED_UNLOCK_KEY"
   ```

4. **Enable ADB in USB Configuration:**
   First, query your modem's current USB configuration:
   ```at
   AT+QCFG="usbcfg"
   ```
   The modem will reply with something like:
   ```text
   +QCFG: "usbcfg",0x2C7C,0x0801,1,1,1,1,1,0,0
   ```
   Change the **second-to-last `0` to `1`** and send the updated string:
   ```at
   AT+QCFG="usbcfg",0x2C7C,0x0801,1,1,1,1,1,1,0
   ```

   > [!CAUTION]
   > **DO NOT blindly copy/paste the VID/PID (`0x2C7C,0x0801`) from the example above!** Use the exact VID/PID and `1` flags returned by your own modem, changing only the second-to-last `0` to `1`. Incorrect `usbcfg` values can render your modem's USB ports inaccessible.

5. **Reboot Modem:**
   ```at
   AT+CFUN=1,1
   ```

---

### 4.4 Using ADB & Fastboot (Platform Tools)

Now we will use the **Android SDK Platform Tools** downloaded during preparation.

1. Extract `platform-tools-latest-windows.zip` (e.g., to `C:\platform-tools`).
2. Open that folder, right-click an empty area, and choose **Open in Terminal** (or open **Command Prompt / PowerShell** and run `cd C:\platform-tools`).
3. **Verify ADB detects your modem:**
   ```powershell
   .\adb.exe devices
   ```
   *(On Linux/macOS or if added to `PATH`, simply run `adb devices`)*. Confirm your device ID appears with status `device`.
4. **Verify internet connectivity inside the modem shell:**
   ```powershell
   .\adb.exe shell ping 8.8.8.8
   ```
   Press **`Ctrl + C`** to stop once you see replies. If it fails, verify SIM detection, APN settings, and that `AT+QMAPWAC=1` was applied.
5. **Enter the modem's internal Linux shell:**
   ```powershell
   .\adb.exe shell
   ```
6. *(Optional - Fastboot)* If you ever need to check the device in bootloader/fastboot mode using Platform Tools:
   ```powershell
   .\fastboot.exe devices
   ```

---

## 🖥️ 5. WebUI Installation

Choose **one** of the WebUIs below based on your preference. Ensure your modem has internet access and is reachable via `adb`.

### Quick WebUI Comparison

| WebUI | Tech Stack | Status | Key Highlights |
| :--- | :--- | :--- | :--- |
| **SimpleAdmin** | Shell + Lighttpd | Legacy (Discontinued) | Lightweight, simple, classic RGMII Toolkit experience |
| **quectool-fork** | Go + React (Single Binary) | Active | Ultra-lightweight, no Entware required, real-time signal history chart + 4x4 MIMO |
| **QManager** | Next.js + Rust AT Broker (`qmanager_atd`) | Active **(Recommended)** | Official successor to SimpleAdmin, most feature-rich (Band/Tower Lock, Watchdog, Tailscale, OTA Updates) |

---

### a. SimpleAdmin

Repository: **[iamromulan/quectel-rgmii-toolkit (branch development-SDXLEMUR)](https://github.com/iamromulan/quectel-rgmii-toolkit/tree/development-SDXLEMUR)**

1. Open an ADB shell to the modem:
   ```bash
   adb shell
   ```
2. Download and run the toolkit installer:
   ```bash
   cd /tmp && wget -O RMxxx_rgmii_toolkit.sh https://raw.githubusercontent.com/iamromulan/quectel-rgmii-toolkit/development-SDXLEMUR/RMxxx_rgmii_toolkit.sh && chmod +x RMxxx_rgmii_toolkit.sh && ./RMxxx_rgmii_toolkit.sh && cd /
   ```
3. From the **RGMII Toolkit** menu, select the option to **Install SimpleAdmin**.
4. Set the **SimpleAdmin WebUI password** and **root password** when prompted.
5. Open a browser and navigate to `https://192.168.225.1/` *(accept the self-signed SSL certificate warning)*.

---

### b. quectool-fork

Repository: **[fa0xh1/quectool-fork-release](https://github.com/fa0xh1/quectool-fork-release)**

Make sure `adb` is connected to the modem (`adb devices`).

**Windows (PowerShell):**
```powershell
Invoke-WebRequest https://raw.githubusercontent.com/fa0xh1/quectool-fork-release/main/deploy.ps1 -OutFile deploy.ps1
.\deploy.ps1
```

**Linux / macOS / WSL / Git Bash:**
```bash
curl -L https://raw.githubusercontent.com/fa0xh1/quectool-fork-release/main/deploy.sh -o deploy.sh
chmod +x deploy.sh
./deploy.sh
```

<details>
<summary>Click for manual installation (without deploy script)</summary>

Download the `.tar.gz` from [Releases](https://github.com/fa0xh1/quectool-fork-release/releases), then run:
```bash
adb push quectool-v2.0.0-armv7.tar.gz /tmp/q.tar.gz
adb shell "set -e; cd /tmp && rm -rf q && mkdir q && cd q && tar xzf ../q.tar.gz && sh install.sh"
```

</details>

- **WebUI URL:** `https://<modem-ip>` (e.g., `https://192.168.225.1`)
- **Default Credentials:** Username `admin` | Password `quectool` *(change it under Account settings after logging in)*.

---

### c. QManager (Recommended)

Repository: **[dr-dolomite/QManager-RM520N](https://github.com/dr-dolomite/QManager-RM520N)**

> [!NOTE]
> QManager is the official successor to SimpleAdmin and installs standalone without requiring SimpleAdmin or the RGMII Toolkit. It also supports the RG501Q-EU (SDX55) at the community tier.

1. Open an ADB shell (`adb shell`) or SSH session to the modem and run:
   ```sh
   curl -fsSL -o /tmp/qmanager-installer.sh https://github.com/dr-dolomite/QManager-RM520N/raw/refs/heads/main/qmanager-installer.sh && bash /tmp/qmanager-installer.sh
   ```
2. If `curl` is not pre-installed on your modem (common on x5x/x6x firmwares such as RG501Q-EU/RM502/RM520):
   - **Using `wget`:**
     ```sh
     wget -O /tmp/qmanager-installer.sh https://github.com/dr-dolomite/QManager-RM520N/raw/refs/heads/main/qmanager-installer.sh && bash /tmp/qmanager-installer.sh
     ```
   - **Or push from Windows PowerShell via ADB:**
     ```powershell
     curl -fsSL -o qmanager-installer.sh https://github.com/dr-dolomite/QManager-RM520N/raw/refs/heads/main/qmanager-installer.sh
     adb push .\qmanager-installer.sh /tmp/
     adb shell bash /tmp/qmanager-installer.sh
     ```
3. Follow the interactive installer prompts (Entware, `lighttpd`, and `systemd` services will be configured automatically, followed by a reboot).
4. **WebUI URL:** Open your browser and go to `https://192.168.225.1/` (or your modem's gateway IP), then complete the initial setup wizard to set your password.

---

## 🛠️ 6. AT Commands Cheat Sheet & Troubleshooting

### 6.1 If `wget` is Not Installed (RG501Q-EU)

Some Quectel modem firmwares (such as RG501Q-EU) do not include `wget` by default. You can install it directly from the modem shell (SSH / ADB) using **[ikhsanh/wget-rg501q](https://github.com/ikhsanh/wget-rg501q)**:

```sh
curl -fsSL https://raw.githubusercontent.com/ikhsanh/wget-rg501q/main/install_wget.sh | bash
```

Verify installation:
```sh
wget --version
```

---

### 6.2 Permanent TTL Fix (`TTL=64` / `HL=64`)

To permanently lock outgoing packet TTL/Hop Limit to `64` on the `rmnet+` interface via `iptables` and a `systemd` service, use **[ikhsanh/fixttl](https://github.com/ikhsanh/fixttl)**:

**Using `curl`:**
```sh
curl -fsSL https://raw.githubusercontent.com/ikhsanh/fixttl/main/install.sh | sh
```

**Using `wget`:**
```sh
wget -qO- https://raw.githubusercontent.com/ikhsanh/fixttl/main/install.sh | sh
```

Verify service status and `iptables` rules:
```sh
systemctl status ttl-override.service
iptables -t mangle -L POSTROUTING -v -n
```

---

### 6.3 Complete Quectel 5G AT Commands List

<details>
<summary>Click to expand the full AT Commands reference (IMEI, PCI Lock, Band Lock, Signal, Reset)</summary>

#### 1️⃣ Device Info & Temperature
| AT Command | Description |
| :--- | :--- |
| `ATI` | Display modem model and basic information |
| `AT+QGMR` | Check current modem firmware version |
| `AT+QTEMP` | Check internal modem temperature sensors (°C) |

#### 2️⃣ Query & Change IMEI
| AT Command | Description |
| :--- | :--- |
| `AT+EGMR=0,7` | Read currently configured IMEI |
| `AT+EGMR=1,7,"<15_DIGIT_IMEI>"` | Write/change modem IMEI (follow with `AT+CFUN=1,1` to apply) |

> [!NOTE]
> Use IMEI modification responsibly and comply with local telecommunications regulations in your jurisdiction.

#### 3️⃣ SIM, Signal, Carrier Aggregation (CA) & IP Status
| AT Command | Description |
| :--- | :--- |
| `AT+QSIMSTAT?` | Check SIM card detection (`0,1` = detected, `0,0` = not detected) |
| `AT+QUIMSLOT?` | Check active SIM slot |
| `AT+QUIMSLOT=1` | Switch to SIM slot 1 (use `2` for slot 2) |
| `AT+QENG="servingcell"` | Show serving cell info, EARFCN, PCI, RSRP/RSRQ/SINR (`NOCONN` is normal, `LIMSERV` usually means wrong APN) |
| `AT+QENG="neighbourcell"` | Scan neighboring cells for PCI locking reference |
| `AT+QCAINFO` | Show active Carrier Aggregation (CA) details |
| `AT+QRSRP` | Show per-antenna RSRP values (4x4 MIMO) |
| `AT+QMAP="WWAN"` | Check WAN IP address assigned by the carrier |
| `AT+CGPADDR` | Show active IP address per PDP context |

#### 4️⃣ Network Mode & Band Locking (LTE / 5G NR)
| AT Command | Description |
| :--- | :--- |
| `AT+QNWPREFCFG="mode_pref"` | Query current network mode preference |
| `AT+QNWPREFCFG="mode_pref",LTE` | Lock to **4G LTE only** |
| `AT+QNWPREFCFG="mode_pref",NR5G` | Lock to **5G SA only** |
| `AT+QNWPREFCFG="mode_pref",LTE:NR5G` | Allow **4G LTE + 5G** (Auto / NSA) |
| `AT+QNWPREFCFG="lte_band"` | Query currently enabled LTE bands |
| `AT+QNWPREFCFG="lte_band",1:3:40` | Lock specific LTE bands (e.g., B1, B3, B40) |
| `AT+QNWPREFCFG="nsa_nr5g_band"` | Query currently enabled 5G NSA bands |
| `AT+QNWPREFCFG="nr5g_band",78` | Lock specific 5G SA/NR bands (e.g., n78) |

#### 5️⃣ PCI / Cell Locking (4G LTE & 5G SA)
First run `AT+QENG="servingcell"` or `AT+QENG="neighbourcell"` to find the target **EARFCN/FREQ** and **PCI**.

| AT Command | Description |
| :--- | :--- |
| `AT+QNWLOCK="common/4g"` | Query 4G cell lock status (`0` = unlocked) |
| `AT+QNWLOCK="common/4g",1,<EARFCN>,<PCI>` | Lock to a specific 4G cell (e.g., `AT+QNWLOCK="common/4g",1,1474,251`) |
| `AT+QNWLOCK="common/4g",0` | Unlock 4G cell lock |
| `AT+QNWLOCK="common/5g"` | Query 5G SA cell lock status (`0` = unlocked) |
| `AT+QNWLOCK="common/5g",1,<FREQ>,<PCI>,<SCS>,<BAND>` | Lock to a specific 5G SA cell (e.g., `AT+QNWLOCK="common/5g",1,634000,546,30,78`) |
| `AT+QNWLOCK="common/5g",0` | Unlock 5G SA cell lock |

#### 6️⃣ APN, MBN Profiles & Reboot / Reset
| AT Command | Description |
| :--- | :--- |
| `AT+CGDCONT?` | List configured APNs per PDP context |
| `AT+CGDCONT=1,"IPV4V6","apn_name"` | Set APN in PDP context 1 |
| `AT+QMAPWAC=1` | Enable WAN auto-connect for Ethernet/RGMII mode |
| `AT+QMBNCFG="AutoSel",0` | Disable automatic MBN profile selection (prevents APN override) |
| `AT+QMBNCFG="list"` | List available MBN profiles |
| `AT+QMBNCFG="deactivate"` | Deactivate the currently active MBN profile |
| `AT+CFUN=0` / `AT+CFUN=1` | Turn cellular radio off / on without a full reboot |
| `AT+CFUN=1,1` | Perform a full modem reboot |
| `AT+QCFG="resetfactory"` | Factory reset modem configuration (automatically reboots after `OK`) |

</details>

---

## 🙏 7. Credits & References

This tutorial was compiled and summarized from various community sources, including the GitHub repositories below:

- **[4IceG/RM520N-EU](https://github.com/4IceG/RM520N-EU)** — Reference for Windows (QFlash) & Linux/OpenWrt (QFirehose) firmware flashing instructions and screenshots.
- **[iamromulan/cellular-modem-wiki](https://github.com/iamromulan/cellular-modem-wiki)** — Reference for the Direct M.2 Modem to Ethernet guide, ADB unlock, and SDXPRAIRIE/SDXLEMUR setup.
- **[iamromulan/quectel-rgmii-toolkit](https://github.com/iamromulan/quectel-rgmii-toolkit/tree/development-SDXLEMUR)** — Developer of *RGMII Toolkit* & *SimpleAdmin*.
- **[fa0xh1/quectool-fork-release](https://github.com/fa0xh1/quectool-fork-release)** — Developer of *quectool-fork* (fork of [snowzach/quectool](https://github.com/snowzach/quectool)).
- **[dr-dolomite/QManager-RM520N](https://github.com/dr-dolomite/QManager-RM520N)** — Developer of *QManager*.
- **[carp4/qadbkey-unlock](https://github.com/carp4/qadbkey-unlock)** — Quectel ADB unlock key generator script.

---
<div align="center">
  <sub>Compiled to help the Quectel 5G modem community. ⭐ Feel free to star the repository if you found this guide helpful!</sub>
</div>
