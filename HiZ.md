# HiZ Mode (High Impedance)

This is the **default mode** when the firmware starts.  
All I/O pins are placed in a high-impedance (Hi-Z) state, effectively disconnected from the circuit.

---

## 🧩 Commands

There are **no specific commands** available in HiZ mode.

You can still use global commands like:

| Command         | Description                        |
|-----------------|------------------------------------|
| `mode <name>`   | Switch to another mode             |
| `help`          | Display available commands         |
| `P`, `p`        | Pull-up management (has no effect) |

---

## 📝 Notes

- This mode is useful as a **safe idle state** — no pins are driven, avoiding unintended interaction with circuits.
- Switching to a new mode automatically leaves HiZ and reconfigures the pins accordingly.
- The `P` and `p` commands have **no practical effect** in HiZ mode since no pins are active.

---

## 📌 Example Usage

```bash
mode         # open mode selector
