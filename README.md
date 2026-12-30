# oxygenmove-pc

Windows BLE receiver for the **oxygenmove** CMF Watch 3 Pro app.

> [!IMPORTANT]
> HEY!! This app is vibe-coded btw

Connects to your watch over Bluetooth Low Energy (`channel K` via `wp2apps`), receives `5 Hz` gyroscope batches (`25` samples/sec), and interpolates them into smooth `~120 Hz` Windows mouse cursor movement, Left/Middle/Right clicks, and crown scroll.

## Setup & Usage (Windows)

1. Install [uv](https://docs.astral.sh/uv/).
2. Clone this repository and run:
   ```powershell
   uv run python oxygenmove_pc.py
   ```
3. Pick your **CMF Watch 3 Pro** from the BLE scan list, then open **oxygenmove** on your watch.

### Optional Flags
- `--address <MAC>` — Skip scanning and connect directly to your watch's BLE address.
- `--udp <PORT>` — Listen for forwarded UDP packets instead of BLE.
