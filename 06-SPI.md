# SPI Mode

This mode allows interaction with devices using the Serial Peripheral Interface (SPI) protocol.  
It supports sniffing, configuration, and accessing SPI flash chips — though most features are currently not implemented.

---

## 🧩 Commands

| Command               | Description                                |
|------------------------|--------------------------------------------|
| `sniff`               | Monitor SPI bus traffic [NYI]              |
| `sdcard`               | Monitor SD card operations  [NYI]          |
| `flash probe`         | Detect and identify attached flash chip [NYI] |
| `flash read <adr> <len>`          | Read data from SPI flash [NYI]             |
| `flash write <adr> <data>`         | Write data to SPI flash [NYI]              |
| `flash erase`         | Erase sectors/blocks of flash [NYI]        |
| `config`              | Configure SPI pins and settings [NYI]      |
| `[0x9F r:3]`           | Send raw SPI instructions (e.g., JEDEC ID) [NYI] |

---

## 📝 Notes

- SPI mode is **under development**, and commands are currently placeholders.
- The goal is to support:
  - Passive sniffing of SPI traffic.
  - Basic flash chip detection (`0x9F` JEDEC ID).
  - Reading/writing to SPI NOR flash (e.g., W25Q series).
  - Custom instructions via bytecode syntax (`[0x... r:N]`).
- The `config` command will later allow selection of pins (MOSI, MISO, SCK, CS), speed, and mode (0–3).
- Bytecode instruction syntax is planned but **not yet functional**.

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
flsh write 64 16 16 16
[0x9F r:3]    # Read JEDEC ID
