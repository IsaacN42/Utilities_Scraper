# Utilities Scraper - Implementation Plan

This document captures the planned improvements for making the integration HACS-ready and polished for public release.

---

## Overview

**Purpose**: Help users understand the relationship between their HVAC activity and energy consumption by overlaying both data streams in a unified dashboard.

**Target Audience**: Huntsville, AL Home Assistant users with HSV Utilities accounts and/or Ecobee thermostats.

---

## Phase 1: Core Fixes (HACS-ready)

### File Structure Changes

Rename scraper files for clarity:
```
custom_components/utilities_scraper/scrapers/
├── hsv_utils.py      (was: hsv_scraper_incremental.py)
├── ecobee.py         (was: ecobee_scraper_incremental.py)
└── __init__.py
```

### Fix Import Paths

Update imports in:
- `config_flow.py`
- `coordinator.py`

```python
# Before
from .scrapers.hsv_incremental import ...
from .scrapers.ecobee_incremental import ...

# After
from .scrapers.hsv_utils import ...
from .scrapers.ecobee import ...
```

### Add HACS Files

**hacs.json** (repo root):
```json
{
  "name": "Utilities Scraper",
  "content_in_root": false,
  "country": ["US"],
  "render_readme": true,
  "homeassistant": "2024.4.1"
}
```

**manifest.json** updates:
```json
{
  "domain": "utilities_scraper",
  "name": "Utilities Scraper",
  "codeowners": ["@IsaacN42"],
  "documentation": "https://github.com/IsaacN42/Utilities_Scraper",
  "issue_tracker": "https://github.com/IsaacN42/Utilities_Scraper/issues",
  ...
}
```

### README Updates

- Add HACS installation instructions at the top
- Move standalone usage to "Advanced Usage" section
- Add screenshots of setup flow and dashboard

---

## Phase 2: Setup Flow UX

### Step 1: Service Selection

- Both HSV Utilities and Ecobee **checked by default**
- User unchecks whichever they don't have
- Either service can be used independently

```
┌─────────────────────────────────────────────────────┐
│          Utilities Scraper Setup                    │
│                                                     │
│  Track your energy usage and HVAC activity in      │
│  one place. Enable the services you use:           │
│                                                     │
│  [✓] HSV Utilities                                 │
│      Track electric, gas, and water usage          │
│                                                     │
│  [✓] Ecobee Thermostat                             │
│      Track HVAC runtime and temperatures           │
│                                                     │
│                              [Next →]               │
└─────────────────────────────────────────────────────┘
```

### Step 2: HSV Utilities Login

```
┌─────────────────────────────────────────────────────┐
│          HSV Utilities                              │
│                                                     │
│  Enter your HSV SmartHub credentials.               │
│  These are stored locally on your HA instance.      │
│                                                     │
│  Email                                              │
│  ┌─────────────────────────────────────────────┐   │
│  │                                             │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
│  Password                                           │
│  ┌─────────────────────────────────────────────┐   │
│  │                                             │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
│  [Test Connection]                    Status: ✓     │
│                                                     │
│                    [← Back]    [Next →]             │
└─────────────────────────────────────────────────────┘
```

### Step 3: Ecobee Login

```
┌─────────────────────────────────────────────────────┐
│          Ecobee Thermostat                          │
│                                                     │
│  Enter your Ecobee account credentials.             │
│  These are stored locally on your HA instance.      │
│                                                     │
│  Email                                              │
│  ┌─────────────────────────────────────────────┐   │
│  │                                             │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
│  Password                                           │
│  ┌─────────────────────────────────────────────┐   │
│  │                                             │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
│  TOTP Secret (from 2FA setup)  [?]                  │
│  ┌─────────────────────────────────────────────┐   │
│  │                                          ↗  │   │
│  └─────────────────────────────────────────────┘   │
│   ↗ opens ecobee.com/account/security              │
│                                                     │
│  [Test Connection]                    Status: ✓     │
│                                                     │
│                    [← Back]    [Next →]             │
└─────────────────────────────────────────────────────┘
```

### Step 4: Setup Complete

