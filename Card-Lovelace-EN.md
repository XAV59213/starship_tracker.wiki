🇫🇷 [[Français|Carte-Lovelace]]

# Lovelace card

```yaml
type: custom:starship-tracker-card
show_carousel: true
carousel_count: 25
show_details_button: true
```

The visual editor lets you set every option.

| Option | Default | Purpose |
|---|---|---|
| `show_carousel` | `true` | Image carousel of all Starship missions |
| `carousel_count` | `25` | Max number of thumbnails (⚠️ an old value of `10` stops the carousel at the 6th flight) |
| `show_details_button` | `true` | **Details** button: photo, description, video, flight plan, countdown and timeline |
| `show_videos` | `true` | Video links (spacex.com, X @SpaceX) |
| `show_stats` | `true` | Missions / landings / reflights counters |
| `show_missions` / `missions_count` | `true` / `3` | Upcoming missions / latest flights lists |
| `show_countdown` / `show_live` | `true` | Countdown and live status |
| `show_news` / `news_count` | `true` / `5` | News |

Tap a carousel thumbnail to open its details; the arrows move one thumbnail at a time and a counter shows the position.

A version built from native (markdown) cards is available in [`docs/lovelace-card.yaml`](https://github.com/XAV59213/starship_tracker/blob/main/docs/lovelace-card.yaml).


## Carousels — 1.17.0 to 1.23.0

The card shows **4 separate carousels**, in this order:

1. **SpaceX**: every Starship mission, no limit, with the **Details** button right below.
2. **UFOTINIK (FR)**: the channel's Starship videos.
3. **StarBase FR (FR)**: project videos (if enabled in the options).
4. **NASASpaceflight (EN)**: always shown, whatever the language (Starship lives).

Tap a YouTube thumbnail to open the video. **Upcoming** (with date/time, "≈" if estimated), **Live** and **Ended** badges on live streams.

```yaml
type: custom:starship-tracker-card
show_carousel: true
show_carousel_spacex: true
show_carousel_youtube_fr: true
show_carousel_youtube_fr_starbase: true
show_carousel_youtube_en: true
youtube_count_youtube_fr: 0            # 0 = toutes (max 50)
youtube_count_youtube_fr_starbase: 0
youtube_count_youtube_en: 0
youtube_live_badges_en: true           # badges live NASASpaceflight
youtube_carousel_lang: both            # auto | fr | en | both
```

| Option | Default | Purpose |
|---|---|---|
| `show_carousel_<channel>` | `true` | Show / hide a carousel |
| `youtube_count_<channel>` | `0` | Number of videos (0 = all, up to 50) |
| `youtube_live_badges_en` | `true` | Live badges on NASASpaceflight |
| `youtube_carousel_lang` | `both` | Language filter for the FR carousels (NASASpaceflight always visible) |
