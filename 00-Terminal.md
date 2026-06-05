
# Terminal Selection

The ESP32 Bus Pirate firmware supports **three main modes of interaction**:

- 🖥️ **Serial CLI** – Connect over USB to send commands via a terminal.
- 🌐 **Web CLI** – Access a browser-based interface through an existing Wi-Fi network or the device's own Wi-Fi hotspot.
- 📟 **Standalone** – Use the device screen and keyboard without another device. Available on the Cardputer only.

All modes offer the same commands and features, but their setup differs depending on your device.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/6ae8adca-9db5-4e14-9ded-c9d34dc5cf05" />

<img width="600" alt="standalonemode_s" src="https://github.com/user-attachments/assets/fe74b9b2-63d3-413e-9b89-8065416887ec" />

---

## Getting Started with Stick
![m5stick](https://github.com/user-attachments/assets/a0e50c47-dc77-4a6c-820b-b2069971872e)
<img width="290" alt="image" src=https://github.com/user-attachments/assets/f499afc9-8e34-447b-9d07-fd29ca97c30d>



Since the **M5Stick** has no built-in keyboard, you must:

1. Connect to the device via **Serial** using USB (see [Serial](https://github.com/geo-tp/ESP32-Bus-Pirate/wiki/99-Serial)).  
2. Select WiFi mode and use the `connect` command to join your Wi-Fi.
3. Restart the device and select **WiFi Web** mode to use the browser-based CLI.


## Instant Setup with Cardputer
![cardputer](https://github.com/user-attachments/assets/021fa815-8016-47d3-a5be-d76246964cef)

The **M5Stack Cardputer** includes a built-in keyboard and a screen, so:

- Choose **Standalone** mode to use on its own, no connection or serial needed.
- For the **Standalone** mode, use `arrows up/down` to scroll and `esc` to scroll down line by line.
- For the **Standalone** mode, use `tab` to retype automatically previous commands.
- You can **type your Wi-Fi credentials directly** on the device to connect to the Web CLI.
- You can also use it with the normal serial connection.


---

## Getting Started with M5StampS3, AtomS3, S3 DevKit, Xiao S3
![stamps3](https://github.com/user-attachments/assets/7a074dca-e483-4460-9281-fe381a7e42a3)
![atom](https://github.com/user-attachments/assets/569fd6ca-93be-4140-b962-4c0f230ccfdc)
![s3-devkit](https://github.com/user-attachments/assets/809a5f81-f376-44ac-89db-601ec4a137c2)
![xiaos3](https://github.com/user-attachments/assets/b63e425f-a237-48a9-a8d8-db616e73adbd)


These devices have no built-in screen or keyboard, so initial setup must be done **via Serial**.

### First-Time Setup

Before using the Web CLI, you **must connect over USB Serial**:

1. Open a terminal (see [Serial](https://github.com/geo-tp/ESP32-Bus-Pirate/wiki/99-Serial)) on your computer.
2. Type:  
   ```
   mode wifi
   connect
   ```
3. Select the network, password, and wait for connection confirmation, ssid and password are now saved to NVS (non-volatile memory).
4. Reboot the device normally.

### Boot Procedure and LED Feedback

On each boot if the board button is pressed within 3 seconds, the device enters in **Wi-Fi connection process** to be able to use the WEBUI instead of Serial.

- ⚪ A **white LED** will turn on indicating the start of the WiFi connection.
- 🔵 If the LED **flashes blue**, no saved Wi-Fi credentials were found on the device.
- 🟢 If the LED **flashes green**, the device successfully connected to Wi-Fi, you can now acces the WEBUI
- 🔴 If it **flashes red**, the connection failed.

> ⚠️ **Important:**  
> Do **not hold the BOOT button** when powering the device, or it will enter **USB boot mode**, which is not used for normal operation.

### Fallback to Serial

If the Wi-Fi connection fails (invalid credentials or no network), you can always:

- Connect via **Serial**, go to the **Wi-Fi mode** and use `connect` to select and connect to you WiFi.

## Instant WiFi Setup with the T-Embeds
![tembedcc1101](https://github.com/user-attachments/assets/bac4ae2e-25c0-46b8-9481-f9db42f2e787)
![tembed](https://github.com/user-attachments/assets/4693a582-cec7-4636-b6af-9fb9d3e853d7)

1. Power the device and choose WiFi Web terminal mode.  
2. Select your WiFi and type your password with the encoder.
3. If the connection is successful, the WEB UI IP will show on the screen.


## Instant WiFi Setup with the T-Dispay

![t_displays3](https://github.com/user-attachments/assets/1b08ae2d-0bcd-4338-b4d1-c079916f1ae0)


1. Power the device and choose WiFi Web terminal mode.  
2. Select your WiFi and type your password with the buttons.
3. If the connection is successful, the WEB UI IP will show on the screen.

### Fallback to Serial

If the Wi-Fi connection fails (invalid credentials or no network), you can always:

- Connect via **Serial**, go to the **Wi-Fi mode** and use `connect` to select and connect to you WiFi.

---

## Serial Connection

See the dedicated page about [Serial](https://github.com/geo-tp/ESP32-Bus-Pirate/wiki/99-Serial)

## Note

⚠️ Some commands can interrupt the current terminal session depending on your connection type.

For example, if you're connected via WiFi and use the disconnect command, the browser terminal will close.
Similarly using USB commands will end the USB Serial connection.

💡 Tip: For features that generate a large amount of output — such as 1Wire or I2C sniffers — it's recommended to use the Serial CLI over USB to avoid missing data in the Web terminal.
