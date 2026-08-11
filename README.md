# solakon-monitor

Real-time terminal monitoring for **Solakon ONE** hybrid solar inverters via **Modbus TCP**.

```bash
Solakon ONE Monitor - Art Mode
                                             <- 495 W PV
NETZ -> 2 W -> HAUS  <- 137 W <- Solakon One
                                             -> 267 W -> BATT [Lade SOC:35%] T:41°C
```


## Quick Start

### Find the Solakon ONE IP

```bash
# Scan your network for the Solakon ONE (port 502 = Modbus)
nmap -p 502 192.168.178.0/24

# Or use your router's DHCP client list
# Look for devices named "Solakon" or vendor "Solakon"
```

### Copy-Paste Setup & Run

```bash
# 1. Clone
git clone https://github.com/YOURUSER/solakon-monitor.git
cd solakon-monitor

# 2. Build
meson setup build && ninja -C build

# 3. Run (replace IP with your Solakon ONE)
./build/solakon-monitor 192.168.178.121
```

## Features

- **Modbus-TCP-Client** — Low-level access to Holding/Input Registers (CRC check, Big-Endian)
- **Device abstraction** — Reads inverter info, meter data (Meter1/2), BMS data, energy statistics
- **Terminal monitor** — btop-like real-time view in your terminal
- **Test suite** — Catch2 tests for CRC, data structures, formatting

## Build

```bash
meson setup build
ninja -C build
```

### With Make

```bash
make build    # Build
make test     # Build + tests
make clean    # Clean
make run      # Start monitor
make run-once # Single snapshot
```

### Tests

```bash
ninja -C build test
# or: ./build/solakon-monitor_test
```

## Usage

```bash
# Start monitor (default IP: 192.168.178.121)
./build/solakon-monitor

# With custom IP
./build/solakon-monitor 192.168.178.121

# With interval (Hz)
./build/solakon-monitor 192.168.178.121 --interval 2

# Single snapshot
./build/solakon-monitor --once

# JSON output (for Chrome plugins, dashboards, APIs)
./build/solakon-monitor --once --json

# Help
./build/solakon-monitor --help
```

### Server Mode

```bash
# Start HTTP server (default port: 8080)
./build/solakon-monitor --server

# With custom port
./build/solakon-monitor --server 9090

# Access data from browser/Chrome plugin
# curl http://localhost:8080/data
# curl http://localhost:8080/health
```

The server mode runs the Solakon monitor in the background and exposes a REST API:
- `GET /data` — Full snapshot as JSON
- `GET /health` — Health check `{"status": "ok"}`

The terminal shows live power values while the server runs.
Press `q` to stop.

### JSON Output

```bash
./build/solakon-monitor --once --json
```

Returns a JSON object with all inverter data:
```json
{
  "timestamp": 1722883200,
  "valid": true,
  "power": {
    "smart_meter_w": 1234.5,
    "ac_power_w": 2345.6,
    "pv_power_w": 3456.7,
    "battery_power_w": -500.0
  },
  "energy": {
    "charge_total_kwh": 1234.5,
    "charge_today_kwh": 12.3,
    "discharge_total_kwh": 1100.2,
    "discharge_today_kwh": 10.1,
    "feeder_total_kwh": 2000.0,
    "feeder_today_kwh": 15.5,
    "consumption_total_kwh": 1800.0,
    "consumption_today_kwh": 8.2,
    "output_total_kwh": 1500.0,
    "output_today_kwh": 5.0,
    "load_total_kwh": 1300.0,
    "load_today_kwh": 4.5
  },
  "battery": {
    "soc_pct": 75,
    "voltage_v": 48.5,
    "current_a": -10.2,
    "temperature_c": 25.3
  },
  "meter1": {
    "connected": true,
    "voltage_v": 230.5,
    "current_a": 5.43,
    "power_w": 1234.5
  },
  "meter2": {
    "connected": true,
    "voltage_v": 230.5,
    "current_a": 5.43,
    "power_w": 1234.5
  }
}
```

Useful for Chrome plugins, Grafana dashboards, or any HTTP-based monitoring tool.

