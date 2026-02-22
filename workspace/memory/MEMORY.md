# 🦞 PicoClaw Agent Memory
> Initialized: 2026-02-22 | Device: Meter-M260131D0001

---

## 🖥️ Device Identity

| Field            | Value                                      |
|------------------|--------------------------------------------|
| **Hostname**     | `Meter-M260131D0001`                       |
| **Hardware**     | NanoPi Duo2 (ARM Cortex-A7, armv7l)       |
| **OS**           | Avrio OS 3.1.9 (Yocto dunfell)            |
| **Kernel**       | Linux 5.10.99 (custom, built 2022-02-08)  |
| **Build**        | 20230502154224 by Nikhil Raut             |
| **Purpose**      | Polyphase Energy Monitor / Power Meter    |
| **Runtime**      | linux arm, Go go1.25.7                    |

---

## 🌐 Network Interfaces

| Interface  | Address            | Description                          |
|------------|--------------------|--------------------------------------|
| `lo`       | 127.0.0.1/8        | Loopback                             |
| `eth0`     | **172.31.0.10/24** | Wired LAN — ESP32 hardware link      |
| `wlan0`    | **192.168.0.108/24** | WiFi uplink (DHCP, GW 192.168.0.1) |
| `vpn-wg1`  | **10.10.2.67/32**  | WireGuard VPN (10.10.0.0/16 net)    |

**Default route:** via `wlan0` → 192.168.0.1  
**VPN route:** 10.10.0.0/16 via `vpn-wg1`  
**ESP32 subnet:** 172.31.0.0/24 via `eth0`

---

## ⚡ Hardware Data Acquisition

### ESP32 → NanoPi Duo2 Link
- ESP32 connects to NanoPi over **Ethernet (172.31.0.10)**
- **TCP raw server** listens at `172.31.0.10:5500`
  - Binary: `/etc/avrio-root-services/hw-tcp-service/tcp_raw_server.bin`
  - Service: `avrio.root.hw.tcp.service`
- Raw binary packets written to `/tmp/hw/raw/*.bin` (timestamped filenames, e.g. `1771778549387.bin`)
- Meta packets written to `/tmp/hw/meta/*.bin`
- ESP32 GPIO control pins (via `sunxi-pio`):
  - **PA15** — ESP32 enable
  - **PA16** — ESP32 reset
  - **PG11** — Status LED

### Meter Configuration (`/home/avriodev/raw-pipeline/settings.py`)
- **Sampling frequency:** 6000 Hz
- **Grid frequency:** 50 Hz
- **Samples per packet:** 2400 (= 0.4 seconds of data)
- **Voltage channels:** `va`, `vb`, `vc` (3-phase voltages)
- **Current channels:** `ca`, `cb`, `cc`, `cd`, `cn` (4 current + neutral)
- **Three-phase mode:** False (single-phase connections per channel pair)
- **Odd harmonics count:** 10

### Channel Connections (`/home/avriodev/raw-pipeline/connections.json`)
```json
[["va","cn"], ["vb","ca"], ["vc","cb"], ["va","cc"], ["vb","cd"]]
```

### Calibration Factors (`/home/avriodev/raw-pipeline/calibration_data.json`)
| Channel | Factor         |
|---------|----------------|
| va      | 93.427         |
| vb      | 93.491         |
| vc      | 93.473         |
| ca–cn   | 15245.268 (all)|

---

## 🔄 Data Pipeline (ZMQ-based, localhost)

All stages communicate via **ZMQ PUB/SUB** on `tcp://127.0.0.1:<port>`.

```
ESP32 Hardware
     │  TCP (172.31.0.10:5500)
     ▼
[avrio.root.hw.tcp.service]          tcp_raw_server.bin
     │  writes → /tmp/hw/raw/*.bin + /tmp/hw/meta/*.bin
     ▼
[avrio.root.hw.zmq_publisher.service] hw_zmq_publisher.py
     │  inotify watches /tmp/hw/raw/
     │  ZMQ PUB port 10002  topics: "raw", "meta"
     ▼
[P02] avrio.dev.raw.p02.preprocess.service
     │  p02_raw_packet_preprocessor.py
     │  SUB port 10002 ("raw") → PUB port 10003 ("perprocessed_raw_data")
     │  Parses int32 arrays: va@0, vb@9600, vc@19200, ca@28800, cb@38400, cc@48000, cn@57600
     ▼
[P03] avrio.dev.raw.p03.wave_dispatch.service
     │  p03_wave_dispatcher.py
     │  SUB port 10003 → PUB port 10004 ("wave_batch")
     │  Batches waves (batch_size=10)
     ▼
[P04] avrio.dev.raw.p04.fft.service
     │  p04_fft.py
     │  SUB port 10004 ("wave_batch") → PUB port 10005 ("harmonics")
     │  FFT / harmonic extraction
     ▼
[P05] avrio.dev.raw.p05.power_calculator.service
     │  p05_power_calculator.py
     │  SUB port 10004 ("wave_batch") → PUB port 10011 ("power_data", "downsampled_data")
     ▼
[P06] avrio.dev.raw.p06.mqtt_collector.service
     │  p06_mqtt_collector.py
     │  SUB port 10011 ("downsampled_data", "harmonics")
     │  Downsamples/aggregates into 5-second groups
     │  MQTT send via ZMQ REQ → tcp://127.0.0.1:15000  topic: "rms"
     │  PUB port 10007 ("RMS_POWER", "HARMONICS")
     ▼
[avrio.root.os.mqtt.service]          mqtt_connector binary
     │  ZMQ REP on port 15000 — bridges to external MQTT broker
     ▼
External MQTT / Cloud
```

