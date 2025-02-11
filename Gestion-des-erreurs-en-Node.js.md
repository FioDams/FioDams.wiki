La gestion et le logging efficaces des erreurs sont cruciaux pour maintenir la stabilité et la fiabilité d'une application web Node.js. Voici une approche complète pour gérer et logger les erreurs :

1. Utilisation d'un logger robuste

Winston est une bibliothèque de logging populaire et flexible pour Node.js.

Installation :

```bash
npm install winston
```

Configuration de base :

**File: /path/to/your/project/config/logger.js**
```javascript
const winston = require('winston');
const path = require('path');

const logger = winston.createLogger({
  level: 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.json()
  ),
  transports: [
    new winston.transports.File({ filename: path.join(__dirname, '../logs/error.log'), level: 'error' }),
    new winston.transports.File({ filename: path.join(__dirname, '../logs/combined.log') }),
  ],
});

if (process.env.NODE_ENV !== 'production') {
  logger.add(new winston.transports.Console({
    format: winston.format.simple(),
  }));
}

module.exports = logger;
```

2. Middleware de gestion des erreurs Express

Créez un middleware pour capturer et logger les erreurs :

**File: /path/to/your/project/middleware/errorHandler.js**
```javascript
const logger = require('../config/logger');

function errorHandler(err, req, res, next) {
  // Log l'erreur
  logger.error({
    message: err.message,
    stack: err.stack,
    method: req.method,
    path: req.path,
    body: req.body,
    query: req.query,
    headers: req.headers,
  });

  // Déterminer le statut HTTP
  const statusCode = err.statusCode || 500;

  // Envoyer une réponse au client
  res.status(statusCode).json({
    status: 'error',
    message: process.env.NODE_ENV === 'production' ? 'Une erreur est survenue' : err.message,
  });
}

module.exports = errorHandler;
```

3. Classe d'erreur personnalisée

Créez une classe d'erreur personnalisée pour une meilleure gestion :

**File: /path/to/your/project/utils/AppError.js**
```javascript
class AppError extends Error {
  constructor(message, statusCode) {
    super(message);
    this.statusCode = statusCode;
    this.status = `${statusCode}`.startsWith('4') ? 'fail' : 'error';
    this.isOperational = true;

    Error.captureStackTrace(this, this.constructor);
  }
}

module.exports = AppError;
```

4. Gestion des erreurs asynchrones

Utilisez un wrapper pour gérer les erreurs dans les fonctions asynchrones :

**File: /path/to/your/project/utils/catchAsync.js**
```javascript
module.exports = fn => {
  return (req, res, next) => {
    fn(req, res, next).catch(next);
  };
};
```

5. Intégration dans l'application Express

**File: /path/to/your/project/app.js**
```javascript
const express = require('express');
const errorHandler = require('./middleware/errorHandler');
const AppError = require('./utils/AppError');
const logger = require('./config/logger');

const app = express();

// ... autres middlewares et routes

// Gestion des routes non trouvées
app.all('*', (req, res, next) => {
  next(new AppError(`Can't find ${req.originalUrl} on this server!`, 404));
});

// Middleware de gestion des erreurs
app.use(errorHandler);

// Gestion des erreurs non capturées
process.on('uncaughtException', (error) => {
  logger.error('UNCAUGHT EXCEPTION! 💥 Shutting down...');
  logger.error(error.name, error.message);
  process.exit(1);
});

process.on('unhandledRejection', (error) => {
  logger.error('UNHANDLED REJECTION! 💥 Shutting down...');
  logger.error(error.name, error.message);
  server.close(() => {
    process.exit(1);
  });
});

module.exports = app;
```

6. Utilisation dans les routes

**File: /path/to/your/project/routes/userRoutes.js**
```javascript
const express = require('express');
const catchAsync = require('../utils/catchAsync');
const AppError = require('../utils/AppError');
const router = express.Router();

router.get('/users', catchAsync(async (req, res) => {
  // ... logique pour obtenir les utilisateurs
  if (!users) {
    throw new AppError('Aucun utilisateur trouvé', 404);
  }
  res.json(users);
}));

module.exports = router;
```

7. Logging structuré

Pour un logging plus structuré, vous pouvez utiliser des niveaux de log et des métadonnées :

```javascript
logger.info('Opération réussie', { userId: user.id, action: 'login' });
logger.warn('Tentative d'accès non autorisé', { ip: req.ip, endpoint: req.originalUrl });
logger.error('Erreur de base de données', { error: err, query: queryString });
```

8. Rotation des logs

Pour gérer la taille des fichiers de log, utilisez `winston-daily-rotate-file` :

```bash
npm install winston-daily-rotate-file
```

Mettez à jour votre configuration de logger :

**File: /path/to/your/project/config/logger.js**
```javascript
const winston = require('winston');
require('winston-daily-rotate-file');

const transport = new winston.transports.DailyRotateFile({
  filename: 'logs/application-%DATE%.log',
  datePattern: 'YYYY-MM-DD',
  zippedArchive: true,
  maxSize: '20m',
  maxFiles: '14d'
});

const logger = winston.createLogger({
  // ... autres configurations
  transports: [transport]
});

// ... reste de la configuration
```

9. Monitoring des erreurs

Pour un monitoring plus avancé, envisagez d'utiliser des services comme Sentry ou New Relic, qui peuvent être intégrés à votre application Node.js pour un suivi en temps réel des erreurs et des performances.

Cette approche fournit une gestion et un logging robustes des erreurs pour votre application web Node.js. Elle permet de :

- Capturer et logger de manière cohérente les erreurs.
- Fournir des réponses appropriées aux clients.
- Différencier les erreurs opérationnelles des erreurs de programmation.
- Faciliter le débogage grâce à des logs détaillés et structurés.
- Gérer efficacement les erreurs asynchrones.
- Assurer la stabilité de l'application en gérant les exceptions non capturées.

N'oubliez pas d'ajuster cette configuration en fonction des besoins spécifiques de votre projet et de votre environnement de production.