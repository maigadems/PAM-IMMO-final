# 🏗️ ARCHITECTURE TECHNIQUE - PAM IMMO SERVICES

**Projet réalisé par :** POWER DIGITALISATION
**Client :** PAM IMMO SERVICES
**Date :** Février 2025

---

## 📋 TABLE DES MATIÈRES

1. [Vue d'ensemble](#vue-densemble)
2. [Architecture technique](#architecture-technique)
3. [Stack technologique](#stack-technologique)
4. [Modèle de données](#modèle-de-données)
5. [Structure du backend](#structure-du-backend)
6. [API Endpoints](#api-endpoints)
7. [Intégration Frontend-Backend](#intégration-frontend-backend)
8. [Sécurité](#sécurité)
9. [Déploiement](#déploiement)

---

## 🎯 VUE D'ENSEMBLE

### Objectifs du projet

- ✅ Créer une API métier centralisée et réutilisable
- ✅ Connecter le frontend existant à l'API
- ✅ Préparer le système pour une future application mobile
- ✅ Solution prête pour déploiement sur Hostinger
- ✅ Respecter le cahier des charges et le modèle métier

### Architecture générale

```
┌─────────────────────────────────────────────────────────┐
│                    CLIENTS                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │   Web App    │  │  Mobile App  │  │  Admin Panel │  │
│  │  (React)     │  │  (Future)    │  │   (React)    │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└────────────┬────────────────┬────────────────┬──────────┘
             │                │                │
             └────────────────┼────────────────┘
                              │
                    ┌─────────▼─────────┐
                    │    API REST       │
                    │   (NestJS)        │
                    │  Port: 3001       │
                    └─────────┬─────────┘
                              │
                    ┌─────────▼─────────┐
                    │   PostgreSQL      │
                    │   (Supabase)      │
                    └───────────────────┘
```

---

## 🛠️ STACK TECHNOLOGIQUE

### Frontend 
- **Framework :** React 19
- **Build Tool :** Create React App + CRACO
- **UI Library :** shadcn/ui + Radix UI
- **Styling :** Tailwind CSS
- **Routing :** React Router DOM v7
- **HTTP Client :** Axios
- **Form Handling :** React Hook Form + Zod
- **State Management :** React Hooks (local state)

### Backend
- **Framework :** NestJS (Node.js)
- **Language :** TypeScript
- **ORM :** TypeORM
- **Authentication :** JWT (Passport.js)
- **Validation :** class-validator + class-transformer
- **Documentation :** Swagger/OpenAPI
- **Testing :** Jest

### Base de données
- **SGBD :** PostgreSQL
- **Hosting :** PostgreSQL direct (ou Supabase)
- **Migrations :** TypeORM migrations

### Déploiement
- **Frontend :** Hostinger (Static files ou Node.js app)
- **Backend :** Hostinger (Node.js application)
- **Process Manager :** PM2
- **Reverse Proxy :** Nginx (fourni par Hostinger)

---

## 📊 MODÈLE DE DONNÉES

### Entités principales

#### 1. Utilisateur
```typescript
{
  id: UUID
  nom: string
  prenom: string
  email: string (unique)
  telephone: string
  motDePasse: string (hashed)
  role: ADMIN | AGENT
  actif: boolean
  dateCreation: timestamp
  dateModification: timestamp
}
```

#### 2. BienImmobilier
```typescript
{
  id: UUID
  titre: string
  description: text
  descriptionDetaille: text
  typeBien: TERRAIN | VILLA | APPARTEMENT | IMMEUBLE
  usage: HABITATION | INVESTISSEMENT | COMMERCIAL | MIXTE
  surface: number (m²)
  prix: number
  devise: string (XOF, EUR, USD)
  prixSurDemande: boolean
  statut: DISPONIBLE | RESERVE | VENDU | EN_COURS
  actif: boolean
  datePublication: timestamp
  referenceBien: string (unique)

  // Caractéristiques
  chambres: number (nullable)
  sallesDeBain: number (nullable)
  parking: number (nullable)
  garage: number (nullable)
  etage: number (nullable)
  anneConstruction: number (nullable)

  // Équipements (boolean)
  ascenseur: boolean
  climatisation: boolean
  jardin: boolean
  piscine: boolean
  groupeElectrogene: boolean
  videoSurveillance: boolean
  titreFoncier: boolean
  routeGoudronnee: boolean

  // Relations
  idLocalisation: UUID (FK)
  idAgentResponsable: UUID (FK)

  dateCreation: timestamp
  dateModification: timestamp
}
```

#### 3. Localisation
```typescript
{
  id: UUID
  pays: string
  ville: string
  zone: string
  adresseComplete: text
  latitude: number (nullable)
  longitude: number (nullable)
  dateCreation: timestamp
}
```

#### 4. ImageBien
```typescript
{
  id: UUID
  idBien: UUID (FK)
  urlImage: string
  ordreAffichage: number
  estPrincipale: boolean
  dateAjout: timestamp
}
```

#### 5. ServiceImmobilier
```typescript
{
  id: UUID
  nomService: string
  description: text
  icone: string (nullable)
  actif: boolean
  ordreAffichage: number
  dateCreation: timestamp
  dateModification: timestamp
}
```

#### 6. DemandeClient
```typescript
{
  id: UUID
  nomClient: string
  prenomClient: string (nullable)
  telephoneClient: string
  emailClient: string (nullable)
  message: text
  typeDemande: CONTACT | BIEN | SERVICE
  idBienConcerne: UUID (nullable, FK)
  idServiceConcerne: UUID (nullable, FK)
  statut: NOUVEAU | EN_COURS | TRAITE | CLOS
  dateDemande: timestamp
  dateTraitement: timestamp (nullable)
  idAgentTraiteur: UUID (nullable, FK)
  commentaireInterne: text (nullable)
}
```

### Relations

```
Utilisateur (1) ──────── (N) BienImmobilier
Localisation (1) ─────── (N) BienImmobilier
BienImmobilier (1) ───── (N) ImageBien
Utilisateur (1) ──────── (N) DemandeClient (traitement)
BienImmobilier (0..1) ── (N) DemandeClient
ServiceImmobilier (0..1) ─ (N) DemandeClient
```

---

## 🏛️ STRUCTURE DU BACKEND

### Architecture modulaire NestJS

```
backend/
├── src/
│   ├── app.module.ts
│   ├── main.ts
│   ├── common/
│   │   ├── decorators/
│   │   ├── filters/
│   │   ├── guards/
│   │   ├── interceptors/
│   │   └── pipes/
│   ├── config/
│   │   ├── database.config.ts
│   │   ├── jwt.config.ts
│   │   └── app.config.ts
│   ├── modules/
│   │   ├── auth/
│   │   │   ├── auth.controller.ts
│   │   │   ├── auth.service.ts
│   │   │   ├── auth.module.ts
│   │   │   ├── strategies/
│   │   │   │   ├── jwt.strategy.ts
│   │   │   │   └── local.strategy.ts
│   │   │   └── dto/
│   │   │       ├── login.dto.ts
│   │   │       └── register.dto.ts
│   │   ├── users/
│   │   │   ├── entities/
│   │   │   │   └── user.entity.ts
│   │   │   ├── users.controller.ts
│   │   │   ├── users.service.ts
│   │   │   ├── users.module.ts
│   │   │   └── dto/
│   │   │       ├── create-user.dto.ts
│   │   │       └── update-user.dto.ts
│   │   ├── properties/
│   │   │   ├── entities/
│   │   │   │   ├── property.entity.ts
│   │   │   │   └── property-image.entity.ts
│   │   │   ├── properties.controller.ts
│   │   │   ├── properties.service.ts
│   │   │   ├── properties.module.ts
│   │   │   └── dto/
│   │   │       ├── create-property.dto.ts
│   │   │       ├── update-property.dto.ts
│   │   │       └── filter-property.dto.ts
│   │   ├── locations/
│   │   │   ├── entities/
│   │   │   │   └── location.entity.ts
│   │   │   ├── locations.controller.ts
│   │   │   ├── locations.service.ts
│   │   │   ├── locations.module.ts
│   │   │   └── dto/
│   │   ├── services/
│   │   │   ├── entities/
│   │   │   │   └── service.entity.ts
│   │   │   ├── services.controller.ts
│   │   │   ├── services.service.ts
│   │   │   ├── services.module.ts
│   │   │   └── dto/
│   │   └── requests/
│   │       ├── entities/
│   │       │   └── request.entity.ts
│   │       ├── requests.controller.ts
│   │       ├── requests.service.ts
│   │       ├── requests.module.ts
│   │       └── dto/
│   └── database/
│       ├── migrations/
│       └── seeds/
├── .env.example
├── .env
├── package.json
├── tsconfig.json
└── nest-cli.json
```

---

## 🔌 API ENDPOINTS

### Authentication

| Méthode | Endpoint | Description | Auth |
|---------|----------|-------------|------|
| POST | `/api/auth/login` | Connexion utilisateur | Non |
| POST | `/api/auth/register` | Inscription (admin only) | Admin |
| GET | `/api/auth/profile` | Profil utilisateur | Oui |
| POST | `/api/auth/refresh` | Rafraîchir le token | Oui |

### Users

| Méthode | Endpoint | Description | Auth |
|---------|----------|-------------|------|
| GET | `/api/users` | Liste des utilisateurs | Admin |
| GET | `/api/users/:id` | Détail utilisateur | Admin |
| POST | `/api/users` | Créer un utilisateur | Admin |
| PATCH | `/api/users/:id` | Modifier un utilisateur | Admin |
| DELETE | `/api/users/:id` | Supprimer un utilisateur | Admin |

### Properties (Biens Immobiliers)

| Méthode | Endpoint | Description | Auth |
|---------|----------|-------------|------|
| GET | `/api/properties` | Liste des biens (avec filtres) | Non |
| GET | `/api/properties/:id` | Détail d'un bien | Non |
| POST | `/api/properties` | Créer un bien | Agent/Admin |
| PATCH | `/api/properties/:id` | Modifier un bien | Agent/Admin |
| DELETE | `/api/properties/:id` | Supprimer un bien | Admin |
| POST | `/api/properties/:id/images` | Ajouter des images | Agent/Admin |
| DELETE | `/api/properties/:id/images/:imageId` | Supprimer une image | Agent/Admin |

### Locations

| Méthode | Endpoint | Description | Auth |
|---------|----------|-------------|------|
| GET | `/api/locations` | Liste des localisations | Non |
| GET | `/api/locations/:id` | Détail d'une localisation | Non |
| POST | `/api/locations` | Créer une localisation | Agent/Admin |
| PATCH | `/api/locations/:id` | Modifier une localisation | Admin |
| DELETE | `/api/locations/:id` | Supprimer une localisation | Admin |

### Services

| Méthode | Endpoint | Description | Auth |
|---------|----------|-------------|------|
| GET | `/api/services` | Liste des services | Non |
| GET | `/api/services/:id` | Détail d'un service | Non |
| POST | `/api/services` | Créer un service | Admin |
| PATCH | `/api/services/:id` | Modifier un service | Admin |
| DELETE | `/api/services/:id` | Supprimer un service | Admin |

### Requests (Demandes clients)

| Méthode | Endpoint | Description | Auth |
|---------|----------|-------------|------|
| GET | `/api/requests` | Liste des demandes | Agent/Admin |
| GET | `/api/requests/:id` | Détail d'une demande | Agent/Admin |
| POST | `/api/requests` | Créer une demande | Non |
| PATCH | `/api/requests/:id` | Modifier/traiter une demande | Agent/Admin |
| DELETE | `/api/requests/:id` | Supprimer une demande | Admin |

---

## 🔗 INTÉGRATION FRONTEND-BACKEND

### Configuration Axios (Frontend)

**Fichier : `src/services/api.js`**

```javascript
import axios from 'axios';

const API_URL = process.env.REACT_APP_API_URL || 'http://localhost:3001/api';

const api = axios.create({
  baseURL: API_URL,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Intercepteur pour ajouter le token JWT
api.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem('access_token');
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) => Promise.reject(error)
);

// Intercepteur pour gérer les erreurs
api.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      localStorage.removeItem('access_token');
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);

export default api;
```

### Services API (Frontend)

**Fichier : `src/services/propertyService.js`**

```javascript
import api from './api';

export const propertyService = {
  getAllProperties: (filters = {}) => {
    return api.get('/properties', { params: filters });
  },

  getPropertyById: (id) => {
    return api.get(`/properties/${id}`);
  },

  createProperty: (data) => {
    return api.post('/properties', data);
  },

  updateProperty: (id, data) => {
    return api.patch(`/properties/${id}`, data);
  },

  deleteProperty: (id) => {
    return api.delete(`/properties/${id}`);
  },
};
```

---

## 🔒 SÉCURITÉ

### Mesures implémentées

1. **Authentication JWT**
   - Tokens signés avec secret fort
   - Expiration configurée (1h pour access token)
   - Refresh tokens pour renouvellement

2. **Autorisation basée sur les rôles**
   - Guards personnalisés (RolesGuard)
   - Decorators pour protéger les routes

3. **Validation des données**
   - class-validator sur tous les DTOs
   - Sanitization des inputs
   - Whitelist automatique des propriétés

4. **Protection des mots de passe**
   - Hash avec bcrypt (salt rounds: 10)
   - Jamais de mot de passe en clair

5. **CORS**
   - Configuration stricte
   - Whitelist des origines autorisées

6. **Rate Limiting**
   - Protection contre les attaques par force brute
   - Limites configurables par endpoint

7. **Helmet.js**
   - Headers de sécurité HTTP
   - Protection XSS, clickjacking, etc.

---

## 🚀 DÉPLOIEMENT

### Configuration des variables d'environnement

**Backend (.env)**
```env
# Database
DATABASE_HOST=your-supabase-host
DATABASE_PORT=5432
DATABASE_NAME=pam_immo
DATABASE_USER=your-user
DATABASE_PASSWORD=your-password

# JWT
JWT_SECRET=your-super-secret-key-change-in-production
JWT_EXPIRATION=1h

# Application
NODE_ENV=production
PORT=3001
FRONTEND_URL=https://your-frontend-domain.com

# CORS
CORS_ORIGINS=https://your-frontend-domain.com

# Upload
MAX_FILE_SIZE=5242880
ALLOWED_FILE_TYPES=image/jpeg,image/png,image/webp
```

**Frontend (.env.production)**
```env
REACT_APP_API_URL=https://your-backend-domain.com/api
REACT_APP_COMPANY_NAME=PAM IMMO SERVICES
REACT_APP_WHATSAPP_NUMBER=+221783352626
```

### Étapes de déploiement sur Hostinger

#### 1. Préparation du backend

```bash
# Build du projet
npm run build

# Structure à uploader
backend/
├── dist/
├── node_modules/ (installer sur le serveur)
├── package.json
├── .env
└── ecosystem.config.js (PM2)
```

#### 2. Configuration PM2

**ecosystem.config.js**
```javascript
module.exports = {
  apps: [{
    name: 'pam-immo-api',
    script: 'dist/main.js',
    instances: 2,
    exec_mode: 'cluster',
    env: {
      NODE_ENV: 'production',
      PORT: 3001
    },
    error_file: 'logs/err.log',
    out_file: 'logs/out.log',
    log_date_format: 'YYYY-MM-DD HH:mm:ss Z',
  }]
};
```

#### 3. Commandes de déploiement

```bash
# Sur le serveur Hostinger
cd ~/api.pam-immo.com

# Installer les dépendances
npm install --production

# Lancer les migrations
npm run migration:run

# Seed la base de données (première fois)
npm run seed

# Démarrer avec PM2
pm2 start ecosystem.config.js
pm2 save
pm2 startup
```

#### 4. Préparation du frontend

```bash
# Build de production
npm run build

# Upload du dossier build/ vers Hostinger
# Via FTP ou file manager Hostinger
```

#### 5. Configuration Nginx (Hostinger)

Le reverse proxy sera configuré par Hostinger pour :
- Frontend : https://pam-immo.com
- Backend API : https://api.pam-immo.com

### Checklist de déploiement

- [ ] Base de données PostgreSQL créée sur Supabase
- [ ] Variables d'environnement configurées
- [ ] Backend buildé et uploadé
- [ ] Migrations exécutées
- [ ] Données de seed importées
- [ ] PM2 configuré et démarré
- [ ] Frontend buildé et uploadé
- [ ] DNS configurés (si domaine personnalisé)
- [ ] HTTPS activé (Let's Encrypt via Hostinger)
- [ ] Tests de l'API en production
- [ ] Tests du frontend en production

---

## 📚 RESSOURCES

### Documentation
- [NestJS Documentation](https://docs.nestjs.com)
- [TypeORM Documentation](https://typeorm.io)
- [Supabase Documentation](https://supabase.com/docs)
- [Hostinger Node.js Hosting](https://www.hostinger.com/tutorials/nodejs)

### Support
- **Développement :** POWER DIGITALISATION
- **Email technique :** [votre email support]
- **Documentation API :** https://api.pam-immo.com/api/docs (Swagger)

---

**Document créé le :** 05 Février 2025
**Version :** 1.0
**Auteur :** POWER DIGITALISATION
