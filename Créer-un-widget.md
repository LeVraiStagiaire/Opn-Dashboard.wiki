# Guide pour les développeurs

## Structure du projet
- `/widgets` → widgets individuels
- `/index.html` → page principale
- `/script.js` → script principal
- `/style.css` → styles principaux

## Structure d'un widget
- `/widgets/<nom-widget>` → dossier du widget
- `/widgets/<nom-widget>/main.js` → script principal du widget
- `/widgets/<nom-widget>/style.css` → styles du widget

## Contribution
- Lire attentivement le [CONTRIBUTING.md](https://github.com/LeVraiStagiaire/Opn-Dashboard/blob/main/CONTRIBUTING.md)
- Créer des widgets modulaires dans `/widgets`
- Suivre les conventions de code : JS pur, indentation 2 espaces, fichiers nommés en minuscules

## Templates de PR et Issues
- Utiliser les templates pour :
  - Rapport de bug
  - Proposition de fonctionnalité
  - Soumission de widget

## Sécurité
- Ne jamais inclure de secrets dans le code
- Respecter les bonnes pratiques côté client (XSS, validation)

## Exemples de widget
```js
// widgets/example-widget/main.js
export const __initialize__ = (widgetElem, props) {
    // Code de rendu du widget
    widgetElem.appendChild(votreWidget);
}
