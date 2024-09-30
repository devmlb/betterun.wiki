Fichiers concernés : 
* fichiers dans `mods/`
* `mods.json`

***

Les mods sont des fonctionnalités modulables ajoutées à l'extension à l'aide de fichiers CSS et JS.

### Création des fichiers nécessaires

Il faut commencer par créer un dossier intitulé `nom-du-mod` dans le dossier `mods`. Puis, il faut y ajouter les fichiers CSS et/ou JS nécessaires au fonctionnement du mod. 

> Note 1 : les noms du dossier contenant le mod et ceux des fichiers présents dedans utilisent la notation avec des tirets

> Note 2 : chaque nom de fichier doit être unique  

Chaque fichier requis doit ensuite être [ajouté à la liste correspondant à la clé `chromiumFiles` et/ou `firefoxFiles` dans `mods.json`](#d%C3%A9claration-dun-mod). 

De même, toutes les ressources nécessaires au mod (par exemple des images) doivent être stockées dans `mods/nom-du-mod/`. Elles ne doivent cependant pas être déclarées dans `mods.json`: seul vos fichiers CSS et/ou JS devront y accéder.

### Déclaration d'un mod

Pour que le [service worker](https://github.com/devmlb/itsbetter/wiki/Service-worker) de l'extension détecte le mod et l'ajoute à la liste de ceux disponibles pour l'utilisateur, celui-ci doit être déclaré dans le fichier `mods.json`.  
Un mod se présente sous la forme suivante :

```json 
[
    ...
    {
        "id": "apps-menu",
        "title": "Moderniser le menu des applications",
        "desc": "Apporte une touche de fraicheur au menu donnant accès aux services numériques de l'Université sur l'accueil de l'intranet.",
        "frame": "all",
        "enabled": true,
        "chromiumFiles": ["/mods/apps-menu/apps-menu.css", "/mods/apps-menu/apps-menu.js"],
        "firefoxFiles": ["/mods/apps-menu/apps-menu.css", "/mods/apps-menu/apps-menu.js"],
        "matches": ["https://intraetu.univ-nantes.fr*"],
        "version": "beta",
        "hidden": false,
        "pageId": "intranet",
        "sectionId": "main"
    },
    ...
]
```

- `id` : identifiant **unique** utilisé par le [service worker](https://github.com/devmlb/itsbetter/wiki/Service-worker) de l'extension pour identifier le mod
- `title` : titre du mod affiché dans le popup de l'extension
- `desc` : description du mod affichée dans le popup de l'extension
- `frame` : `main` pour que les fichiers du mod soient injectés dans la frame principale uniquement ou `all` pour qu'ils soient injectés dans toutes les frames (iframes)
- `enabled` : `true` pour que le mod soit activé par défaut quand l'utilisateur installe l'extension ou la met à jour, ou au contraire `false`
- `chromiumFiles` : liste des chemins des fichiers CSS et/ou JS mélangés nécessaires pour faire fonctionner le mod sur les navigateurs basés sur Chromium
- `firefoxFiles` : liste des chemins des fichiers CSS et/ou JS mélangés nécessaires pour faire fonctionner le mod sur Firefox
  
> Note 3 : les fichiers listés pour `chromiumFiles` et `firefoxFiles` peuvent être identiques si les deux types de navigateurs les font fonctionner de la même manière ; certaines fonctionnalités sont propres à chacun d'entre eux, il faudra donc dans ce cas créer un fichier pour les navigateurs basés sur Chromium et un autre pour Firefox

- `matches` : la ou les URL pour laquelle/lesquelles le mod sera appliqué
- `version` : la version du mod affichée dans le popup de l'extension
- `hidden` : `true` pour que le mod soit affiché dans le popup de l'extension, ou au contraire `false`
- `pageId` : l'id de la page dans lequel le mod sera placé dans le popup
- `sectionId` : l'id de la section appartenant à la page dans lequel le mod sera placé dans le popup

### Développement d'un mod

À chaque modification du fichier `mods.json`, il est nécessaire d'actualiser l'extension dans le gestionnaire d'extensions de Chrome avec le bouton `Mettre à jour`.  
En revanche, une actualisation de la page Itslearning suffit pour que les nouvelles modifications apparaissent lors des modifications des fichiers du mod.  

#### Conseils

* Pour comprendre le fonctionnement interne des pages web de l'Université et repérer les classes/ids des éléments à modifier, il est absolument nécessaire de s'aider des outils de développement fournis par le navigateur (`Ctrl+Maj+i`).  
* Les fichiers injectés [ne sont pour l'instant pas prioritaires](https://github.com/devmlb/itsbetter/wiki/Service-worker#injection-des-fichiers) dans l'ordre de chargement des ressources par le navigateur. Il sera donc très souvent nécessaire d'ajouter `!important` dans les règles CSS d'un mod pour remplacer celles de l'Université.
* Lors de l'obtention d'éléments du DOM en JavaScript, il faut garder en tête que ceux-ci [ne se trouvent pas forcément dans la frame](https://github.com/devmlb/itsbetter/wiki/Service-worker#injection-des-fichiers) où est injecté le fichier JS, même si le mod est appliqué pour une URL spécifique. Il peut donc être intéressant d'utiliser des structures adaptées pour éviter les erreurs dans la console, comme par exemple :
``` js
try {
    ...
} catch (e) {
    ...
}
```