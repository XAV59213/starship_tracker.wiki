# Capteurs et entités

| Entité | Description |
|---|---|
| `binary_sensor.starship_tracker_starship_live` | `on` pendant une diffusion en direct |
| `sensor.starship_tracker_next_starship_mission` | Prochaine mission (date, rampe, image, description, vidéos…) |
| `sensor.starship_tracker_starship_launch_countdown` | Compte à rebours |
| `sensor.starship_tracker_starship_mission_status` | Statut de la mission |
| `sensor.starship_tracker_starship_missions` | Toutes les missions (attributs `upcoming` / `past`) |
| `sensor.starship_tracker_starship_news` | Actualités (si clé NewsAPI) |
| `sensor.starship_tracker_spacex_completed_missions` | Missions SpaceX terminées |
| `sensor.starship_tracker_spacex_total_landings` | Atterrissages totaux |
| `sensor.starship_tracker_spacex_total_reflights` | Réutilisations totales |

Un bouton permet de forcer le rafraîchissement. Les diagnostics sont téléchargeables depuis la page de l'intégration.  
*Les entity_id peuvent différer si votre Home Assistant est en français.*
