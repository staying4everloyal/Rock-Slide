# ESP32-S3 Starter (PlatformIO)

This repository contains a minimal PlatformIO project targeted at the ESP32-S3 (example: `ESP32-S3-N16R8`).

Quick tasks:

- Build (PlatformIO):

```powershell
pip install -U platformio
platformio run -e esp32-s3-devkitc-1
```

- Upload to a connected board (replace `COM3` with your port):

```powershell
platformio run -e esp32-s3-devkitc-1 -t upload -p COM3
```

- Serial monitor:

```powershell
platformio device monitor -e esp32-s3-devkitc-1 -p COM3
```

Notes:

- This project uses PlatformIO because it handles board cores and dependencies cleanly for ESP32 variants. If you prefer `arduino-cli`, follow the official Espressif core docs to install the board package and use `arduino-cli compile` / `arduino-cli upload`.
- The `board` in `platformio.ini` is `esp32-s3-devkitc-1`. If your exact board variant differs (N16R8), update the `board` or `upload_port` fields accordingly.
