# Building & Running meshtasticd with Friend Finder on Linux

## Prerequisites

Install dependencies on Ubuntu/Debian:

```bash
# Install system dependencies
sudo apt update
sudo apt install -y python3 python3-pip python3-venv git

# Install PlatformIO
pip3 install platformio

# Install additional Linux build tools
sudo apt install -y libulfius-dev libyaml-cpp-dev libuv1-dev
```

On other distributions, install equivalent packages for:
- `libulfius` (HTTP server)
- `libyaml-cpp` (YAML config parser)
- `libuv` (async I/O)

---

## Building the Firmware

### 1. Clone & Setup the Repository

```bash
cd ~/projects
git clone https://github.com/fabsss/ff_meshtastic_firmware.git
cd ff_meshtastic_firmware
git submodule update --init
```

### 2. Build for Linux (Portduino/Native)

There are three variants available:

#### **Option A: Headless (Recommended for meshtasticd)**
```bash
pio run --environment native
```
- No display support
- Minimal dependencies
- ~10-15 MB binary

#### **Option B: With X11 Display Support**
```bash
pio run --environment native-tft
```
- Full display support via X11
- Requires: `libx11-dev libinput-dev libxkbcommon-dev`
- ~50+ MB binary

#### **Option C: Framebuffer Display Support**
```bash
pio run --environment native-fb
```
- Direct framebuffer rendering
- Lighter than X11
- Good for headless with --fb flag

---

## Running meshtasticd

### Basic Usage (Simulated Radio)

```bash
# Run with simulated LoRa radio
./build/native/program -s

# With verbose logging
./build/native/program -s -v

# Check all options
./build/native/program --help
```

### Friend Finder CLI Pairing

#### **Initiate Pairing with Auto-Accept**
```bash
# Start daemon and immediately open pairing window (60 second timeout)
./build/native/program -s -a

# In another terminal, start second instance for testing
./build/native/program -s -hwid 0x87654321 -a
```

#### **Pair Two Instances Together**

**Terminal 1 - Node A (auto-accept enabled):**
```bash
./build/native/program -s -a
```

**Terminal 2 - Node B (initiate pairing):**
```bash
./build/native/program -s -a
```

Both will automatically pair and start tracking each other.

#### **Pair Specific Node**
```bash
# Node A listens with auto-accept
./build/native/program -s -a

# Node B initiates pairing with Node A (node ID in hex)
./build/native/program -s -f 0x12345678 -a
```

---

## Available CLI Options

```
Usage: meshtasticd [OPTIONS]

  -p, --port PORT                 TCP port for API (default: 4403)
  -c, --config CONFIG_PATH        Path to config.yaml
  -h, --hwid HWID                 MAC address (e.g., 0x123456789ABC)
  -s, --sim                       Use simulated radio instead of real hardware
  -v, --verbose                   Enable debug logging
  -y, --output-yaml               Output config as YAML and exit
  -f, --friend-finder NODE_ID     Friend Finder CLI pairing (hex node ID)
  -a, --friend-finder-auto        Auto-accept Friend Finder pairing requests
```

---

## Common Scenarios

### Scenario 1: Two Nodes Discover & Pair Automatically

**Terminal 1:**
```bash
./build/native/program -s -a
```

**Terminal 2:**
```bash
./build/native/program -s -hwid 0x87654321 -a
```

Both will:
1. Start headless pairing
2. Exchange REQUEST packets
3. Auto-accept each other
4. Begin sharing location data

### Scenario 2: Manual Pairing Control

**Terminal 1 - Acceptor (waits for requests):**
```bash
./build/native/program -s -a
```

**Terminal 2 - Initiator:**
```bash
./build/native/program -s -f 0x<node_id_from_terminal_1> -a
```

### Scenario 3: With Real LoRa Hardware

```bash
# Using config.yaml for real hardware
./build/native/program -c /etc/meshtasticd/config.yaml -a

# With Friend Finder
./build/native/program -c /etc/meshtasticd/config.yaml -f 0x12345678 -a
```

---

## Monitoring Friend Finder Activity

Watch the logs in real-time:

```bash
# Run with verbose output
./build/native/program -s -v 2>&1 | grep -i "friendfinder\|pairing\|tracking"
```

You should see output like:
```
[FriendFinder] Headless pairing initiated (will auto-accept for 60000 ms)
[FriendFinder] RX FF type=REQUEST(1) from=0x12345678
[FriendFinder] Headless mode: auto-accepting pairing from 0x12345678
[FriendFinder] Received final acceptance. Pairing complete!
[FriendFinder] Now tracking node 0x12345678
```

---

## Troubleshooting

### Build Fails with Missing libulfius

```bash
# Install development headers
sudo apt install libulfius-dev

# Or build without HTTP server (if available)
```

### Permission Denied on First Run

```bash
chmod +x ./build/native/program
```

### Port Already in Use

By default, meshtasticd listens on port 4403. Change it:

```bash
./build/native/program -s -p 4404
```

### Can't Find config.yaml

Place one in the current directory or specify path:

```bash
# Copy example or create custom
cp /path/to/config.yaml ./

# Run with explicit path
./build/native/program -c ./config.yaml
```

---

## Building Without Display Support (Minimal)

For servers or headless systems:

```bash
pio run --environment native
```

This is the lightest build (~10 MB) and ideal for `meshtasticd` running as a daemon.

---

## Next Steps

- **Test Friend Finder:** Run two instances with `-a` flag to test auto-pairing
- **Monitor Mesh:** Use Meshtastic Android/iOS app to connect and see nodes
- **Config Files:** Create `/etc/meshtasticd/config.yaml` for permanent setup
- **Systemd Service:** Set up as a systemd service for production deployment

---

## Sources

- [Meshtastic Official Build Docs](https://meshtastic.org/docs/development/firmware/build)
- [Meshtastic GitHub](https://github.com/meshtastic)
