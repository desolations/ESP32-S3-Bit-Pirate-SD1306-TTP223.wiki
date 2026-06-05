# Terminal Selection

The ESP32 Bit Pirate firmware supports **three main modes of interaction**:

- 🖥️ **Serial CLI** – Connect over USB to send commands via a terminal.
- 🌐 **Web CLI** – Access a browser-based interface through an existing Wi-Fi network or the device's own Wi-Fi hotspot.
- 📟 **Standalone** – Use the device screen and keyboard without another device. Available on the Cardputer only.

All modes offer the same commands and features, but their setup differs depending on your device.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/6ae8adca-9db5-4e14-9ded-c9d34dc5cf05" />

<img width="600" alt="standalonemode_s" src="https://github.com/user-attachments/assets/fe74b9b2-63d3-413e-9b89-8065416887ec" />

---

## Web CLI Connection Modes

The Web CLI can be accessed using two different Wi-Fi modes.

### WiFi Connect

The device connects to an existing Wi-Fi network.

Your phone or computer must be connected to the same network as the ESP32 Bit Pirate.

This mode requires valid Wi-Fi credentials saved on the device.

### WiFi Hotspot

The device creates its own Wi-Fi hotspot.

Connect your phone or computer directly to the hotspot to access the Web CLI without an existing Wi-Fi network, router or Internet connection.

This is especially useful for:

- First-time setup.
- Portable or field usage.
- Networks where the device cannot connect.
- Devices without saved Wi-Fi credentials.

> ⚠️ **Important:**  
> The Web CLI is not active when the device is started in Serial mode.
>
> Reset the device and select either **WiFi Connect** or **WiFi Hotspot** to launch the Web CLI.

---

## Getting Started with Stick

