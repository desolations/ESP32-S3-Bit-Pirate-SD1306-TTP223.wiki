# LoRa Mode

LoRa mode provides access to **SX1262** LoRa transceivers for packet transmission, reception and RF analysis.

It supports raw LoRa communication, RSSI monitoring, frequency scanning, recording/replay and Meshtastic packet analysis.



## 🧩 Commands

Arguments in `< >` are required, while arguments in `[ ]` are optional.

Command | Description
--- | ---
`send <payload>` | Send a text or hexadecimal LoRa payload
`spam <payload> [interval]` | Repeatedly transmit a payload ⚠️
`jam [seconds]` | Transmit a continuous carrier for RF testing ⚠️
`receive` | Receive LoRa packets and display payload, RSSI and SNR
`record` | Receive and save a LoRa packet to LittleFS
`load` | Load and transmit a previously recorded `.lora` packet
`rssi [interval]` | Monitor RSSI at the current frequency
`scan` | Scan a frequency range for RF activity
`waterfall` | Display real-time frequency activity on supported screens
`cad [interval]` | Run LoRa Channel Activity Detection
`ear` | Convert RSSI variations into audio tones
`airtime [bytes]` | Calculate estimated LoRa Time-on-Air
`setfreq <MHz>` | Set the operating frequency
`status` | Display the current radio configuration and statistics
`meshtastic` | Open the Meshtastic analysis shell
`config` | Configure SX1262 pins and LoRa parameters


## ⚠️ Important Warning (Transmission / Jamming)

* RF transmission may be regulated depending on frequency, power and local legislation.
* Jamming can interfere with legitimate radio communications. Use only in controlled test environments.
* Always use an antenna suitable for the selected frequency.


## ⚙️ `config`

Configure the SX1262 pins and radio parameters:

* SCK / MISO / MOSI / CS
* RESET / BUSY / DIO1
* Frequency
* Bandwidth
* Spreading Factor
* Coding Rate
* TX Power
* Preamble
* Sync Word
* CRC / IQ / TCXO

Default profile: **868 MHz, 125 kHz bandwidth, SF9, CR 4/7, 14 dBm**.


## 📝 Notes

* LoRa mode currently targets the **SX1262**.
* `record` stores the radio configuration together with the payload in a `.lora` file.
* `scan`, `rssi`, `waterfall` and `cad` can be used to identify and analyze LoRa activity.
* `meshtastic` provides a lightweight shell for sending, receiving and inspecting Meshtastic frames using common modem presets and optional channel keys.
* Long-running commands can be stopped by pressing **ENTER**.
* Transmitter and receiver must use compatible frequency and LoRa modulation parameters.


## 📌 Example Usage

    config                 # Configure SX1262 and LoRa parameters
    status                 # Display current configuration
    send Hello             # Send a LoRa packet
    receive                # Receive LoRa packets
    scan                   # Scan for RF activity
    waterfall              # Display frequency activity
    record                 # Save a received packet
    load                   # Replay a saved .lora packet
    meshtastic             # Open Meshtastic analysis shell


## 🔧 Hardware

LoRa mode requires an **SX1262** transceiver, either integrated into the board or connected as an external SPI module.

The SX1262 uses SPI together with **RESET**, **BUSY** and **DIO1** control lines.

> ⚠️ Voltage Warning: Devices should only operate at 3.3V or 5V.
> Do not connect peripherals using other voltage levels — doing so may damage your ESP32.