# 🛰 RFMailNet Wiki

Welcome to the official documentation for **RFMailNet**,  
an open, decentralised radio messaging system bridging **amateur HF**, **Net44**, and modern internet-linked nodes.

---

## ⚙️ Overview

RFMailNet allows **radio-linked gateways** to exchange small, delay-tolerant messages —  
similar to a decentralised **Winlink-style network**, but fully open and peer-to-peer.

Each node runs a lightweight Python gateway that:
- Stores and forwards messages (`inbox`, `outbox`)
- Advertises itself to peers via `HELLO` beacons
- Maintains a route map in `routes.json`
- Syncs automatically using TTL-based propagation

---

## 🌍 System Components

| Component | Platform | Role |
|------------|-----------|------|
| Raspberry Pi Node | Linux (Python) | Local RFMailNet gateway for HF or UHF connections |
| VPS Node | Ubuntu (WireGuard + RFMailNet) | Acts as relay, route discovery, and cloud peer |
| Optional RF Modem | e.g., VaraHF / Direwolf / Soundmodem | Physical link to radio layer |

---

## 🔧 Setup Guides

### Raspberry Pi (Field Node)
1. Clone the repository:
   ```bash
   git clone https://github.com/vk2icw/vk2icw-rfmailnet.git

> 🟢 **Note for existing node operators:**  
> If your RFMailNet gateway is already installed and running as a `systemd` service,  
> simply update and restart it using:
> ```bash
> cd ~/vk2icw-rfmailnet
> git pull
> sudo systemctl restart rfmailnet-gateway
> ```
