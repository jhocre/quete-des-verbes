# La quête des verbes : mise en ligne et base de données

## Partie 1 : mettre le site en ligne avec GitHub Pages (gratuit, 10 minutes)

1. Décompresse le fichier zip sur ton ordinateur. Tu obtiens : `index.html`, `config.js`, `manifest.webmanifest`, `sw.js`, `LISEZMOI.md` et les dossiers `icons` et `sprites`.
2. Va sur https://github.com et connecte-toi.
3. En haut à droite, clique sur **+** puis **New repository**.
4. Repository name : `quete-des-verbes`. Coche **Public**. Clique sur **Create repository**.
5. Sur la page du dépôt vide, clique sur le lien **uploading an existing file**.
6. Glisse-dépose **tout le contenu** du dossier décompressé (les fichiers ET les dossiers `icons` et `sprites`).
   Attention : dépose le contenu du dossier, pas le dossier lui-même. `index.html` doit être à la racine.
7. En bas, clique sur **Commit changes**.
8. Va dans l'onglet **Settings** du dépôt, puis **Pages** (menu de gauche).
9. Dans « Build and deployment » : Source = **Deploy from a branch**, Branch = **main** et **/ (root)**, puis **Save**.
10. Attends 1 à 2 minutes et recharge la page : l'adresse s'affiche en haut, par exemple
    `https://TON-PSEUDO.github.io/quete-des-verbes/`

À ce stade, le jeu marche, mais chaque appareil garde sa propre progression.

## Partie 2 : la base de données pour partager la progression (gratuit, 10 minutes)

On utilise Firebase (Google), gratuit pour un usage familial.

### A. Créer la base
1. Va sur https://console.firebase.google.com et connecte-toi avec un compte Google.
2. Clique sur **Créer un projet**. Nom : `quete-des-verbes`. Tu peux désactiver Google Analytics. Clique sur **Créer le projet**.
3. Dans le menu de gauche : **Créer** (Build) → **Firestore Database** → **Créer une base de données**.
4. Choisis l'emplacement **eur3 (europe-west)**, puis **Démarrer en mode production** → **Créer**.

### B. Autoriser le jeu à écrire dans la base
5. Dans Firestore, ouvre l'onglet **Règles**.
6. Remplace tout le texte par celui-ci, puis clique sur **Publier** :

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /families/{code}/{doc=**} {
      allow read, write: if code.size() >= 20;
    }
  }
}
```

Ces règles signifient que seul un appareil qui connaît votre code famille (20 caractères tirés au hasard) peut lire ou écrire vos données.

### C. Récupérer la configuration
7. Clique sur la roue dentée en haut à gauche → **Paramètres du projet**.
8. En bas, dans « Vos applications », clique sur l'icône **</>** (Web).
9. Surnom : `quete-des-verbes`. Ne coche pas Hosting. Clique sur **Enregistrer l'application**.
10. Firebase affiche un bloc `const firebaseConfig = { ... }`. Copie uniquement la partie entre les accolades, accolades comprises.

### D. Brancher la configuration dans le jeu
11. Sur GitHub, ouvre le fichier `config.js` de ton dépôt, puis clique sur le crayon (Edit).
12. Remplace la dernière ligne `window.FB_CONFIG = null;` par :
```
window.FB_CONFIG = { ...colle ici ce que tu as copié... };
```
Exemple :
```
window.FB_CONFIG = {
  apiKey: "AIza...",
  authDomain: "quete-des-verbes.firebaseapp.com",
  projectId: "quete-des-verbes",
  storageBucket: "quete-des-verbes.firebasestorage.app",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
};
```
13. Clique sur **Commit changes**. Attends 1 minute que le site se mette à jour.

### E. Relier les appareils
14. Sur le premier appareil (par exemple le PC) : ouvre le site → **Espace parents** → **Synchronisation des appareils** → **Créer un nouveau code famille**.
15. Rouvre **Synchronisation des appareils** et clique sur **Copier le code**. Envoie-toi ce code (SMS, e-mail…).
16. Sur chaque autre appareil (téléphone, tablette) : ouvre le site → **Espace parents** → **Synchronisation des appareils** → colle le code → **J'ai déjà un code : relier cet appareil**.

C'est fait : Jack, Sam et leurs créatures sont les mêmes partout. En bas de l'Espace parents, la ligne « Sauvegarde » indique si la synchronisation fonctionne.

## Installer le jeu comme une app
- **iPhone ou iPad** : ouvre l'adresse dans Safari → bouton Partager → **Sur l'écran d'accueil**.
- **Android** : ouvre l'adresse dans Chrome → menu ⋮ → **Installer l'application**.
- **PC** : dans Chrome ou Edge, clique sur l'icône d'installation à droite de la barre d'adresse.

## Mettre à jour le jeu plus tard
Sur GitHub : **Add file** → **Upload files**, puis dépose le nouveau `index.html` (et les nouveaux fichiers s'il y en a) → **Commit changes**.
Ne remplace pas `config.js`, sinon il faudra recoller la configuration. La progression des enfants est conservée.
