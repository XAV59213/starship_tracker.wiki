# Carte Lovelace

```yaml
type: custom:starship-tracker-card
show_carousel: true
carousel_count: 25
show_details_button: true
```

L'éditeur visuel permet de régler toutes les options.

| Option | Défaut | Rôle |
|---|---|---|
| `show_carousel` | `true` | Carrousel d'images de toutes les missions Starship |
| `carousel_count` | `25` | Nombre max de vignettes (⚠️ une ancienne valeur `10` arrête le carrousel au 6e vol) |
| `show_details_button` | `true` | Bouton **Détails** : photo, description, vidéo, plan de vol, compte à rebours et chronologie |
| `show_videos` | `true` | Liens vidéo (spacex.com, X @SpaceX) |
| `show_stats` | `true` | Compteurs missions / atterrissages / réutilisations |
| `show_missions` / `missions_count` | `true` / `3` | Listes prochaines missions / derniers vols |
| `show_countdown` / `show_live` | `true` | Compte à rebours et statut live |
| `show_news` / `news_count` | `true` / `5` | Actualités |

Touchez une vignette du carrousel pour ouvrir ses détails ; les flèches avancent d'une vignette et un compteur indique la position.

Une version en cartes natives (markdown) est disponible dans [`docs/lovelace-card.yaml`](https://github.com/XAV59213/starship_tracker/blob/main/docs/lovelace-card.yaml).


## Vignettes YouTube — 1.16.0

Les dernières vidéos des chaînes configurées sont ajoutées en tête du carrousel : miniature, titre original, date et badge **FR** / **EN**. Cliquez pour ouvrir la vidéo dans YouTube (pas de panneau Détails).

```yaml
type: custom:starship-tracker-card
show_youtube: true
show_carousel: true
youtube_carousel_lang: auto
carousel_count: 25
```

`youtube_carousel_lang` : `auto` (défaut : FR si interface HA française, EN sinon), `fr`, `en`, `both`. `lang: fr` dans la carte force une interface française. Le compteur et la limite `carousel_count` incluent les vignettes YouTube. `show_youtube: false` masque liens et vignettes ; `show_carousel: false` masque le carrousel seulement. Le bloc de liens liste toujours les deux chaînes configurées.

*EN: latest-video thumbnail tiles, language-aware auto mode or fr/en/both override; click opens YouTube. The counter and tile limit include videos.*


### StarBase FR en option

Activez `youtube_starbase_fr` dans les options de l'intégration pour ajouter le suivi du projet (`youtube_channel_fr2`, suggestion `@StarBaseFR`). Une vignette **FR** supplémentaire apparaît en mode `auto` français / `fr` / `both`, avec un lien **FR · StarBase FR** dans le bloc YouTube. `both` peut donc afficher trois sources. Pour un capteur renommé, utilisez `youtube_fr_starbase: sensor.mon_capteur`. Le filtre Starship est désactivé par défaut pour cette chaîne seulement.
