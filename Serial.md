# Serial Connection Guide

This guide explains how to connect to the ESP32 Bus Pirate using a serial terminal on your computer.  
Whether you're using Windows, macOS, or Linux, several tools are available to open a serial port and interact with the CLI.

---

## 🪟 Windows

### ✅ Recommended: [**PuTTY**](https://www.putty.org/)
- Free, open-source, lightweight.
- Supports serial (COMx) mode easily.
- Simple raw text display for command-line interaction.

### 🔄 Alternatives:
- [**CoolTerm**](https://freeware.the-meiers.org/) — Visual, easy to configure.
- [**RealTerm**](https://realterm.sourceforge.net/) — Advanced features, older UI.
- [**YAT (Yet Another Terminal)**](https://sourceforge.net/projects/y-a-terminal/) — Clean and MCU-friendly.

---

## 🍎 macOS

### ✅ Recommended: [**CoolTerm**](https://freeware.the-meiers.org/)
- Auto-detects USB serial ports (CH340, CP210x, FTDI, etc.).
- Friendly interface and customizable.

### 🔄 Alternatives:
- **Serial** (commercial): [https://www.decisivetactics.com/products/serial/](https://www.decisivetactics.com/products/serial/)
- **screen** in terminal:
  ```bash
  screen /dev/tty.usbserial-XXXX 115200
  ```

---

## 🐧 Linux

### ✅ Recommended: `screen` or `minicom`

#### 📦 `screen`
- Pre-installed on most distros.
- Simple to use:
  ```bash
  screen /dev/ttyUSB0 115200
  ```

#### 🧩 `minicom`
- Configurable with menus.
- First time setup: run `sudo minicom -s`

### 🔄 Alternatives:
- **gtkterm**
- **CuteCom**
- **PuTTY for Linux**

---

## ℹ️ Tips

- Make sure to select the correct serial port (e.g. `COM3`, `/dev/ttyUSB0`, or `/dev/tty.usbserial-*`).
- Use **115200 baud rate**, 8 data bits, no parity, 1 stop bit.
- If you don’t see the welcome message, **send any key** to “wake” the Bus Pirate and trigger the banner.

