🇬🇧 [[English|Installation-EN]]

# Installation

## Via HACS (recommandé)

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=XAV59213&repository=starship_tracker&category=integration)

1. HACS → recherchez **Starship Tracker** → **Télécharger**.
2. Redémarrez Home Assistant.
3. **Paramètres → Appareils et services → Ajouter une intégration → Starship Tracker**.

## Dépôt personnalisé (secours)
1. HACS → menu ⋮ → **Dépôts personnalisés** → ajoutez `https://github.com/XAV59213/starship_tracker` (catégorie *Intégration*).
2. Recherchez **Starship Tracker** → **Télécharger**.
3. Redémarrez Home Assistant.
4. **Paramètres → Appareils et services → Ajouter une intégration → Starship Tracker**.

## Manuelle
Copiez `custom_components/starship_tracker` (ou le contenu de `starship_tracker.zip` de la [dernière release](https://github.com/XAV59213/starship_tracker/releases/latest)) dans `config/custom_components/`, puis redémarrez.

La carte `custom:starship-tracker-card` est livrée avec l'intégration : aucune installation séparée.

*EN: search Starship Tracker in HACS (default catalog), download, restart, then add the integration. Fallback: custom repository.*
