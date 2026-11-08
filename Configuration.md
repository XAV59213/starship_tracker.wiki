🇬🇧 [[English|Configuration-EN]]

# Configuration

Tout se fait dans l'interface : **Paramètres → Appareils et services → Starship Tracker → Configurer**.

| Option | Description |
|---|---|
| Clé NewsAPI (facultative) | Active les actualités Starship ([newsapi.org](https://newsapi.org)). Sans clé, l'intégration fonctionne normalement. |
| Traduction française | Traduit titres, statuts, compte à rebours, chronologie et descriptions. La carte propose un bouton **Texte original**. |

Reconfiguration et ré-authentification de la clé NewsAPI sont disponibles sans supprimer l'intégration.  
🔒 Ne publiez jamais votre clé NewsAPI (ni dans un fichier, ni dans une capture).

*EN: configure from the integration options: optional NewsAPI key, French translation toggle.*


## Chaînes YouTube FR / EN — 1.16.0

À partir de la version 1.16.0 (mise à jour requise), **Configurer** propose :

| Option | Valeur |
|---|---|
| `youtube_channel_fr` | Chaîne française facultative : URL YouTube, @pseudo ou ID UC… |
| `youtube_channel_en` | Chaîne anglaise/américaine facultative : URL YouTube, @pseudo ou ID UC… |
| `youtube_keyword` | Filtre sur le titre, sans distinction de casse ; `starship` par défaut ; vide = toutes les vidéos |

Chaînes proposées par défaut : **@UFOTINIK** (FR) et **@NASASpaceflight** (EN). Enregistrez pour activer ; modifiez ou videz les champs selon vos préférences. Le même filtre `starship` s’applique aux deux chaînes FR et EN et reste activé car NSF publie également sur d’autres sujets. Les Shorts présents dans RSS sont inclus s’ils correspondent au filtre.

Exemple : `https://www.youtube.com/@nom` ou `@nom`. L'URL / le pseudo est résolu une fois et seul l'ID de chaîne est conservé. Si YouTube bloque la résolution, utilisez l'ID UC directement. Videz la chaîne pour la désactiver. Aucun compte ni clé API YouTube n'est nécessaire. Les mêmes options sont disponibles à l'installation.

RSS public toutes les 10 minutes ; uniquement les vidéos récentes présentes dans le flux. Pas de détection de langue : FR/EN sont les chaînes que vous choisissez. Pas d'alerte pour l'historique initial ni lors d'un changement de chaîne/filtre. Le suivi est conservé après redémarrage. Une longue interruption peut manquer des vidéos ; les premières peuvent apparaître avant leur diffusion. Ce n'est pas un détecteur fiable de démarrage de direct.

La carte affiche les liens et les vignettes avec `show_youtube: true` (par défaut). La dernière vidéo de la langue choisie est en tête du carrousel : miniature, titre original, date et badge FR/EN. `youtube_carousel_lang: auto` suit la langue de HA (FR si interface française, EN sinon), ou choisissez `fr`, `en`, `both`. Un clic ouvre la vidéo YouTube, jamais le panneau Détails. Le compteur et `carousel_count` incluent les vidéos ; `show_youtube: false` les masque. Un échec YouTube ne bloque ni SpaceX ni l'autre chaîne.

*EN: optional FR/EN channel URL, @handle or UC… ID; title keyword defaults to starship, empty for all uploads. Keyless public RSS every 10 minutes; persistent deduplication, silent initial baseline. FR/EN are user-selected labels, not language detection.*


### Suivi StarBase FR facultatif

`youtube_starbase_fr` : activer le suivi du projet Starship / Starbase (**désactivé par défaut**). Le champ `youtube_channel_fr2` propose `@StarBaseFR` et accepte une autre URL, @pseudo ou ID UC. Résolution uniquement à l'activation ; aucune requête RSS si désactivé. Désactiver conserve l'ID enregistré ; vider le champ désactive aussi son flux.

`youtube_starbase_filter` : **désactivé par défaut**, toutes les publications RSS sont incluses, même sans Starship dans le titre. Activez pour appliquer le filtre commun `youtube_keyword`. Le filtre principal reste appliqué à UFOTINIK et NASASpaceflight.

Capteur distinct `sensor.starship_tracker_youtube_fr_starbase`, classé **FR** dans les événements et le carrousel. Cette source ne remplace pas UFOTINIK. Le carrousel français montre les deux dernières vidéos FR ; `both` inclut aussi EN. Historique persistant indépendant, sans alerte initiale.

*EN: optional second French source @StarBaseFR; enable youtube_starbase_fr, off by default. Separate FR sensor and events, keyword bypassed unless youtube_starbase_filter is enabled.*
