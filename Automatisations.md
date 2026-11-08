🇬🇧 [[English|Automations-EN]]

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


## Nouvelle vidéo YouTube par langue — 1.16.0

L'événement `starship_tracker_youtube_video` contient `language` (`fr` / `en`), `title`, `url`, `channel` (ID UC) et `published` (ISO 8601 avec fuseau). Il est émis uniquement pour une vidéo encore inconnue, pas lors de la première lecture ; les identifiants vus sont conservés au redémarrage.

À copier dans l'éditeur YAML d'une automatisation. Remplacez le service de notification ; pour les anglophones, utilisez `language: en` et adaptez le titre. Aucune notification n'est envoyée sans cette automatisation.

```yaml
# Configuration > Automatisations > Créer > Modifier en YAML.
# FR: remplacer le service notify par celui du téléphone. EN: replace notify service.
# Pour l'anglais / For English: change language: fr to language: en.
alias: "Starship - vidéo YouTube FR"
triggers:
  - trigger: event
    event_type: starship_tracker_youtube_video
    event_data:
      language: fr
actions:
  - action: notify.mobile_app_mon_telephone
    data:
      title: "📺 Starship — YouTube FR"
      message: "{{ trigger.event.data.title }}"
      data:
        url: "{{ trigger.event.data.url }}"
        clickAction: "{{ trigger.event.data.url }}"
mode: queued
max: 20
```

*EN: replace the notification service and choose language: en for English or fr for French. RSS polls every 10 minutes; no initial/history notification. Channel/filter changes establish a new silent baseline.*


### StarBase FR (option)

Après activation de `youtube_starbase_fr`, ses nouvelles vidéos émettent aussi `starship_tracker_youtube_video` avec `language: fr`. L'exemple FR couvre donc UFOTINIK **et** StarBase FR. Pour une automatisation réservée à StarBase FR, ajoutez `channel: UC…` dans `event_data` avec l'ID indiqué dans les attributs du capteur `sensor.starship_tracker_youtube_fr_starbase` (ne mettez pas @StarBaseFR à la place de l'ID). Le filtre de titre est désactivé par défaut pour cette seule source. Aucune notification initiale ni doublon après redémarrage.


## Live YouTube à venir / en cours — 1.21.0

Événement `starship_tracker_youtube_live` : `status` (`upcoming` / `live`), `scheduled`, `title`, `url`, `channel`, `language`. Émis une seule fois par vidéo et par état, sans répétition au redémarrage. Seuls les lives dont le titre contient le mot-clé (starship) sont pris en compte.

```yaml
alias: "Starship - live YouTube"
triggers:
  - trigger: event
    event_type: starship_tracker_youtube_live
actions:
  - action: notify.mobile_app_mon_telephone
    data:
      title: "🔴 Starship {{ trigger.event.data.status }}"
      message: "{{ trigger.event.data.title }} {{ trigger.event.data.url }}"
```

*EN: `starship_tracker_youtube_live` fires once per video and state (upcoming, live) for Starship lives.*
