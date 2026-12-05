# OPTCG FR

PWA (installable sur iPhone) de gestion d'une collection One Piece Card Game en version française : scanner de cartes, catalogue officiel VF, prix Cardmarket FR, manquants, doublons. Sauvegarde privée facultative via un petit service Node + Turso (`server/`).

## Stack

- React 19 + TypeScript, Vite 8, Tailwind 4, `vite-plugin-pwa`, Dexie (IndexedDB), React Router 7, `tesseract.js` (scan), Capacitor (iOS).
- Service de sauvegarde `server/` (TypeScript lancé par `tsx`, `@libsql/client`), hébergé sur Vercel.
- Tests Vitest (`tests/`, jsdom), lint oxlint (`.oxlintrc.json`). Node 22 en CI.

## Commandes

- `npm ci`, `npm run dev`, `npm run preview`.
- `npm test` : Vitest (147 tests, environ 35 s).
- `npm run lint` : oxlint (avertissements seulement, code de sortie 0).
- `npm run build` : `tsc -b && vite build` vers `dist/` ; `npm run backup:check` : typecheck du service.
- Données : `npm run data:cards`, `data:prices`, `data:hashes`, `data:images`, `data:all`, `data:audit`, `data:cardmarket-fr` (accès réseau à des sites externes).
- Sauvegarde locale : `npm run backup:setup` (une fois), `npm run backup:server` ; `npm run backup:build` prépare le paquet Vercel (voir `server/README.md`).

## Déploiement

- Oui : tout push sur `main` lance `.github/workflows/deploy.yml` (tests, `backup:check`, audit du catalogue, build) et publie sur GitHub Pages (https://skeox.github.io/optcg-fr/). Le même workflow tourne chaque jour à 06:15 UTC et commite lui-même les prix sur `main`.
- Le dépôt local prend donc du retard chaque jour : faire `git pull --ff-only` avant de travailler.
- Marqueurs de message de commit : `[refresh-prices]` (actualise les prix sur un push), `[export-catalogue]`, `[skip ci]` (pas de déploiement).
- Service de sauvegarde : déploiement manuel sur Vercel (`server/README.md`). App iOS : workflow `ios-ipa.yml` manuel ou tag `ios-*`.

## Conventions

- Commits en français, préfixe `data:`, `fix:`, `docs:` (« data: catalogue Cardmarket du AAAA-MM-JJ » est réservé au robot).

## Pièges

- `public/data/*.json` est généré par les scripts `data:*` et par la CI : ne pas l'éditer à la main.
- Variables (noms seulement) : `TURSO_DATABASE_URL`, `TURSO_AUTH_TOKEN`, `BACKUP_ACCESS_KEY_HASH`, `BACKUP_ALLOWED_ORIGINS`, `BACKUP_HOST`, `PORT` (dans `server/.env.local`), `BASE_PATH` (build), `CARDTRADER_TOKEN` (secret CI). Jamais de secret dans une variable `VITE_*`.
- `server/.env.local` et `server/recovery*.local.json` sont privés (ignorés par git) : ne jamais les afficher ni les commiter.
- Une copie locale vide ne doit jamais écraser la collection distante (garantie testée dans `tests/backup.test.ts`).

Les règles globales (`~/.codex/AGENTS.md`, importées aussi par Claude Code) s'appliquent en complément.
