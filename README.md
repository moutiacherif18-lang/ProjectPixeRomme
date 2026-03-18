# PixRoom - Application de Photographie avec React.js

Une application web moderne de photographie construite avec React.js, Bootstrap 5 et des bibliothèques complémentaires pour une expérience utilisateur exceptionnelle.

## 🚀 Fonctionnalités

### 📸 Gestion des Photos
- Upload par drag & drop
- Galerie photo avec vue grille et liste
- Édition des titres et descriptions
- Modal d'aperçu des photos
- Support multiple formats d'image

### 🏠 Rooms Photo
- Création de rooms publiques et privées
- Protection par mot de passe pour les rooms privées
- Gestion des photos par room
- Partage des rooms
- Statistiques de vues

### 👤 Système d'Authentification
- Login utilisateur classique
- Login photographe avec compétences
- Connexion sociale (Google, Facebook)
- Session persistante
- Types d'utilisateurs multiples

### 🎨 Portfolio Photographe
- Gestion des compétences avec niveaux
- Portfolio de réalisations
- Statistiques professionnelles
- Système de notation
- Catégories de compétences

### 🎯 Interface Moderne
- Design responsive avec Bootstrap 5
- Animations avec Framer Motion
- Lazy loading des images
- Notifications toast
- Navigation fluide

## 🛠️ Technologies Utilisées

### Frontend
- **React 18.2.0** - Framework JavaScript
- **React Router 6.8.0** - Routage client
- **React Bootstrap 2.7.0** - Composants UI
- **Bootstrap 5.3.0** - Framework CSS
- **Framer Motion 9.0.0** - Animations
- **React Dropzone 14.2.0** - Upload de fichiers
- **React Lazy Load Image Component 1.5.0** - Lazy loading
- **React Toastify 9.1.0** - Notifications
- **React Modal 3.16.0** - Modaux

### Outils
- **React Scripts 5.0.1** - Build tool
- **TypeScript 4.9.0** - Typage (optionnel)
- **Axios 1.3.0** - Requêtes HTTP

## 📦 Installation

```bash
# Cloner le projet
git clone <repository-url>
cd pixroom-react

# Installer les dépendances
npm install

# Démarrer le serveur de développement
npm start
```

L'application sera disponible sur `http://localhost:3000`

## 🏗️ Structure du Projet

```
src/
├── components/          # Composants réutilisables
│   ├── Navbar.js      # Barre de navigation
│   ├── RoomModal.js   # Modal de création de room
│   ├── PhotoModal.js  # Modal d'édition de photo
│   └── SkillModal.js  # Modal d'ajout de compétence
├── contexts/           # Contextes React
│   └── AuthContext.js # Contexte d'authentification
├── pages/              # Pages de l'application
│   ├── Home.js                    # Page d'accueil
│   ├── Login.js                   # Login utilisateur
│   ├── PhotographerLogin.js       # Login photographe
│   ├── Dashboard.js               # Tableau de bord utilisateur
│   ├── PhotographerPortfolio.js   # Portfolio photographe
│   └── Room.js                   # Page de room photo
├── App.js              # Composant principal
├── index.js            # Point d'entrée
└── index.css           # Styles globaux
```

## 🔐 Comptes de Test

### Utilisateurs
- **Email**: `user@pixroom.com`
- **Mot de passe**: `password123`

### Photographes
- **Email**: `photo@pixroom.com`
- **Mot de passe**: `photo123`

### Connexion Sociale
- **Google**: `photographer@gmail.com`
- **Facebook**: `photo@facebook.com`

## 📱 Pages Disponibles

1. **Accueil (/)** - Page principale avec galerie
2. **Login (/login)** - Connexion utilisateur classique
3. **Login Photographe (/photographer-login)** - Espace professionnel
4. **Dashboard (/dashboard)** - Gestion des rooms (protégé)
5. **Portfolio (/photographer-portfolio)** - Portfolio photographe (protégé)
6. **Room (/room/:id)** - Room photo spécifique

## 🎨 Personnalisation

### Thème
Les couleurs personnalisables sont définies dans `src/index.css` :

```css
:root {
  --primary-color: #667eea;
  --secondary-color: #764ba2;
  --accent-color: #e74c3c;
  --light-bg: #f8f9fa;
  --dark-text: #2c3e50;
}
```

### Animations
Les animations sont gérées par Framer Motion et peuvent être personnalisées dans chaque composant.

## 🚀 Build pour Production

```bash
# Créer le build de production
npm run build

# Lancer les tests
npm test
```

## 📝 Fonctionnalités à Venir

- [ ] Système de commentaires sur les photos
- [ ] Intégration avec stockage cloud (AWS S3)
- [ ] Système de messagerie entre photographes et clients
- [ ] Gestion des réservations de séances photo
- [ ] Galerie publique avec recherche et filtres
- [ ] Système de paiement pour rooms premium
- [ ] API REST complète avec backend Node.js

## 🤝 Contribution

1. Fork le projet
2. Créer une branche de fonctionnalité (`git checkout -b feature/AmazingFeature`)
3. Commit les changements (`git commit -m 'Add some AmazingFeature'`)
4. Push vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrir une Pull Request

## 📄 Licence

Ce projet est sous licence MIT - voir le fichier [LICENSE](LICENSE) pour plus de détails.

## 👨‍💻 Auteur

Développé avec ❤️ pour la communauté photographique

---

**PixRoom** - Votre espace personnel pour partager et découvrir de magnifiques photographies
