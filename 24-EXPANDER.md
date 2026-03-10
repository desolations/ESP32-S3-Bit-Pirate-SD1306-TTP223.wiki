# EXPANDER



The **EXPANDER mode** allows the Bus Pirate to communicate with an external **ESP32 Bus Expander** device.


Instead of running all features on the main microcontroller, the Bus Pirate can delegate specific hardware capabilities to a secondary device connected via UART.


The expander acts as a **radio coprocessor**, extending the capabilities of the main Bus Pirate firmware.



---



## 🧠 Concept



Some hardware features are not available on the primary Bus Pirate board.



The **ESP32 Bus Expander** solves this by adding a secondary microcontroller dedicated to additional radios or peripherals.



Architecture:



ESP32 Bus Pirate (ESP32-S3)

        │

        │ UART

        ▼

ESP32 Bus Expander (ESP32-C5)



- The **Bus Pirate remains the main interface** (CLI, scripting, tools).

- The **Expander provides additional hardware capabilities**.



This architecture allows new hardware features to be added **without modifying the main Bus Pirate board**.



---


## 📦 Project



The firmware for the expander is developed in a separate repository.



https://github.com/geo-tp/ESP32-Bus-Expander