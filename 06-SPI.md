# SPI Mode

This mode allows interaction with devices using the Serial Peripheral Interface (SPI) protocol.  
It supports sniffing, sd operations, and accessing SPI flash chips.

---

## 🧩 Commands

| Command               | Description                                |
|------------------------|--------------------------------------------|
| `sniff`               | Monitor SPI bus traffic [NYI]              |
| `slave`               | Acts as a slave device logging master input              |
| `sdcard`               | Monitor SD card operations          |
| `flash probe`         | Detect and identify attached flash chip  |
| `flash analyze`	| Analyze flash for entropy, signatures, secrets | 
| `flash strings [minlen]`	| Extract printable ASCII strings from flash | 
| `flash search <keyword>`	| Search flash memory for a specific ASCII/hex string | 
| `flash read <addr> <len>`          | Read data from SPI flash              |
| `flash write <addr> <data>`         | Write data to SPI flash              |
| `flash erase`         | Erase sectors/blocks of flash       |
| `config`              | Configure SPI pins and settings     |
| `[0x9F r:3]`           | Send raw SPI instructions (e.g., JEDEC ID)  |

---

## 📝 Notes

- JEDEC ID detection using command flash probe (0x9F).
- Reading and writing SPI NOR flash (e.g., W25Q series) using flash read, flash write, and flash erase.
- Patch write: flash writes that automatically preserve the target sector.
- ASCII and hex/decimal input, including escaped strings (e.g., "Hello\\0").
- Custom bytecode instructions.
- Slave mode is not available on M5Stick.
- Slave mode uses the following library: https://github.com/hideakitai/ESP32SPISlave
- Sd Card shell supports operations such as: 
  - `cd [dir]` – Change directory  
  - `ls` – List files and directories  
  - `cat <filepath>` – Display file content  
  - `touch <filepath>` – Create an empty file  
  - `rm <file|dir>` – Delete a file or a directory
  - `mkdir <dir>` – Create a new directory  
  - `echo TEXT > <filepath> ` – Write data to a file (overwrite)  
  - `echo TEXT >> <filepath>` – Append data to a file  
- Standard SPI flash pinout:
<img width="224" height="119" alt="image" src="https://github.com/user-attachments/assets/892e8eaf-a034-4e4b-bdbf-80a44f3f1463" />



---

## 📌 Example Usage

```bash
mode spi
config
sniff
slave
sdcard        # Enter SD card operations mode
flash probe
flash analyze
flash analyze 0x0
flash strings
flash strings 12
flash search buffer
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

![sd](https://github.com/user-attachments/assets/ddb2d82e-c3b9-414f-95fd-bfc05ce0962f)
![71QG61eK5tL](https://github.com/user-attachments/assets/d7e9f28a-cba1-4e9e-9357-71e57ded3e5e)

