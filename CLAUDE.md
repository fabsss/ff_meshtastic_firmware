# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

This is a fork of the Meshtastic firmware with an added **Friend Finder** feature — a LoRa-based proximity tracking system using GPS and optional magnetometer for directional indication. The upstream fork is at `LeapYeet/firmware`.

---

## Build System

Uses **PlatformIO**. The default target device is the **Heltec ESP32-S3 v3** (`heltec-v3`).

```bash
# Build for Heltec v3
pio run --environment heltec-v3

# Build for a different device
pio run --environment <environment-name>

# Build filesystem image
pio run --environment heltec-v3 -t buildfs

# Flash to device (after connecting via USB)
pio run --environment heltec-v3 -t upload

# Run static analysis
./bin/check-all.sh
```

Environments are defined in `platformio.ini` (root) and `variants/**/platformio.ini`. Architecture-specific settings are in `arch/*/*.ini`.

---

## Architecture Overview

### Module System

All features are implemented as modules in `src/modules/`. Each module typically extends `ProtobufModule<T>` and handles its own protobuf message type on a dedicated port number. Modules are registered in `src/modules/Modules.cpp::setupModules()`. The module lifecycle uses an `OSThread` pattern — modules run `runOnce()` on a timer and observe input events via `InputBroker`.

### Display / UI

The display system lives in `src/graphics/`. Key files:
- `Screen.h` — display abstraction layer
- `draw/MenuHandler.cpp` — menu navigation and frame routing
- `draw/CompassRenderer.h` — compass and bearing graphics

The UI is frame-based: each screen is a registered frame, and navigation moves between frames. Frames can register overlay banners for transient notifications.

### Protobuf / Mesh Protocol

Generated code lives in `src/mesh/generated/meshtastic/`. New port numbers are defined in `meshtastic/portnums.pb.h`. Packets are routed to modules by port number.

### Platform Layers

- `src/platform/` — hardware abstraction
- `src/gps/` — GPS handling and interval management
- `src/input/` — button and input event routing
- `src/concurrency/` — threading primitives (wraps FreeRTOS)

---

## Friend Finder Feature

### Files
- `src/modules/FriendFinderModule.h` / `.cpp` — all logic (~1400 lines)
- `src/mesh/generated/meshtastic/friendfinder.pb.h` / `.pb.cpp` — protobuf definition
- `src/graphics/draw/MenuHandler.cpp` — Friend Finder UI integration

### Protocol
- **Port:** `meshtastic_PortNum_FRIEND_FINDER_APP = 157`
- **Max packet size:** 30 bytes
- **Pairing range:** `hop_limit=1` (one-hop local broadcast only)
- **Tracking:** direct addressing with routed packets

### Message Types
```
NONE (0)        — periodic location update (background keepalive)
REQUEST (1)     — initiate pairing or request mutual tracking session
ACCEPT (2)      — accept pairing or tracking request
REJECT (3)      — decline
END_SESSION (4) — terminate active tracking session
```

### State Machine (simplified)
```
IDLE
  ├─ user initiates → PAIRING_DISCOVERY → broadcast REQUEST
  │     └─ peer confirms → AWAITING_FINAL_ACCEPTANCE → IDLE + friend saved
  └─ user selects friend → AWAITING_RESPONSE → send directed REQUEST
        └─ peer accepts → TRACKING_TARGET ↔ BEING_TRACKED
              └─ user/peer ends → IDLE
```

### Persistence
Up to 8 friends stored in ESP32 NVS as a binary blob (loaded via `loadFriends()`, saved via `saveFriends()`).

### GPS Modes
- Normal: 5-minute interval (`DEFAULT_GPS_INTERVAL = 300s`)
- Active tracking: 2-second interval (`HIGH_GPS_INTERVAL = 2s`) — automatically activated and restored

### Key Timing Constants
- Active tracking update: 20 s
- Background (IDLE) update to friends: 120 s
- Pairing window: 30 s
- Inbound confirmation window: 15 s

### Display Screens (Heltec v3, 128×64 OLED, currently horizontal layout)
1. **Tracking screen** — arrow to friend, distance with trend, battery/age footer
2. **Friend Map** — circular map, self at center, friends as dots, rotates with magnetometer
3. **Compass screen** — heading, cardinal direction, calibration controls
4. **Pairing UI** — countdown timer, overlay banner for peer confirmation

### Both Devices Must Run This Firmware
Standard Meshtastic firmware does not handle port 157. All pairing packets, tracking packets, and location updates are silently dropped by unmodified firmware. There is no fallback — pairing fails immediately if either party lacks the module.

---

## Planned Changes (Context for Future Sessions)

1. **Vertical display layout for Heltec v3** — change Friend Finder screen rendering from horizontal to vertical orientation.
2. **Auto-load Friend Finder on boot** — bypass menu navigation and enter Friend Finder directly after startup.
3. **Full vertical UI for Heltec v3** — change the entire Meshtastic UI to vertical orientation.
4. **Port to `meshtasticd`** — port Friend Finder to the Linux native daemon so Linux clients can participate as friends.

---

## Key Upstream Relationships

- `origin` → `fabsss/ff_meshtastic_firmware` (this fork)
- `upstream` → `LeapYeet/firmware` (upstream FF fork, itself a fork of meshtastic/firmware)

When rebasing against upstream, be aware that `MenuHandler.cpp` and `FriendFinderModule.*` are the primary conflict hotspots.
