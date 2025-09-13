# LittleFS (Filesystem)

LittleFS is a lightweight filesystem available on the ESP32 Bus Pirate, useful for uploading/downloading small files directly in the flash memory.

<img width="558" height="572" alt="image" src="https://github.com/user-attachments/assets/f3cb8d83-b50d-45d0-98f0-c78c4a535547" />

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

With LittleFS, you can treat your ESP32 like a tiny USB stick accessible over Wi-Fi.