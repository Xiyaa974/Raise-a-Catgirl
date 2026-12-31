# Raise a Catgirl - standalone build

Standalone build of the Raise a Catgirl menu (v0.20.6, 746,294 bytes), packaged with the vendored Otterhook UI. No key, HWID check, or loader session required. Everything runs from a single Luau file.

**Status:** v0.20.6, validated live in Raise a Catgirl.

## Loadstring

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/Xiyaa974/Raise-a-Catgirl/main/Raise-a-Catgirl.lua"))()
```

Run inside Raise a Catgirl in your executor.

## Features

- **Main:** Auto Tap Bonus with click delay, Auto Training (+ restart), Auto Perfect Throw, Auto Throw, Complete Index, Auto Equip Best catgirls, Auto Sell useless catgirls, Auto Lounge Seats, Auto Upgrade Bar, Auto Buy Best Food, Auto Equip Best Food, Auto Claim Index Rewards, Auto Claim Rewards (Daily / Offline / Group / Advent, never Robux), catch reveal skip, Server Hop.
- **UI / overlays:** compact Live Stats overlay (F8 by default), themes and accent color, watermark (FPS, money earned per hour, local clock), keybind list, draggable UI, Animations toggle.
- **Configs:** named JSON configs with optional autoload, saved in the `catgirl/` folder of the executor workspace (linked to `Documents\catgirl` on Real). Saves include UI positions.
- **Anti-idle:** platform Idled guard + virtual Insert tap every 3-4 minutes.
- **Menu:** English interface built with the vendored Otterhook UI.

## Details

- Shipped file: `Raise-a-Catgirl.lua` (746,294 bytes, 14,233 lines).
- Otterhook UI is vendored inside the bundle; no external dependency at runtime.
- No key system, no HWID check, no loader session, no cloud configs. Configs stay local in the executor workspace and are never uploaded. The only external HTTP request fetches Roblox's public server list for Server Hop.
- Personal config files (for example `xiya.json` in the `catgirl/` folder) are not part of this repository.
- Credit: Xiya974 on Discord; Otterhook UI authors.
- Use only on accounts/places you are authorised to test.

SHA-256: `993E20BB019B26F0A67F854B4860556EC311B6650F2EC01F72CE08A8E652307C`
