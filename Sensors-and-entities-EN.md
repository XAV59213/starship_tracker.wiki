🇫🇷 [[Français|Capteurs-et-entites]]

# Sensors and entities

| Entity | Description |
|---|---|
| `binary_sensor.starship_tracker_starship_live` | `on` during a live broadcast |
| `sensor.starship_tracker_next_starship_mission` | Next mission (date, pad, image, description, videos…) |
| `sensor.starship_tracker_starship_launch_countdown` | Countdown |
| `sensor.starship_tracker_starship_mission_status` | Mission status |
| `sensor.starship_tracker_starship_missions` | All missions (`upcoming` / `past` attributes) |
| `sensor.starship_tracker_starship_news` | News (if NewsAPI key) |
| `sensor.starship_tracker_spacex_completed_missions` | Completed SpaceX missions |
| `sensor.starship_tracker_spacex_total_landings` | Total landings |
| `sensor.starship_tracker_spacex_total_reflights` | Total reflights |

A button lets you force a refresh. Diagnostics can be downloaded from the integration page.  
*Entity IDs may differ if your Home Assistant is in French.*


## YouTube — 1.16.0

| Entity | Description |
|---|---|
| `sensor.starship_tracker_youtube_fr` | Latest video matching the filter on the configured French channel |
| `sensor.starship_tracker_youtube_en` | Same for the English/American channel |

These entities only exist if the matching channel is configured. State: title (255 characters max). Attributes: `title` (full), `url`, `published`, `thumbnail`, `channel` (UC ID), `video_id`. No result: state unknown. Feed failure: unavailable, without blocking the other language or the SpaceX sensors. Public RSS, every 10 minutes; the latest video is kept if it drops out of the feed.

The card detects them automatically. If they are renamed, use `youtube_fr` / `youtube_en` in the card configuration; `show_youtube: false` hides the block and the carousel thumbnails. `youtube_carousel_lang: auto` picks the FR channel if HA is in French, EN otherwise; `fr`, `en` and `both` force the choice. Thumbnails show the latest video for each chosen language and open YouTube directly. Titles are not translated and live status is not guaranteed by RSS.


### Second French channel: StarBase FR

`sensor.starship_tracker_youtube_fr_starbase` only appears if the `youtube_starbase_fr` option is enabled and `youtube_channel_fr2` is filled in (suggestion `@StarBaseFR`). Same state/attributes as the other YouTube sensors. Source classified FR; it does not replace the main sensor. `youtube_starbase_filter` is disabled by default so that project updates without the word Starship in the title are included. Unavailability and history are independent.
