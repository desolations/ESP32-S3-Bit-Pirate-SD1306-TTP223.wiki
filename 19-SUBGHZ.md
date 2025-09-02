# SubGHz Mode

Sub-GHz refers to radio frequencies below 1 GHz—common bands including 315 MHz, 433 MHz, 868 MHz (EU) and 902–928 MHz (US). This mode works with the **CC1101** sub‑GHz radio module.

---

## 🧩 Commands

| Command        | Description                                                                |
|----------------|----------------------------------------------------------------------------|
| `scan`         | Sweep supported frequencies and report **RSSI peaks**                      |
| `sniff`        | Raw **pulse** sniffer (RMT) at the current frequency; press **ENTER** to stop |
| `setfrequency` | Set the operating **frequency** (choose a band list or enter a **Custom** MHz value) |
| `config`       | Interactive setup of **SPI pins** and **GDO0**; initializes CC1101 defaults |

---

## 📝 Notes

- **TI CC1101** (ASK/OOK by default), using the **ELECHOUSE_CC1101** driver.
- Sniffer uses **ESP32 RMT** on your **GDO0** pin.
- `scan` uses a permissive packet profile primarily to read **RSSI** quickly; it doesn’t decode protocols.
---

## ⚙️ `config`

Configure the SPI bus pins/params and the CC1101.

**Supported parameters:**

- **CSN** (Chip Select)
- **SCK / MISO / MOSI**
- **GDO0**
- **Default profile** — OOK, ~4.8 kbps, 135 kHz RX BW
- CC1101 Pinout
- ![e9lninwf098d1](https://github.com/user-attachments/assets/67be792e-1611-4f78-85d0-c82503045292)



---

## 📌 Example Usage

```bash
# SubGHz
config             # Configure SPI pins and GDO0, initialize CC1101
setfrequency       # Choose a band or enter a custom MHz value
scan               # Sweep band and print RSSI peaks (press ENTER to stop)
sniff              # Raw pulse capture at current freq (press ENTER to stop)
```

---

## 🔧 Hardware


![61nc3Go5p6L](https://github.com/user-attachments/assets/9d04a417-a9dc-4ee9-96f0-2cb60d0806f7)

