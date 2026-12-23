# CMEGC
CMEGC — Plateforme d'Appel, Scan & Correction IA

Application web autonome (1 seul fichier index.html) conçue pour permettre aux enseignants de faire l'appel, scanner les copies manuscrites sur téléphone, corriger automatiquement avec l'IA Google Gemini et synchroniser toutes les copies via Google Drive (un dossier dédié par session d'examen).

Fichiers du dépôt

index.html : Application complète (HTML + Tailwind CSS + JavaScript).

manifest.json : Permet d'installer l'application sur l'écran d'accueil du téléphone (PWA).

README.md : Ce guide d'installation et d'utilisation.

1. Déploiement sur GitHub Pages

Déposez index.html, manifest.json et README.md dans votre dépôt GitHub (ex: moujidi-prog/CMEGC).

Allez dans Settings → Pages et sélectionnez la branche main (/root).

Votre application est accessible sur https://<votre-pseudo>.github.io/CMEGC/.

2. Configuration initiale (dans l'onglet Barème)

Clé API Google Gemini : collez votre clé AIza... et cliquez sur Enregistrer (modèle utilisé : gemini-flash-latest).

Liste des étudiants : cliquez sur Importer Excel / CSV (colonne A : Code Apogée, colonne B : Nom & Prénom).

Barème de l'examen :

Par défaut : Q1 (4 pts), Q2 (6 pts), Q3 (6 pts), Q4 (6 pts) — Total : 22 pts.

Vous pouvez aussi importer un Examen ou un Corrigé (.pdf, .docx, image) et cliquer sur Extraire réponses (IA).

Cliquez sur Enregistrer les réponses (une copie de secours automatique est conservée dans le navigateur).

3. Obtenir votre Client ID Google OAuth (gratuit, une seule fois)

Cette étape prend environ 3 minutes et permet la synchronisation directe avec votre Google Drive.

Créer un projet sur Google Cloud

Allez sur console.cloud.google.com et connectez-vous avec votre compte Google (personnel ou académique @ump.ac.ma).

En haut à gauche, cliquez sur le sélecteur de projet → Nouveau projet.

Donnez-lui un nom (ex : CMEGC) puis cliquez sur Créer.

Activer l'API Google Drive

Dans la barre de recherche en haut, tapez Google Drive API.

Cliquez sur Google Drive API puis sur le bouton bleu Activer.

Configurer l'écran de consentement OAuth

Dans le menu de gauche, allez dans API et services → Écran de consentement OAuth (ou Google Auth Platform).

Choisissez Externe → Créer.

Remplissez uniquement les champs obligatoires :

Nom de l'application : CMEGC

Adresse e-mail d'assistance et Coordonnées du développeur : votre adresse e-mail.

Cliquez sur Enregistrer et continuer jusqu'au bout.

(Important) Si l'application est en mode « Test », ajoutez votre adresse e-mail (et celles de vos collègues si besoin) dans la section Utilisateurs tests.

Créer le Client ID OAuth

Allez dans API et services → Identifiants (Credentials).

Cliquez en haut sur + Créer des identifiants → ID client OAuth.

Dans Type d'application, choisissez Application Web.

Dans la section Origines JavaScript autorisées, cliquez sur + Ajouter un URI et collez l'adresse exacte de votre site GitHub Pages :

https://moujidi-prog.github.io


(Sans le /CMEGC/ à la fin, et sans barre oblique / finale.)

Cliquez sur Créer.

Copier et coller dans CMEGC

Une fenêtre s'affiche avec votre ID client (ex : 1234567890-abcdef.apps.googleusercontent.com).

Copiez-le.

Dans CMEGC, allez dans l'onglet Barème, collez-le dans Synchronisation directe Google Drive → Client ID Google OAuth, puis cliquez sur Enregistrer Client ID.

4. Synchronisation directe Google Drive (PC ↔ Téléphone)

Chaque enseignant utilise son propre compte Google Drive et le dossier est nommé automatiquement selon la session ouverte (ex: SEDIMENTOLOGY, MECANIQUE_SOLS, etc.) :

Mode Direct (recommandé) :

Après avoir enregistré votre Client ID Google OAuth, cliquez sur Connecter Drive en haut à droite sur le PC et sur le Téléphone.

L'application crée/retrouve automatiquement le dossier <SESSION> et synchronise Session_<SESSION>.json directement à l'intérieur de l'application.

Mode Partage rapide (sans OAuth) :

Sur téléphone, utilisez le bouton Drive (<SESSION>) après avoir scanné une copie pour l'enregistrer dans votre Google Drive.

Sur PC, importez le fichier via Barème → Charger JSON / Drive.

5. Utilisation au quotidien

Changer de session : cliquez sur le badge vert en haut à droite (SEDIMENTOLOGY).

Appel & Scan : sélectionnez un étudiant, marquez-le Absent ou photographiez ses pages, puis cliquez sur Drive, Envoyer au PC ou Terminer et corriger.

Notes & Détail d'une copie :

Consultez la moyenne, le min/max, le taux de réussite et l'histogramme.

Cliquez sur Voir pour ouvrir la copie : Visionner la copie, + Ajouter des pages, Transférer la copie, Re-corriger, Export PDF annoté ou Drive (PDF).

Exportez toute la promotion en CSV Excel ou en archive ZIP de PDF.
