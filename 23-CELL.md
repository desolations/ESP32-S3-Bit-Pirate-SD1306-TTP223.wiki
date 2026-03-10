# CELL Mode

The **CELL mode** interfaces with a **cellular modem module** to interact with GSM/LTE networks.  
It allows you to query modem status, manage the SIM card, send SMS messages, place calls, and execute USSD commands.

---

## 🧩 Commands



| Command        | Description |
|----------------|-------------|
| `modem`        | Show modem information and firmware details |
| `network`      | Display current network registration and signal information |
| `operator`     | List available cellular operators |
| `sim`          | Show SIM card status and identifiers |
| `unlock`       | Unlock the SIM card using the PIN code |
| `phonebook`    | Display contacts stored on the SIM |
| `sms`          | Perform SMS operations (send, read, delete) |
| `call`         | Perform call operations |
| `ussd [code]`  | Send a USSD command (balance, services, etc.) |
| `setmode`      | Change modem operating mode |
| `config`       | Configure modem settings and communication parameters |

---

## 📝 Notes

- The modem communicates using **AT commands** over a serial interface.
- Cellular modules require a **valid SIM card** and **network coverage**.
- Some commands may require the **SIM to be unlocked first**.
- SMS, calls, and USSD operations may incur **charges depending on your mobile operator**.
- Always ensure the **antenna is connected** before powering the modem.
- Connect UART TX/RX/GND to the ESP32 Bus Pirate and power the module:

<img width="267" alt="image" src="https://github.com/user-attachments/assets/f4158da9-6091-4522-ad60-91add3eb600b" />



---



## 📝 Notes



- The modem communicates using **AT commands** over a serial interface.
- `network` can be used to check **signal strength and registration state**.
- `operator` scans nearby carriers and lists the ones available.
- `ussd` commands allow interaction with operator services (balance, activation codes, etc.).
- `setmode` may switch between modes such as **GSM / LTE / automatic** depending on modem capabilities.



---


