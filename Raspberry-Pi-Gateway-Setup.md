# 🍓 Raspberry Pi Gateway Setup

This page guides you through setting up a full RFMailNet gateway node on a Raspberry Pi.

---

## ⚙️ Prerequisites
- Raspberry Pi 4 or 5 (2 GB RAM minimum)
- Hermes Lite 2 SDR (for radio integration)
- Internet or Net44 connectivity (WireGuard VPN recommended)
- Linux (Debian / Raspberry Pi OS)

---

## 🧩 Installation

```bash
sudo apt update
sudo apt install python3 python3-pip git -y
git clone https://github.com/vk2icw/vk2icw-rfmailnet.git
cd vk2icw-rfmailnet
