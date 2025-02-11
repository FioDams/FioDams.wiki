L'intégration d'une architecture MVC (Modèle-Vue-Contrôleur) dans un projet Node.js est une excellente façon d'organiser votre code de manière structurée et maintenable. Voici comment vous pouvez mettre en place une architecture MVC dans un projet Node.js, en utilisant Express.js comme framework web :

1. Structure de dossiers

Commencez par créer une structure de dossiers qui reflète l'architecture MVC :

```
project-root/
│
├── models/
├── views/
├── controllers/
├── routes/
├── public/
├── config/
├── app.js
└── package.json
```

2. Installation des dépendances

Installez les dépendances nécessaires :

```bash
npm init -y
npm install express ejs mongoose
```

Ici, nous utilisons EJS comme moteur de template pour les vues et Mongoose pour interagir avec une base de données MongoDB.

3. Configuration de l'application

**File: /path/to/your/project/app.js**
```javascript
const express = require('express');
const path = require('path');
const mongoose = require('mongoose');

const app = express();

// Configuration de la base de données
mongoose.connect('mongodb://localhost/your_database', { useNewUrlParser: true, useUnifiedTopology: true });

// Configuration du moteur de vue
app.set('view engine', 'ejs');
app.set('views', path.join(__dirname, 'views'));

// Middleware pour parser le corps des requêtes
app.use(express.urlencoded({ extended: true }));
app.use(express.json());

// Servir les fichiers statiques
app.use(express.static(path.join(__dirname, 'public')));

// Routes
const userRoutes = require('./routes/userRoutes');
app.use('/users', userRoutes);

// Démarrage du serveur
const PORT = process.env.PORT || 3000;
app.listen(PORT, () => console.log(`Serveur démarré sur le port ${PORT}`));
```

4. Création du modèle

**File: /path/to/your/project/models/User.js**
```javascript
const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
  name: String,
  email: String,
  age: Number
});

module.exports = mongoose.model('User', userSchema);
```

5. Création du contrôleur

**File: /path/to/your/project/controllers/userController.js**
```javascript
const User = require('../models/User');

exports.getAllUsers = async (req, res) => {
  try {
    const users = await User.find();
    res.render('users/index', { users });
  } catch (error) {
    res.status(500).send(error.message);
  }
};

exports.createUser = async (req, res) => {
  try {
    const newUser = new User(req.body);
    await newUser.save();
    res.redirect('/users');
  } catch (error) {
    res.status(400).send(error.message);
  }
};

// Ajoutez d'autres méthodes du contrôleur selon vos besoins
```

6. Création des routes

**File: /path/to/your/project/routes/userRoutes.js**
```javascript
const express = require('express');
const router = express.Router();
const userController = require('../controllers/userController');

router.get('/', userController.getAllUsers);
router.post('/', userController.createUser);

// Ajoutez d'autres routes selon vos besoins

module.exports = router;
```

7. Création des vues

**File: /path/to/your/project/views/users/index.ejs**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Liste des utilisateurs</title>
</head>
<body>
    <h1>Liste des utilisateurs</h1>
    <ul>
        <% users.forEach(user => { %>
            <li><%= user.name %> - <%= user.email %></li>
        <% }); %>
    </ul>
</body>
</html>
```

8. Ajout d'un formulaire pour créer un utilisateur

**File: /path/to/your/project/views/users/index.ejs**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Liste des utilisateurs</title>
</head>
<body>
    <h1>Liste des utilisateurs</h1>
    <ul>
        <% users.forEach(user => { %>
            <li><%= user.name %> - <%= user.email %></li>
        <% }); %>
    </ul>

    <h2>Ajouter un utilisateur</h2>
    <form action="/users" method="POST">
        <input type="text" name="name" placeholder="Nom" required>
        <input type="email" name="email" placeholder="Email" required>
        <input type="number" name="age" placeholder="Âge" required>
        <button type="submit">Ajouter</button>
    </form>
</body>
</html>
```

Cette structure de base met en place une architecture MVC dans votre projet Node.js :

- Les Modèles (dans le dossier `models/`) définissent la structure des données et interagissent avec la base de données.
- Les Vues (dans le dossier `views/`) gèrent l'affichage des données.
- Les Contrôleurs (dans le dossier `controllers/`) contiennent la logique de l'application et font le lien entre les Modèles et les Vues.
- Les Routes (dans le dossier `routes/`) définissent les points d'entrée de l'application et dirigent les requêtes vers les contrôleurs appropriés.

Cette architecture permet une séparation claire des responsabilités, facilitant ainsi la maintenance et l'évolution de votre application. Vous pouvez étendre cette structure de base en ajoutant plus de modèles, vues et contrôleurs selon les besoins de votre application.
