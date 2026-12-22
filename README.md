# POS Converter — Field Tech

Outil web (un seul fichier `index.html`, 100 % local, aucune donnée envoyée) pour techniciens de caisse :
importer une carte (Nova, CSV Popina, JSON Popina, flyer PDF/photo, cahier des charges JDC), la contrôler,
la modifier en masse puis l'exporter pour Popina.

Site : https://cypjdc83.github.io/popina-converter/

## Utilisation
1. **Mode** : « Créer une carte » ou « Modifier un JSON existant ».
2. **Établissement** (mode création) : nom, SIRET/SIREN, TVA intracommunautaire (bouton « Générer »), etc. Sauvegardé dans le navigateur.
3. **Import** : glisser-déposer le fichier.
4. **Contrôle** : pastilles d'alerte cliquables, édition des cellules, actions en masse (TVA, pôles, prix, déplacement).
5. **Export** : JSON Back-Office Popina, CSV Popina, CSV SmartTDE. La barre du bas indique les erreurs restantes.

Raccourcis : `/` rechercher · `Entrée` cellule du dessous · `Maj+Entrée` cellule du dessus · `Ctrl+Z` annuler.

## Développement
Aucune compilation : modifier `index.html` et l'ouvrir dans un navigateur. Les fichiers `*.json` d'export (données clients) sont ignorés par git.

© 2026 cyp. Tous droits réservés (voir `LICENSE`).
