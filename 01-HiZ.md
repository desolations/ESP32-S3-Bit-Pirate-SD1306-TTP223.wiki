# HiZ Mode (High Impedance)

This is the **default mode** when the firmware starts, it disables all lines.

---

## 🧩 Commands

There are **no specific commands** available in HiZ mode.

You can still use global commands like:

| Command         | Description                        |
|-----------------|------------------------------------|
| `mode <name>`   | Switch to another mode             |
| `system`        | Opens an interactive shell for system commands       |
| `man`           | Opens a firmware guide (quick start, examples, etc) |
| `profile`           | Opens a shell to load and save pins configuration |
| `wizard <pin>`           | Monitor a pin and detect signal type |
| `logic <pin>`   | Display a logic analyzer on the ESP32 screen         |
| `analogic <pin>`  | Read and display analog values of the given pin on the ESP32 screen                 |
| `help`          | Display available commands         |
| `P`, `p`        | Pull-up management (has no effect in HiZ mode) |

---

## 📝 Notes

> ⚠️ **Note on ESP32 hardware limitations**:
> The term **HiZ** comes from the original Bus Pirate, where pins could be fully tri-stated.  
> On the ESP32, there is **no true "disconnected" state** — instead, we configure all pins as inputs with no pull-up or pull-down resistors.


---

## 📌 Example Usage

```bash
mode         # open mode selector
logic 1
analogic 1
wizard 1
help
system
P
p
```

## ▶️ Demo

![system](https://github.com/user-attachments/assets/7a036f24-90f1-4d0c-a964-d8482c6f1555)
