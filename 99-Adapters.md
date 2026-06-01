# USB Adapters

## What is a USB adapter?

A USB adapter mode temporarily turns the device into a dedicated USB tool instead of the normal interactive CLI.

In normal mode, the firmware behaves like a multi-protocol terminal. In adapter mode, it reboots into one specific USB-compatible protocol so that existing desktop tools can use the ESP32 as if it were a real hardware adapter.

Typical flow:

1. Open the normal firmware CLI.
2. Select a USB adapter mode.
3. Configure the GPIOs used by this adapter.
4. The configuration is saved as a one-shot boot mode.
5. The device reboots and exposes a dedicated USB CDC interface.
6. Use the matching desktop tool on `/dev/ttyACM0`, `/dev/ttyACM1`, etc.
7. Reset the device to return to normal firmware mode.

This makes it possible to reuse mature tools such as `flashrom`, `avrdude`, `OpenOCD`, `sigrok/PulseView`, `LIRC`, or simple serial scripts without adding all of their complexity to the firmware UI.

# Available USB adapters

## USB-UART adapter

### Description

The USB-UART adapter exposes one USB CDC serial port and bridges it to two ESP32 GPIOs used as UART RX and TX.

The adapter RX pin is an ESP32 input and must be connected to the target TX pin.  
The adapter TX pin is an ESP32 output and must be connected to the target RX pin.

### What it is useful for

- Reading boot logs from microcontrollers.
- Accessing a serial console.
- Talking to AT-command modules.
- Debugging UART devices.
- Using the ESP32 as a simple USB-to-serial dongle.
- Flashing some targets when their boot/reset sequence is handled manually.

### Compatible tools

- `screen`
- `picocom`
- `minicom`
- `pyserial`
- `esptool.py` in some cases, if the target is already in bootloader mode or reset/boot is handled externally
- Any program able to open a serial port

### Wiring

| Adapter pin | Target pin |
|---|---|
| Adapter RX GPIO | Target TX |
| Adapter TX GPIO | Target RX |
| GND | GND |

### Examples

```bash
picocom -b 115200 /dev/ttyACM0
```

```bash
screen /dev/ttyACM0 115200
```

```bash
python3 -m serial.tools.miniterm /dev/ttyACM0 115200
```

---

## Flashrom SPI adapter

### Description

The Flashrom SPI adapter exposes a `serprog`-compatible SPI programmer over USB CDC. It allows `flashrom` to communicate with SPI flash chips through the ESP32 GPIOs.

This mode is mainly designed for external SPI NOR flash chips.

### What it is useful for

- Reading SPI flash chips.
- Writing SPI flash chips.
- Verifying firmware images.
- Dumping BIOS/UEFI flash memories.
- Testing unknown SPI flash chips.
- Recovering devices when the flash can be accessed externally.

### Compatible tools

- `flashrom`
- Scripts that can speak the `serprog` protocol

### Wiring

| Adapter pin | Flash chip pin |
|---|---|
| CS GPIO | CS# |
| SCK GPIO | CLK |
| MISO GPIO | DO / IO1 |
| MOSI GPIO | DI / IO0 |
| GND | GND |

Additional notes:

- Use **3.3 V flash chips only**, or add proper level shifting.
- Connect `WP#` and `HOLD#` high if the chip requires it.
- Power the chip correctly before starting `flashrom`.
- In-circuit flashing may fail if the rest of the board drives the SPI bus.

### Examples

Read a flash chip:

```bash
flashrom -p serprog:dev=/dev/ttyACM0:921600,spispeed=4M -r dump.bin
```

Probe with verbose output:

```bash
flashrom -p serprog:dev=/dev/ttyACM0:921600,spispeed=4M -V
```

Write and verify an image:

```bash
flashrom -p serprog:dev=/dev/ttyACM0:921600,spispeed=4M -w firmware.bin
```

---

## AVRDUDE Bus Pirate SPI adapter

### Description

The AVRDUDE adapter exposes the legacy Bus Pirate binary SPI protocol expected by `avrdude -c buspirate`.

It is intended for AVR ISP programming over SPI. The CS pin is used as the AVR RESET line.

### What it is useful for

