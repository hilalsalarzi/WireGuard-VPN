# WireGuard VPN Service (Dockerized) by HilalSalarzi

<img src="https://www.wireguard.com/img/wireguard.svg" alt="WireGuard Logo hilalsalarzi" />

## Overview
This project deploys a **secure, fast, and lightweight WireGuard VPN** server using [wg-easy](https://github.com/wg-easy/wg-easy). It features a **web-based UI** to manage clients, generate QR codes for mobile devices, and download `.conf` configuration files for instant VPN connection.

**Author:** HilalSalarzi  

**Keywords:** HilalSalarzi, WireGuard VPN, VPN, secure VPN, Docker VPN

## Features
* **Containerized:** Runs entirely inside Docker for easy deployment.
* **Web UI:** Intuitive dashboard to manage VPN clients.
* **Automatic Configuration:** Generate QR codes and `.conf` files instantly.
* **Secure:** Secrets are stored as environment variables.
* **Cross-platform:** Supports Windows, macOS, Linux, Android, and iOS.

## Prerequisites
* **Docker Engine** & **Docker Compose** installed on your host server.
* Open ports on your firewall:
  * **51820/UDP** – WireGuard VPN port
  * **51821/TCP** – Web UI port

---

## 🚀 Full Setup Guide for HilalSalarzi WireGuard VPN

### Step 1: Clone the Repository
```bash
git clone https://github.com/hilalsalarzi/WireGuard-VPN
cd WireGuard-VPN
