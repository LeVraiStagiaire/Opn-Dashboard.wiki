# Guide pour les utilisateurs

## Installation
1. Télécharger le projet depuis GitHub.
2. Dézipper et ouvrir `index.html` dans votre navigateur.
3. Optionnel : utiliser un serveur local (ex: `Live Server` dans VSCode).

## Configuration du tableau de bord
Pour organiser votre tableau de bord, vous devez créer un dossier `config` à la racine du site et y créer les deux fichiers suivants :
- `settings.json` pour y stocker les paramètres du tableau de bord
- `layout.json` pour y indiquer les widgets à placer

Pour plus d'informations sur la configuration, rendez-vous sur la page [Fichiers de configuration](https://github.com/LeVraiStagiaire/Opn-Dashboard/wiki/Fichiers-de-configuration)

## Widgets intégrés
- **Horloge** : Affiche l’heure locale sous forme digitale ou analogique
- **Météo** : Affiche la température et la météo actuelle
- **Calendrier** : Affiche la date et les prochains événements
- **Autres** : widgets divers fournis dans `/widgets`

## FAQ / Dépannage
- **Le tableau de bord ne s’affiche pas correctement** : vérifier que JavaScript est activé.
- **Problème avec certains navigateurs** : Opn Dashboard est testé sur Chrome et Firefox principalement.
- **Widget qui ne fonctionne pas** : vérifier la console pour les erreurs JavaScript.
