# 👵 Grandma Mode – Smartphone Assistance & Protection

[![Readme EN](https://img.shields.io/badge/README-EN-blue.svg)](./README.md)
[![Readme RU](https://img.shields.io/badge/README-RU-blue.svg)](./README_RU.md)
[![GitHub license](https://img.shields.io/badge/license-MIT-458a7b.svg)](../LICENSE)
[![GitHub](https://img.shields.io/badge/GitHub-BespredeL%2FMacroDroid-181717?logo=github&logoColor=white)](https://github.com/BespredeL/MacroDroid)
[![MacroDroid](https://img.shields.io/badge/MacroDroid-Template%20Store-orange.svg)](https://templates.macrodroid.com/user/94)

**A MacroDroid macro designed to make a smartphone easier and safer to use for elderly family members.** It helps prevent accidental changes to important settings, reminds the user to charge the phone, reads messages aloud and lets a trusted contact check the device's location.

📲 **[Open in MacroDroid](https://templates.macrodroid.com/view/32932)** ·
📥 **[Download macros](./Grandma_mode.macro)** ·
👤 **[All macros by BespredeL](https://templates.macrodroid.com/user/94)**

---

## ⚙️ How it works

- 🔊 **Volume protection:** reacts when the volume is turned down and restores the selected audio streams to 100%;
- 🔄 **Screen rotation:** turns off auto-rotate if it is enabled;
- 🔔 **Sound protection:** reacts when Silent Mode is enabled to help prevent important calls from being missed;
- ✈️ **Airplane Mode:** includes an action to turn Airplane Mode off;
- 📍 **GPS:** includes an action to turn Location back on;
- 🔋 **Low battery reminder:** speaks a reminder when the battery level reaches 30%;
- 💬 **SMS assistant:** reads incoming SMS messages from the configured contact aloud;
- 📍 **Location request:** replies with the device's last known location link when it receives the message `Where are you?` from that contact;
- 📞 **Automatic call answering:** automatically answers incoming calls from the configured contact and attempts to enable speakerphone.

> **Note:** The Airplane Mode and GPS recovery actions are included in the macro but are **disabled by default**. Enable and configure them only if your Android version and device support the required controls and permissions. Speakerphone activation may also be restricted on Android 10 and later.

---

## 🔧 Requirements & Setup

1. Import the macro into **MacroDroid** and grant the permissions it requests.
2. When prompted, enter the **trusted contact's phone number**. This is the number the macro will accept SMS messages and calls from, and the number it will send the location link to.
3. Make sure location access is enabled and available if you want to use the location-response feature.
4. Review the Airplane Mode and GPS actions before enabling them. They are disabled in the supplied macro and may require additional permissions or device-specific configuration.
5. Test SMS, call answering and location sharing before relying on them.

If no phone number is entered, the SMS and incoming-call triggers are disabled.

---

## 🌐 Language Support

The macro's built-in prompts and low-battery reminder support:

**English, Russian, German, French, Spanish, Italian, Portuguese, Dutch, Polish, Turkish, Chinese, Japanese, Korean, Arabic and Hindi.**

The macro selects its interface language using the device's language setting. SMS messages are read aloud using the device's text-to-speech engine.

---

## 💬 Tip

Set up and test the macro before giving the phone to an elderly family member. In particular, check the trusted contact's number, text-to-speech, location sharing and call-answering behavior on the target device.
