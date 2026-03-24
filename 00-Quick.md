# Quick Start

<img width="900" alt="ESP32 Bus Pirate Logo and Supported Protocols" src="https://github.com/user-attachments/assets/08328b5e-a526-46b0-8579-016e55dc7295" />


## What is ESP32 Bus Pirate?

ESP32 Bus Pirate is a **multi-protocol exploration and debugging tool** for hardware hacking.

It allows you to:

* Explore electronic buses (I2C, SPI, UART, 1-Wire, JTAG, SWD, CAN, etc.)
* Explore radio protocols (RFID, RF, Bluetooth, WiFi)
* Reverse engineer unknown devices
* Send raw transactions
* Read / write memories (EEPROM, Flash, Smartcards)
* Automate tests and scripts

Think of it as a **modern, scriptable toolbox** running on ESP32, with a large range of supported protocols.

---


## What You Need

To get started with ESP32 Bus Pirate, you only need a few basic components.

<img width="200" height="200" alt="568630861-19fed0c9-b2b0-442c-ae62-88eccc37fe32" src="https://github.com/user-attachments/assets/b9ffca22-95bd-45cf-91f8-fc001c90df09" />
<img width="200" height="200" alt="568627997-190ad2f3-1d80-419a-ac79-5ce62debcbd5" src="https://github.com/user-attachments/assets/22e46aff-4188-4f79-bf95-319d426fba3d" />
<img width="200" height="200" alt="568627898-b41af0d3-04c8-49d0-bef4-dd905d43a88d" src="https://github.com/user-attachments/assets/a2721a20-1f61-481c-814f-4adda2f38e6a" />
<img width="220" height="199" alt="568632135-e0a3e5f6-2545-4999-b5bb-97189c6d50d8" src="https://github.com/user-attachments/assets/8e0476ab-f563-4d0d-b370-9330b1fb67ee" />



- An **ESP32-S3 board**
  - Any ESP32N8 or ESP32N16, **at least 8MB Flash**, no PSRAM required
  - For maximum compatibility, use the boards listed in the [README](https://github.com/geo-tp/ESP32-Bus-Pirate?tab=readme-ov-file#supported-devices)
  - You can install the firmware in one click using the [Web Flasher](https://geo-tp.github.io/ESP32-Bus-Pirate/webflasher/)
- Wiring:
  - Dupont jumper wires (male/female)
  - Or Grove → Dupont / Qwiic → Dupont cables
  - Test hooks / grabbers


## Optional Accessories

Additional protocol support and features can be enabled by connecting external modules:

<img width="200" height="200" alt="568631174-d9edacbe-f27f-4f12-adf7-11878c4df502" src="https://github.com/user-attachments/assets/f968f66f-7070-45da-9ca4-6541e41e4320" />
<img width="200" height="200" alt="568633519-5f0afe52-606f-480b-9129-241bbbb055fb" src="https://github.com/user-attachments/assets/7d89d737-e8ca-4d6a-aab9-37fe16a91451" />
<img width="200" height="200" alt="568632742-4c7113a9-0d81-4d5b-b46e-dfda51d7b6ae" src="https://github.com/user-attachments/assets/678795ab-7d66-4dae-aaad-e4cc78082db5" />
<img width="200" height="200" alt="568638081-aa359678-d140-46ad-bdaa-39b91ca2d969" src="https://github.com/user-attachments/assets/a38641f9-885c-4d0f-8c16-135c6b8d2ce3" />




- [Accessories from the Original Bus Pirate ecosystem](https://buspirate.com/get/) 
- [ESP32 Bus Pirate Dock for ESP32S3 DevKit](https://github.com/AndreiVladescu/ESP32-Bus-Pirate-Dock)
- [ESP32 Bus Expander for WiFi 5GHZ](https://github.com/geo-tp/ESP32-Bus-Expander)

The connection details, references, and information for each module are described in the corresponding [mode](https://github.com/geo-tp/ESP32-Bus-Pirate/wiki).

---


## Basic Concept

Everything is done using commands.
Don’t worry though, **most commands are intentionally kept very simple**. 

In many cases, **you only need to type a single word** with no arguments or flags at all, such as `read`, `receive`, or `scan`.
Some commands do accept arguments, but they follow straightforward and **intuitive formats**.

General form:

```
command [arg1] [arg2] ...
```

Examples:

```
scan
monitor 0x13
wizard 1
sniff
logic 1
jam
read 0x13 6
```

* Arguments are space-separated
* Arguments in `< >` are required
* Arguments in `[ ]` are optionnal
* Numbers can be decimal or hex:

```
255
0xFF
```
You can **chain multiple commands**, **repeat commands**, and **insert delays** between actions.  
This makes it possible to build simple scripts directly from the command line interface.

Exemples:
```
m dio || read 1 || set 1 LOW || delayms 1 || set 1 HIGH
repeat 5 scan
repeat 10 set 1 LOW || delayus 100 || set 1 HIGH || delayus 100
```

---

## Switching Protocol Modes

You usually start by selecting a protocol:

Type `m`, `mode` or `m uart`, `m i2c`.

```
m         (prompt for mode)
mode      (prompt for mode)
mode uart (direct mode access)
m dio     (direct mode access)
```
---

## Example 1 – Some I2C operations

![490790516-229dc03c-cb8a-40f2-935c-096d59462378](https://github.com/user-attachments/assets/740447cc-65c2-4281-a9b7-8634a6d7b853)

## Example 2 – Some UART operations

![466254812-6c6752c8-dc4e-47a8-b10c-7e178987f9b1](https://github.com/user-attachments/assets/e3c2dc1e-886f-41a8-8fd3-e51864dd302c)

---

## Bytecode Instructions

ESP32 Bus Pirate also supports **instruction-based execution**(similar to bytecode).
See [Instruction Syntax](https://github.com/geo-tp/ESP32-Bus-Pirate/wiki/99-Instructions).


![demo17](https://github.com/user-attachments/assets/e89bd841-4366-4cdb-ba7f-279c2281c8de)



---

## Python Scripting

You can control ESP32 Bus Pirate from Python over Serial. See [Python Automation](https://github.com/geo-tp/ESP32-Bus-Pirate/wiki/99-Python)

![ezgif-4508b9f0394d2712](https://github.com/user-attachments/assets/654d90df-23f2-4788-b5e8-0c6f8bf34732)


---


ESP32 Bus Pirate is designed to be **explored**.
Type commands, experiment, break things, learn.
