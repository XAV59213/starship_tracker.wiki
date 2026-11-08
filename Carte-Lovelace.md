🇬🇧 [[English|Card-Lovelace-EN]]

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


## Carrousels — 1.17.0 à 1.23.0

La carte affiche **4 carrousels séparés**, dans cet ordre / *4 separate carousels*:

1. **SpaceX** : toutes les missions Starship, sans limite, avec le bouton **Détails** juste dessous.
2. **UFOTINIK (FR)** : vidéos Starship de la chaîne.
3. **StarBase FR (FR)** : vidéos du projet (si activé dans les options).
4. **NASASpaceflight (EN)** : toujours affiché, quelle que soit la langue (lives Starship).

Touchez une vignette YouTube pour ouvrir la vidéo. Badges **À venir** (avec date/heure, « ≈ » si estimée), **En direct** et **Terminé** sur les lives.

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

| Option | Défaut | Rôle |
|---|---|---|
| `show_carousel_<chaîne>` | `true` | Afficher / masquer un carrousel |
| `youtube_count_<chaîne>` | `0` | Nombre de vidéos (0 = toutes, jusqu'à 50) |
| `youtube_live_badges_en` | `true` | Badges live sur NASASpaceflight |
| `youtube_carousel_lang` | `both` | Filtre langue des carrousels FR (NASASpaceflight toujours visible) |

*EN: SpaceX carousel (all missions) with Details below, then UFOTINIK, StarBase FR and NASASpaceflight carousels. Per-channel video count (0 = all, up to 50), per-carousel toggles, live badges ("≈" marks estimated times). NASASpaceflight is always shown.*
