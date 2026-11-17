🇫🇷 [[Français|Installation]]

# Installation

## Via HACS (recommended)

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=XAV59213&repository=starship_tracker&category=integration)

1. HACS → search for **Starship Tracker** → **Download**.
2. Restart Home Assistant.
3. **Settings → Devices & services → Add integration → Starship Tracker**.

## Custom repository (fallback)
1. HACS → ⋮ menu → **Custom repositories** → add `https://github.com/XAV59213/starship_tracker` (category *Integration*).
2. Search for **Starship Tracker** → **Download**.
3. Restart Home Assistant.
4. **Settings → Devices & services → Add integration → Starship Tracker**.

## Manual
Copy `custom_components/starship_tracker` (or the contents of `starship_tracker.zip` from the [latest release](https://github.com/XAV59213/starship_tracker/releases/latest)) into `config/custom_components/`, then restart.

The `custom:starship-tracker-card` card ships with the integration: no separate installation needed.
