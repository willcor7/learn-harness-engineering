# Journal du parcours

Journal de session, d'après le modèle `docs/en/resources/templates/claude-progress.md`. Chaque fil le lit au début et ajoute une entrée avant sa demande de fusion. Le dépôt est public : aucune donnée personnelle, aucune preuve brute.

## État vérifié

- Racine : dossier `parcours/` du dépôt, branche `parcours`.
- Démarrage : lire `feature_list.json`, ce journal et `session-handoff.md`.
- Contrôles avant fusion (ceux de la CI) : `npm ci`, `npm run anchors:check`, `npm run docs:build`.
- Modules acquis : 0 sur 10.
- Module en cours : aucun.
- Blocage : aucun.

## Sessions

### Session 001 — Installer le harness du parcours

- Date : 2026-12-05
- But : créer le registre du parcours sur la branche `parcours`.
- Fait : création de `parcours/README.md`, `feature_list.json` (dix modules, tous `not_started`), `claude-progress.md`, `session-handoff.md`. Aucun fichier existant du cours modifié.
- Contrôles lancés : `npm ci`, `npm run anchors:check`, `npm run docs:build` (résultats dans la demande de fusion).
- Preuve : sans objet (aucun module).
- Risque ou question ouverte : la preuve attendue et la durée de chaque module restent à définir, module par module, avant l'écriture de sa leçon.
- Étape suivante : fil « Fixer la cible » (ordre des modules, langue) et fil « Grille du marché ».

### Session 002 — Grille du marché

- Date : 2026-12-05
- But : relever les compétences demandées par les offres à distance « AI engineer », « AI architect », « AI automation engineer » et les rattacher aux modules.
- Fait : `parcours/grille-marche.md` (44 pages lues, 19 offres gardées, 12 échecs, 13 écartées ; grille compétences vers modules ; trois propositions). `feature_list.json` non modifié.
- Contrôles lancés : `npm ci`, `npm run anchors:check`, `npm run docs:build` (résultats dans la demande de fusion).
- Preuve : sans objet (aucun module).
- Risque ou question ouverte : les sites d'offres sont bloqués pour les commandes du terminal ; seul l'outil de lecture web passe, parfois sur une copie de quelques jours. Python et TypeScript (13 et 10 offres sur 19) ne sont couverts par aucun module.
- Étape suivante : William décide des trois propositions de `grille-marche.md`, une à la fois.
