# CMEGC — Plateforme d'Appel, Scan & Correction IA

Application web autonome (1 seul fichier `index.html`, installable sur téléphone en PWA) conçue pour permettre aux enseignants de **faire l'appel**, **scanner les copies manuscrites**, **corriger automatiquement avec l'IA** (tampons `V` / `0` et commentaires) et **exporter les résultats** (PDF annotés, CSV Excel et archive ZIP).

---

## Démarrage rapide pour les collègues (2 minutes)

1. Ouvrez l'application : **`https://moujidi-prog.github.io/CMEGC/`**
2. **Fenêtre d'identification** : saisissez votre **email académique** et le nom de votre **module** (ex. `MECANIQUE_DES_SOLS`, `BIOLOGIE`, etc.).
   * Si vous laissez le champ module vide, la session par défaut sera **`EXAM_2026`** (et s'adaptera automatiquement à l'année en cours).
   * Vous pourrez changer de module à tout moment en cliquant sur le badge en haut à droite.
3. **Confidentialité** : toutes vos données (étudiants, copies, barème et clés API) sont stockées **localement sur votre propre appareil**. Personne d'autre n'y a accès et vous ne partagez aucun quota avec vos collègues.

---

## 1. Configurer l'IA (dans l'onglet **Barème**)

Chaque enseignant utilise **sa propre configuration API gratuite**. Vous avez **2 choix** :

### Option A — Mode rapide (1 minute, 1 seule clé)
1. Créez une clé API gratuite sur [**aistudio.google.com**](https://aistudio.google.com/) (*Get API key*).
2. Dans **CMEGC → Barème → Clé API Google Gemini**, collez votre clé (`AIza...`) et cliquez sur **Enregistrer**.

### Option B — Mode complet Multi-API (recommandé, bascule automatique)
Pour ne jamais être bloqué par les quotas d'un seul fournisseur, vous pouvez connecter votre propre projet gratuit **Supabase** avec l'Edge Function `grade-copy` :
1. Créez un projet gratuit sur [**supabase.com**](https://supabase.com/).
2. Ajoutez vos clés gratuites dans **Edge Functions → Secrets** :
   * `GEMINI_API_KEY` (Google AI Studio)
   * `GROQ_API_KEY` ([console.groq.com](https://console.groq.com/)) — secours rapide
   * `OPENROUTER_API_KEY` ([openrouter.ai](https://openrouter.ai/)) — modèles gratuits `:free`
   * `MISTRAL_API_KEY` ([console.mistral.ai](https://console.mistral.ai/)) — plan gratuit *Experiment*
3. Déployez l'Edge Function **`grade-copy`** (et désactivez **Verify JWT** dans *Settings*).
4. Dans **CMEGC → Barème → Moteur Supabase**, collez votre **Project URL** et votre clé **`anon` / public**, puis cliquez sur **Enregistrer Supabase**.

> L'application basculera automatiquement dans l'ordre : **Gemini → Groq → OpenRouter → Mistral**.

---

## 2. Préparer votre examen (onglet **Barème**)

1. **Liste des étudiants** : cliquez sur **Importer Excel / CSV** (Colonne A : *Code Apogée*, Colonne B : *Nom & Prénom*).
2. **Sujet & Corrigé** : importez votre examen et/ou corrigé (`.pdf`, `.docx` ou image) puis cliquez sur **Extraire réponses (IA)** (ou saisissez les questions/points directement à la main).
3. Cliquez sur **Enregistrer les réponses**.

---

## 3. Utilisation au quotidien

1. **Onglet *Appel & Scan*** :
   * Sélectionnez un étudiant, marquez-le **Absent — Suivant** ou cliquez sur **Présent — Scanner** (caméra ou import de photos).
   * Cliquez sur **Corriger toute la copie (IA)** pour obtenir les notes, les commentaires et les tampons **`V` (juste)** / **`0` (faux)**.
   * Vous pouvez aussi enregistrer plusieurs copies et cliquer sur **Corriger tout maintenant**.
2. **Onglet *Notes*** :
   * Consultez la moyenne, le min/max, le taux de réussite et l'histogramme.
   * Cliquez sur **Voir** sur une copie pour modifier les notes à la main, poser des tampons `V`/`0`, ajouter/effacer des pages ou transférer la copie.
   * Exportez toute la promotion en **Export CSV Excel** ou **Export tous PDF (.zip)**.

---

## 4. Sauvegarde & Google Drive (Optionnel)

**Google Drive n'est pas obligatoire** pour utiliser CMEGC.
* **Sans Drive** : utilisez les boutons **Exporter JSON** et **Charger JSON** dans l'onglet **Barème** pour sauvegarder ou transférer votre session entre votre téléphone et votre PC.
* **Avec Drive (optionnel)** : si vous souhaitez synchroniser automatiquement vos copies via votre Google Drive, ajoutez votre **Client ID Google OAuth** dans **Barème → Synchronisation directe Google Drive**, puis cliquez sur **Connecter Drive**.

---

## Fichiers du dépôt

* **`index.html`** : Application complète autonome (HTML + Tailwind CSS + JavaScript).
* **`manifest.json`** : Configuration PWA pour installer l'application sur l'écran d'accueil du téléphone.
* **`grade-copy.ts`** : Code de l'Edge Function Supabase (IA multi-fournisseurs).
* **`README.md`** : Ce guide d'utilisation pour les enseignants.