### Configuration

The tool auto-discovers config in this order:
1. `--config <path>` (CLI override)
2. `~/.config/solakon-monitor/solakon.conf` (XDG config)
3. `./solakon.conf` (current directory)

The config file is a simple INI format:

```ini
[solakon]
; IP-Adresse des Solakon ONE Wechselrichters
ip = 192.168.178.121

; Modbus TCP Port (Standard: 502)
modbus_port = 502

; HTTPS Port für Web-Oberfläche (Standard: 443)
https_port = 443

; Aktualisierungsrate in Hz (1-60)
refresh_hz = 1

; Netzwerk-Scan-Einstellungen
; Subnet zum Scannen (CIDR-Notation)
scan_subnet = 192.168.178.0/24

; Zu scannende Ports (kommagetrennt)
scan_ports = 502,443
```

#### First Start

On first run, the tool prompts for the Solakon ONE IP if no config exists:

```bash
./build/solakon-monitor
# or
./build/solakon-monitor --scan
```

The `--scan` flag scans the configured subnet for Solakon ONE devices (ports 502/443).
If exactly one device is found, you can save its IP to the config file.

#### Network Scan

```bash
# Scan for Solakon ONE devices
./build/solakon-monitor --scan

# Scan with custom subnet (via config)
# Edit ~/.config/solakon-monitor/solakon.conf:
# scan_subnet = 10.0.0.0/24
# scan_ports = 502,443
```

### Monitor Keys

| Key | Action |
|-----|--------|
| `q` | Quit |

## Register Addresses

All addresses and data types are based on *Solakon ONE Modbus Protocol v02/26*.
Correct addresses and scaling factors are defined in `include/solakon_device.h`.

## Project Structure

```
meson.build           # Build configuration
Makefile              # Convenience targets (build, test, clean, run)
include/
  modbus_client.h     # Modbus-TCP client (header)
  solakon_device.h    # Device abstraction (header)
  ui.h                # Terminal UI (header)
src/
  modbus_client.cpp   # Modbus-TCP client (implementation)
  solakon_device.cpp  # Device abstraction (implementation)
  main.cpp            # Main program
  ui.cpp              # Terminal UI
tests/
  test_main.cpp       # Catch2 test main
  test_modbus_crc.cpp # CRC tests
  test_data_structures.cpp # Structure tests
  test_ui_formatting.cpp # Formatting tests
  test_helpers.hpp    # Test helpers
LICENSE               # GPL-3.0
```

## License

GPL-3.0

This project was developed with assistance from AI tools (Qwen 3.6).
The author retains all rights and licenses this work under GPL-3.0.

---

# solakon-monitor

C++-Tool zum Echtzeit-Monitoring eines **Solakon ONE** Hybrid-Wechselrichters über **Modbus TCP**.

## Funktionen

- **Modbus-TCP-Client** — Low-Level-Zugriff auf Holding/Input Registers (CRC-Prüfung, Big-Endian)
- **Geräte-Abstraktion** — Liest Inverter-Info, Zähler-Daten (Meter1/2), BMS-Daten und Energiebilanzen
- **Terminal-Monitor** — btop-ähnliche Echtzeit-Ansicht im Terminal
- **Test-Suite** — Catch2-Tests für CRC, Datenstrukturen, Formatierung

## Build

```bash
meson setup build
ninja -C build
```

### Mit Make

```bash
make build    # Build
make test     # Build + Tests
make clean    # Clean
make run      # Monitor starten
make run-once # Ein Snapshot
```

### Tests

```bash
ninja -C build test
# oder: ./build/solakon-monitor_test
```

## Verwendung

```bash
# Monitor starten (default IP: 192.168.178.121)
solakon-monitor

# Mit eigener IP
solakon-monitor 192.168.178.121

# Mit Intervall (Hz)
solakon-monitor 192.168.178.121 --interval 2

# Ein Snapshot
solakon-monitor --once

# Hilfe
solakon-monitor --help
```

#### Konfigurationsdatei

