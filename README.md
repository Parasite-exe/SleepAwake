<div align="center">

# 🌙 SleepAwake

**A lightweight Windows power timer: shut your PC down, or turn it off now and bring it back to life automatically.**

![Version](https://img.shields.io/badge/version-1.3-green)
![Platform](https://img.shields.io/badge/platform-Windows%207%20%7C%208%20%7C%2010%20%7C%2011-blue)
![Language](https://img.shields.io/badge/built%20with-Python-yellow)

</div>

---

## ✨ What is SleepAwake?

SleepAwake is a small desktop app with a modern dark interface that automates your PC's power management. Set a timer once and walk away: SleepAwake shuts the PC down, or puts it into hibernation and wakes it up again at the time you choose.

## ⚙️ Features

| Feature | Description |
|---|---|
| ⏻ **Turn Off PC After** | Schedule a complete shutdown after a set time (hours, minutes and optional seconds). |
| ⏰ **Turn On PC After** | Turn the PC off and have it wake up again after the time you set (uses hibernation and a wake timer). |
| 🕒 **Turn off now or later** | When setting a wake-up timer, choose to turn the PC off immediately, or at a later time that is at least 1 minute before it wakes up. |
| ⏱️ **Optional seconds** | Tick **Enable Second** to set timers down to the second. |
| 📊 **Time Remaining** | A live countdown window for any active timer, with a Back button and a Cancel button. |
| 🔁 **Reset SleepAwake** | Cancel every scheduled timer with one click. |
| 💻 **Dual-boot support** | Better time synchronisation for Linux/Windows dual-boot users. |
| 🔔 **Automatic updates** | Get notified when a newer version is available (older or equal versions never trigger a prompt). |
| 🪶 **Low resource usage** | Small, fast and quiet in the background. |

## 📥 Installation

1. Go to the [**Releases**](../../releases) page.
2. Download the latest `SleepAwake_Setup_x.x.exe`.
3. Run the installer and follow the steps. A desktop shortcut is optional.

> Windows may show a SmartScreen or antivirus warning for a new, unsigned app. This is a known false positive.

## 🚀 Quick start

1. Open **SleepAwake** (only one copy can run at a time).
2. Choose **Turn Off PC After** or **Turn On PC After**.
3. Type the time. Leave any box empty to count it as `0`. Extra minutes carry over automatically (`1 h 70 min` becomes `2 h 10 min`).
4. Press **Start SleepAwake** (or **Schedule Wake**).
5. For a wake timer, pick **Turn Off Now** or **Turn Off Later**.
6. Use **Time Remaining** to watch the countdown and **Reset SleepAwake** to cancel.

**Input limits:** Hour up to 4 digits, Minute up to 3 digits, Second up to 4 digits. Only numbers can be typed.

## ⚠️ Good to know

- **Wake-up depends on your hardware.** Automatic wake uses a hardware timer, so it may not work on some PCs or laptops.
- **Enable "Resume by Alarm"** (or similar) in your BIOS/UEFI for best results, especially on dual-boot systems.
- **Don't unplug the PC.** If the power is manually disconnected, the wake timer is lost and the PC won't start by itself. To make a desktop turn on as soon as power returns, set **Restore on AC Power Loss** to **Power On** in the BIOS/UEFI.
- **Keep SleepAwake open** when you choose *Turn Off Later*, because the app turns the PC off at the chosen time.
- Run as administrator for full functionality.

## 💻 System requirements

- Windows 7, 8, 10 or 11
- About 50 MB of free disk space
- Administrator privileges recommended

## 🔄 How updates work

SleepAwake reads [`version.txt`](version.txt) from this repository. An update prompt appears **only when that number is higher** than the installed version. For example, `1.4` offers an update to `1.3` or `1.2`, while `1.2` never prompts on `1.3`.

## 📝 Changelog

See the [Releases](../../releases) page for the full notes of every version.

## 🛠️ Support & Feedback

If you encounter a bug, have a feature request, or just want to support the project, feel free to reach out:

* **Discord Community:** [Join Parasite's Server](https://discord.gg/jRxdQhxxGQ) for live support, updates, and discussions.
* **Email & Donations:** You can reach me directly at **anik.mazumder.info@gmail.com**. If you find this tool helpful, consider dropping a message or supporting the development!
* **GitHub Issues:** Feel free to open a ticket in the "Issues" tab of this repository to report specific bugs or suggest new features for future updates.

## 📄 License
This project is licensed under the MIT License. Developed by **Anik Mazumder Turno**.
