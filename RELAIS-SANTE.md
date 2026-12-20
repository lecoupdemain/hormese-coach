# Santé automatique : le relais personnel (sans Mac)

Principe : ton iPhone lit Santé (Raccourci), envoie les chiffres à TON petit relais Cloudflare (gratuit), et l'appli Hormèse les récupère toute seule à chaque ouverture. Plus de copier-coller. Les données ne vont que dans ton compte Cloudflare, pas chez Gemini (relais séparé), et sont effacées au bout de 60 jours.

Je n'ai pas pu tester sur un vrai iPhone. Le relais et l'appli ont été testés avec des données simulées.

## 1. Créer le relais (10 minutes, une seule fois)
1. cloudflare.com > **Workers & Pages > KV > Create** : crée un espace nommé `sante`.
2. **Workers & Pages > Create > Worker**, nomme-le `hormese-sante`, **Deploy**, puis **Edit code** : remplace tout par `outils/RelaisSante/worker.js`, **Deploy**.
3. Worker > **Settings > Bindings > Add > KV namespace** : nom de variable `SANTE`, espace `sante`.
4. **Settings > Variables and secrets** :
   - `SANTE_TOKEN` (Secret) : un mot de passe long de ton choix (30 caractères ou plus).
   - `ALLOWED_ORIGIN` (Texte) : `https://lecoupdemain.github.io`
5. Note l'adresse du Worker, du type `https://hormese-sante.TON-COMPTE.workers.dev`.

## 2. Brancher l'appli
Onglet **Moi > Synchronisation automatique** : colle l'adresse et le jeton, puis « Enregistrer et tester ». Message attendu : « Connecté ».

## 3. Raccourci « HormeseEnvoi »
Dans Raccourcis, nouveau raccourci :
1. **Date actuelle**, puis **Formater la date** au format personnalisé `yyyy-MM-dd` → variable `jour`.
2. Les mêmes lectures Santé que dans RACCOURCIS-SANTE.md (sommeil, cœur au repos, variabilité, poids, énergie active), chacune dans sa variable.
3. **Obtenir le contenu de l'URL** : l'adresse du Worker + `/sante`
   - Méthode **POST**
   - En-tête : `X-Token` = ton jeton
   - Corps de la requête : **JSON**, avec les champs `date` (= jour), `sleep`, `rhr`, `hrv`, `weight`, `active` (nombres, en texte accepté).
4. Facultatif : **Afficher la notification** « Santé envoyée ».

## 4. Automatiser
Raccourcis > **Automatisation > Personnelle > Alarme** > « Est arrêtée » > Exécuter `HormeseEnvoi`, avec **Exécuter immédiatement** (sans demander). Chaque matin, ton réveil envoie Santé, et l'appli s'actualise à l'ouverture.

## Limites
- Pas de lecture « en direct » : les données partent quand le Raccourci tourne (réveil, ou à la main).
- Le sommeil de la nuit n'est complet qu'après le réveil, d'où l'alarme comme déclencheur.
- Le jeton protège contre les curieux, garde-le privé.