Die Konfigurationsdatei wird automatisch an folgenden Orten gesucht:
1. `--config <pfad>` (CLI-Überschreibung)
2. `~/.config/solakon-monitor/solakon.conf` (XDG-Konfig)
3. `./solakon.conf` (aktuelles Verzeichnis)

Die Datei hat ein einfaches INI-Format:

```ini
[solakon]
; IP-Adresse des Solakon ONE Wechselrichters
ip = 192.168.178.121

; Modbus TCP Port (Standard: 502)
modbus_port = 502

; HTTPS Port für Web-Oberfläche (Standard: 443)
https_port = 443

; Aktualisierungsrate in Hz (1-60)
refresh_hz = 1

; Netzwerk-Scan-Einstellungen
; Subnet zum Scannen (CIDR-Notation)
scan_subnet = 192.168.178.0/24

; Zu scannende Ports (kommagetrennt)
scan_ports = 502,443
```

#### Erster Start

Beim ersten Start fragt das Tool nach der Solakon ONE IP, falls keine Config existiert:

```bash
./build/solakon-monitor
# oder
./build/solakon-monitor --scan
```

Der `--scan`-Flag scannt das konfigurierte Subnet nach Solakon ONE Geräten (Ports 502/443).
Wenn genau ein Gerät gefunden wird, kann die IP in die Config-Datei gespeichert werden.

#### Netzwerk-Scan

```bash
# Nach Solakon ONE Geräten scannen
./build/solakon-monitor --scan

# Mit anderem Subnet (über Config)
# ~/.config/solakon-monitor/solakon.conf bearbeiten:
# scan_subnet = 10.0.0.0/24
# scan_ports = 502,443
```

### Tasten im Monitor

| Taste | Funktion |
|-------|----------|
| `q` | Beenden |

## Register-Adressen

Alle Adressen und Datentypen basieren auf *Solakon ONE Modbus Protocol v02/26*.
Korrekte Adressen und Skalierungsfaktoren sind in `include/solakon_device.h` definiert.

## Projektstruktur

```
meson.build           # Build-Konfiguration
Makefile              # Convenience-TARGETS (build, test, clean, run)
Makefile.nice         # Globale Makefile-Hilfsziele
include/
  modbus_client.h     # Modbus-TCP-Client (Header)
  solakon_device.h    # Geräte-Abstraktion (Header)
  ui.h                # Terminal-UI (Header)
src/
  modbus_client.cpp   # Modbus-TCP-Client (Implementierung)
  solakon_device.cpp  # Geräte-Abstraktion (Implementierung)
  main.cpp            # Hauptprogramm
  ui.cpp              # Terminal-UI
tests/
  test_main.cpp       # Catch2-Test-Hauptprogramm
  test_modbus_crc.cpp # CRC-Tests
  test_data_structures.cpp # Struktur-Tests
  test_ui_formatting.cpp # Formatierungs-Tests
  test_helpers.hpp    # Test-Hilfsfunktionen
LICENSE               # GPL-3.0
```

## Lizenz

GPL-3.0

Dieses Projekt wurde mit Unterstützung von KI-Tools (Qwen 3.6) entwickelt.
Der Autor behält alle Rechte und lizenziert dieses Werk unter GPL-3.0.

---

## Disclaimer

This software is provided "as is" without warranty of any kind.
The author assumes no liability for damages arising from the use or
inability to use this software. Use at your own risk.

Data obtained via Modbus TCP is for informational purposes only and
must not be used for safety-critical decisions. No guarantee is given
for the correctness, completeness, or timeliness of the data.

## Haftungsausschluss

Dieses Tool wird ohne jegliche Garantie oder Gewährleistung bereitgestellt.
Der Autor übernimmt keine Haftung für Schäden, die durch die Nutzung oder
Nichtnutzung dieser Software entstehen. Die Nutzung erfolgt auf eigene Gefahr.

Die über Modbus TCP ermittelten Daten dienen nur zur Information und dürfen
nicht für sicherheitsrelevante Entscheidungen verwendet werden. Für die
Korrektheit, Vollständigkeit und Aktualität der Daten wird keine Gewähr
übernommen.
