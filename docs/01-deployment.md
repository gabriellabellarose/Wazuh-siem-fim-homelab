# Deployment Guide: Wazuh Manager & Windows Agent

This guide documents the end-to-end deployment of the Wazuh all-in-one SIEM stack on an Ubuntu Server VM and the enrollment of a Windows host endpoint for real-time File Integrity Monitoring (FIM).

---

## 1. Environment & Network Prerequisites
* **Hypervisor:** UTM configured with a **Bridged Adapter** so the Ubuntu VM and Windows host sit on the same local subnet and can communicate directly.
* **Wazuh Manager Node:** Ubuntu Server 26.04 with internet access.
* **Monitored Endpoint:** Windows host machine with local Administrator privileges.

## 2. Installing the Wazuh Manager (Ubuntu Server)
* Update packages: `sudo apt update && sudo apt upgrade -y`
* Download the Wazuh installation script via `curl`: `curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh`
* Install the Wazuh indexer, manager, and dashboard: `sudo bash ./wazuh-install.sh -a`

