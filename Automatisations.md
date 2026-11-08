# Automatisations

Événements émis : `starship_tracker_live_started`, `starship_tracker_live_ended`, `starship_tracker_launch_soon` (T-1h).

```yaml
alias: Starship - live
trigger:
  - platform: event
    event_type: starship_tracker_live_started
action:
  - service: notify.notify
    data:
      title: "🚀 Starship en direct"
      message: "{{ trigger.event.data.mission | default('Starship') }} est en live !"
```

```yaml
alias: Starship - lancement dans 1 h
trigger:
  - platform: event
    event_type: starship_tracker_launch_soon
action:
  - service: notify.notify
    data:
      message: "Lancement Starship dans environ 1 heure."
```