![m5stick](https://github.com/user-attachments/assets/a0e50c47-dc77-4a6c-820b-b2069971872e)

<img width="290" alt="image" src="https://github.com/user-attachments/assets/f499afc9-8e34-447b-9d07-fd29ca97c30d" />

Since the **M5Stick** has no built-in keyboard, you can use one of the following methods.

### WiFi Connect

1. Connect to the device via **Serial** using USB. See [Serial](https://github.com/geo-tp/ESP32-Bit-Pirate/wiki/99-Serial).
2. Select Wi-Fi mode and use the `connect` command:

   ```text
   mode wifi
   connect
   ```

3. Select your Wi-Fi network and enter its password.
4. Restart the device and select **WiFi Connect** to use the browser-based CLI.

The Wi-Fi credentials are saved in NVS and reused on the next connection.

### WiFi Hotspot

Select **WiFi Hotspot** during startup to make the device create its own Wi-Fi network.

Connect your phone or computer directly to this network and open the Web CLI address displayed by the device.

WiFi Hotspot does not require saved credentials or an existing Wi-Fi network.

---

## Instant Setup with Cardputer

![cardputer](https://github.com/user-attachments/assets/021fa815-8016-47d3-a5be-d76246964cef)

The **M5Stack Cardputer** includes a built-in keyboard and screen, so you can:

- Choose **Standalone** mode to use it on its own, with no connection or Serial terminal required.
- Choose **WiFi Connect** to connect to an existing Wi-Fi network.
- Choose **WiFi Hotspot** to create a direct Wi-Fi network for the Web CLI.
- Use it with a normal USB Serial connection.

### Standalone Controls

- Use the `up/down arrows` to scroll.
- Use `esc` to scroll down line by line.
- Use `tab` to automatically restore previous commands.

### WiFi Connect

You can select your Wi-Fi network and type the password directly using the Cardputer keyboard.

If the connection is successful, the Web CLI address is displayed on the screen.

### WiFi Hotspot

Select **WiFi Hotspot** to create a Wi-Fi network directly from the Cardputer.

Connect your phone or computer to this network, then open the Web CLI in a browser.

No existing Wi-Fi network is required.

---

## Getting Started with M5StampS3, AtomS3, S3 DevKit, Xiao S3

![stamps3](https://github.com/user-attachments/assets/7a074dca-e483-4460-9281-fe381a7e42a3)

![atom](https://github.com/user-attachments/assets/569fd6ca-93be-4140-b962-4c0f230ccfdc)

![s3-devkit](https://github.com/user-attachments/assets/809a5f81-f376-44ac-89db-601ec4a137c2)

![xiaos3](https://github.com/user-attachments/assets/b63e425f-a237-48a9-a8d8-db616e73adbd)

These devices have no built-in screen or keyboard.

The board button can be used during startup to select between **WiFi Connect** and **WiFi Hotspot**.

### First-Time WiFi Connect Setup

Before using WiFi Connect, you must save Wi-Fi credentials through USB Serial:

1. Open a terminal. See [Serial](https://github.com/geo-tp/ESP32-Bit-Pirate/wiki/99-Serial).
2. Enter:

   ```text
   mode wifi
   connect
   ```

3. Select the network and enter its password.
4. Wait for the connection confirmation.

The SSID and password are saved in NVS, the ESP32 non-volatile memory.

WiFi Hotspot does not require this initial setup.

### Boot Procedure

1. Reset or power on the device without holding the board button.
2. Once powered, press the board button within three seconds:
   - **Short press** – Start **WiFi Connect**.
   - **Hold press** – Start **WiFi Hotspot**.
3. Wait for the connection or hotspot to start.
4. Open the Web CLI from your browser.

> ⚠️ **Important:**  
> Do **not hold the BOOT button while powering or resetting the device**, or it may enter USB bootloader mode.
>
> Wait until the device is powered, then press the button during the three-second selection window.

### LED Feedback

The built-in LED indicates the Wi-Fi status:

- 🔵 **Blue** – No saved Wi-Fi credentials were found.
- ⚪ **White** – The Wi-Fi connection is in progress.
- 🟢 **Green** – Connected successfully. Open the Web CLI in your browser.
- 🔴 **Red** – The connection failed.

### WiFi Connect

Use a short button press during the three-second startup window.

The device connects using the Wi-Fi credentials stored in NVS.

Your phone or computer must be connected to the same Wi-Fi network.

### WiFi Hotspot

Hold the button during the three-second startup window.

The device creates its own Wi-Fi network. Connect your phone or computer directly to this hotspot to access the Web CLI.

This mode works without saved credentials or an existing Wi-Fi network.

### Fallback to Serial

If WiFi Connect fails because of invalid credentials or an unavailable network, you can:

- Reset the device and select **WiFi Hotspot**.
- Connect through Serial, enter Wi-Fi mode and use `connect` again:

  ```text
  mode wifi
  connect
  ```

---

## Instant WiFi Setup with the T-Embeds

![tembedcc1101](https://github.com/user-attachments/assets/bac4ae2e-25c0-46b8-9481-f9db42f2e787)

![tembed](https://github.com/user-attachments/assets/4693a582-cec7-4636-b6af-9fb9d3e853d7)

### WiFi Connect

1. Power the device and select **WiFi Connect**.
2. Select your Wi-Fi network.
3. Enter your password using the encoder.
4. If the connection is successful, the Web CLI address is displayed on the screen.

### WiFi Hotspot

1. Power the device and select **WiFi Hotspot**.
2. Connect your phone or computer to the Wi-Fi network created by the device.
3. Open the Web CLI in your browser.

No existing Wi-Fi network or saved credentials are required.

---

## Instant WiFi Setup with the T-Display

![t_displays3](https://github.com/user-attachments/assets/1b08ae2d-0bcd-4338-b4d1-c079916f1ae0)

### WiFi Connect

1. Power the device and select **WiFi Connect**.
2. Select your Wi-Fi network.
3. Enter your password using the device buttons.
4. If the connection is successful, the Web CLI address is displayed on the screen.

### WiFi Hotspot

1. Power the device and select **WiFi Hotspot**.
2. Connect your phone or computer to the Wi-Fi network created by the device.
3. Open the Web CLI in your browser.

No existing Wi-Fi network or saved credentials are required.

### Fallback to Serial

If the Wi-Fi connection fails, you can:

- Reset the device and select **WiFi Hotspot**.
- Connect through Serial, enter Wi-Fi mode and use `connect` again:

  ```text
  mode wifi
  connect
  ```

---

## Serial Connection

See the dedicated page about [Serial](https://github.com/geo-tp/ESP32-Bit-Pirate/wiki/99-Serial).

---

## Note

⚠️ Some commands can interrupt the current terminal session depending on your connection type.

For example:

- Using a Wi-Fi disconnect command while connected through the Web CLI will close the browser terminal.
- Using some USB commands will end the USB Serial connection.
- Starting the device in Serial mode does not activate the Web CLI.

To access the Web CLI after starting in Serial mode, reset the device and select:

- **WiFi Connect** to connect to an existing network.
- **WiFi Hotspot** to create a direct Wi-Fi network.

💡 For features that generate a large amount of output, such as 1-Wire or I2C sniffers, it is recommended to use the Serial CLI over USB to avoid missing data in the Web terminal.

