# 2WIRE Mode

This mode is intended for basic serial communication protocols using 2 wires (typically clockless or synchronous),  
such as UART-like or proprietary bus sniffing. Most functionality is **not implemented yet**.

---

## 🧩 Commands

| Command       | Description                                      |
|----------------|--------------------------------------------------|
| `sniff`       | Sniff 8-bit data with start/stop bits [NYI]      |
| `config`      | Configure pins and detection thresholds [NYI]    |
| `[0xAB r:4]`  | Raw instruction syntax for 2WIRE bit patterns [NYI] |

---

## 📝 Notes

- **All features are currently inactive (NYI)**.

---

## 📌 Example Usage (Planned)

```bash

sniff
config
[0x5A r:1] 
