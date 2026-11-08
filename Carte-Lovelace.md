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
