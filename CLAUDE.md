# CLAUDE.md

Ce fichier guide Claude Code (claude.ai/code) pour tout travail dans ce dépôt.

Règles de conception transverses (stack, nomenclature, identité visuelle / charte graphique, modèle d'accès,
langue, collecte de données pour l'IA) : `D:\OneDrive\97 - IA\UrBizia - Anthropic\Regles Generales de Conception des Modules UrBizia.md`
— à lire en premier, ce fichier ne couvre que ce qui est propre à SpotSan. Marche à suivre au démarrage d'une
conversation : `D:\OneDrive\97 - IA\UrBizia - Anthropic\Prompt de Demarrage.md`. Organisation du PC (anciens → nouveaux
chemins) : `D:\OneDrive\00 - Identité du PC\Organisation du PC - à lire par Claude.md`.

Le code vit ici (`D:\Dépôts\SpotSan`, hors OneDrive, ne jamais le recopier dans OneDrive) ; les documents du
chantier vivent dans `D:\OneDrive\97 - IA\UrBizia - Anthropic\`.

## Ce que c'est

**SpotSan** est la PWA grand public de constat terrain des toilettes publiques : carte, fiche sanitaire en
lecture seule, avis par étapes (un avis par personne et par lieu, amendable), photos à 3 niveaux, et le flux
**« Signaler une Incivilité ou un Vandalisme »**.

**Raison d'être pour UrBizia** : ce flux I&V (Incivilités et Vandalismes) constitue le jeu de données
d'entraînement des modules d'IA en aval (IRUM aujourd'hui). La carte et la fiche ne sont que la façade — voir les
règles générales, « Principe de collecte de données pour l'IA ». Toute décision touchant à la déclaration I&V
(facilité, qualité et quantité des photos, tags servant de labels) passe avant le confort des autres écrans.

SpotSan est l'un des deux seuls outils UrBizia à garder son propre écran d'entrée (avec EkoMa) : public, bouton
« Commencer », connexion de compte facultative dans l'appli. Il est conçu comme app autonome (exception à la
règle « IHM sous EkoMa »).

- URL : `https://gibruga.github.io/SpotSan/` — dépôt `GiBruGa/SpotSan` (public).
- Clé `tool_access.tool` : `pointsan_mobile` (clé historique, affichée « SpotSan » dans EkoMa ; volontairement pas
  renommée pour éviter une migration de données purement cosmétique).

## Historique et noms (ne pas s'y perdre)

- **PointSan est abandonné, remplacé par SpotSan.** « PointSan Mobile » (PWA mono-fichier) est devenu SpotSan v1
  (renommé en 2026-08), puis la refonte « V2 » (Svelte, comptes, photos à 3 niveaux) a pris la place de v1 le
  2026-08-29/30. « PointSan Desktop » est devenu **StatSan** (dépôt `GiBruGa/StatSan`) — voir son `CLAUDE.md`.
- Ancienne v1 : dépôt `GiBruGa/SpotSan-v1-archive` (archivé, lecture seule) — dossier local `D:\Dépôts\SpotSan-v1-archive`.
- Le « V2 » du plan de refonte (`docs/V2-PLAN.md`) est de l'histoire exacte, pas un nom de produit : l'appli
  s'appelle simplement SpotSan. Le numéro affiché (`APP_VERSION`, v9.0 au 2026-08-29) est celui de l'appli.
- Les noms de buckets Storage `PointSan-Photos` (public) et `PointSan-Incidents` (privé) ont été conservés tels quels
  (aucune migration pour un changement de nom cosmétique).

## Stack et commandes

Svelte 5 + Vite 8 + `vite-plugin-pwa` (service worker généré, manifeste maintenu à la main dans
`public/manifest.json`), Leaflet + `leaflet.markercluster` (npm, pas de CDN), `@supabase/supabase-js`,
`@tensorflow-models/blazeface` (floutage des visages côté client), `qrcode`.

```
npm ci          # une fois
npm run dev     # serveur de développement
npm run build   # build dans dist/ (ignoré par Git)
npm run preview # prévisualiser le build
```

Déploiement : GitHub Actions (`.github/workflows/deploy.yml`) construit et publie sur GitHub Pages à chaque
`push` sur `main`. `vite.config.js` fixe `base: '/SpotSan/'` — à garder cohérent avec le nom du dépôt.

## Structure

- `src/App.svelte` — écran racine, état `ecran` unique et navigation par historique (`allerA` / `history.back()`).
- `src/lib/components/` — écrans et composants (`Carte`, `FicheSanitaire`, `FormulaireAvis`, `SignalerIncivilite`,
  `Connexion`, `Inscription`, `SecuriserCompte`, `MesInformations`, `BandeauEntete`, `EchelleEtat`…).
- `src/lib/` — logique : `supabaseClient`, `auth`, `profil`, `sanitaires`, `avis`, `incidents`, `photos`,
  `anonymisation` (floutage des visages), `queueAvis` + `stockageHorsLigne` (file hors ligne sur IndexedDB, photos
  comprises), `geolocalisation`, `classification`, `identiteVisuelle` (logos lus dans `acronymes` à l'exécution),
  `version` (`APP_VERSION` + `CHANGELOG`), `retourFerme` (retour système géré par l'historique).
- `src/lib/config/` — `cellules.js` (configuration par genre : PMR, compactes, Enfant, urinoirs, douches), `statut.js`.
- `supabase/functions/` — Edge Functions `delete-own-account` et `retrouver-compte-par-telephone`.
- `docs/V2-PLAN.md` — plan de refonte, décisions actées et suivi lot par lot : **source de vérité de l'historique
  et des décisions** (les sections obsolètes y sont barrées et datées).
- `SpotSan Europe/` et `SpotSan Europe.zip` — extraction OSM internationale (table `toilettes_international`),
  **non versionnés** et non branchés dans l'appli.

## Données (Supabase `UrBizia-DataWareHouse`, `mnsfstjgrueyuvejfvvk`)

- `SanitaryBlocks_Inventory` : table **partagée avec StatSan** (StatSan en est la source de vérité) — jamais « propre à SpotSan ».
- Comptes : extension de `SitInZen_Users` (module badge, **ne pas modifier incidemment**) ; connexion téléphone +
  mot de passe avec code SMS (OTP). La clé technique d'un avis est l'UUID interne, pas le téléphone.
- `Sanitary_Reviews` : un avis par `(user_id, ub_id)`, `upsert` uniquement ; `configuration` (faits structurels) et
  `etats` (état, volatil) séparés. RPC `get_avis_summary(ub_id)` pour la synthèse.
- `Incident_Reports` + `Incident_Report_Tags` (multi-tags), taxonomie dans `Incivilites_Taxonomie` ; l'usager ne voit
  que les tags avec `propose_utilisateur = true`. Détails côté consommateur : `D:\Dépôts\IRUM\CLAUDE.md`.
- Seule la clé `anon` (publique) est dans le code ; la sécurité repose sur RLS + `has_tool_access`. Jamais de clé
  `service_role` dans ce dépôt.

## Conventions

- Français partout (textes, libellés, commentaires) ; identifiants de code en anglais acceptés. **Vouvoiement de
  rigueur** dans tous les textes adressés à l'utilisateur.
- « Incivilités et Vandalismes » toujours au pluriel dans les textes visibles (le nom de table `Incident_Reports` reste en anglais).
- Téléphones : international `+33 000 000 001`, local `0 000 000 01`.
- Lecture ≠ saisie : les infos remontées par d'autres sont en blocs non cliquables ; la saisie n'a lieu que dans les formulaires dédiés.
- Échelle d'état unique (👎 🙁 😐 🙂 👍, plus Abs / HS / Vide / Débordante selon l'élément) partout, y compris l'avis général.
  Le texte d'un bouton à fond fixe ne doit jamais hériter de la couleur du thème clair/sombre.
- Hors ligne d'abord : file locale, synchronisation différée, dégradation silencieuse — à préserver.
- Cible tactile ≥ 44 px pour toute action fréquente.
- Incrémenter `APP_VERSION` et ajouter une entrée au `CHANGELOG` (`src/lib/version.js`) pour tout changement visible.
- Identité visuelle : charte graphique UrBizia ; logo et icônes lus dans `acronymes` à l'exécution, jamais figés en dur
  (repli intégré dans `identiteVisuelleRepli.js`).

## Pièges connus

- Toutes les PWA UrBizia partagent l'origine `gibruga.github.io` : la session Supabase Auth (stockée dans
  `localStorage`) est donc partagée entre EkoMa, StatSan, FBS, RFQ et SpotSan. Décision d'isolation encore ouverte (voir `docs/V2-PLAN.md` §4.4).
- Les raccourcis PWA déjà installés ne suivent pas un changement d'adresse : toute modification d'URL ou de `base`
  impose de réinstaller.
- Le floutage ne détecte que les visages (pas les plaques d'immatriculation) et télécharge le modèle depuis un CDN
  au premier usage.
- La carte publique masque les sanitaires virtuels `UB-VERIA` / `UB-DETECIA` (essais IA).
