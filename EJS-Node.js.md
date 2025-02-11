EJS (Embedded JavaScript) est un moteur de template simple et puissant pour Node.js. Il permet d'intégrer du JavaScript directement dans le HTML, offrant ainsi une grande flexibilité pour générer du contenu dynamique côté serveur. Voici une présentation détaillée d'EJS :

1. Caractéristiques principales

- Syntaxe simple : Utilise des balises spéciales pour insérer du JavaScript dans le HTML.
- Performance : EJS est rapide et léger.
- Facile à apprendre : Si vous connaissez HTML et JavaScript, EJS est très intuitif.
- Pas de nouvelle syntaxe à apprendre : Utilise du JavaScript standard.
- Fonctionne côté serveur avec Node.js.

2. Installation

Pour utiliser EJS dans un projet Node.js :

```bash
npm install ejs
```

3. Configuration avec Express

**File: /path/to/your/project/app.js**
```javascript
const express = require('express');
const app = express();

app.set('view engine', 'ejs');
app.set('views', './views');
```

4. Syntaxe de base

EJS utilise plusieurs types de balises :

- `<% %>` : Pour du code JavaScript qui ne produit pas de sortie
- `<%= %>` : Pour insérer des valeurs échappées dans le HTML
- `<%- %>` : Pour insérer des valeurs non échappées (utile pour le HTML brut)
- `<%# %>` : Pour les commentaires (non exécutés, non affichés)

5. Exemple d'utilisation

**File: /path/to/your/project/views/index.ejs**
```html
<!DOCTYPE html>
<html>
<head>
    <title><%= title %></title>
</head>
<body>
    <h1><%= heading %></h1>
    <ul>
        <% for(let i=0; i<items.length; i++) { %>
            <li><%= items[i] %></li>
        <% } %>
    </ul>
</body>
</html>
```

**File: /path/to/your/project/routes/index.js**
```javascript
const express = require('express');
const router = express.Router();

router.get('/', (req, res) => {
    res.render('index', {
        title: 'Ma page EJS',
        heading: 'Bienvenue sur EJS',
        items: ['Item 1', 'Item 2', 'Item 3']
    });
});

module.exports = router;
```

6. Inclusions et partials

EJS permet d'inclure d'autres fichiers EJS, ce qui est utile pour réutiliser des éléments comme les en-têtes et les pieds de page :

**File: /path/to/your/project/views/partials/header.ejs**
```html
<header>
    <h1>Mon site web</h1>
    <nav>
        <a href="/">Accueil</a>
        <a href="/about">À propos</a>
    </nav>
</header>
```

**File: /path/to/your/project/views/index.ejs**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Ma page</title>
</head>
<body>
    <%- include('partials/header') %>
    <main>
        <h2>Contenu principal</h2>
        <!-- ... -->
    </main>
</body>
</html>
```

7. Avantages d'EJS

- Facilité d'utilisation : Pas besoin d'apprendre une nouvelle syntaxe de template.
- Flexibilité : Vous pouvez utiliser toute la puissance de JavaScript dans vos templates.
- Performance : EJS est conçu pour être rapide et efficace.
- Intégration facile : S'intègre bien avec Express et d'autres frameworks Node.js.
- Débogage facile : Les erreurs dans les templates EJS sont faciles à localiser et à corriger.

8. Considérations

- Séparation des préoccupations : Avec EJS, il faut faire attention à ne pas trop mélanger la logique et la présentation.
- Sécurité : Assurez-vous d'échapper correctement les données dynamiques pour éviter les failles XSS.

En résumé, EJS est un excellent choix pour les développeurs qui veulent un moteur de template simple, flexible et puissant pour Node.js. Il est particulièrement apprécié pour sa courbe d'apprentissage douce et sa capacité à utiliser directement JavaScript dans les templates.