# 💡 Wake PC

[![Readme EN](https://img.shields.io/badge/README-EN-blue.svg)](./README.md)
[![Readme RU](https://img.shields.io/badge/README-RU-blue.svg)](./README_RU.md)
[![GitHub license](https://img.shields.io/badge/license-MIT-458a7b.svg)](../LICENSE)
[![GitHub](https://img.shields.io/badge/GitHub-BespredeL%2FMacroDroid-181717?logo=github&logoColor=white)](https://github.com/BespredeL/MacroDroid)
[![MacroDroid](https://img.shields.io/badge/MacroDroid-Template%20Store-orange.svg)](https://templates.macrodroid.com/user/94)

**Turn on your computer via network (WoL)**

This macro allows you to power on your computer or any other device on the local network using Wake-on-LAN (WoL).
Simply connect to the same Wi-Fi network, enter the device’s MAC and broadcast address - and MacroDroid will send a special *Magic Packet* to wake it
up.

📲 **[Open in MacroDroid](https://templates.macrodroid.com/view/27708)** ·
📥 **[Download macros](./Wake_PC.macro)** ·
👤 **[All macros by BespredeL](https://templates.macrodroid.com/user/94)**

---

## ⚙️ How it works

- Sends a Wake-on-LAN UDP packet to the specified address;
- Works if the target device supports and is configured to receive WoL signals;
- Can be triggered manually, on schedule, or automatically when connecting to your home Wi-Fi.

---

## 🔧 Requirements

- The target device must be connected via **Ethernet**;
- The **BIOS/UEFI** must have *Wake on LAN* enabled;
- The phone must be connected to the same **Wi-Fi network** as the device.

---

## 💬 Tip

You can change the trigger - for example, to wake your PC automatically when connecting to home Wi-Fi or by a voice command.