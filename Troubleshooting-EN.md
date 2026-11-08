🇫🇷 [[Français|Depannage]]

# Troubleshooting

**HACS update stuck at 50% / "The update could not be started: [object Object]"**  
Restart Home Assistant, then HACS → Starship Tracker → ⋮ → **Redownload**, and restart again.

**The card doesn't change after an update**  
Clear the browser or companion app cache.

**The carousel stops at the 6th flight**  
Your card has `carousel_count: 10`: change it to `25`.

**Empty countdown / TBD**  
SpaceX hasn't published the date yet; it is also read from the mission page as soon as it appears there.

**Texts in English**  
Enable translation in the integration options (French translation).

**Logs**: Settings → System → Logs, filter on `starship_tracker`.


## NASASpaceflight carousel missing

Since 1.23.0 it is always shown. Otherwise: check the English channel in **Configure** and the state of `sensor.starship_tracker_youtube_en`, update via HACS, restart and clear the browser cache.
