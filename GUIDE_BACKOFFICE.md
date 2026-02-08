# 🏢 Guide d'Utilisation du Backoffice - PAM IMMO SERVICES

**Développé par :** POWER DIGITALISATION
**Version :** 1.0.0
**Date :** Février 2025

---

## 📋 Table des matières

1. [Vue d'ensemble](#vue-densemble)
2. [Accès au backoffice](#accès-au-backoffice)
3. [Dashboard](#dashboard)
4. [Gestion des biens immobiliers](#gestion-des-biens-immobiliers)
5. [Gestion des demandes clients](#gestion-des-demandes-clients)
6. [Gestion des utilisateurs](#gestion-des-utilisateurs)
7. [Fonctionnalités par rôle](#fonctionnalités-par-rôle)
8. [Guide de démarrage](#guide-de-démarrage)

---

## 🎯 Vue d'ensemble

Le backoffice PAM IMMO SERVICES est une interface d'administration complète permettant de gérer :
- ✅ Les biens immobiliers (villas, appartements, terrains, immeubles)
- ✅ Les demandes clients
- ✅ Les utilisateurs (administrateurs et agents)
- ✅ Les statistiques en temps réel

### Design & Technologies

- **Design :** Moderne, inspiré du frontend (Tailwind CSS + shadcn/ui)
- **Responsive :** Fonctionne sur desktop, tablette et mobile
- **Performance :** Loading states, pagination, lazy loading
- **Sécurité :** Authentification JWT, protection par rôles

---

## 🔐 Accès au backoffice

### URL d'accès

```
https://votre-domaine.com/backoffice/login
```

En développement local :
```
http://localhost:3000/backoffice/login
```

### Comptes par défaut (après seeding)

**Administrateur**
- **Email :** admin@pamimmo.sn
- **Mot de passe :** admin123
- **Rôle :** ADMIN (accès complet)

**Agent**
- **Email :** agent@pamimmo.sn
- **Mot de passe :** agent123
- **Rôle :** AGENT (accès limité)

### Connexion

1. Accéder à la page de login
2. Saisir l'email et le mot de passe
3. Cliquer sur "Se connecter"
4. Redirection automatique vers le dashboard

**Sécurité :**
- Token JWT stocké dans le localStorage
- Expiration après 1h d'inactivité
- Redirection automatique si déconnecté

---

## 📊 Dashboard

**Route :** `/backoffice/dashboard`

### Vue d'ensemble

Le dashboard affiche :

#### Statistiques principales
- **Total des biens** - Nombre total de biens dans le système
- **Total des demandes** - Nombre de demandes clients
- **Nouvelles demandes** - Demandes avec statut "Nouveau"

#### Actions rapides
- **Ajouter un bien** → Création rapide d'un bien
- **Voir les demandes** → Liste complète des demandes
- **Gérer les utilisateurs** → Gestion des comptes (Admin only)

#### Dernières demandes
- Tableau des 5 dernières demandes
- Changement de statut direct
- Lien vers le détail

---

## 🏠 Gestion des biens immobiliers

**Route :** `/backoffice/properties`

### Liste des biens

#### Fonctionnalités

1. **Tableau complet**
   - Image miniature
   - Titre
   - Type (Villa, Appartement, Terrain, Immeuble)
   - Localisation (ville, zone)
   - Prix
   - Statut (Disponible, Réservé, Vendu, En cours)
   - Actif (Oui/Non)
   - Actions (Voir, Modifier, Supprimer)

2. **Filtres**
   - Par type de bien
   - Par statut
   - Actif/Inactif
   - Recherche par titre

3. **Actions**
   - **Ajouter un bien** - Bouton en haut à droite
   - **Modifier** - Icône crayon sur chaque ligne
   - **Supprimer** - Icône poubelle avec confirmation
   - **Voir sur le site** - Icône œil (ouvre dans un nouvel onglet)

### Créer/Modifier un bien

**Route :** `/backoffice/properties/new` ou `/backoffice/properties/edit/:id`

#### Formulaire complet

**Informations de base**
- Titre
- Type de bien (select)
- Usage (Habitation, Investissement, Commercial, Mixte)
- Statut (Disponible, Réservé, Vendu, En cours)

**Localisation**
- Pays
- Ville
- Zone
- Adresse complète
- Latitude/Longitude (optionnel)

**Prix**
- Prix (montant)
- Devise (XOF par défaut)
- Prix sur demande (checkbox)

**Caractéristiques**
- Surface (m²)
- Nombre de chambres
- Nombre de salles de bain
- Parking/Garage
- Étage
- Année de construction

**Description**
- Description courte
- Description détaillée

**Équipements** (checkboxes)
- Ascenseur
- Climatisation
- Jardin
- Piscine
- Groupe électrogène
- Vidéo surveillance
- Titre foncier
- Route goudronnée

**Images**
- URL des images
- Ajout/Suppression d'images
- Image principale

**Autres**
- Actif (publier le bien)

#### Validation

- Tous les champs requis sont validés
- Messages d'erreur clairs
- Toast de succès après sauvegarde

---

## 📝 Gestion des demandes clients

**Route :** `/backoffice/requests`

### Liste des demandes

#### Tableau

- Nom du client
- Email
- Téléphone
- Type de demande (Contact, Bien, Service)
- Statut (Nouveau, En cours, Traité, Clos)
- Date de demande
- Actions

#### Filtres

- Par statut
- Recherche par nom/email

#### Changement de statut

Changer le statut directement depuis le tableau :
- Nouveau → En cours
- En cours → Traité
- Traité → Clos

#### Détail d'une demande

Modal affichant :
- Informations du client (nom, prénom, email, téléphone)
- Message complet
- Type de demande
- Bien concerné (si applicable)
- Service concerné (si applicable)
- Statut actuel
- Dates (demande, traitement)
- Commentaire interne (si applicable)

#### Actions

- **Voir détail** - Modal avec toutes les informations
- **Changer statut** - Dropdown avec les statuts
- **Supprimer** - Avec confirmation

---

## 👥 Gestion des utilisateurs

**Route :** `/backoffice/users` (Admin uniquement)

### Liste des utilisateurs

#### Tableau

- Nom complet
- Email
- Téléphone
- Rôle (Admin, Agent)
- Statif (Actif/Inactif)
- Actions

#### Filtres

- Par rôle (Admin, Agent, Tous)

### Créer/Modifier un utilisateur

#### Formulaire dans modal

**Création**
- Nom
- Prénom
- Email (unique)
- Téléphone
- Mot de passe
- Rôle (Admin/Agent)
- Actif (checkbox)

**Modification**
- Tous les champs sauf mot de passe
- Pour changer le mot de passe, utiliser une autre fonctionnalité

#### Actions

- **Ajouter** - Bouton en haut
- **Modifier** - Icône crayon
- **Supprimer** - Icône poubelle avec confirmation

**Sécurité :**
- Seuls les admins peuvent gérer les utilisateurs
- Impossible de supprimer son propre compte
- Mot de passe hashé côté backend

---

## 🔑 Fonctionnalités par rôle

### ADMIN (Administrateur)

**Accès complet à :**
- ✅ Dashboard
- ✅ Gestion des biens (CRUD complet)
- ✅ Gestion des demandes (voir, modifier statut, supprimer)
- ✅ Gestion des utilisateurs (CRUD complet)
- ✅ Toutes les statistiques

**Peut :**
- Créer, modifier, supprimer des biens
- Créer, modifier, supprimer des utilisateurs
- Voir et traiter toutes les demandes
- Accéder à toutes les sections

### AGENT

**Accès à :**
- ✅ Dashboard (statistiques limitées)
- ✅ Gestion des biens (créer, modifier uniquement)
- ✅ Gestion des demandes (voir, changer statut)
- ❌ Gestion des utilisateurs (pas d'accès)

**Peut :**
- Créer et modifier des biens
- Voir et traiter les demandes
- Voir les statistiques générales

**Ne peut pas :**
- Supprimer des biens
- Gérer les utilisateurs
- Supprimer des demandes

---

## 🚀 Guide de démarrage

### 1. Premier lancement

```bash
# Terminal 1 : Backend
cd backend
npm install
npm run start:dev

# Terminal 2 : Frontend
cd front-pam-immo
npm install
npm start
```

### 2. Accéder au backoffice

1. Ouvrir `http://localhost:3000/backoffice/login`
2. Se connecter avec le compte admin
3. Explorer le dashboard

### 3. Créer votre premier bien

1. Aller dans "Biens Immobiliers"
2. Cliquer sur "Ajouter un bien"
3. Remplir le formulaire
4. Sauvegarder
5. Le bien apparaît dans la liste

### 4. Traiter une demande

1. Aller dans "Demandes"
2. Cliquer sur l'icône œil pour voir le détail
3. Changer le statut via le dropdown
4. Ajouter un commentaire interne si besoin

### 5. Créer un agent

1. Aller dans "Utilisateurs" (Admin only)
2. Cliquer sur "Ajouter un utilisateur"
3. Remplir le formulaire avec rôle AGENT
4. Sauvegarder
5. L'agent peut maintenant se connecter

---

## 🎨 Interface & Navigation

### Sidebar

**Navigation principale :**
- 🏠 **Dashboard** - Vue d'ensemble
- 🏘️ **Biens Immobiliers** - Gestion des biens
- 📨 **Demandes** - Demandes clients
- 👥 **Utilisateurs** - Gestion des comptes (Admin only)
- 🚪 **Déconnexion** - Se déconnecter

### Header

- Logo PAM IMMO SERVICES
- Nom de l'utilisateur connecté
- Rôle (Admin/Agent)
- Icône utilisateur

### Design

- **Couleurs :** Amber (actions) et Slate (interface)
- **Polices :** Inter (system fonts)
- **Icons :** Lucide React
- **Composants :** shadcn/ui (modern, accessible)

---

## 💡 Astuces & Bonnes pratiques

### Performance

- ✅ Utiliser la pagination (10 éléments par page)
- ✅ Utiliser les filtres pour réduire les résultats
- ✅ Les images sont chargées en lazy loading

### Sécurité

- 🔒 Changer les mots de passe par défaut
- 🔒 Utiliser des mots de passe forts
- 🔒 Se déconnecter après utilisation
- 🔒 Ne jamais partager vos identifiants

### Gestion des biens

- 📝 Remplir tous les champs pour un meilleur référencement
- 📸 Ajouter plusieurs images (recommandé : 3-5 images)
- ✍️ Soigner les descriptions (SEO)
- 🎯 Mettre à jour régulièrement les statuts

### Gestion des demandes

- ⚡ Traiter les nouvelles demandes rapidement
- 💬 Utiliser les commentaires internes pour le suivi
- 📊 Clôturer les demandes traitées
- 🔄 Vérifier régulièrement les nouvelles demandes

---

## 🐛 Résolution de problèmes

### Impossible de se connecter

1. Vérifier que le backend est démarré
2. Vérifier les identifiants (email/mot de passe)
3. Vérifier la connexion à la base de données
4. Consulter la console du navigateur (F12)

### Les biens ne s'affichent pas

1. Vérifier que l'API backend répond (`http://localhost:3001/api/properties`)
2. Vérifier la connexion à la base de données
3. Vérifier qu'il y a des biens dans la BDD
4. Consulter les logs du backend

### Erreur lors de la création d'un bien

1. Vérifier que tous les champs requis sont remplis
2. Vérifier que l'email est unique
3. Vérifier la console navigateur pour les erreurs
4. Vérifier les logs backend

### Token expiré

1. Se reconnecter
2. Le token JWT expire après 1h
3. Sera automatiquement rafraîchi dans une future version

---

## 📞 Support

**Développeur :** POWER DIGITALISATION
**Email technique :** contact@powerdigitalisation.com
**Client :** PAM IMMO SERVICES

**Documentation complémentaire :**
- [ARCHITECTURE.md](./ARCHITECTURE.md) - Architecture technique
- [DEPLOYMENT_HOSTINGER.md](./DEPLOYMENT_HOSTINGER.md) - Guide de déploiement
- [backend/README.md](./backend/README.md) - Documentation backend

---

**Version du guide :** 1.0
**Dernière mise à jour :** 06 Février 2025

✨ **Backoffice prêt à l'emploi !**
