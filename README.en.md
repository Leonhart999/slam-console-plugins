<h1 align="center">SLAM &amp; AutoNav Console Plugins</h1>

<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>

<p align="center">
  <a href="#index-format"><img src="https://img.shields.io/badge/Plugin_API-v1-22314e" alt="Plugin API v1"></a>
  <a href="#plugin-directory"><img src="https://img.shields.io/badge/Plugins-10-0369a1" alt="10 Plugins"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-f59e0b" alt="MIT License"></a>
</p>

<p align="center"><strong>Official plugin market index and documentation catalog for <a href="https://github.com/Leonhart999/slam-autonav-console">SLAM &amp; AutoNav Console</a></strong></p>

<p align="center"><a href="#plugin-directory">Plugin Directory</a> · <a href="#installation--usage">Installation</a> · <a href="#adding-or-updating-a-plugin">Development &amp; Submission</a> · <a href="#related-repositories">Related Repositories</a></p>

This repository hosts [`index.json`](index.json) (read by the console's **Plugins → Plugin market** tab), per-plugin documentation, and index validation tools. The catalog lists two kinds of entries:

- **Bundled + Market**: In console v0.7.0, only `ai_assistant` (alongside the unlisted `hello_console` example) is in `BUNDLED_PLUGIN_IDS` and bundled with the console; `ai_assistant` is also published here as a `bundled-ai_assistant-v<version>` release asset so it can be updated independently without reinstalling the console.
- **Market**: Plugins installed from the plugin market, covering both the 4 plugins whose source lives in `slam-autonav-console/robot_console/plugins/` and are packaged as `bundled-<id>-v<version>` releases in this repository (`bag_convert`, `dynamic_removal`, `eye_care_ui`, `ground_seg`), and external plugins maintained in their own repositories and distributed via `console-<id>-v<version>` release assets.

![Console Plugin Market UI](docs/images/plugins_market.png)

## Plugin Directory

### By Category

- **Map Post-Processing & Analysis**: [`dynamic_removal`](plugins/dynamic_removal/README.md) (dynamic object removal), [`ground_seg`](plugins/ground_seg/README.md) (ground segmentation), [`map_eval`](plugins/map_eval/README.md) (map quality evaluation), [`loop_closures`](plugins/loop_closures/README.md) (loop closure check), [`map_merge`](plugins/map_merge/README.md) (map alignment & merge)
- **Data & Workflow Tools**: [`bag_convert`](plugins/bag_convert/README.md) (ROS1 to ROS2 bag converter)
- **Navigation Extensions**: [`multi_floor_nav`](plugins/multi_floor_nav/README.md) (multi-floor navigation)
- **AI Assistant, Themes & Remote Control**: [`ai_assistant`](plugins/ai_assistant/README.md) (AI assistant), [`eye_care_ui`](plugins/eye_care_ui/README.md) (eye-care anti-blue-light UI), [`remote_control`](plugins/remote_control/README.md) (remote control)

### All Plugins

| Plugin | Version | Distribution | Upstream / License | Summary | Docs |
|---|---|---|---|---|---|
| `ai_assistant` AI assistant | `0.6.0` | Bundled + Market | Original / MIT (optional embedded CLIProxyAPI v8.1.2) | Floating header chat drawer backed by OpenAI/Anthropic endpoints or embedded CPA OAuth accounts, with 14 read-only tools, 4 controlled run tools, searchable history, and usage stats. | [Details](plugins/ai_assistant/README.md) |
| `bag_convert` Bag converter | `0.1.0` | Market | [ternaris/rosbags](https://gitlab.com/ternaris/rosbags) (Apache-2.0) / MIT | Converts ROS1 `.bag` files (including Livox `CustomMsg`) into ROS2 sqlite3 or MCAP bags ready for the Playback page. | [Details](plugins/bag_convert/README.md) |
| `dynamic_removal` Dynamic object removal | `0.1.0` | Market | [KTH-RPL/dufomap](https://github.com/KTH-RPL/dufomap) (BSD-3) / MIT | Uses DUFOMap with saved raw scans to remove moving-object ghost points and saves a cleaned derived map version. | [Details](plugins/dynamic_removal/README.md) |
| `eye_care_ui` Eye-care anti-blue-light UI | `0.1.0` | Market | Original / MIT | Adds a warm amber low-blue-light UI theme and optional full-screen optical filter with 5 warmth presets, filter strength, and soft-contrast controls. | [Details](plugins/eye_care_ui/README.md) |
| `ground_seg` Ground segmentation | `0.1.0` | Market | [url-kaist/patchwork-plusplus](https://github.com/url-kaist/patchwork-plusplus) (BSD-2) / MIT | Segments ground and non-ground points with Patchwork++ and rebuilds the 2D occupancy grid from height above local ground for ramps and uneven floors. | [Details](plugins/ground_seg/README.md) |
| `loop_closures` Loop closure check | `0.1.0` | Market | [PRBonn/MapClosures](https://github.com/PRBonn/MapClosures) (MIT) / MIT | Detects revisited places in maps with raw scans (with optional KISS-ICP refinement) to quantify planar, height, and heading odometry drift without ground truth. | [Details](plugins/loop_closures/README.md) |
| `map_eval` Map quality evaluation | `0.1.0` | Market | [koide3/small_gicp](https://github.com/koide3/small_gicp) (MIT) / MIT | Registers an estimated map onto a reference cloud with small_gicp and computes accuracy, completeness, precision, F-score, Chamfer distance, and an error top view. | [Details](plugins/map_eval/README.md) |
| `map_merge` Map alignment & merge | `0.1.0` | Market | [MIT-SPARK/KISS-Matcher](https://github.com/MIT-SPARK/KISS-Matcher) (MIT) / MIT | Globally aligns two 3D maps from different sessions without an initial guess via KISS-Matcher and small_gicp, previews overlap, and saves a voxel-merged derived map. | [Details](plugins/map_merge/README.md) |
| `multi_floor_nav` Multi-floor navigation | `0.4.0` | Market | Original / MIT | Calibrates floor maps, lift handover points, and goals for multi-floor navigation via manual transfers or automatic Open-RMF lift rides with wheel-odom docking, obstacle guard, AMCL settle, and durable recovery. | [Details](plugins/multi_floor_nav/README.md) |
| `remote_control` Remote control | `0.3.0` | Market | [Peteroooooooo/remote-control](https://github.com/Peteroooooooo/remote-control) (Apache-2.0) / Apache-2.0 | Installs and manages Remote Control P2P remote desktop on the Windows 10/11 host running the WSL console, mirroring the lobby window, QR pairing, network diagnostics, and background service. | [Details](plugins/remote_control/README.md) |

## Installation & Usage

Install and manage plugins directly from the console web UI:

1. **Browse & install**: Open **Plugins → Plugin market** in the sidebar. The console reads `index.json` from this repository, downloads the plugin zip, verifies its file size and SHA-256 checksum, and unpacks it into the local plugins directory.
2. **Enable & restart**: Newly installed plugins start disabled. Enable the plugin in the installed list and restart the console to activate its backend routes and UI pages.
3. **Build the plugin venv**: Plugins with third-party Python dependencies (`bag_convert`, `dynamic_removal`, `ground_seg`, `loop_closures`, `map_eval`, `map_merge`) show a `PythonGate` prompt at the top of their page. Click install to build an isolated virtual environment for `requirements` without touching the console or ROS 2 environment.
4. **Update independently**: When a newer version appears in **Plugins → Plugin market**, install the update in place and restart the console. Bundled plugins can also be updated from the market without reinstalling the console.

## Related Repositories

- **[SLAM and AutoNav Console](https://github.com/Leonhart999/slam-autonav-console)**: Main console repository for LiDAR SLAM mapping, Nav2 autonomous navigation, and `evo` trajectory evaluation on ROS 2 Humble and Gazebo Fortress.
- **[Read-only Online Console Preview](https://leonhart999.github.io/slam-autonav-console/console/)**: Static browser preview of the console pages, saved maps, evaluation charts, and plugin market catalog with no ROS 2 backend required.
- **[Latest Console Release](https://github.com/Leonhart999/slam-autonav-console/releases/latest)**: Download the latest console release and view release notes.

## Repository Structure

```text
slam-console-plugins/
├── index.json               # Main market catalog index (format: 1)
├── plugins/
│   └── <id>/
│       └── README.md        # Detailed per-plugin documentation (features, parameters, API)
├── docs/
│   └── images/              # Plugin screenshots and result previews
├── tools/
│   └── add_entry.py         # CLI tool to validate and upsert entries into index.json
├── CONTRIBUTING.md          # Plugin development rules, UI guidelines, and submission checks
├── README.md                # Simplified Chinese README
├── README.en.md             # English README (this file)
└── LICENSE                  # MIT License
```

## Index Format

`index.json` holds one entry per plugin (the latest version):

```json
{
  "format": 1,
  "name": "SLAM & AutoNav console plugins",
  "updated": "2026-12-02",
  "plugins": [
    {
      "id": "map_eval",
      "version": "0.1.0",
      "api": 1,
      "name": { "zh": "地图质量评估", "en": "Map quality evaluation" },
      "description": { "zh": "...", "en": "..." },
      "author": "Leonhart999",
      "license": "MIT",
      "homepage": "https://...",
      "source": "https://...",
      "upstream": "https://...",
      "requirements": ["small_gicp==1.0.1", "numpy>=1.23,<3"],
      "url": "https://github.com/<owner>/<repo>/releases/download/console-map_eval-v0.1.0/map_eval-0.1.0.zip",
      "sha256": "<64 hex digits>",
      "size": 79707,
      "published": "2026-11-21"
    }
  ]
}
```

- `api`: Console plugin interface version required by the plugin (currently `1`); consoles that do not support it mark the entry incompatible.
- `requirements`: PEP 508 dependency list shown to the user before installation and installed into the plugin's isolated Python venv on demand.
- `sha256` / `size`: Integrity metadata checked by the console after downloading the plugin zip.

## Adding or Updating a Plugin

1. **Package the plugin**: Build the frontend bundle (`ui/plugin.js` and `ui/plugin.css`), then run the packaging script for the plugin's repository layout:
   - **External plugin repositories**:
     ```bash
     python3 robot_console_plugin/package.py <id>
     ```
     Produces a reproducible `dist/<id>-<version>.zip` and `dist/<id>-<version>.entry.json`.
   - **In-console-repo plugins** (`slam-autonav-console/robot_console/plugins/`): From `robot_console/`, run:
     ```bash
     python3 tools/package_shipped_plugins.py [id ...]
     ```
     Produces `dist/shipped_plugins/<id>-<version>.zip` and `.entry.json` (using the default `bundled-` tag prefix).
2. **Create a GitHub Release**:
   - External plugin repositories: Publish a release tagged `console-<id>-v<version>` in the plugin's repository with `dist/<id>-<version>.zip` attached.
   - In-console-repo plugins: Publish a release tagged `bundled-<id>-v<version>` in `slam-console-plugins` with `<id>-<version>.zip` attached.
3. **Update the market index**: In this repository, validate and upsert the entry, then commit and push `index.json`:
   ```bash
   python3 tools/add_entry.py path/to/<id>-<version>.entry.json --check-url
   ```
   `--check-url` downloads the release asset and verifies both file size and SHA-256.

For the full runtime plugin interface, see `docs/plugins.md` in the console repository. Development rules, isolation boundaries, UI design tokens, and submission checks are documented in [`CONTRIBUTING.md`](CONTRIBUTING.md).

## License

The index, documentation, and tooling in this repository are licensed under the [MIT License](LICENSE). Each plugin carries its own license (listed in its `index.json` entry and plugin README), and upstream open-source projects retain their respective licenses.
