# Installation PHP et MySQL

Le site utilise maintenant PHP pour les comptes et MySQL pour les annonces, les photos, les favoris et les commentaires. Il ne fonctionne plus en ouvrant directement `index.html` avec `file://` : il doit être servi par Apache ou un autre serveur PHP.

## Prérequis

- PHP 8.1 ou plus récent, avec `PDO`, `pdo_mysql` et `fileinfo` activés.
- MySQL 8 ou MariaDB 10.5 ou plus récent.
- Un serveur web configuré pour exécuter PHP et servir les images du dossier `uploads`.

XAMPP sous Windows fournit Apache, PHP, MySQL/MariaDB et phpMyAdmin.

## Installation locale avec XAMPP

1. Copiez le contenu du projet dans `C:\xampp\htdocs\inkoko-immo`.
2. Dans le panneau XAMPP, démarrez Apache et MySQL.
3. Ouvrez `http://localhost/phpmyadmin/`, choisissez **Importer**, puis importez `api/schema.sql`.
4. Importez ensuite `api/seed.sql` pour charger les dix annonces et photos de démonstration.
5. Copiez `api/config.example.php` sous le nom `api/config.local.php`, puis saisissez les accès MySQL de votre machine dans ce fichier. Ne publiez pas ce fichier avec de vrais identifiants dans un dépôt public.
6. Ouvrez `http://localhost/inkoko-immo/` et créez un compte depuis l’écran d’accueil.

Les annonces utilisent les images fournies à la racine du projet. Gardez ces images lors de la copie.

## Installation sur un hébergement

Téléversez les fichiers du projet sur un hébergement qui exécute PHP 8.1+ et MySQL. Créez d’abord la base et son utilisateur dans le panneau de l’hébergeur. Si son nom est préfixé (par exemple `compte_inkoko_immo`), remplacez `inkoko_immo` dans les deux premières instructions de `api/schema.sql` et dans la première instruction de `api/seed.sql` avant l’import. Importez le schéma, puis les annonces de démonstration. Créez `api/config.local.php` à partir de `api/config.example.php` avec les paramètres fournis par l’hébergeur, et assurez-vous que PHP peut écrire dans `uploads/properties/`.

Utilisez HTTPS en production. Si le site est servi par Nginx, configurez aussi le serveur pour interdire l’exécution de scripts dans `uploads/properties/` ; le fichier `.htaccess` fourni ne s’applique qu’à Apache.

Pour l’envoi des photos JSON, la limite PHP `post_max_size` doit accepter au moins 32 Mo. Chaque photo est réduite dans le navigateur et l’API limite une image reçue à 5 Mo.

## Ce qui est stocké

- Les mots de passe sont hachés avec `password_hash()` et ne sont jamais enregistrés en clair.
- Les photos d’annonces sont stockées dans `uploads/properties/` ; MySQL ne conserve que leur chemin.
- Les favoris et les fils de commentaires/réponses sont communs à tous les visiteurs et associés au compte connecté.
- Les documents justificatifs du formulaire ne sont pas encore téléversés.
- Le paiement des frais de publication n’est pas encore intégré ; la publication est donc immédiate après connexion.

PHP et MySQL ne sont pas installés dans l’environnement de développement actuel, donc l’API n’a pas pu être exécutée ici. La configuration ci-dessus est nécessaire avant de tester l’inscription ou d’ajouter une annonce.