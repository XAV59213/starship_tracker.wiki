# Dépannage

**Mise à jour HACS bloquée à 50 % / « The update could not be started: [object Object] »**  
Redémarrez Home Assistant, puis HACS → Starship Tracker → ⋮ → **Retélécharger**, redémarrez encore.

**La carte ne change pas après une mise à jour**  
Videz le cache du navigateur ou de l'application compagnon.

**Le carrousel s'arrête au 6e vol**  
Votre carte a `carousel_count: 10` : passez-le à `25`.

**Compte à rebours vide / TBD**  
SpaceX n'a pas encore publié la date ; elle est aussi lue dans la page mission dès qu'elle y apparaît.

**Textes en anglais**  
Activez la traduction dans les options de l'intégration.

**Logs** : Paramètres → Système → Journaux, filtrez sur `starship_tracker`.
