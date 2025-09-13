# LittleFS (Filesystem)

LittleFS is a lightweight filesystem available on the ESP32 Bus Pirate, useful for uploading/downloading small files directly in the flash memory.

<img width="552" height="550" alt="image" src="https://github.com/user-attachments/assets/7419759e-94a1-4f42-a18d-03a5a2c09b8b" />

## WebUI

The firmware provides a **web interface** accessible from your browser: 
- <img width="180" height="64" alt="image" src="https://github.com/user-attachments/assets/fd85f2e9-cce2-49f4-bd92-cc390dc05842" />
- Upload files directly into the panel
- See all stored files with their sizes
- Download files
- Delete files

## Limitations

- ⚠️ Maximum space available: about **1.5 MB**
- 🚫 No support for subfolders: only the root (`/`) is available
- 🧹 Filesystem size is fixed at compile time


---

With LittleFS, your can import/export data from the ESP32 Bus Pirate.