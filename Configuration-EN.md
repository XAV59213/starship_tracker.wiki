🇫🇷 [[Français|Configuration]]

# Configuration

Everything is done in the UI: **Settings → Devices & services → Starship Tracker → Configure**.

| Option | Description |
|---|---|
| NewsAPI key (optional) | Enables Starship news ([newsapi.org](https://newsapi.org)). Without a key, the integration works normally. |
| French translation | Translates titles, statuses, countdown, timeline and descriptions. The card offers an **Original text** button. |

Reconfiguration and re-authentication of the NewsAPI key are available without removing the integration.  
🔒 Never publish your NewsAPI key (neither in a file nor in a screenshot).


## FR / EN YouTube channels — 1.16.0

Starting with version 1.16.0 (update required), **Configure** offers:

| Option | Value |
|---|---|
| `youtube_channel_fr` | Optional French channel: YouTube URL, @handle or UC… ID |
| `youtube_channel_en` | Optional English/American channel: YouTube URL, @handle or UC… ID |
| `youtube_keyword` | Case-insensitive title filter; `starship` by default; empty = all videos |

Default suggested channels: **@UFOTINIK** (FR) and **@NASASpaceflight** (EN). Save to enable; edit or clear the fields to suit your preferences. The same `starship` filter applies to both FR and EN channels and stays enabled because NSF also publishes on other topics. Shorts present in the RSS feed are included if they match the filter.

Example: `https://www.youtube.com/@name` or `@name`. The URL / handle is resolved once and only the channel ID is stored. If YouTube blocks the resolution, use the UC ID directly. Clear the channel to disable it. No YouTube account or API key is required. The same options are available during setup.

Public RSS every 10 minutes; only recent videos present in the feed. No language detection: FR/EN are simply the channels you choose. No alert for the initial history or when the channel/filter changes. Tracking is kept across restarts. A long outage may miss videos; early ones may appear before they air. This is not a reliable live-start detector.

The card shows links and thumbnails with `show_youtube: true` (default). The latest video in the chosen language leads the carousel: thumbnail, original title, date and FR/EN badge. `youtube_carousel_lang: auto` follows the HA language (FR if the UI is French, EN otherwise), or choose `fr`, `en`, `both`. A click opens the YouTube video, never the Details panel. The counter and `carousel_count` include the videos; `show_youtube: false` hides them. A YouTube failure blocks neither SpaceX nor the other channel.


### Optional StarBase FR tracking

`youtube_starbase_fr`: enable tracking of the Starship / Starbase project (**disabled by default**). The `youtube_channel_fr2` field suggests `@StarBaseFR` and accepts another URL, @handle or UC ID. Resolution only happens when enabled; no RSS request when disabled. Disabling keeps the stored ID; clearing the field also disables its feed.

`youtube_starbase_filter`: **disabled by default**, all RSS posts are included, even without Starship in the title. Enable it to apply the shared `youtube_keyword` filter. The main filter still applies to UFOTINIK and NASASpaceflight.

Separate sensor `sensor.starship_tracker_youtube_fr_starbase`, classified **FR** in events and in the carousel. This source does not replace UFOTINIK. The French carousel shows the two latest FR videos; `both` also includes EN. Independent persistent history, no initial alert.
