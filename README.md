# Suivi de tâches quotidien

Une petite application web pour suivre ses tâches du jour, cocher au fur et à mesure, et voir sa progression en temps réel — pensée pour un usage mobile rapide, sans compte ni serveur.

## Aperçu

- Ajoute tes tâches du jour en quelques secondes
- Coche-les au fur et à mesure qu'elles sont terminées
- Suis ta progression avec une barre de pourcentage et un indicateur style terminal 
- Une nouvelle liste vide se crée automatiquement chaque jour
- Fonctionne hors ligne : aucune donnée n'est envoyée sur un serveur

## Technologies

- HTML5
- CSS3
- JavaScript (aucune librairie, aucune dépendance)
- `localStorage` pour la sauvegarde locale

## Utilisation

1. Ouvre `tasks.html` dans un navigateur (ou visite le lien GitHub Pages ci-dessous)
2. Ajoute une tâche dans le champ prévu et appuie sur **+** ou Entrée
3. Coche les tâches accomplies au fil de la journée
4. Ta progression et tes tâches sont sauvegardées automatiquement sur l'appareil

Aucune installation, aucune inscription requise .

## Démo en ligne

_À ajouter une fois GitHub Pages activé :_ `https://BouBoule69.github.io/daily-tasks/`

## Fonctionnement des données

Les tâches sont stockées localement dans le navigateur (`localStorage`), sous une clé différente pour chaque jour. Cela veut dire :

- Rien n'est envoyé ni stocké en ligne
- Les données restent propres à l'appareil et au navigateur utilisés
- L'historique des jours précédents n'est pas supprimé, mais n'est pas encore consultable dans l'interface

## Améliorations prévues

-  Version PWA (installable sur écran d'accueil Android, fonctionnement garanti hors ligne dès le premier chargement)
-  Historique des jours précédents
-  Thème visuel personnalisable

## Auteur

Projet réalisé par Haimanjary Andriamasimanana, étudiant en informatique (Université de Moncton).
