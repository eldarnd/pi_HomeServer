# Home OpenMediaVault File Server (Raspberry Pi 4)

[🇺🇦 Українська версія (README.uk.md)](README.uk.md)

Documentation for a home NAS (Network Attached Storage) built on a **Raspberry Pi 4 Model B Rev 1.2 (4 GB)**, **OpenMediaVault (OMV)**, and two **4 TB Western Digital Red (`WD40EFAX-68JH4N1`)** hard drives connected via SATA-to-USB adapters.

> [!NOTE]
> **Project Status:** Hardware is assembled, OpenMediaVault is installed and reachable on the local network, and initial shared folder experiments have been started. Final disk formatting, backup automation, and service hardening are tracked in the [Configuration Checklist](#configuration-checklist).

---

## 1. Architecture Overview

```mermaid
flowchart LR
    Clients["Client Devices<br/>(PC / macOS / Mobile)"] <-->|"SMB/CIFS & Web UI<br/>192.168.2.x"| Router["Home Router<br/>(DHCP Reservation)"]
    Router <-->|"Gigabit Ethernet"| RPi["Raspberry Pi 4 Model B Rev 1.2<br/>4 GB RAM · OpenMediaVault<br/>IP: 192.168.2.116"]
    RPi <-->|"USB 3.0 + SATA Adapter<br/>(Case PSU 12V/5V)"| Disk1["HDD 1: WD40EFAX-68JH4N1<br/>4 TB WD Red (SMR)"]
    RPi <-->|"USB 3.0 + SATA Adapter<br/>(Case PSU 12V/5V)"| Disk2["HDD 2: WD40EFAX-68JH4N1<br/>4 TB WD Red (SMR)"]
```

---

## 2. Network & Access

| Parameter | Value / Notes |
| :--- | :--- |
| **Software** | OpenMediaVault (OMV) |
| **Web UI URL** | `http://192.168.2.116` |
| **Local IP Address** | `192.168.2.116` *(ensure DHCP static lease / reservation is configured on the router)* |
| **Credentials** | Stored securely in **Bitwarden** |

> [!CAUTION]
> **Security Rule:** Never commit passwords, SSH private keys, API tokens, or `.env` files to this repository. Keep all credentials exclusively in Bitwarden.

---

## 3. Hardware Specifications

### 3.1. Compute Node: Raspberry Pi 4 Model B (Rev 1.2)

| Component | Specification |
| :--- | :--- |
| **Board Model** | Raspberry Pi 4 Model B, **Revision 1.2** |
| **SoC / CPU** | Broadcom BCM2711, Quad-core ARM Cortex-A72 (ARMv8 64-bit) @ 1.5 GHz |
| **Memory (RAM)** | **4 GB** LPDDR4-3200 SDRAM |
| **Networking** | True Gigabit Ethernet (1000 Mbps); Dual-band 802.11ac Wi-Fi; Bluetooth 5.0 |
| **USB Ports** | 2 × USB 3.0 (5 Gbps — blue ports, recommended for HDDs) + 2 × USB 2.0 |
| **Power Input** | 5V DC via USB-C (minimum 3A / 15W) or PoE via optional HAT |
| **OS Storage** | microSD card slot |

**Why Rev 1.2 matters:** Revision 1.2 fixed the non-compliant shared CC pull-down resistor layout from Rev 1.1, meaning standard E-marked USB-C cables and modern USB-C power supplies work reliably without power negotiation issues.

---

### 3.2. Storage Drives: 2 × Western Digital Red (`WD40EFAX-68JH4N1`)

The identifier `EFAX-68JH4N1` corresponds to the **Western Digital WD Red (`WD40EFAX`)** NAS hard drive family.

| Specification | Value |
| :--- | :--- |
| **Quantity** | 2 drives (8 TB total raw capacity) |
| **Full Model** | `WD40EFAX-68JH4N1` |
| **Series** | Western Digital Red (NAS Hard Drive) |
| **Capacity** | 4 TB per drive |
| **Form Factor** | 3.5-inch |
| **Interface** | SATA 6 Gb/s (SATA III) |
| **Rotational Speed** | 5,400 RPM class |
| **Cache (Buffer)** | 256 MB |
| **Sustained Transfer Rate** | Up to ~150 MB/s (internal) |
| **Recording Technology** | **SMR** (Device-Managed Shingled Magnetic Recording) |
| **Firmware / Format** | NASware 3.0, Advanced Format (512e / 4096-byte physical sectors) |
| **Workload Rating** | Up to 180 TB/year |
| **Power Consumption (Typical)** | Active Read/Write: ~4.5 W · Idle: ~3.3 W · Standby/Sleep: ~0.4 W *(higher peak current during 12V motor spin-up)* |

---

### 3.3. SATA-to-USB Connection & Integrated Power Supply

- **Integrated Case PSU:** The server enclosure includes a built-in power supply with pre-routed internal power cables feeding the system and drives. Because both `WD40EFAX-68JH4N1` drives are **3.5-inch** HDDs requiring **12V + 5V** (which Raspberry Pi USB ports cannot supply on their own), powering them directly from the case's internal PSU solves the 12V power requirement cleanly.
- **USB 3.0 Ports:** Connect the SATA-to-USB adapter(s) to the **blue USB 3.0 ports** on the Raspberry Pi 4 for full throughput.
- **UASP Support:** Verify that the USB-SATA bridge chipset supports **UASP** (USB Attached SCSI Protocol) under Linux without S.M.A.R.T. or spin-down issues (`lsusb -t` should show `Driver=uas`).

---

## 4. Storage Design Considerations (SMR + USB)

Before finalizing the disk configuration in OpenMediaVault, keep two hardware constraints in mind:

1. **USB + Software RAID (`mdadm`):** OpenMediaVault intentionally blocks creating `mdadm` RAID arrays over USB-attached drives because brief USB bus resets or adapter hiccups can drop a drive and corrupt the array.
2. **SMR Recording (`WD40EFAX`):** Because these drives use **Device-Managed SMR**, heavy sustained random writes or RAID array rebuilds/resilvering can trigger severe write latency spikes and drive timeouts.

### Recommended Layout Options

| Option | Configuration | Usable Space | Pros & Cons |
| :--- | :--- | :--- | :--- |
| **Option A (Recommended)** | **2 independent `ext4` drives + scheduled `rsync`** (Disk 1 = Primary NAS data; Disk 2 = Mirror backup) | **4 TB** | Safe over USB, zero SMR rebuild issues, protects against both accidental deletion (with versioned/delayed sync) and single-drive failure. |
| **Option B** | **2 independent `ext4` drives** (or pooled via `openmediavault-mergerfs`) | **8 TB** | Maximum capacity, simple recovery (any Linux PC can read individual drives). No local redundancy — requires external backup. |

---

## 5. Configuration Checklist

Track setup progress directly in this document:

- [x] Assemble Raspberry Pi 4 Model B Rev 1.2 (4 GB) + 2 × `WD40EFAX-68JH4N1` in server case with integrated PSU and pre-routed power wiring
- [x] Install OpenMediaVault and verify Web UI access at `http://192.168.2.116`
- [x] Save Web UI credentials in Bitwarden
- [x] Initial experiments with Shared Folders / network shares
- [ ] Reserve `192.168.2.116` as a static DHCP lease in router settings
- [ ] Verify USB 3.0 UASP driver (`lsusb -t`) and drive recognition (`lsblk`)
- [ ] Install `omv-extras` and enable the **`openmediavault-flashmemory`** plugin *(protects the microSD card from excessive log/metric writes)*
- [ ] Wipe and format both drives with **`ext4`** and mount them in **Storage → File Systems**
- [ ] Configure drive power management (**APM / spindown** 30–60 min, or `hd-idle` if USB bridge ignores `hdparm`) and set S.M.A.R.T. power mode to `Standby`
- [ ] Create dedicated non-root user(s), configure **per-user GB quotas** (`ext4` quotas in OMV), Shared Folders, and **SMB/CIFS** shares (with optional Time Machine support)
- [ ] Enable **S.M.A.R.T.** monitoring and schedule periodic short/extended self-tests
- [ ] Configure scheduled **`rsync`** mirror job from Disk 1 to Disk 2 *(RAID 1-like redundancy safe for USB + SMR)*
- [ ] Set up secure remote access via **Tailscale** or **WireGuard** VPN *(no router port forwarding)*
- [ ] Set up convenient client access (macOS Finder, Windows, iPhone Files/Infuse/VLC)
- [ ] Set up automated iPhone gallery & file sync (**Immich** via `openmediavault-compose` with ML disabled/offloaded for 4 GB RAM, or **PhotoSync** over SMB; optionally **Syncthing** for folders)

---

## 6. Planned Features & Roadmap

Target configuration goals and implementation notes for this server:

1. **Drive Power Management & Sleep (`Spindown`):**
   - Configure **Storage → Disks → Edit** (APM + spindown timeout of **30–60 minutes**) to balance power savings against mechanical wear from frequent spin-ups.
   - If the SATA-to-USB bridge ignores `hdparm` commands, use **`hd-idle`** (SCSI `START STOP UNIT` commands).
   - Set S.M.A.R.T. checks to **`Standby`** power mode so monitoring does not wake sleeping drives.
2. **RAID 1-Like Redundancy (`ext4` + Scheduled `rsync`):**
   - Because OMV blocks `mdadm` RAID over USB and `WD40EFAX` drives use **SMR**, use two independent `ext4` drives with scheduled nightly **`rsync`** mirroring from Disk 1 to Disk 2 (Disk 2 stays spun down between syncs and avoids SMR rebuild hazards).
3. **Secure Remote Access:**
   - Use **Tailscale** (zero port forwarding, works behind CGNAT) or **WireGuard** VPN instead of exposing OMV Web UI or SMB ports to the internet.
4. **Users & Storage Quotas:**
   - Create separate user accounts in **Users → Users** and enforce per-user GiB/TiB limits via **Storage → File Systems → Quota** (natively supported on `ext4` for SMB access).
   - For containerized cloud apps (e.g., Immich/Nextcloud) that write files under one service account, manage per-user quotas inside the app's admin panel.
5. **Convenient Client Access (Laptop & Smartphone):**
   - **macOS:** Finder (`Cmd + K`) → `smb://192.168.2.116` (+ optional Time Machine backup target).
   - **Windows:** Map network drive `\\192.168.2.116`.
   - **iPhone:** Built-in **Files** app (`Connect to Server` → `smb://192.168.2.116`), plus **VLC** or **Infuse** for direct media streaming.
6. **Automated Photo & File Sync (iPhone Gallery):**
   - **Immich** (via Docker / `openmediavault-compose`) for a self-hosted Google Photos / iCloud-style timeline with background iOS sync and per-user quotas *(disable heavy local ML container or offload it to a PC to fit comfortably within 4 GB RAM)*;
   - Or **PhotoSync (iOS)** pushing directly to an SMB share on Wi-Fi without extra server containers;
   - Optionally **Syncthing** for cross-device folder synchronization.

---

## 7. Maintenance & Diagnostic Commands

Run via SSH on the Raspberry Pi when troubleshooting or verifying hardware state:

```bash
# Check connected drives, partitions, and mount points
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT,MODEL

# Verify USB 3.0 speed (5000M) and UASP driver (Driver=uas)
lsusb -t

# Check Raspberry Pi SoC temperature and throttling status
vcgencmd measure_temp
vcgencmd get_throttled   # 0x0 means no undervoltage or thermal throttling

# Inspect S.M.A.R.T. health for a drive (replace sdX with sda or sdb)
sudo smartctl -a /dev/sdX

# Check available disk space
df -h

# OpenMediaVault CLI rescue / network reconfiguration tool
sudo omv-firstaid
```

### Safe Shutdown
Always shut down OpenMediaVault cleanly via **Web UI → Power → Shutdown** (or `sudo poweroff` over SSH) before disconnecting power or unplugging the USB drives to prevent filesystem corruption.

### Remote Access Note
Do **not** forward OMV Web UI (port 80/443) or SMB (port 445) directly to the public internet on your router. If remote access outside the home LAN is needed later, use a VPN such as **WireGuard** or **Tailscale**.
