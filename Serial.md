# 🔌 Connecting to the ESP32 Bus Pirate via Serial

This guide explains how to connect to the ESP32 Bus Pirate using a serial interface across different operating systems.

---

## 🪟 Windows

### Recommended Tool: [Tera Term](https://osdn.net/projects/ttssh2/releases/)

1. Download and install **Tera Term**.
2. Launch it and select the correct COM port.
3. Set the **baud rate** to `115200` and other settings to:
   - Data: 8 bit
   - Parity: None
   - Stop: 1 bit
   - Flow control: None
4. Press **Enter** once connected to "wake" the Bus Pirate.
5. You should see the welcome banner.

---

## 🐧 Linux

### Recommended Tool: `minicom`

1. Install minicom:
   ```bash
   sudo apt install minicom
   ```
2. Open it:
   ```bash
   sudo minicom -D /dev/ttyUSB0 -b 115200
   ```
3. If needed, configure:
   ```bash
   sudo minicom -s
   ```
4. Press any key to wake the Bus Pirate.

#### Alternative: `screen`
```bash
screen /dev/ttyUSB0 115200
```

---

## 🍎 macOS

### Recommended Tool: `screen`

1. Open Terminal.
2. Identify the serial port:
   ```bash
   ls /dev/tty.*
   ```
3. Connect using `screen`:
   ```bash
   screen /dev/tty.usbserial-XXXXX 115200
   ```
4. Press **Enter** to wake up the Bus Pirate.

#### Exit screen:
Press `Ctrl + A`, then `K`, then confirm with `y`.

---

## ℹ️ Tip

If you see nothing after connecting, try pressing **Enter** or sending any character — this will wake the device and trigger its welcome prompt.