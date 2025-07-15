# SPI Mode

This mode allows interaction with devices using the Serial Peripheral Interface (SPI) protocol.  
It supports sniffing, sd operations, and accessing SPI flash chips.

---

## 🧩 Commands

| Command               | Description                                |
|------------------------|--------------------------------------------|
| `sniff`               | Monitor SPI bus traffic [NYI]              |
| `sdcard`               | Monitor SD card operations  [NYI]          |
| `flash probe`         | Detect and identify attached flash chip [NYI] |
| `flash read <addr> <len>`          | Read data from SPI flash [NYI]             |
| `flash write <addr> <data>`         | Write data to SPI flash [NYI]              |
| `flash erase`         | Erase sectors/blocks of flash [NYI]        |
| `config`              | Configure SPI pins and settings [NYI]      |
| `[0x9F r:3]`           | Send raw SPI instructions (e.g., JEDEC ID) [NYI] |

---

## 📝 Notes

- JEDEC ID detection using command flash probe (0x9F).
- Reading and writing SPI NOR flash (e.g., W25Q series) using flash read, flash write, and flash erase.
- Patch write: flash writes that automatically preserve the target sector.
- ASCII and hex/decimal input, including escaped strings (e.g., "Hello\\0").
- Custom bytecode instructions.

---

## 📌 Example Usage (Future)

```bash
mode spi
config
sdcard        # Enter SD card operations mode
flash probe
flash read 0x0 1024
flash read 128 32
flash write 0x0 0xAA 0xBB 0xCC... 
flash write 0x1 "hello\\0"
flash write 64 16 16 16
[0x9F r:3]    # Read JEDEC ID
```

## ▶️ Demo
![demo3](https://github.com/user-attachments/assets/4d5c2e86-07ee-4056-a632-b6422e375ff4)

## 🔧 Hardware


![flash-dip8-ff3a91001150163130bcc8f3e015165f](https://github.com/user-attachments/assets/569ceccb-dcc7-4a09-9776-3c03b212b2a2)

![519rJR65O-L _AC_UF1000,1000_QL80_](https://github.com/user-attachments/assets/a0ed8fd3-71d6-403d-ae1d-fa23ee6f1670)
![519rJR65O-L _AC_UF1000,1000_QL80_](https://github.com/user-attachments/assets/2eec1b3d-cdf1-4ea6-b2ef-8a69151c1eb8)

