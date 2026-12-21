# Duel INSP

Quiz à deux joueurs sur les questions du concours externe de l'INSP (écrits de mars 2027).
Cinq questions, un adversaire (un inconnu ou un ami), 20 secondes par question en mode Standard, 30 en mode Avancé.
Chaque bonne réponse vaut 100 points, plus jusqu'à 100 points de bonus de rapidité.

## Jouer
- **Jouer contre un ami** : on obtient un lien (et un code) à envoyer. L'adversaire l'ouvre, choisit un pseudo et le duel démarre. Il faut garder la page ouverte tant que l'adversaire n'est pas arrivé.
- **Jouer contre un inconnu** : l'appli met en relation deux personnes qui cherchent en même temps le même thème et le même niveau.
- **S'entraîner seul** : cinq questions sans adversaire.
- Thèmes : toutes les épreuves, question contemporaine, économie, droit public, finances publiques, questions sociales, européennes, internationales, transitions.
- Les statistiques (parties, victoires, réussite par thème) restent sur l'appareil.

## Fonctionnement
- Page statique (`index.html`, aucune installation), hébergée par GitHub Pages.
- Les parties passent de navigateur à navigateur (WebRTC, bibliothèque PeerJS intégrée dans la page). Un serveur public de mise en relation PeerJS sert seulement à établir la connexion. Aucun serveur de jeu, aucune donnée enregistrée.
- Si la connexion directe échoue (réseau d'entreprise ou d'école très restrictif), l'appli propose de réessayer. Un relais public (TURN) est configuré en secours, sans garantie de disponibilité.
- 480 questions à choix multiples tirées des cartes de révision. Les mauvaises réponses sont des réponses d'autres cartes du même thème.

## Version précédente
L'ancienne plateforme de révision par cartes (calendrier, streak, onglet de notes) reste disponible dans l'historique Git, sous le tag `v1-revision`.
