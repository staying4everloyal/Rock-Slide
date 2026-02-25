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

Audio examples and Resources

- Examples added to this repo:
	- `examples/stream_mp3/main.cpp` — streams an MP3 web radio URL to an I2S DAC (uses `ESP32-audioI2S`).
	- `examples/sd_play/main.cpp` — plays a file from an SD card (`/test.mp3`).

- New: dedicated build environments are available so you can build examples without copying files into `src/`:
	- `stream_mp3` — `platformio run -e stream_mp3`
	- `sd_play` — `platformio run -e sd_play`

See `docs/wiring.md` for wiring notes and quick test checklist.

- Wiring (common):
	- MAX98357A (I2S amp) pins: `VIN=3V3`, `GND=GND`, `BCLK` -> ESP32 `BCK`, `LRC` -> ESP32 `LRCK`, `DIN` -> ESP32 `DATA`.
	- Example pin mapping used in examples: `BCK=26`, `LRC=25`, `DOUT=22` — change these to match your board.
	- SD card: standard SPI pins (MOSI/MISO/SCLK) + CS (example CS=5 in `examples/sd_play`).

- Installing example dependencies (PlatformIO):
	- `lib_deps` is set in `platformio.ini` to include `schreibfaul1/ESP32-audioI2S`.
	- Build the example by copying it into `src/` or by creating a dedicated environment; easiest workflow:

```powershell
# Build stream example (replace COM port when uploading)
cp -r examples/stream_mp3/src .\src
platformio run -e esp32-s3-devkitc-1
platformio run -e esp32-s3-devkitc-1 -t upload --upload-port COM17
```

Resources and next steps
- PlatformIO Library Registry: https://platformio.org/lib — search for "audio", "I2S", "ESP32".
- GitHub searches: "ESP32 I2S audio", "ESP32 web radio" will find many community examples.
- Espressif Audio Development Framework (ADF) — for advanced audio streaming, multiroom, and voice features: https://docs.espressif.com/projects/esp-adf/en/latest/

If you want, I can:
	- add the `examples/*` code into a buildable `env` so you can build them directly, or
	- add a wiring diagram image and a short checklist for testing audio on your board, or
	- create a simple web-radio sketch that auto-reconnects and shows status on serial.

Note: test commit made to verify git push from local environment (2026-02-24).

**Wiring**

- **Power:** Connect the audio DAC or I2S amplifier VCC to 3.3V and GND to a common ground with the ESP32-S3 board.
- **I2S pins (example mappings):** use GPIO numbers for BCLK (bit clock), LRCK/WS (word select), and DOUT (data out).
	- **Example (used in repo):** `audio.setPinout(26, 25, 22);` — BCLK=26, LRCK/WS=25, DOUT=22
	- **Alternative common mapping:** `audio.setPinout(18, 5, 23);`
	- **Another option:** `audio.setPinout(14, 15, 13);`
- **Notes:**
	- Avoid pins reserved for USB/flash or strapping pins on your board; consult your board's pinout.
	- If you get `ws_io_num invalid`, the LRCK/WS pin you've selected is unsupported by the I2S driver for that board — pick a different GPIO.
	- For the MAX98357A (I2S DAC): connect `DIN` on the DAC to the ESP32 `DOUT` pin, `LRC/WS` to LRCK, and `BCLK` to BCLK.

See docs/wiring.md for a more detailed diagram and checklist.

Secrets and WiFi

- To avoid committing credentials, copy `include/secrets.example.h` to `include/secrets.h` and fill in your `WIFI_SSID` and `WIFI_PASS`.

Git hooks (recommended)

- This repo includes a small pre-commit hook under `.githooks/` that prevents accidentally committing `include/secrets.h`.
- To enable the hooks for this repository run (PowerShell):

```powershell
.\.\scripts\install-githooks.ps1
```

- Or manually run:

```powershell
git config core.hooksPath .githooks
```

After that, commits that stage `include/secrets.h` will be rejected locally and you'll see instructions to remove it from the index.

Security note

- Keep `include/secrets.h` local and do NOT commit it to the repository.
- If you accidentally add and commit it, remove it from the index and push the change:

```powershell
git rm --cached include/secrets.h
echo "include/secrets.h" >> .gitignore
git add .gitignore
git commit -m "chore: remove local secrets file from repo"
git push
```

- If you ever pushed actual credentials to a public remote, rotate the exposed credentials immediately. For history removal, I can guide you through `git filter-repo` or the BFG repo-cleaner if needed.


```
