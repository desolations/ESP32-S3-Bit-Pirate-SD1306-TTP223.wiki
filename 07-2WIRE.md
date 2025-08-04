# 2WIRE Mode

This mode is designed for interacting with smartcards and synchronous serial devices over a simple 2-wire interface, typically used in memory cards.

---

## 🧩 Commands

| Command                | Description                                              |
|------------------------|----------------------------------------------------------|
| `sniff`                | Sniff 8-bit data with start/stop bits [NYI]              |
| `config`               | Configure pins and detection thresholds                  |
| `smartcard probe`      | Read ATR (Answer to Reset) from smartcard                |
| `smartcard security`   | Read security memory and remaining attempts              |
| `smartcard dump`       | Dump all memory (main, security, protection)             |
| `smartcard unlock`     | Unlock smartcard using the PSC (PIN code)                |
| `smartcard psc [get]`  | Read current PSC (if smartcard is unlocked)              |
| `smartcard psc set`    | Update PSC (PIN code) if smartcard is unlocked           |
| `smartcard write`      | Write a given byte at a given offset                     |
| `smartcard protect`    | Lock smartcard memory by setting protection bits to 1    |
| `[0xAB r:4]`           | Raw instruction syntax for 2WIRE bit patterns [NYI]      |

---

## 📝 Notes

- `smartcard` subcommands support reading from SLE44XX-compatible cards.
- `psc get`, `psc set`, `write` and `protect` require unlocking the card.
- `write` will prompt for an offset (memory address) and the data byte to write.
- Some SLE44XX clone cards ignore the protection memory, even after setting protection bits, writing to memory may still be possible.
- Most SLE44XX cards require a 5V power supply to operate reliably
- SLE44XX pinout:

![Smart-Card-Pin-out-3](https://github.com/user-attachments/assets/038dad60-d2a3-452d-8e3f-2ba08d2d4508)


---

## 📌 Example Usage

```bash
smartcard probe
smartcard dump
smartcard security
smartcard unlock
smartcard psc
smartcard psc set
smartcard protect
smartcard write
sniff
config
[0x5A r:1]
```
## ▶️ Demo
![demo9](https://github.com/user-attachments/assets/e569d43b-e60f-4ede-8784-943f750f2863)


## 🔧 Hardware

![flash_sim8_front](https://github.com/user-attachments/assets/9c451e8b-392b-489b-b6a9-24e0fef55245)
![smart-costa-card-500x500](https://github.com/user-attachments/assets/2c6357c2-a8c4-4d8b-9ad6-47e664f94821)

