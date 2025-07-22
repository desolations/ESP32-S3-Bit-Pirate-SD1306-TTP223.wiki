# 2WIRE Mode

This mode is intended for basic serial communication protocols using 2 wires (typically clockless or synchronous),  
such as UART-like or proprietary bus sniffing. Most functionality is **not implemented yet**.

---

## 🧩 Commands

| Command       | Description                                      |
|----------------|--------------------------------------------------|
| `sniff`       | Sniff 8-bit data with start/stop bits [NYI]      |
| `config`      | Configure pins and detection thresholds    |
| `smartcard probe`    | Read ATR (Answer to Reset) from smartcard        |
| `smartcard security` | Read security memory and remaining attempts      |
| `smartcard dump`     | Dump all memory (main, security, protection)     |

| `[0xAB r:4]`  | Raw instruction syntax for 2WIRE bit patterns [NYI] |

---

## 📝 Notes

- `smartcard` subcommands support reading from SLE44XX-compatible cards.

---

## 📌 Example Usage (Planned)

```bash
smartcard probe
smartcard dump
smartcard security
sniff
config
[0x5A r:1]
```

## 🔧 Hardware

![flash_sim8_front](https://github.com/user-attachments/assets/9c451e8b-392b-489b-b6a9-24e0fef55245)
![smart-costa-card-500x500](https://github.com/user-attachments/assets/2c6357c2-a8c4-4d8b-9ad6-47e664f94821)