### ZMQ Port Map
| Port  | Stage / Role                        | Topics                          |
|-------|-------------------------------------|---------------------------------|
| 10002 | HW ZMQ Publisher (PUB)              | `raw`, `meta`                   |
| 10003 | P02 Preprocessor (PUB)              | `perprocessed_raw_data`         |
| 10004 | P03 Wave Dispatcher (PUB)           | `wave_batch`                    |
| 10005 | P04 FFT (PUB)                       | `harmonics`                     |
| 10010 | Uncalibrated RMS (PUB)              | `uncalibrated_rms`              |
| 10011 | P05 Power Calculator (PUB)          | `power_data`, `downsampled_data`|
| 10012 | Event Detector (PUB)                | `event_data`                    |
| 10007 | P06 Collector (PUB)                 | `RMS_POWER`, `HARMONICS`        |
| 15000 | MQTT Connector (ZMQ REP)            | `rms` (bridge to MQTT broker)   |

---

## 🛠️ Systemd Services

### Root Services (`/etc/avrio-root-services/`)
| Service                             | Binary/Script                                    | Status  |
|-------------------------------------|--------------------------------------------------|---------|
| `avrio.root.hw.tcp.service`         | `hw-tcp-service/tcp_raw_server.bin --host 172.31.0.10:5500` | active |
| `avrio.root.hw.zmq_publisher.service` | `hw-tcp-service/hw_zmq_publisher.py`           | active |
| `avrio.root.os.credentials.service` | `credential-service/credential_service avrio`   | active |
| `avrio.root.os.hotspot.service`     | `wifi-hotspot/start.sh`                          | active |
| `avrio.root.os.mqtt.service`        | `mqtt-connector/mqtt_connector avrio`            | active |

### Data Storage Services (`/home/avriodev/avrio-os-dev-data-storage-service/`)
| Service                                      | Role                                      | Status  |
|----------------------------------------------|-------------------------------------------|---------|
| `avrio.os.dev.storage.service`               | Subscribes ZMQ port 10011 `power_data`, writes CSV.gz to `/mnt/meter_data/power_data/` | active |
| `avrio.os.dev.storage.upload.timer`          | Triggers upload service hourly            | active (waiting) |
| `avrio.os.dev.storage.upload.service`        | Syncs data files to S3 via rclone         | triggered by timer |

**Storage partition:** `/dev/mmcblk3p3` → `/mnt/meter_data` (ext4, ~76 GB)  
**Swap file:** `/mnt/meter_data/swapfile` (1 GB, active)  
**Source repo:** `https://github.com/avrio-energy/avrio-os-dev-data-storage-service`

---

### Raw Pipeline Services (`/home/avriodev/raw-pipeline/`)
| Service                                      | Script                           | Status  |
|----------------------------------------------|----------------------------------|---------|
| `avrio.dev.raw.p02.preprocess.service`       | `p02_raw_packet_preprocessor.py` | active  |
| `avrio.dev.raw.p03.wave_dispatch.service`    | `p03_wave_dispatcher.py`         | active  |
| `avrio.dev.raw.p04.fft.service`              | `p04_fft.py`                     | active  |
| `avrio.dev.raw.p05.power_calculator.service` | `p05_power_calculator.py`        | active  |
| `avrio.dev.raw.p06.mqtt_collector.service`   | `p06_mqtt_collector.py`          | active  |

### Other Notable Services
| Service                        | Role                                    |
|--------------------------------|-----------------------------------------|
| `NetworkManager.service`       | Network management                      |
| `systemd-networkd.service`     | Low-level network config                |
| `chronyd.service`              | NTP time sync                           |
| `dnsmasq.service`              | DNS forwarder + DHCP (for hotspot/eth0) |
| `avahi-daemon.service`         | mDNS / service discovery                |
| `supervisor.service`           | Process supervisor (Supervisord)        |
| `bluetooth.service`            | Bluetooth                               |
| `rpcbind.service`              | RPC bind                                |

