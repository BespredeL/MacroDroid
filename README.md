# 📱 MacroDroid Macros Collection

[![Readme EN](https://img.shields.io/badge/README-EN-blue.svg)](https://github.com/BespredeL/MacroDroid/blob/main/README.md)
[![Readme RU](https://img.shields.io/badge/README-RU-blue.svg)](https://github.com/BespredeL/MacroDroid/blob/main/README_RU.md)
[![GitHub license](https://img.shields.io/badge/license-MIT-458a7b.svg)](https://github.com/BespredeL/MacroDroid/blob/main/LICENSE)
[![GitHub](https://img.shields.io/badge/GitHub-BespredeL%2FMacroDroid-181717?logo=github&logoColor=white)](https://github.com/BespredeL/MacroDroid)
[![MacroDroid](https://img.shields.io/badge/MacroDroid-Template%20Store-orange.svg)](https://templates.macrodroid.com/user/94)

A curated collection of powerful and customizable [MacroDroid](https://www.macrodroid.com) macros to automate your Android device.

Each macro is stored in its own folder with:

- The macro file (for direct import)
- A dedicated `README.md` with full instructions and features

> ## ❤️ Your support means a lot to me
>
> I want to sincerely thank everyone who uses my macros, leaves a ⭐, shares feedback, or simply takes the time to check out my projects.
>
> **Your support is incredibly important to me!**
>
> It gives me motivation and inspiration to keep creating, experimenting, and making new things.
>
> Even the smallest gesture of support can make a big difference.
>
> **Thank you! ❤️**

---

## 📦 Macro List

### 🤖 [Simple Telegram Bot](./SimpleTelegramBot/)

Remote control your Android device via Telegram.

- 🔐 Authorized control via Telegram ID
- 📍 Geolocation, device info, and sound alert tools
- 🔁 Notification and SMS forwarding
- 📸 Intruder detection with photo capture
- 📞 Call handling (reject/call specific number)
- 🧠 AI assistant via DeepSeek (optional)
- 🌐 URL scanning via VirusTotal (optional)
- 🗂️ Save media, documents, and text notes
- 🌍 Multilingual interface support

📂 **[Source code](./SimpleTelegramBot/)** ·
📄 **[Documentation](./SimpleTelegramBot/README.md)** ·
📲 **[MacroDroid Store](https://templates.macrodroid.com/view/25355)**

---

### 🤖 [Telegram Secretary](./TelegramSecretary/)

AI-powered automatic replies for selected private Telegram chats using a connected Telegram Business Bot.

- 🤖 AI replies from your personal Telegram account
- 💬 Supports selected private chats
- ⏱️ Configurable delay before AI response
- 🛑 Manual reply takes priority
- 🌐 Automatic language detection
- 📝 Multilingual customizable prompts
- 🚫 No conversation history storage
- 🔗 Automatic MacroDroid webhook registration

📂 **[Source code](./TelegramSecretary/)** ·
📄 **[Documentation](./TelegramSecretary/README.md)** ·
📲 **[MacroDroid Store](https://templates.macrodroid.com/view/32229)**

---

### 🔦 [Shake Flashlight](./ShakeFlashlight/)

Turn on your flashlight by simply shaking your phone in low-light conditions.

- 🌑 Activates only if ambient light < 50 lux
- 🔒 Works only when screen is locked but turned on
- 📏 Requires proximity sensor to be clear
- ⚙️ Fully configurable shake sensitivity

📂 **[Source code](./ShakeFlashlight/)** ·
📄 **[Documentation](./ShakeFlashlight/README.md)** ·
📲 **[MacroDroid Store](https://templates.macrodroid.com/view/134)**

---

### 🛡️ [Parental Control](./ParentalControl/)

This macro is designed for parental monitoring - it collects the following data from a child’s device and sends it securely to the parent’s device:

- 📞 Incoming & outgoing calls
- ✉️ SMS messages
- 🔔 Notifications from apps
- 📍 GPS location tracking
- 📶 Wi-Fi connection history
- 🌍 Multi-language support via `langs` variable

📂 **[Source code](./ParentalControl/)** ·
📄 **[Documentation](./ParentalControl/README.md)** ·
📲 **[MacroDroid Store](https://templates.macrodroid.com/view/30796)**

---

### 👵 [Grandma Mode](./GrandmaMode/)

Helps make an Android smartphone easier and safer to use for elderly family members, preventing accidental changes to important settings and helping
them stay connected.

- 🔊 Helps prevent accidental volume reduction
- 🔕 Prevents accidental activation of Silent Mode
- 🔄 Protects preferred screen rotation settings
- 🔋 Voice reminder when battery reaches 30%
- ✉️ Reads incoming SMS messages aloud
- 📍 Sends device location when receiving an SMS containing "Where are you?"
- 📞 Automatically answers calls from a configured trusted number and enables speakerphone
- ✈️ Optional protection against Airplane Mode and GPS changes (requires additional setup)
- 🌍 Multi-language support

📂 **[Source code](./GrandmaMode/)** ·
📄 **[Documentation](./GrandmaMode/README.md)** ·
📲 **[MacroDroid Store](https://templates.macrodroid.com/view/32932)**

---

### 💡 [Wake PC](./WakePC/)

This macro allows you to turn on a computer or any other device in your local network using Wake-on-LAN (WoL).
Simply connect to the same Wi-Fi network, enter the device’s MAC address and broadcast address - and MacroDroid will send a special *Magic Packet*
that powers it on.

- 🖥️ Automatic/manual WOL packet sending
- 🌐 Broadcast support with auto-detection
- 📡 Ability to wake the device from other macros or widgets
- 🔧 Customizable MAC address and network segment settings

📂 **[Source code](./WakePC/)** ·
📄 **[Documentation](./WakePC/README.md)** ·
📲 **[MacroDroid Store](https://templates.macrodroid.com/view/27708)**

---

### ⏩ [AutoSkip YouTube Ads](./AutoSkipYouTubeAds/)

Automatically skips YouTube ads in videos and Shorts.

- ⏩ Automatically skips skippable ads
- 🔇 Mutes audio during advertisements
- 📱 Supports regular YouTube videos
- 🎬 Supports YouTube Shorts
- 🌍 Multi-language support
- ⚡ Temporary screen scan optimization for better detection
- ⚙️ Uses MacroDroid UI Interaction accessibility service

📂 **[Source code](./AutoSkipYouTubeAds/)** ·
📄 **[Documentation](./AutoSkipYouTubeAds/README.md)** ·
📲 **[MacroDroid Store](https://templates.macrodroid.com/view/27954)**

---

### 📸 [IntruderCam](./IntruderCam/)

This macro automatically records any unauthorized access attempt and collects key evidence.

- 🤳 Takes photos from the front and rear cameras in case of unsuccessful login attempts (by default, 2 attempts within 10 minutes).
- 🗺️ Saves GPS coordinates as an HTML page with an interactive map.
- 🎥 Records 30 seconds of video from the front camera.
- 🔔 After successful unlocking, it shows a violation notification.

📂 **[Source code](./IntruderCam/)** ·
📄 **[Documentation](./IntruderCam/README.md)** ·
📲 **[MacroDroid Store](https://templates.macrodroid.com/view/27640)**

---

### 🛡️ [Anti-Scam Protector](./AntiScamProtector/)

Protects against phone call scams that use simultaneous SMS with confirmation codes.

- 📴 Hides incoming code notifications during calls
- 📩 Sends emergency alert SMS to trusted contact
- 🚨 Shows fraud warning notifications and dialogs
- ⏱️ Automatically ends calls if no response in 30 sec
- 🔄 Reinforces warning with repeated dialog
- 🌍 Multi-language support via `langs` variable

📂 **[Source code](./AntiScamProtector/)** ·
📄 **[Documentation](./AntiScamProtector/README.md)** ·
📲 **[MacroDroid Store](https://templates.macrodroid.com/view/25801)**

---

### 📁 [Remote Filemanager](./RemoteFilemanager/)

Access and manage your device files directly from a browser - fully local, no cloud required.

- 🌐 Browser-based file access
- 📂 Directory navigation
- 📄 File listing
- 📊 File info (size, date)
- 🗑️ Delete files and folders
- 📁 Create directories
- 📋 Copy files
- ✂️ Move files
- 🌍 Multi-language support
- 🔐 Works over local network (Wi-Fi / hotspot)

📂 **[Source code](./RemoteFilemanager/)** ·
📄 **[Documentation](./RemoteFilemanager/README.md)** ·
📲 **[MacroDroid Store](https://templates.macrodroid.com/view/29850)**

---

### 🤝 [ShakeContacts](./ShakeContacts/)

Quickly share contact information and social profiles using QR codes.

- 🤳 Launch by shaking the device
- ☎️ Share phone contacts as vCard QR codes
- 🌐 Share websites and social profiles
- 💬 Support for WhatsApp and Telegram
- 🔗 Support for multiple social networks and services
- 📱 Display QR codes directly on the device
- 💾 Save QR codes locally
- 🌍 Multi-language interface

📂 **[Source code](./ShakeContacts/)** ·
📄 **[Documentation](./ShakeContacts/README.md)** ·
📲 **[MacroDroid Store](https://templates.macrodroid.com/view/31634)**

---

### 🎚️ [Fast Media Vol.](./FastMediaVol/)

Quickly mute and restore media volume using the hardware volume buttons.

- 🔇 Mute media with a long press of Volume Down
- 🔊 Restore the previous media volume with a long press of Volume Up
- 💾 Automatically save the previous volume level
- 📢 Show the current sound status
- ⚡ Fast hardware button control
- 🌍 Multi-language status messages

📂 **[Source code](./FastMediaVol/)** ·
📄 **[Documentation](./FastMediaVol/README.md)** ·
📲 **[MacroDroid Store](https://templates.macrodroid.com/view/31466)**

---

## 🌐 Find My Macros

- 📦 [Browse all macros on GitHub](https://github.com/BespredeL/MacroDroid)
- 📲 [Browse all my macros in MacroDroid Store](https://templates.macrodroid.com/user/94)

> ℹ️ More macros coming soon - stay tuned for updates.

---

## 🛠 Usage Instructions

1. Open MacroDroid on your Android device
2. Import the macro from the `.macro` file inside the folder
3. Read the `README.md` in each folder for detailed setup
4. Customize logic, triggers, and variables as needed

---

## 💬 Community & Feedback

Have a question, idea, found a bug, or want to contribute?

Here are a few ways to get involved:

- 💬 [Join GitHub Discussions](https://github.com/BespredeL/MacroDroid/discussions) — ask questions, share ideas, and exchange experiences.
- 🐛 [Report a bug](https://github.com/BespredeL/MacroDroid/issues) — let me know if something isn't working as expected.
- 🔧 [Submit a Pull Request](https://github.com/BespredeL/MacroDroid/pulls) — contribute improvements or share your modifications.
- 📧 [Contact me](mailto:hello@bespredel.name) — get in touch directly.

---

## 🧩 About This Repository

This repository is intended as a toolbox of advanced MacroDroid automation templates.
It’s perfect for:

- 🔐 Security and anti-theft automation
- 📦 Remote device management
- 🧠 AI assistant and automation workflows
- 📡 Notification forwarding setups
- 🔧 Learning and building your own complex macros

---

## ❤️ Support

If the macros were useful, give them a ⭐ star and share the repository!