- Programming ATmega/ATtiny chips through ISP.
- Reading AVR flash.
- Writing AVR flash.
- Reading or writing fuses.
- Recovering Arduino-compatible boards through the ISP header.

### Compatible tools

- `avrdude`

### Wiring

| Adapter pin | AVR target pin |
|---|---|
| RESET / CS GPIO | RESET |
| SCK GPIO | SCK |
| MISO GPIO | MISO |
| MOSI GPIO | MOSI |
| GND | GND |

Additional notes:

- The adapter does **not** supply target power.
- Power the AVR separately.
- Use a safe SPI speed first, especially with low-clocked AVR chips.

### Examples

Probe an ATmega328P:

```bash
avrdude -c buspirate -P /dev/ttyACM0 -p m328p -v -x spifreq=1
```

Read flash:

```bash
avrdude -c buspirate -P /dev/ttyACM0 -p m328p -U flash:r:dump.hex:i -x spifreq=1
```

Write flash:

```bash
avrdude -c buspirate -P /dev/ttyACM0 -p m328p -U flash:w:firmware.hex:i -x spifreq=1
```

Read fuses:

```bash
avrdude -c buspirate -P /dev/ttyACM0 -p m328p -U lfuse:r:-:h -U hfuse:r:-:h -U efuse:r:-:h
```

---

## SUMP logic analyzer

### Description

The SUMP logic analyzer adapter exposes a SUMP/Open Bench Logic Sniffer-compatible device over USB CDC.

The selected GPIOs are mapped to logic analyzer channels `D0` to `D7`. The sampling rate and capture size are configured by the host tool.

### What it is useful for

- Capturing digital signals.
- Debugging SPI, I2C, UART, 1-Wire, IR, or custom protocols.
- Checking timing issues.
- Verifying bit-banged protocol implementations.
- Exporting captures to `.sr`, `.vcd`, or other formats.

### Compatible tools

- PulseView
- `sigrok-cli`
- Tools compatible with SUMP or Open Bench Logic Sniffer devices



### Wiring

| Adapter channel | Target signal |
|---|---|
| D0 | First selected GPIO signal |
| D1 | Second selected GPIO signal |
| D2 | Third selected GPIO signal |
| ... | ... |
| D7 | Eighth selected GPIO signal |
| GND | GND |

### Examples

Open PulseView:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/e323e2d6-9ce2-4077-b950-4835fcaca356" />

```bash
pulseview
```

In PulseView, select a SUMP/Open Bench Logic Sniffer compatible driver and use the serial port exposed by the device, for example `/dev/ttyACM0`.

Capture with `sigrok-cli`:

```bash
sigrok-cli --driver=ols:conn=/dev/ttyACM0 --config samplerate=1m --samples 100000 -o capture.sr
```

Export to VCD:

```bash
sigrok-cli --driver=ols:conn=/dev/ttyACM0 --config samplerate=1m --samples 100000 -O vcd -o capture.vcd
```

---

## OpenOCD Bus Pirate adapter

### Description

The OpenOCD adapter exposes a Bus Pirate-compatible transport for JTAG and SWD through USB CDC.

OpenOCD connects to the adapter through the serial port and selects the transport at runtime. JTAG uses `TCK`, `TMS`, `TDI`, and `TDO`. SWD uses `SWCLK` and `SWDIO`.

### What it is useful for

- Debugging ARM microcontrollers over SWD.
- Debugging JTAG targets.
- Reading target IDs.
- Flashing supported MCUs.
- Using `gdb` through OpenOCD.
- Basic hardware bring-up and recovery.

### Compatible tools

- `openocd`
- `gdb`
- IDEs that use OpenOCD internally

### Wiring

JTAG wiring:

| Adapter pin | Target pin |
|---|---|
| TCK GPIO | TCK |
| TMS GPIO | TMS |
| TDI GPIO | TDI |
| TDO GPIO | TDO |
| GND | GND |

SWD wiring:

| Adapter pin | Target pin |
|---|---|
| SWCLK GPIO | SWCLK |
| SWDIO GPIO | SWDIO |
| GND | GND |

Additional notes:

- Connect target reset if your setup or OpenOCD target config needs it.
- Bus Pirate-compatible transports are usually not as fast as dedicated JTAG/SWD probes.
- This mode is better for debug, probing, recovery, and experimentation than for high-speed production flashing.