### ⚠️ Known Issues (at initialization)
- `systemd-networkd-wait-online.service` — **FAILED**
- `systemd-sysctl.service` — **FAILED**

---

## 📁 Key File Locations

| Path                                          | Description                              |
|-----------------------------------------------|------------------------------------------|
| `/etc/avrio-root-services/hw-tcp-service/`    | TCP server binary + ZMQ publisher        |
| `/etc/avrio-root-services/credential-service/`| Credentials service binary               |
| `/etc/avrio-root-services/mqtt-connector/`    | MQTT connector binary                    |
| `/etc/avrio-root-services/wifi-hotspot/`      | Hotspot scripts + web server             |
| `/etc/avrio-root-services/esp32_files/`       | ESP32 firmware flash scripts             |
| `/etc/avrio-root-services/secure-drive/`      | Secure storage utility                   |
| `/etc/avrio-root-services/zmq-scripts/`       | ZMQ utility scripts                      |
| `/home/avriodev/raw-pipeline/`                | Python pipeline stages P02–P06           |
| `/home/avriodev/raw-pipeline/settings.py`     | All pipeline config & ZMQ ports          |
| `/home/avriodev/raw-pipeline/connections.json`| Active V/I channel pairing config        |
| `/home/avriodev/raw-pipeline/calibration_data.json` | Calibration scale factors          |
| `/home/avriodev/PicoClaw/`                    | PicoClaw AI gateway binary               |
| `/tmp/hw/raw/`                                | Live raw ADC binary files from ESP32     |
| `/tmp/hw/meta/`                               | Corresponding metadata files             |
| `/etc/systemd/system/avrio.*.service`         | All Avrio systemd unit files             |

---

## 🔧 Debugging Quick Reference

### Check Pipeline Health
```bash
# All avrio service statuses
systemctl status avrio.dev.raw.p0*.service avrio.root.hw.*.service avrio.root.os.*.service

# Tail logs for a specific stage
journalctl -fu avrio.dev.raw.p02.preprocess.service
journalctl -fu avrio.root.hw.zmq_publisher.service

# Check if raw data is flowing from ESP32
ls -lt /tmp/hw/raw/ | head -10
ls -lt /tmp/hw/meta/ | head -10

# Watch ZMQ ports in use
ss -tlnp | grep -E '1000[0-9]|15000'
```

### Check Network
```bash
# Interface status
ip addr show
ip route show

# VPN connectivity
ping 10.10.0.1

# ESP32 link (eth0)
ping 172.31.0.10   # self; ESP32 should be at 172.31.0.x
arp -n             # check ESP32 MAC on eth0

# WiFi uplink
ping 192.168.0.1
```

### ESP32 Hardware Control
```bash
# Reset ESP32 manually
sunxi-pio -m PA15=1   # enable
sunxi-pio -m PA16=0   # reset low
sleep 0.2
sunxi-pio -m PA16=1   # reset high

# LED status
sunxi-pio -m PG11=1   # LED on
sunxi-pio -m PG11=0   # LED off

# Flash ESP32
/etc/avrio-root-services/esp32_files/flash_esp32.sh
```

### MQTT / Data Flow Test
```bash
# Check MQTT connector (ZMQ REP port 15000)
ss -tlnp | grep 15000

# Monitor ZMQ publisher output (port 10002)
# Use Python: zmq SUB connect to tcp://127.0.0.1:10002, subscribe b"raw"
```

### Restart Services
```bash
# Restart full pipeline
systemctl restart avrio.root.hw.tcp.service
systemctl restart avrio.root.hw.zmq_publisher.service
systemctl restart avrio.dev.raw.p02.preprocess.service
systemctl restart avrio.dev.raw.p03.wave_dispatch.service
systemctl restart avrio.dev.raw.p04.fft.service
systemctl restart avrio.dev.raw.p05.power_calculator.service
systemctl restart avrio.dev.raw.p06.mqtt_collector.service

# Restart MQTT connector
systemctl restart avrio.root.os.mqtt.service
```

---

## 🔐 GitHub Credentials

Used for installing new services and updating existing services from GitHub repositories.

| Field                  | Value                                          |
|------------------------|------------------------------------------------|
| **Username**           | `sanjay-av`                                    |
| **Personal Access Token** | `[REDACTED]` |

### Usage
```bash
# Clone a private repo
git clone https://sanjay-av:[REDACTED]@github.com/sanjay-av/<repo>.git

# Or configure git credential store
git config --global credential.helper store
# Credentials: https://sanjay-av:[REDACTED]@github.com
```

---

## 📝 Session Notes
- 2026-02-22: Agent initialized. All pipeline stages P02–P06 active. PicoClaw gateway service inactive/dead — may need investigation. Two systemd failures: `systemd-networkd-wait-online` and `systemd-sysctl`.
