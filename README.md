# INSP 2027 — plateforme de révision d'Anton

Application web statique (un seul fichier `index.html`, aucune installation) pour réviser chaque jour les cartes Anki du concours externe de l'INSP, sur le modèle de la plateforme CFA.

## Fonctions
- **Drill du jour** : file de cartes pondérée par les coefficients des 5 épreuves, cartes à revoir (boîtes de Leitner : 1, 2, 4, 8, 16, 32, 64 jours) puis nouvelles cartes ; objectif quotidien réglable.
- Notation en 3 niveaux (À revoir / Hésité / Su), raccourcis clavier `Espace`, `1`, `2`, `3`, `←`, `→`, `E`, `F`, annulation de la dernière note.
- **Série (streak)**, calendrier de révision jusqu'aux écrits (15-19 mars 2027), taux de réussite, couverture, diagnostic par épreuve sur 14 jours, bouton « points faibles ».
- **Cartes** : recherche, ajout, modification (recto, verso, mnémo, image, épreuve, sous-thème, transition), suppression, import d'un export Anki ou d'un JSON, export de sauvegarde.
- **Mes notes** : saisie de chaque copie corrigée (épreuve, date, sujet, note /20, moyenne de la promo, meilleure note, rang, points faibles relevés, commentaire). L'onglet calcule la moyenne par épreuve et la moyenne pondérée par les coefficients, l'écart à la promo et à la moyenne des candidats du concours, la tendance, l'évolution dans le temps, les points faibles récurrents et des priorités de révision croisées avec la réussite aux cartes. Option : adapter la file du jour aux épreuves où les notes sont sous la moyenne.
- Moyennes des candidats utilisées (concours externe, sur 20) : 2026 : question contemporaine 8,08 · économie 8,50 · droit public 7,49 · QRC 8,82 · cas pratique 9,16 (rapport du président des jurys INSP 2026). 2025 (source secondaire RoomSpace) : 9,36 · 8,11 · 6,90 · 8,65 · 8,97. L'INSP ne publie ni barre d'admissibilité ni moyenne des admissibles : la comparaison porte sur la moyenne de tous les candidats, pas sur le seuil.
- Thèmes = les 5 épreuves écrites : 1 Question contemporaine · 2 Économie · 3 Droit public · 4 QRC (finances publiques, questions sociales, européennes, internationales) · 5 Transitions écologique/numérique.
- 930 cartes déjà chargées (doublons inversés supprimés, artefacts de copie `[cite: …]` nettoyés).

## Mise en ligne avec GitHub Pages
1. Créer un dépôt GitHub (ex. `insp-revision`), y déposer `index.html` et `cards.json`.
2. Settings → Pages → Deploy from a branch → `main` / root.
3. Ouvrir `https://<compte>.github.io/insp-revision/`.

Sans réglage supplémentaire, la progression reste dans le navigateur de l'appareil.

## Synchronisation entre appareils (facultatif)
Onglet **Réglages & sync** : compte, dépôt, branche et jeton GitHub à granularité fine limité à ce dépôt (permission « Contents : Read and write »). L'appli lit et écrit `progress.json` et `cards.json` dans le dépôt. Le jeton n'est stocké que dans le navigateur. Sinon : *Exporter → Sauvegarde complète* puis *Importer* sur l'autre appareil.

## Date du concours
INSP, concours externe 2027 (calendrier prévisionnel) : écrits d'admissibilité la semaine du 15 mars 2027, résultats d'admissibilité le 29 avril, oraux de mai à mi-juillet, résultats d'admission le 16 juillet. La date est modifiable dans les réglages.
