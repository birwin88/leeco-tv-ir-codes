# leeco-tv-ir-codes
IR codes for a LeEco Super4 X55 TV
# LeEco Smart TV IR Codes (`NECext 0x4C 0x65`)

Complete, hardware-verified infrared (IR) command table for **LeEco Super4 / uMax85** US Smart TVs.

Because the OEM LeEco remote switches almost all buttons to Bluetooth once paired, full IR tables for these TVs have been difficult to find online. Every code below was captured directly from an OEM remote in IR fallback mode (with the TV unplugged) and cross-verified with a full `0x00`–`0xFF` live sweep against a LeEco TV using a Tuya UFO-R4Z (`TS1201`) Zigbee2MQTT IR blaster.

---

## Protocol Summary

| Property | Value |
| :--- | :--- |
| **Protocol** | Extended NEC (`NECext` / `NEC1`) |
| **Carrier Frequency** | 38 kHz |
| **16-bit Address (Hex)** | `0x4C 0x65` (ASCII `"Le"`) |
| **Device / Subdevice (Dec)** | `76` / `101` (`76.101`) |
| **Verified Commands** | 28 (all 20 physical remote buttons + 8 discrete/hidden commands) |

---

## Included Files

- **`LeEco_Super4_TV.ir`** — Flipper Zero / Flipper-IRDB format (`NECext`)
- **`LeEco_Super4_TV_irdb.csv`** — Open IRDB CSV format (`functionname,protocol,device,subdevice,function`)
- **`leeco_tv_ufo_r4z.json`** — Tuya UFO-R4Z (`TS1201` / Zigbee2MQTT) Base64 payloads + raw captures

---

## Command Table

| Hex | Dec | Function | Notes |
| :---: | :---: | :--- | :--- |
| `0x00` | `0` | **Settings** | Opens TV Settings |
| `0x0A` | `10` | **Power** | Power toggle |
| `0x0B` | `11` | **Up** | D-pad Up |
| `0x0C` | `12` | **Input / Source** | Opens Input/Source menu |
| `0x0D` | `13` | **OK / Enter** | D-pad Center |
| `0x0E` | `14` | **Down** | D-pad Down |
| `0x0F` | `15` | **Mute** | Audio mute toggle |
| `0x10` | `16` | **Left** | D-pad Left |
| `0x11` | `17` | **Right** | D-pad Right |
| `0x15` | `21` | **Volume Up** | |
| `0x16` | `22` | **Home** | Android TV Home (toggles back to last input if already on Home) |
| `0x1C` | `28` | **Volume Down** | |
| `0x1D` | `29` | **Back** | |
| `0x1E` | `30` | **Channel Down** | |
| `0x1F` | `31` | **Channel Up** | |
| `0x37` | `55` | **Menu (`≡`)** | Context menu |
| `0x40` | `64` | **HDMI 3** | Discrete input |
| `0x41` | `65` | **HDMI 2** | Discrete input |
| `0x43` | `67` | **Channels / Google Play** | Discrete Live Channels / Google Play Movies & TV |
| `0x44` | `68` | **VGA** | Discrete input |
| `0x47` | `71` | **AV** | Discrete input |
| `0x60` | `96` | **Voice / Mic** | Prompts to pair BT remote when sent over IR |
| `0x61` | `97` | **123** | On-screen number pad |
| `0x62` | `98` | **Air Mouse** | Hidden command (prompts to pair BT remote over IR) |
| `0x63` | `99` | **Screenshot** | Hidden command — saves screenshot to `Local storage/Pictures/Screenshots/` |
| `0x64` | `100` | **Le (LeView)** | Bottom `Le` button |
| `0x65` | `101` | **Netflix** | Launches Netflix |
| `0x66` | `102` | **Input Menu (Alt)** | Opens Input/Source overlay |

---

## Tip: Capturing IR from a Bluetooth-Paired LeEco Remote

If your OEM remote is paired to the TV over Bluetooth, only **Power** transmits over IR while the TV is reachable. To temporarily put the remote into IR fallback mode **without unpairing it**, simply unplug the TV from power while learning IR codes—when you plug the TV back in, Bluetooth reconnects automatically.
