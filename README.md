# Express Upload Demo

## Fonctionnalités

* Upload d’un fichier unique
* Upload de plusieurs fichiers (maximum 3 fichiers)
* Upload avec métadonnées (titre et description)
* Filtrage des types de fichiers (jpg, png, gif, webp)
* Limitation de taille (5 MB maximum par fichier)
* Gestion des erreurs
* Suppression automatique des fichiers en cas d’erreur

## Technologies utilisées

* Node.js
* Express
* Multer
* Nodemon


## Structure du projet

```
express-upload-demo/
├── public/
│   └── css/style.css
├── uploads/
├── views/
│   └── index.html
├── server.js
├── package.json
└── README.md
```

---

## Installation

1. Cloner le projet ou copier les fichiers

2. Installer les dépendances :

```
npm install
```

---

## Exécution du projet

### Mode développement

```
npm run dev
```

### Mode normal

```
npm start
```

---

## Accès à l’application

Ouvrir dans le navigateur :

```
http://localhost:3000
```

---

## Types de téléversement

### Upload simple

* Un seul fichier image
* Champ : `fichier`

### Upload multiple

* Jusqu’à 3 images
* Champ : `fichiers`

### Upload avec métadonnées

* Image principale + galerie + texte
* Champs :

  * `titre`
  * `description`
  * `image`
  * `galerie`

---

## Contraintes

* Formats autorisés : JPG, PNG, GIF, WebP
* Taille maximale : 5 MB par fichier
* Nombre maximal :

  * 1 fichier (upload simple)
  * 3 fichiers (upload multiple)
  * 2 fichiers pour la galerie

---

## Dossier de stockage

Les fichiers téléversés sont stockés dans le dossier :

```
/uploads
```

---

## Captures d’écran

<img width="1366" height="687" alt="Capture d’écran 2026-05-05 225348" src="https://github.com/user-attachments/assets/b97676c3-a224-4cbf-91ca-dec11f375c59" />
<img width="1358" height="688" alt="Capture d’écran 2026-05-05 225315" src="https://github.com/user-attachments/assets/ad18f2d1-6c41-47a0-8361-3f1b1a6a4f62" />

<img width="888" height="479" alt="Capture d’écran 2026-05-05 225642" src="https://github.com/user-attachments/assets/67cc606a-2d66-49f3-bf28-02b3cbf2cfaf" />

<img width="860" height="455" alt="Capture d’écran 2026-05-05 233315" src="https://github.com/user-attachments/assets/39f423dc-f38e-4954-8623-f42c98e0712e" />

<img width="727" height="440" alt="Capture d’écran 2026-05-05 225735" src="https://github.com/user-attachments/assets/5cc68ae4-ba62-4a9c-93de-d6da804301b7" />


## Auteur

Fatima Ezzahra Sahmad

## Contexte

Projet réalisé dans le cadre du TP :
Implémentation du téléversement de fichiers avec Multer et Express.js

## Statut

Projet fonctionnel et prêt pour amélioration (intégration base de données, amélioration de l’interface utilisateur, etc.)
