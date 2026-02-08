# 🚀 Guide de Déploiement sur Hostinger

Guide complet pour déployer PAM IMMO SERVICES sur Hostinger

**Développé par :** POWER DIGITALISATION

## Prérequis

- Compte Hostinger Business (Node.js support)
- Base de données PostgreSQL (Supabase recommandé)
- Accès SSH au serveur

## Architecture de déploiement

- **Frontend :** pam-immo.com (fichiers statiques React)
- **Backend API :** api.pam-immo.com (Node.js + PM2)
- **Base de données :** Supabase PostgreSQL

## Étapes de déploiement

### 1. Configuration de la base de données (Supabase)

1. Créer un compte sur https://supabase.com
2. Créer un nouveau projet : `pam-immo-prod`
3. Noter les informations de connexion
4. Utiliser ces infos dans le `.env` backend

### 2. Déploiement du Backend

\`\`\`bash
# Build du backend
cd backend
npm install
npm run build

# Uploader sur Hostinger (via FTP ou SSH)
# - dist/
# - package.json
# - .env (avec les bonnes variables de production)
# - ecosystem.config.js

# Sur le serveur Hostinger
npm install --production
pm2 start ecosystem.config.js
pm2 save
\`\`\`

### 3. Déploiement du Frontend

\`\`\`bash
# Build du frontend
cd frontend
npm install
npm run build

# Uploader le contenu de build/ vers public_html/
# Via FTP ou file manager Hostinger
\`\`\`

### 4. Configuration DNS

Dans votre registraire de domaine :
- A record : @ → IP Hostinger
- CNAME : api → api.pam-immo.com

### 5. Tests

- Frontend : https://pam-immo.com
- Backend API : https://api.pam-immo.com/api/docs
- Test de connexion : POST /api/auth/login

## Variables d'environnement Production

### Backend .env
\`\`\`env
DATABASE_HOST=db.xxx.supabase.co
DATABASE_PORT=5432
DATABASE_NAME=postgres
DATABASE_USER=postgres
DATABASE_PASSWORD=your-password
JWT_SECRET=your-secure-secret-key
NODE_ENV=production
PORT=3001
CORS_ORIGINS=https://pam-immo.com
\`\`\`

### Frontend .env.production
\`\`\`env
REACT_APP_API_URL=https://api.pam-immo.com/api
\`\`\`

## Maintenance

\`\`\`bash
# Voir les logs
pm2 logs pam-immo-api

# Redémarrer
pm2 restart pam-immo-api

# Arrêter
pm2 stop pam-immo-api
\`\`\`

## Support

**Email :** contact@powerdigitalisation.com

Voir ARCHITECTURE.md pour plus de détails techniques.
