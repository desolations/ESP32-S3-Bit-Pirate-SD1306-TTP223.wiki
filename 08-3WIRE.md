# 3WIRE Mode

This mode allows interaction with 3-wire EEPROM chips such as the 93C46/56/66/76/86 series. It supports both 8-bit and 16-bit memory organization depending on the ORG pin.

---

## 🧩 Commands

| Command                     | Description                                                   |
|-----------------------------|---------------------------------------------------------------|
| `eeprom probe`              | Detect if a 3-wire EEPROM is present                          |
| `eeprom read <addr> [n]`    | Read one or more words/bytes starting at `<addr>`             |
| `eeprom write <addr> [val]` | Write a value at address `<addr>` or multiple bytes (prompt)  |
| `eeprom dump`               | Dump the entire EEPROM memory                                 |
| `eeprom erase`              | Erase the entire memory (sets all bits to 1)                  |
| `config`                    | Configure 3-wire pin mapping and ORG mode                     |

---

## 📝 Notes

- EEPROMs with an `ORG` pin allow selecting between x8 and x16 organization.
- ORG tied to **GND** → x8 (8-bit) mode.
- ORG tied to **VCC** → x16 (16-bit) mode.
- The probe may misdetect blank chips (all bits = 1). Use `dump` to verify.
- 93XX56A devices are always x8. 93XX56B devices are always x16.
- Pinout for 93CX6 series: 
<img width="239" height="211" alt="56" src="https://github.com/user-attachments/assets/4295ea91-4c26-41c7-94db-956fdf442742" />

---

## 📌 Example Usage

```bash
eeprom probe
eeprom read 0x10
eeprom read 0x00 32
eeprom write 0x20 0xAA
eeprom write 0x20 128
eeprom write 0x30        # Prompt for multiple bytes
eeprom dump
eeprom erase
config
```
## 🔧 Hardware
<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/1b3f714c-ca91-41f6-be71-d67f216f17b3" />

![AD56042 uJPM](https://github.com/user-attachments/assets/670ae6cc-6e13-40ed-82f6-f98a6c043161)