### Examples

SWD target example:

```bash
openocd -f interface/buspirate.cfg -c "buspirate port /dev/ttyACM0; transport select swd" -f target/stm32f1x.cfg
```

JTAG target example:

```bash
openocd -f interface/buspirate.cfg -c "buspirate port /dev/ttyACM0; transport select jtag" -f target/stm32f1x.cfg
```

Connect with GDB:

```bash
arm-none-eabi-gdb firmware.elf
```

Then inside GDB:

```gdb
target extended-remote localhost:3333
monitor reset halt
load
continue
```

---

## USB IR Toy / LIRC adapter

### Description

The USB IR Toy adapter exposes IR TX/RX through a USB CDC interface compatible with tools that support the USB IR Toy / LIRC `irtoy` driver.

It can be used to receive, inspect, and transmit infrared remote-control signals.

### What it is useful for

- Capturing IR remote signals.
- Visualizing raw IR timings.
- Creating LIRC remote configuration files.
- Sending IR commands.
- Testing IR LEDs and receivers.
- Debugging TV, projector, amplifier, air conditioner, or media remote protocols.

### Compatible tools

- `mode2`
- `xmode2`
- `irrecord`
- `irsend`
- `lircd`
- Other LIRC-compatible tools

### Wiring

| Adapter pin | IR component |
|---|---|
| IR TX GPIO | IR LED driver input |
| IR RX GPIO | IR receiver output |
| GND | GND |

Additional notes:

- For IR TX, use a proper transistor/MOSFET driver if the IR LED needs more current than a GPIO can provide.
- For IR RX, use a demodulated IR receiver module when working with common remote-control protocols.
- Make sure the receiver frequency matches the target protocol, usually around 38 kHz for many remotes.

### Examples

Read raw IR pulses:

```bash
mode2 --driver=irtoy --device=/dev/ttyACM0
```

Visualize IR pulses:

```bash
xmode2 --driver=irtoy --device=/dev/ttyACM0
```

Record a remote:

```bash
irrecord -H irtoy -d /dev/ttyACM0 remote.conf
```

Run LIRC manually for testing:

```bash
lircd --driver=irtoy --device=/dev/ttyACM0 --nodaemon
```

---

## SubGHz Raw CDC CC1101 adapter

### Description

The SubGHz Raw CDC adapter exposes a CC1101 radio module through a simple USB CDC serial protocol.

It is designed for raw SubGHz OOK-style experiments where a host script or terminal sends commands to configure the radio, receive raw timings, or transmit raw data.

### What it is useful for

- Testing CC1101 wiring.
- Receiving raw SubGHz OOK signals.
- Transmitting raw SubGHz test signals.
- Building Python tools around a simple serial protocol.
- Experimenting with 315 MHz, 433.92 MHz, 868 MHz, or 915 MHz setups depending on the CC1101 module and legal constraints.
- Debugging your own receivers and transmitters.

### Compatible tools

- `screen`
- `picocom`
- Python scripts using `pyserial`
- Custom serial tools
- Firmware-specific test scripts

### Wiring

| Adapter pin | CC1101 pin |
|---|---|
| SCK GPIO | SCK |
| MISO GPIO | MISO |
| MOSI GPIO | MOSI |
| CS GPIO | CS / SS |
| GDO0 GPIO | GDO0 |
| GND | GND |
| 3.3 V | VCC |

Additional notes:

- Use a CC1101 module that matches the frequency band you want to test.
- Respect local radio regulations.
- Start with low TX power when testing.
- Keep antenna wiring reasonable; bad antennas can make reception and transmission look broken.

### Examples

Open a raw terminal:

```bash
screen /dev/ttyACM0 38400
```

Open with `picocom`:

```bash
picocom -b 38400 /dev/ttyACM0
```

Example Python test script:

```bash
python3 test_subghz_raw_cdc_big_cmd.py --port /dev/ttyACM0 --freq 433.920 --max-len 32768 --pairs 100
```

Example interactive commands depend on the firmware serial protocol. Typical commands include version query, frequency configuration, receive mode, transmit mode, and raw payload transfer.

---
