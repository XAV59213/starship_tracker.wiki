🇬🇧 [[English|Sensors-and-entities-EN]]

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


## YouTube — 1.16.0

| Entité | Description |
|---|---|
| `sensor.starship_tracker_youtube_fr` | Dernière vidéo correspondant au filtre sur la chaîne française configurée |
| `sensor.starship_tracker_youtube_en` | Même chose pour la chaîne anglaise/américaine |

Ces entités existent seulement si la chaîne correspondante est configurée. État : titre (255 caractères max). Attributs : `title` (complet), `url`, `published`, `thumbnail`, `channel` (ID UC), `video_id`. Aucun résultat : état inconnu. Échec du flux : indisponible, sans bloquer l'autre langue ni les capteurs SpaceX. RSS public, toutes les 10 minutes ; dernière vidéo conservée si elle sort du flux.

La carte les détecte automatiquement. En cas de renommage, utilisez `youtube_fr` / `youtube_en` dans la configuration de la carte ; `show_youtube: false` masque le bloc et les vignettes du carrousel. `youtube_carousel_lang: auto` choisit la chaîne FR si HA est en français, EN sinon ; `fr`, `en` et `both` forcent le choix. Les vignettes montrent la dernière vidéo de chaque langue choisie et ouvrent directement YouTube. Les titres ne sont pas traduits et le statut direct n'est pas garanti par RSS.

*EN: optional latest-video sensors, title state and URL/published/thumbnail/channel/video_id attributes; 10-minute keyless polling, independent availability.*


### Deuxième chaîne française : StarBase FR

`sensor.starship_tracker_youtube_fr_starbase` apparaît uniquement si l'option `youtube_starbase_fr` est activée et `youtube_channel_fr2` renseigné (suggestion `@StarBaseFR`). Même état/attributs que les autres capteurs YouTube. Source classée FR ; aucune substitution du capteur principal. `youtube_starbase_filter` est désactivé par défaut pour inclure le suivi de projet sans mot Starship dans le titre. Les indisponibilités et l'historique sont indépendants.
