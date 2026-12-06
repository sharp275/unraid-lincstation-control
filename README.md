# LincStation Control for Unraid

An Unraid WebGUI plugin for controlling the front RGB light strip and drive/system status LEDs on the **LincPlus LincStation N2** NAS, complete with a movable Dashboard chassis tile and live thermal telemetry.

## Features

- **Movable Unraid Dashboard Tile (`LincStationDashboard.page`)**:
  - 6-bay visual chassis diagram (`01`–`02` 2.5" SATA bays, `03`–`06` M.2 NVMe slots) with real-time per-drive temperatures and glowing status LED bars.
  - Automatic bay LED state synchronization from `/disk/state` health and thermal thresholds, plus click-to-cycle manual overrides (`Normal`, `Warning`, `Alert`, `Off`) and bulk `All Normal` / `LEDs Off` actions.
  - Live front RGB light strip preview bar with an inline drawer to adjust animation mode (`Off`, `Normal`, `Breathing`, `Loop`), dual colors, and brightness (`1`–`255`).
  - Summary telemetry row displaying **CPU**, **Max SATA**, and **Max NVMe** temperatures.
- **Settings Page (`Settings -> User Utilities -> LincStation Control`)**:
  - Full control over the front RGB strip (`mode`, `light`, `color0`, `color1`).
  - Individual state buttons (`Off`, `Normal`, `Warning`, `Alert`) for `power`, `network`, `hhd0`, `hhd1`, and `nvme0`–`nvme3`.
- **Zero-Footprint Proxy (`api.php`)**:
  - Communicates locally with the LincPlus Go LED daemon on `http://127.0.0.1:50000` and reads Unraid's cached `/var/local/emhttp/disks.ini` and `coretemp` sysfs sensors without waking sleeping drives.

## Requirements

- **Unraid OS**: `6.12.0` or newer
- **Hardware**: LincPlus LincStation N2 with the stock `/usr/local/sbin/led/led` service listening on `127.0.0.1:50000`

## Installation

1. Open the Unraid WebGUI and navigate to **Plugins -> Install Plugin**.
2. Paste the raw `.plg` URL and click **Install**:
   ```text
   [https://raw.githubusercontent.com/sharp275/unraid-lincstation-control/main/lincstation-control.plg](https://raw.githubusercontent.com/sharp275/unraid-lincstation-control/main/lincstation-control.plg)
   ```
3. Refresh the **Dashboard** tab to view the **LincStation Control** tile, or open **Settings -> LincStation Control** for full LED controls.

## Hardware Bay & Target Mapping

| Dashboard Bay | Type | Block Device | Daemon `targetLed` |
| :--- | :--- | :--- | :--- |
| `01` | 2.5" SATA | `/dev/sdb` | `hhd0` |
| `02` | 2.5" SATA | `/dev/sdc` | `hhd1` |
| `03` | M.2 NVMe | `/dev/nvme0n1` | `nvme0` |
| `04` | M.2 NVMe | `/dev/nvme1n1` | `nvme1` |
| `05` | M.2 NVMe | `/dev/nvme2n1` | `nvme2` |
| `06` | M.2 NVMe | `/dev/nvme3n1` | `nvme3` |

## Repository Structure

- `lincstation-control.plg` — Self-contained Unraid plugin installer deploying `api.php`, `LincStationControl.page`, and `LincStationDashboard.page` into `/usr/local/emhttp/plugins/lincstation-control/`.
- `README.md` — Project documentation and installation guide.
