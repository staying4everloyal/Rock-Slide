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

PlatformIO setup (recommended)

- VS Code (recommended):
	- Install the PlatformIO extension: open Extensions and search for "PlatformIO" or run:

```powershell
code --install-extension platformio.platformio-ide
```

	- After installing, open the project folder in VS Code and use the PlatformIO toolbar to Build/Upload/Monitor.

- CLI-only (no VS Code):

```powershell
python -m pip install -U platformio
platformio --version
```

Setting your serial/upload port

- Edit `platformio.ini` and set `upload_port = COM3` (replace `COM3` with the port your board shows), or pass `-p COM3` to the upload command.

Example:

```powershell
platformio run -e esp32-s3-devkitc-1 -t upload -p COM3
```
