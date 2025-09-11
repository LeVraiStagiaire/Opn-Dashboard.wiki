# Fichiers de configuration

Les fichiers de configurations se trouvent dans le dossier `config` à la racine de l'application

## `layout.json`

Le fichier `layout.json` permet de définir la disposition du tableau de bord, les conteneurs et les widgets qui y sont associés. Il permet également de configurer les widgets en leur donnant des paramètres (props)

### Exemple de configuration

```json
{
    "containers": [
        {
            "id": "container-1",
            "active": true
        },
        {
            "id": "container-2",
            "active": false
        }
    ],
    "widgets": [
        {
            "id": "widget-1",
            "container": "container-1",
            "type": "clock",
            "size": "1-1",
            "props": {
                // Props à passer au widget
            }
        },
        {
            "id": "widget-2",
            "container": "container-1",
            "type": "weather",
            "size": "1-2",
            "props": {
                // Props à passer au widget
            }
        }
    ]
}
```

### Explication

#### `containers`

Il permet de définir les conteneurs en leur donnant un identifiant et en définissant s'il est actif ou non

> [!WARNING]
> Vous ne devez définir qu'un conteneur actif !

#### `widgets`

Il permet de définir les widgets à disposer dans les conteneurs. Les paramètres de base sont : 
- `id`: identifiant du widget
- `container`: conteneur dans lequel le widget va être rendu
- `type`: le type de widget
- `size`: la taille du widget (1-1 pour une case, 1-2 pour deux cases horizontal et une case verticale, full pour prendre tout l'espace du conteneur)
- `props`: les paramètres à passer au widget

> [!NOTE]
> Les paramètres à passer au widget sont indiqués dans la documentation de ce dernier.

## `settings.json`

Le fichier `settings.json` est le fichier comprenant toute la configuration de l'application.

### Exemple de configuration

```json
{
    "title": "My App"
}
```

### Explication

#### `title`

Il s'agit du titre de l'application, qui s'affichera en haut de l'écran et dans le titre de la fenêtre/l'onglet

