# SubGHz Mode

Sub-GHz refers to radio frequencies below 1 GHz—common bands including 315 MHz, 433 MHz, 868 MHz (EU) and 902–928 MHz (US). This mode works with the **CC1101** sub‑GHz radio module.

---

## 🧩 Commands

| Command        | Description                                                                |
|----------------|----------------------------------------------------------------------------|
| `scan`         | Sweep supported bands and report **RSSI peaks** to find the most active frequencies                     |
| `sniff`        | Raw frame sniffer at the current selected frequency |
| `replay`       | Record up to **64 raw frames** and **play them back**            |
| `jam`          | Transmit **random bursts** across a selected band, prompt for hold ms per freq and gap us between burst            |
| `setfrequency` | Set the operating **frequency** (choose a band list or enter a **Custom** MHz value) |
| `config`       | Interactive setup of **SPI pins** and **GDO0**, initializes CC1101 |

---

## 📝 Notes

- **TI CC1101** module is available everywhere for very cheap (1-2$).
- **scan** prompts for an RSSI threshold (in dBm) and only reports peaks that meet or exceed that value.
- Make sure you pick the operating frequency carefully, **a few kilo hertz of offset** can noticeably degrade reception.
- Use `scan` to discover a device’s frequency, for example, start the scan, press the remote repeatedly for few seconds, then hit ENTER to stop and pick the best frequency (the one showing the highest RSSI).
---

## ⚙️ `config`


**Configure the CC1101 pins/params:**

- **CS** (CSN, Chip Select)
- **SCK / MISO / MOSI**
- **GDO0**
- CC1101 Pinout
- ![e9lninwf098d1](https://github.com/user-attachments/assets/67be792e-1611-4f78-85d0-c82503045292)

---

## 📌 Example Usage

```bash
config             # Configure SPI pins and GDO0, initialize CC1101
setfrequency       # Choose a band or enter a custom MHz value
scan               # Sweep band and print RSSI peaks (press ENTER to stop)
sniff              # Raw pulse capture at current freq (press ENTER to stop)
replay             # Record frames and pres ENTER to replay it
jam                # Choose a band and start jamming
```

---

## 🔧 Hardware


![61nc3Go5p6L](https://github.com/user-attachments/assets/9d04a417-a9dc-4ee9-96f0-2cb60d0806f7)