```
┌─────────────────────────────────────────────────────┐
│          Setup Complete!                            │
│                                                     │
│  ✓ HSV Utilities connected                          │
│  ✓ Ecobee connected                                 │
│                                                     │
│  Initial data pull will happen now. This may take   │
│  a minute depending on how much history exists.     │
│                                                     │
│  Data will refresh automatically every 15 minutes.  │
│  (This can be changed in settings)                  │
│                                                     │
│  ───────────────────────────────────────────────    │
│                                                     │
│  Dashboard Card                                     │
│                                                     │
│  This integration includes a pre-built dashboard    │
│  card for visualizing your energy and HVAC data.   │
│                                                     │
│  [Copy Card YAML]    [View Documentation ↗]        │
│                                                     │
│                              [Finish]               │
└─────────────────────────────────────────────────────┘
```

---

## Phase 3: Settings Page

Accessed via: Settings → Devices & Services → Utilities Scraper → Configure

### Data Collection Section

| Setting | Options | Default | Notes |
|---------|---------|---------|-------|
| Enable data pulling | Toggle | On | Master toggle to pause collection |
| Refresh interval | 5m, 15m, 30m, 1h, 6h | 15 min | How often coordinator polls |

### HSV Utilities Section

| Setting | Options | Default | Notes |
|---------|---------|---------|-------|
| Electric interval | 15m, 30m, Hourly, Daily, Monthly | Hourly | |
| Gas interval | 15m, 30m, Hourly, Daily, Monthly | Hourly | |
| Water interval | Monthly | Monthly | Limited by HSV API :( |

### Ecobee Section

| Setting | Options | Default | Notes |
|---------|---------|---------|-------|
| Data interval | 5m, 15m, 30m | 15 min | Ecobee API minimum is 5m |

### Advanced Section

- Re-test HSV Connection
- Re-test Ecobee Connection
- Trigger Manual Refresh Now
- Clear Cached Data

---

## Phase 4: Dynamic Sensors

Only create sensors for data that exists:

```python
# HSV Sensors (if HSV enabled)
if hsv_data.has("ELECTRIC"):
    create_sensor("electric_usage_kwh")

if hsv_data.has("GAS"):
    create_sensor("gas_usage_ccf")

if hsv_data.has("WATER"):
    create_sensor("water_usage_gal")

# Ecobee Sensors (if Ecobee enabled)
if ecobee_data:
    create_sensor("hvac_mode")         # heat/cool/off
    create_sensor("hvac_runtime_min")  # minutes
    create_sensor("indoor_temp")
    create_sensor("outdoor_temp")
```

Use proper `device_class` and `state_class` for HA Energy Dashboard compatibility.

---

## Phase 5: Dashboard

### Unified Graph

Single chart with overlapping data streams:

| Data | Color | Style |
|------|-------|-------|
| Electric usage | Yellow | Solid line |
| Gas usage | Green | Solid line (if available) |
| HVAC runtime | Dynamic | Orange=heat pump, Red=HP+aux, Light blue=cooling |
| Outdoor temp | Black | Thin line, background layer |

### Axes

- **Left Y-axis**: Temperature (°F)
- **Right Y-axis**: Usage (kWh, CCF)

### Time Controls

- Quick presets: 6h, 12h, 24h, 3d, 7d
- Interval selector: 15min, Hourly
- Default: 24 hours, hourly interval

### HVAC Color Logic

Threshold-based with optional gradient transitions:
- If aux heat ran during period → Red
- If heat pump only → Orange
- If cooling → Light blue
- Optional: 15-min gradient transition between modes

### Card Implementation

- Use Lovelace cards + Mushroom cards
- Provide YAML that users can copy into their dashboard
- Card is opt-in, not forced

---

## Future Phases (Post v1)

### Extensibility
- Base scraper class for other utility providers
- Module structure for community contributions

### Insights & Alerts
- ML-based anomaly detection
- Notifications via email/Discord/SMS
- "Your electric usage spiked 40% when aux heat kicked in"

### Additional Data Sources
- Solar inverters
- Smart plugs
- EV chargers

---

## Technical Notes

### HACS Requirements Checklist

- [ ] `hacs.json` in repo root
- [ ] `manifest.json` with codeowners, documentation URL
- [ ] README with HACS install instructions
- [ ] GitHub Release published (not just tags)
- [ ] Single integration per repo
- [ ] Public repository

### Home Assistant Patterns

- Use `DataUpdateCoordinator` for polling
- Use `ConfigEntry` for storing credentials
- Use `OptionsFlow` for settings page
- Use proper `device_class` and `state_class` on sensors

---

## Reference Links

- HSV SmartHub: https://hsvutil.smarthub.coop
- Ecobee Portal: https://www.ecobee.com
- HACS Documentation: https://hacs.xyz/docs/publish/integration/
- HA Developer Docs: https://developers.home-assistant.io/
