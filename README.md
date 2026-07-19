# BSRP Indicators

Lightweight client-side vehicle indicators, hazards, and engine toggle for **BS Race / BSRP**. No dependencies — drop it in and go.

---

## Table of contents

1. [Quick start](#quick-start)
2. [Controls](#controls)
3. [How it works](#how-it-works)
4. [Exports](#exports)
5. [Events](#events)
6. [Integration](#integration)
7. [Notifications](#notifications)
8. [Common mistakes](#common-mistakes)

---

## Quick start

### Folder layout

```
resources/
  bsrp-indicators/
    fxmanifest.lua
    client.lua
```

### `server.cfg`

```
ensure bsrp-indicators
```

No config file, no server-side script, no dependencies. It only needs `thommie-notify` for feedback toasts, and even that is optional — see [Notifications](#notifications).

### `fxmanifest.lua`

```lua
fx_version 'cerulean'
game 'gta5'
author 'BS Race'
description 'Vehicle indicators, hazards, and engine toggle'
version '1.0.0'

client_script 'client.lua'
```

---

## Controls

| Key | Action |
| --- | --- |
| `-` | Left indicator |
| `=` | Right indicator |
| `Backspace` | Hazards |
| `G` | Engine on / off |

Toggling is instant — there's no cooldown or debounce, so keys can be pressed repeatedly to flip state on and off.

Only the **driver** can toggle indicators, hazards, or the engine. Passengers and pedestrians on foot have no effect.

---

## How it works

- A single client-side loop polls the driver's current vehicle every tick and watches for raw key edges (`IsRawKeyPressed`) on the four bound keys.
- Indicator/hazard state is applied via `SetVehicleIndicatorLights` and re-applied every tick while active, so it survives resource restarts of other scripts that might reset vehicle state.
- Switching vehicles (or getting out) clears indicator state on the previous vehicle automatically.
- Engine toggle uses `SetVehicleEngineOn` with a forced-off flag that's re-applied every tick, so the engine can't be auto-restarted by other scripts while it's held off.
- State is broadcast locally after every change — see [Events](#events).

---

## Exports

### Client

```lua
exports['bsrp-indicators']:GetIndicatorState()
-- returns: { left, right, hazard, engineForcedOff }
```

Use this to read current indicator/engine state from another client script (e.g. a HUD or dashboard resource) without listening for events.

---

## Events

### Local (client only)

| Event | Payload | When |
| --- | --- | --- |
| `indicators:state` | `{ left, right, hazard, engineForcedOff }` | Fired after any state change |

Listen with:

```lua
AddEventHandler('indicators:state', function(payload)
    -- payload.left, payload.right, payload.hazard, payload.engineForcedOff
end)
```

### State bag

The same payload is also written to the player's local state bag under the `indicators` key, so other resources (or NUI) can read it without an event listener:

```lua
local state = LocalPlayer.state.indicators
-- { left, right, hazard, engineForcedOff }
```

---

## Integration

This resource is intentionally standalone — it doesn't require `bsrp` (the framework) or any inventory/target dependency. It can be dropped into any FiveM server, BSRP-based or not.

If you're running it alongside `bsrp`, no wiring is needed; it works independently and won't conflict with framework events.

---

## Notifications

Feedback toasts (e.g. "Left indicator ON", "Engine OFF") are sent via:

```lua
exports['thommie-notify']:notify(msg, ntype, length)
```

If `thommie-notify` isn't running, the script automatically falls back to the native GTA "thefeed" ticker notification — no errors, no config needed.

---

## Common mistakes

| Mistake | Fix |
| --- | --- |
| Expecting indicators to work as a passenger | Only the driver seat controls indicators/hazards/engine |
| Binding the same raw keys (`-`, `=`, `Backspace`, `G`) in another resource | Keys are read every tick via `IsRawKeyPressed` — conflicting binds will fight each other |
| Assuming server-side state exists | This is 100% client-side; there's no server script and no persistence across sessions |
| Relying on `thommie-notify` being required | It's optional — the script falls back to the native ticker if it's missing |
