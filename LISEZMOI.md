# Mes Films (version 0.2.3)

Appli web pour iPhone qui transforme des photos (et des vidéos) en petit film avec une musique, puis l'enregistre dans l'application Photos.
Tout se passe sur le téléphone. Aucune photo ni musique n'est envoyée sur Internet.

## 1. Mettre l'appli en ligne (GitHub Pages, gratuit)

1. Crée un dépôt **public** sur GitHub (par exemple `mes-films`).
2. Dépose-y tout le contenu de ce dossier : `index.html`, `encodeur-2.js`, `sw.js`, `manifest.webmanifest` et le dossier `icons/`.
3. Va dans **Settings → Pages → Build and deployment**, choisis **Deploy from a branch**, puis `main` et `/ (root)`.
4. Au bout d'une minute, l'appli est en ligne à l'adresse `https://TON-PSEUDO.github.io/mes-films/`.

⚠️ Ne change plus jamais cette adresse : les musiques enregistrées dans l'appli y sont liées. Si l'adresse change, elles disparaissent.

Le code ne contient aucune musique, donc il peut être public sans problème.

## 2. Faire le test sur un iPhone (avant Noël)

1. Ouvre l'adresse dans **Safari**, touche **Partager**, puis **Sur l'écran d'accueil**.
2. Ouvre l'appli **depuis son icône**, pas depuis Safari.
3. Va dans **Réglages** et touche **5 fois** le titre « Réglages ». Entre le code **2512** : le **mode Guillaume** s'ouvre.
4. Touche **Lancer le film test**. Le film dure 40 secondes et tu le vois se fabriquer.
5. Touche **Enregistrer dans mes photos**, puis **Enregistrer la vidéo**.
6. Vérifie dans l'app **Photos** que le film montre bien les images de 1 à 10, avec le son jusqu'au bout.
7. Fais une capture d'écran du tableau en bas du mode Guillaume (version d'iOS, formats…).

Pendant le test, regarde aussi si l'écran reste allumé jusqu'au bout. Fais-le une fois avec le bouton silencieux activé, pour vérifier que la musique s'entend quand même.

## 3. Installer l'appli chez Papi

1. Installe-la comme à l'étape 2 (Safari → Partager → Sur l'écran d'accueil).
2. **Depuis l'appli installée** (pas depuis Safari), ouvre le mode Guillaume :
   - indique le prénom à afficher (par exemple « Papi ») ;
   - touche **Ajouter des musiques** et choisis les fichiers dans l'app **Fichiers**.
3. Les musiques doivent être des fichiers **MP3 ou M4A**. Les morceaux d'Apple Music ou de Spotify ne fonctionnent pas.
   Pour copier les fichiers sur son iPhone, tu peux utiliser AirDrop, iCloud Drive, ou te les envoyer par mail puis toucher **Enregistrer dans Fichiers**.
4. Sur iOS 16, l'appli dispose d'environ 1 Go en tout. Le mode Guillaume affiche la place déjà utilisée.

## 3 bis. Gérer les musiques à distance (Google Drive)

**Une seule fois, sur ton PC :**
1. Dans Google Drive, crée un dossier « Musiques Papi » et glisses-y les MP3 ou M4A.
2. Clic droit sur le dossier → Partager. Sous « Accès général », choisis « Tous les utilisateurs disposant du lien », rôle Lecteur. Copie le lien. Ne le donne à personne.
3. Va sur console.cloud.google.com et crée un projet (« Mes Films »).
4. Menu → API et services → Bibliothèque → cherche « Google Drive API » → Activer.
5. API et services → Identifiants → Créer des identifiants → Clé API. Copie la clé (elle commence par AIza).
6. Clique sur la clé pour la restreindre : sous « Restrictions relatives aux applications », choisis « Sites Web » et ajoute `https://TON-PSEUDO.github.io/*`. Sous « Restrictions relatives aux API », choisis « Restreindre la clé » et coche Google Drive API. Enregistre.

**Une seule fois, sur l'iPhone de Papi :** dans l'appli installée, ouvre le mode Guillaume, colle le lien du dossier et la clé, puis touche « Enregistrer et synchroniser ».

**Ensuite, depuis ton PC :** ajouter une musique = la mettre dans le dossier ; la renommer = renommer le fichier ; la retirer = supprimer le fichier. L'appli se met à jour toute seule à la prochaine ouverture avec Internet.

## 4. Personnaliser

Tout se règle en haut du script, dans `index.html`, dans l'objet `CONFIG` :

- `codeGuillaume` : le code du mode Guillaume ;
- `defaultPhotoSeconds` : la durée d'une photo par défaut (5 s) ;
- `photoChoices` : les durées proposées dans les Réglages ;
- `fade` et `musicFadeOut` : la durée des fondus ;
- `videoBitrate` : la qualité de la vidéo.

Le nom affiché sous l'icône se trouve à trois endroits : la balise `<title>`, la balise `apple-mobile-web-app-title` et le fichier `manifest.webmanifest`. Change-le avant d'installer l'appli.

## 5. Mettre à jour

Remplace sur GitHub les fichiers modifiés. L'appli prend la nouvelle version la prochaine fois qu'elle s'ouvre avec Internet, sans rien réinstaller. Les musiques sont conservées.
Augmente `CONFIG.version` à chaque fois : le numéro s'affiche en bas des Réglages, ce qui permet de vérifier la mise à jour.
