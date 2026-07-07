# P1 Crank Length Switcher

A tiny web app to change the configured crank arm length on PowerTap P1 power meter pedals over Bluetooth LE — no head unit required. Useful when you move the pedals between bikes with different crank lengths.

## How it works

The P1 implements the standard Bluetooth **Cycling Power Service** (`0x1818`). Crank length is read and written through the **Cycling Power Control Point** characteristic (`0x2A66`):

| Opcode | Operation | Payload |
|--------|-----------|---------|
| `0x05` | Request Crank Length | — (response carries uint16 LE, 0.5 mm units) |
| `0x04` | Set Crank Length | uint16 LE = mm × 2 |

The app uses the Web Bluetooth API, so it runs entirely in the browser — a single `index.html`, no build step, no server-side code.

## Usage

1. **Wake the pedals** — give the cranks a spin.
2. Open the page:
   - **iPhone/iPad:** Safari doesn't support Web Bluetooth. Open the page in the free [Bluefy](https://apps.apple.com/app/bluefy-web-ble-browser/id1492822055) browser.
   - **Desktop / Android:** Chrome or Edge.
3. Tap **Connect to Pedals** and pick the P1 in the device list.
4. Tap a bike preset (or enter a custom length). The app writes the value and reads it back to confirm.

Presets are stored in the browser's localStorage — add one per bike.

## Notes

- Web Bluetooth requires HTTPS (or localhost), which is why this is hosted on GitHub Pages.
- Crank length is stored in 0.5 mm steps (per the Bluetooth spec).
