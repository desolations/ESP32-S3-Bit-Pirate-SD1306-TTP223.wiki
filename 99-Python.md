
# Python Scripts for ESP32 Bus Pirate

https://github.com/geo-tp/ESP32-Bus-Pirate-Scripts

This repository provides a collection of ready-to-use Python scripts to **interact**, **log**, and **automate hardware actions** using the ESP32 Bus Pirate via serial communication.

## Available Scripts

| Script | Description |
|--------|-------------|
| `wifi_scan_log.py` | Periodically scan networks and logs them timestamped to a file |
| `wifi_sniff_log.py` | Perfiodically sniff WiFi and logs timestamped raw packets to a file |
| `wifi_deauth_all.py` | Sends deauth frames to all discovered SSIDs |
| `bluetooth_sniff_log.py` | Perdiocally sniff packets and logs them timestamped to a file |
| `uart_read_log.py` | Logs all UART data receiveid into a file |
| `i2c_dump_eeprom_hex.py` | Dump the content of an I2C EEPROM in hex format to a file |
| `i2c_identify_all.py` | Detects all I2C devices and attempts to identify them |
| `i2c_glitch_all.py` | Detects all I2C devices and attempts to glitch them |
| `led_custom_animation.py` | Custom LED animation using led commands |
| `infrared_devicebgone_loop.py` | Sends 'Device-B-Gone' IR commands in loop |
| `dio_wait_and_pulse.py`  | Wait for a defined pin to go LOW to send a pulse |


## Create Your Script

On the [ESP32 Bus Pirate Scripts Repo](
https://github.com/geo-tp/ESP32-Bus-Pirate-Scripts). The `BusPirate` class abstracts serial communication and provides methods like:

```python
from bus_pirate.bus_pirate import BusPirate

bp = BusPirate.auto_connect()  # Auto-detect the ESP32 Bus Pirate
bp.start()                     # Init connection + clear 
bp.change_mode("dio")          # Switch to I2C, UART, WiFi, etc.
bp.send("set 1 LOW")           # Send a command (string)
bp.wait()                      # Wait for response (default 300ms)
lines = bp.receive()           # Read lines from the device
lines = bp.receive_all(2)      # Read lines from the device until a given silent time
bp.stop()                      # Close connection
```

Additional `Helper` class to parse and manipulate response from the ESP32 Bus Pirate.


