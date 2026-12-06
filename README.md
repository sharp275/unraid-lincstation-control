# LincStation Control for Unraid

An Unraid WebGUI plugin (`v2026.12.06.2`) for controlling the front RGB light strip, system indicator LEDs, and 6-bay drive LEDs on the **LincPlus LincStation N2** (2× SATA + 4× NVMe).

## Features

* **Interactive Dashboard Chassis Tile (`LincStationDashboard.page`):**
  * Displays a 6-bay LincStation N2 front-bezel view (`hhd0`–`hhd1` SATA bays and `nvme0`–`nvme3` M.2 slots) with live per-drive temperatures, CPU package temperature (`coretemp`), and max SATA/NVMe temperature readouts.
  * **Automatic Physical LED Synchronization:** Continuously mirrors computed Dashboard bay states (`normal`, `warning` at **≥ 65 °C**, `alert` on SMART/health failure) directly to the physical chassis LEDs via `/led/opt` and manages `/led/switch` so custom thermal warning states or manual overrides are not overwritten by the daemon's default health-only loop.
  * **Click-to-Cycle Bay Controls:** Click any drive bay card on the Dashboard tile to cycle its physical LED (`Normal` → `Warning` → `Alert` → `Off`), or use the quick action pills (**RGB Strip**, **All Normal**, **LEDs Off**).
  * **Live RGB Strip Preview & Drawer:** Adjust animation mode (`Off`, `Normal`, `Breathing`, `Loop`), brightness (`1`–`255`), and primary/secondary colors directly from the Dashboard.
* **Dedicated Settings Page (`Settings` → `User Utilities` → `LincStation Control`):**
  * Full control over the front RGB strip and all 8 chassis indicators (`power`, `network`, `hhd0`, `hhd1`, `nvme0`–`nvme3`).
* **Local PHP API Proxy (`api.php`):**
  * Bridges Unraid's WebGUI to the LincPlus Go LED daemon (`127.0.0.1:50000`) with 1-second fast-fail telemetry timeouts, dynamic `/disk/state` `DiskPath` → `SlotName` mapping, and Unraid CSRF token validation.

## Requirements

* **Hardware:** LincPlus LincStation N2
* **OS:** Unraid `6.12.0` or newer
* **Daemon:** LincPlus LED service (`/usr/local/sbin/led/led`) listening on `127.0.0.1:50000`

## Installation

1. Open the Unraid WebGUI and navigate to **Plugins** → **Install Plugin**.
2. Paste the raw plugin URL and click **Install**:
   ```text
   https://raw.githubusercontent.com/sharp275/unraid-lincstation-control/main/lincstation-control.plg
   ```
3. Refresh the **Dashboard** tab to view the **LincStation Control** tile, or open **Settings** → **LincStation Control**.

## Thermal & LED Thresholds

| Bay State | LED Color | Trigger Condition |
| :--- | :--- | :--- |
| **Normal** | Green | Drive healthy and temperature `< 65 °C` |
| **Warning** | Amber | Drive temperature `≥ 65 °C` (or manual bay click) |
| **Alert** | Red | Drive `Health === false` reported by `/disk/state` (or manual bay click) |
| **Off** | Off | Manual bay click or **LEDs Off** pill |

Clicking **All Normal** resets manual overrides and re-enables the daemon's built-in `/led/switch` auto-monitor.
