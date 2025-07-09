
# Infrared Mode

This mode allows communication using infrared signals to send and receive remote control commands.  
It supports sending specific codes, learning signals from remotes, broadcasting Device-B-Gone codes, protocol selection, and configuration of TX/RX pins.

---

## 🧩 Commands

| Command                         | Description                                                                 |
|----------------------------------|-----------------------------------------------------------------------------|
| `send <dev> <sub> <cmd>`        | Send an IR command with current protocol, device, sub-device and command    |
| `receive`                       | Listen for incoming IR signal and decode it                                 |
| `setprotocol`                   | Choose from 83 supported IR protocols (NEC, Sony, RC5, etc.)                |
| `devicebgone`                   | Send a sequence of IR commands to power off TVs using known protocols       |
| `config`                        | Configure IR TX and RX pins                                                 |

---

## 📝 Notes

- `send` uses the current protocol defined in `setprotocol` and repeats the command 3 times.
- `receive` continuously listens for IR signals and displays the protocol + data when valid.
- `devicebgone` loops through a list of known "off" commands from 83 common IR protocols.
- `setprotocol` displays a list of all available protocols and lets you choose one.
- `config` allows you to set which GPIOs are used for IR transmit (TX) and receive (RX).

---

## 📌 Example Usage

```bash
mode infrared
config                     # Set TX and RX pins
setprotocol                # Select a protocol (e.g. NEC, Sony)
send 0 0 64                # Send command (device=0, sub=0, command=64)
receive                    # Wait for and decode IR signals
devicebgone                # Try turning off all nearby devices