# Présentathèque

Site statique (GitHub Pages) pour regarder et présenter mes présentations créées avec Claude, sans compte.

- `index.html` : la bibliothèque, générée depuis `decks.json`.
- `player.html?deck=<id>` : lecture d'une présentation (← → pour naviguer, F plein écran, P mode présentateur).
- `player.html?deck=<id>&view=presenter` : mode présentateur (slide actuelle, suivante, notes, chrono). Le bouton « Ouvrir l'écran public » ouvre une fenêtre sans notes à mettre sur le projecteur ; les deux fenêtres restent synchronisées.

## Ajouter une présentation

1. Créer `decks/<id>/` avec les fichiers de la présentation Claude : `deck.json`, `deck.css`, `slides/*.html`.
2. Mettre les images et vidéos dans `decks/<id>/media/`.
3. Ajouter une entrée dans `decks.json` (titre, catégorie, couleurs, et `blobs` qui associe chaque identifiant `/_blob/…` à son fichier dans `media/`).
