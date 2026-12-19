# Foot Value Pro

Application web de **value betting** sur le football : repérage des matchs du jour, suivi de bankroll et rapport PDF.

## Fonctionnalités

- Chargement des matchs du jour (clé API saisie dans l'interface)
- Détection et suivi des paris à valeur (« value bets »)
- Gestion de bankroll avec mise de base configurée
- Clôture manuelle de chaque pari : gagné, perdu, remboursé
- Génération de billets de paris
- Rapport PDF (jsPDF)
- Notifications Telegram (bot token + chat ID, bouton « Tester »)
- Export des données en JSON, mode sombre, cache local

## Démarrage

Application 100 % statique : ouvrez `index.html` dans un navigateur.

Puis configurez dans les réglages :

1. Clé API du fournisseur de matchs
2. Bankroll de départ et mise de base
3. Telegram (optionnel)

## Fichiers

- `index.html` : version courante
- `Football.html` : version précédente conservée pour référence

## Avertissement

Les paris sportifs comportent un risque de perte. Cet outil est fourni à titre informatif, sans garantie de gain. Pariez de manière responsable.
