# Historique des tâches

## 2026-11-05T11:56:39+01:00 — UX/UI Agent

- **Tâche** : Phase 1 — direction de design et design system du site Taloom (aucun code d'implémentation).
- **Contexte lu** : `context/project.md` (seul fichier de contexte disponible).
- **Livrable** : `context/design-direction.md` — 10 sections : palette, typographie, grille/espacement, composants, tokens, mouvement, wireframes, règles « très carré », accessibilité, points à valider.
- **Décisions proposées** : accent bleu encre `#1F4FD8` ; neutres froids ; Archivo (titres) + IBM Plex Sans (texte) via `next/font/google` ; grille 12 colonnes ; rayon `0` ; aucune ombre ; thèmes clair/sombre via `.dark` + `next-themes` (système par défaut, sans flash) ; animations limitées à 3 usages avec `prefers-reduced-motion`.
- **Contenus non inventés** : chiffres, résultats, certifications, coordonnées et tarifs restent `[À COMPLÉTER]`.
- **Points ouverts** : validation du logo, de la couleur d'accent, des captures projets, des chiffres sourcés, du duo typographique, du thème par défaut et de l'affichage public des fourchettes.
- **Fichiers créés** : `context/design-direction.md`, `context/task-history.md`.

## 2026-11-05T11:59:53+01:00 — Research Agent

- **Tâche** : Phase 1 — note de recherche technique (aucun code d'implémentation).
- **Contexte lu** : `context/project.md`, `context/design-direction.md`, `docs/product-spec-phase1.md`.
- **Livrable** : `context/technology-research.md` — comparatif 16 lignes, écarts au brief, 5 décisions, paquets épinglés, risques.
- **Décisions proposées** : Next.js 16.4.5 + React 19.3.1 ; TypeScript 6.0.3 (TS 7 incompatible avec typescript-eslint) ; Tailwind 4.3.4 ; Base UI 1.9.0 ; RHF 7.91.0 + Zod 4.6.7 ; JSON+Zod (MDX optionnel) ; react-pdf 4.9.0 ; Resend 6.37.0 ; Upstash 2.2.0 via abstraction ; next-intl 4.14.9 ; Vitest 5.1.0 + Playwright 1.64.1 ; ESLint 10.14.0 + Prettier 3.9.10 ; Vercel + Docker standalone ; GitHub Actions.
- **Points ouverts (client/architecte)** : Vercel vs Docker, JSON+Zod vs MDX, i18n maintenant vs plus tard, CSP nonce vs statique, Base UI vs Radix/shadcn.
- **Fichiers créés** : `context/technology-research.md`, `context/task-history.md` (mis à jour).

## 2026-11-05 — Initialisation du socle (Phase 2)

- **Tâche** : initialiser l'application, les tokens visuels, le layout, la navigation et la CI.
- **Socle** : Next.js 16.4.5, React 19.3.1, TypeScript strict 6.0.3, Tailwind CSS 4.3.4, next-intl, next-themes.
- **Écrans livrés** : accueil de démarrage bilingue, navigation responsive, thème clair/sombre et preuve Gestilok basée sur les faits fournis.
- **Contenu non inventé** : résultats chiffrés, tarifs, coordonnées, statut légal et captures restent à compléter.
- **Écart technique vérifié** : `localePrefix: 'always'` sert `/fr` et `/en`; `as-needed` bouclait sur `/` en test de production.
- **Validation** : `npm run lint`, `npm run typecheck`, `npm run format:check`, `npm run build` ; réponses HTTP FR/EN et en-têtes défensifs vérifiés.
- **Fichiers créés** : configurations d'application, `src/app`, `src/components`, `src/i18n`, `src/messages`, `Dockerfile`, CI et `README.md`.
- **Dépendances** : l'audit du lockfile signalait 10 avis modérés dus à `minimatch@10.2.6` dans les outils de développement ; override vers `11.0.1`, nouvel audit à zéro vulnérabilité. Évaluations CVE des dépendances directes et du correctif sans CVE connue.

## 2026-11-30T13:17:20+01:00 — Frontend Agent

- **Tâche** : page À propos — retrait de la photo du fondateur, mise à jour de son intitulé et ajout de deux formations vérifiées dans « Certifications et formations ».
- **Contexte lu** : `context/project.md`, `context/design-direction.md`, `context/technology-research.md`, `context/task-history.md`.
- **Fichiers applicatifs modifiés** : `src/app/[locale]/a-propos/page.tsx`, `src/messages/fr.json`, `src/messages/en.json`, `src/app/globals.css`.
- **Changements** : suppression de `next/image`, de `<Image>` et de la clé `founderPhotoAlt` (FR/EN) ; `founderRole` = `ingénieur logiciel | Développeur fullstack` en FR et EN ; carte fondateur restylée avec les tokens (plus de fond sombre codé en dur ni de dégradé), styles morts supprimés ; deux formations ajoutées en liste sémantique `<ul>/<li>` avec filets 1 px et responsive ≤ 600 px ; mention `[À COMPLÉTER]` retirée et phrase sur les certifications vérifiables adaptée ; `public/armel-bougma.png` conservé.
- **Validation** : `git diff --check`, `npm run lint`, `npm run typecheck`, Prettier ciblé sur les 4 fichiers : OK. `npm run format:check` global : échec sur 7 fichiers préexistants non modifiés (`confidentialite/page.tsx`, `realisations/[slug]/page.tsx`, `contact-form.tsx`, `project-gallery.tsx`, `services.ts`, `pricing/config.ts`, `pricing/engine.ts`) ; aucun fichier de cette tâche concerné. `npm run build` non lancé (consigne explicite).
- **Points d'attention QA** : vérifier le rendu 360/600/1440 px clair et sombre, l'association titre ↔ période, l'absence de photo/dégradé sur la carte fondateur, la conservation du H1 et l'absence de régression i18n sur `/fr/a-propos` et `/en/a-propos`. `next-env.d.ts` présente une modification préexistante (références `.next/dev/types/...`) non issue de cette tâche.

## 2026-11-30T13:22:05+01:00 — QA Agent

- **Tâche** : validation de la modification de la page « À propos » (retrait du portrait, intitulé du fondateur, certifications et formations).
- **Contexte lu** : `context/project.md`, `context/design-direction.md`, `context/task-history.md` (source de vérité).
- **Verdict** : **PASS** — aucun défaut bloquant, majeur ou mineur détecté dans le périmètre livré ; aucune correction demandée au Frontend.
- **Contenu exact** : `founderRole` = `ingénieur logiciel | Développeur fullstack` (U+007C, FR = EN) ; deux formations avec tiret cadratin U+2013 (`2024 – 2026`, `2023 – 2024`), associations diplôme ↔ période correctes ; `founderPhotoAlt` et `[À COMPLÉTER]` absents de la section formations ; H1 inchangé (`t("title")`) ; `trainings` présent et identique en FR/EN.
- **Références mortes** : `git grep` ne trouve plus `founderPhotoAlt`, `.founder-photo` ni `placeholder-card` dans le code applicatif ; seul `public/armel-bougma.png` reste (fichier conservé, sans référence, conformément au périmètre).
- **Design system** : nouveaux styles 100 % tokens (`--surface`, `--text`, `--text-secondary`, `--border`), filets 1 px, aucun border-radius décoratif, ombre, dégradé ni texte justifié ajouté ; grille responsive conservée (1 colonne ≤ 600 px, grille 0.8fr/1.2fr au-delà de 860 px) ; contrastes vérifiés : texte/surface 17,21:1 (clair) et 16,16:1 (sombre), secondaire/surface 7,09:1 et 7,16:1.
- **Accessibilité** : liste sémantique `<ul>/<li>` avec intitulé puis période dans le même élément (ordre visuel = ordre de lecture) ; hiérarchie de titres continue (`1,2,2,3…2,2`), un seul H1 ; focus global conservé (`2 px` accent + offset `2 px`) ; aucune information portée par la couleur seule.
- **Automatisations** : `git diff --check`, `npm run lint`, `npm run typecheck`, `npx prettier --check` sur les 4 fichiers modifiés : **OK**. `npm run format:check` global échoue sur 7 fichiers préexistants hors périmètre (`confidentialite/page.tsx`, `realisations/[slug]/page.tsx`, `contact-form.tsx`, `project-gallery.tsx`, `services.ts`, `pricing/config.ts`, `pricing/engine.ts`) : aucun n'est modifié par cette tâche.
- **Rendu HTML** : serveur Next existant sur `http://localhost:3000` (tentative sur 3100 refusée car serveur déjà actif) ; `/fr/a-propos` et `/en/a-propos` répondent 200 ; titre, intitulé, deux formations et périodes présents ; 0 balise `<img>` et aucune référence `armel-bougma` ; `[À COMPLÉTER]` absent du DOM visible et de la section formations (présent uniquement dans le payload RSC d'autres namespaces, inchangé).
- **Hors périmètre confirmé** : `next-env.d.ts` modifié à 13:08 avant les fichiers de la tâche (13:14/13:16), avec références `.next/dev/types/...` typiques d'un lancement en dev ; non causé par cette modification.
- **Aucun fichier applicatif modifié par le QA ; aucun commit effectué.**
