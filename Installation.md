🇬🇧 [[English|Installation-EN]]

# Installation

## Via HACS (recommandé)
1. HACS → menu ⋮ → **Dépôts personnalisés** → ajoutez `https://github.com/XAV59213/starship_tracker` (catégorie *Intégration*).
2. Recherchez **Starship Tracker** → **Télécharger**.
3. Redémarrez Home Assistant.
4. **Paramètres → Appareils et services → Ajouter une intégration → Starship Tracker**.

## Manuelle
Copiez `custom_components/starship_tracker` (ou le contenu de `starship_tracker.zip` de la [dernière release](https://github.com/XAV59213/starship_tracker/releases/latest)) dans `config/custom_components/`, puis redémarrez.

La carte `custom:starship-tracker-card` est livrée avec l'intégration : aucune installation séparée.

*EN: add the repo as a HACS custom repository (Integration), download, restart, then add the integration.*
