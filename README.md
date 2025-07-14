# Mini Application Express.js - Gestion des Clients

Une application web complète pour la gestion des clients avec une API REST et une interface utilisateur moderne.

## 🚀 Fonctionnalités

- **API REST complète** : CRUD complet pour la gestion des clients
- **Interface web intuitive** : Pages HTML responsives avec JavaScript
- **Base de données PostgreSQL** : Stockage persistant et sécurisé
- **Validation des données** : Contrôles côté serveur et client
- **Gestion d'erreurs** : Messages d'erreur appropriés et codes HTTP standards

## 📁 Structure du projet

```
.
├── server.js                # Serveur Express principal
├── package.json             # Dépendances et scripts
├── .env                     # Variables d'environnement (exemple)
├── README.md                # Documentation
└── public/
    ├── index.html           # Page d'accueil
    ├── clients.html         # Page de gestion des clients
    ├── about.html           # Page à propos
    └── style.css            # Styles CSS
```

## 🛠️ Installation

### Prérequis

- `Node.js`
- `PostgreSQL`
- `npm`

### Étapes d'installation

1. **Cloner le projet**
   ```bash
   git clone https://github.com/bayerane/miniAppExpressJsPostgres.git
   cd miniAppExpressJsPostgres
   ```

2. **Installer les dépendances**
   ```bash
   npm install
   ```

3. **Configurer la base de données**
   - Créer une base de données PostgreSQL nommée `clients_db`

4. **Configurer les variables d'environnement**
   ```env
   DB_HOST=localhost
   DB_PORT=5432
   DB_NAME=clients_db
   DB_USER=postgres
   DB_PASSWORD=your_password_here
   PORT=3000
   ```

5. **Démarrer l'application**
   ```bash
   npm start
   ```

   Pour le développement avec rechargement automatique :
   ```bash
   npm run dev
   ```

## 🌐 Utilisation

### Interface Web

L'application est accessible via votre navigateur :

- **Page d'accueil** : http://localhost:3000/
- **Gestion des clients** : http://localhost:3000/clients
- **À propos** : http://localhost:3000/about

### API REST

L'API est disponible à l'adresse `http://localhost:3000/api/clients`

## 📊 Endpoints API

### GET /api/clients
Récupère la liste de tous les clients.

**Réponse :**
```json
[
  {
    "id": 1,
    "name": "Jean Dupont",
    "email": "jean.dupont@email.com",
    "phone": "+33123456789",
    "created_at": "2024-01-15T10:30:00.000Z"
  }
]
```

### GET /api/clients/:id
Récupère un client spécifique par son ID.

**Réponse :**
```json
{
  "id": 1,
  "name": "Jean Dupont",
  "email": "jean.dupont@email.com",
  "phone": "+33123456789",
  "created_at": "2024-01-15T10:30:00.000Z"
}
```

### POST /api/clients
Ajoute un nouveau client.

**Body requis :**
```json
{
  "name": "Marie Martin",
  "email": "marie.martin@email.com",
  "phone": "+33987654321"
}
```

**Réponse :**
```json
{
  "id": 2,
  "name": "Marie Martin",
  "email": "marie.martin@email.com",
  "phone": "+33987654321",
  "created_at": "2024-01-15T11:00:00.000Z"
}
```

### PUT /api/clients/:id
Met à jour un client existant.

**Body requis :**
```json
{
  "name": "Marie Martin-Durand",
  "email": "marie.durand@email.com",
  "phone": "+33987654321"
}
```

### DELETE /api/clients/:id
Supprime un client.

**Réponse :**
```json
{
  "message": "Client supprimé avec succès",
  "client": {
    "id": 1,
    "name": "Jean Dupont",
    "email": "jean.dupont@email.com",
    "phone": "+33123456789",
    "created_at": "2024-01-15T10:30:00.000Z"
  }
}
```

## 🧪 Tests avec curl

### Récupérer tous les clients
```bash
curl http://localhost:3000/api/clients
```

### Récupérer un client spécifique
```bash
curl http://localhost:3000/api/clients/1
```

### Ajouter un nouveau client
```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"name":"Jean Dupont","email":"jean.dupont@email.com","phone":"+33123456789"}' \
  http://localhost:3000/api/clients
```

### Mettre à jour un client
```bash
curl -X PUT \
  -H "Content-Type: application/json" \
  -d '{"name":"Jean Dupont-Martin","email":"jean.dupont@email.com","phone":"+33123456789"}' \
  http://localhost:3000/api/clients/1
```

### Supprimer un client
```bash
curl -X DELETE http://localhost:3000/api/clients/1
```

## ⚠️ Gestion des erreurs

L'API retourne des codes d'erreur HTTP appropriés :

- **400 Bad Request** : Données manquantes ou invalides
- **404 Not Found** : Ressource non trouvée
- **409 Conflict** : Email déjà existant
- **500 Internal Server Error** : Erreur serveur

### Exemples d'erreurs

**Données manquantes :**
```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"name":"Jean Dupont"}' \
  http://localhost:3000/api/clients
```

**Réponse :**
```json
{
  "error": "Les champs name et email sont obligatoires"
}
```

**Client inexistant :**
```bash
curl -X DELETE http://localhost:3000/api/clients/999
```

**Réponse :**
```json
{
  "error": "Client non trouvé"
}
```

## 🗄️ Base de données

### Structure de la table clients

```sql
CREATE TABLE clients (
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  email VARCHAR(255) NOT NULL UNIQUE,
  phone VARCHAR(20),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Contraintes

- **name** : Obligatoire
- **email** : Obligatoire et unique
- **phone** : Optionnel
- **id** : Généré automatiquement
- **created_at** : Généré automatiquement

## 🔧 Scripts disponibles

```bash
# Démarrer l'application
npm start

# Développement avec rechargement automatique
npm run dev
```

## 🛡️ Sécurité

- Validation des données côté serveur
- Requêtes préparées pour éviter les injections SQL
- Gestion appropriée des erreurs
- Headers de sécurité Express

## 📝 License

Ce projet est sous licence MIT.

## 🤝 Contribution

Les contributions sont les bienvenues ! N'hésitez pas à ouvrir une issue ou à proposer une pull request.

## 📞 Support

Pour toute question ou problème, veuillez consulter la documentation ou ouvrir une issue.

---

**Note** : Cette application a été développée comme un challenge de développement en 72h maximum. Elle démontre les principes fondamentaux du développement d'`API REST` avec` Node.js` et `Express.js`.