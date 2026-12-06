# Journal du parcours

Journal de session, d'après le modèle `docs/en/resources/templates/claude-progress.md`. Chaque fil le lit au début et ajoute une entrée avant sa demande de fusion. Le dépôt est public : aucune donnée personnelle, aucune preuve brute.

## État vérifié

- Racine : dossier `parcours/` du dépôt, branche `parcours`.
- Démarrage : lire `feature_list.json`, ce journal et `session-handoff.md`.
- Contrôles avant fusion (ceux de la CI) : `npm ci`, `npm run anchors:check`, `npm run docs:build`.
- Modules acquis : 0 sur 10.
- Module en cours : m00 Entrée sans code, écrit le 2026-12-06 (`in_progress`) ; la preuve de William est attendue.
- Blocage : aucun.
- Langue du parcours : français d'abord. La version anglaise d'un module s'écrit seulement si William décide de le proposer à walkinglabs.
- Ordre des trois premiers modules : m00 Entrée sans code, m01 Sécurité des agents, m06 Agents hors du code.

## Sessions

### Session 001 — Installer le harness du parcours

- Date : 2026-12-05
- But : créer le registre du parcours sur la branche `parcours`.
- Fait : création de `parcours/README.md`, `feature_list.json` (dix modules, tous `not_started`), `claude-progress.md`, `session-handoff.md`. Aucun fichier existant du cours modifié.
- Contrôles lancés : `npm ci`, `npm run anchors:check`, `npm run docs:build` (résultats dans la demande de fusion).
- Preuve : sans objet (aucun module).
- Risque ou question ouverte : la preuve attendue et la durée de chaque module restent à définir, module par module, avant l'écriture de sa leçon.
- Étape suivante : fil « Fixer la cible » (ordre des modules, langue) et fil « Grille du marché ».

### Session 002 — Fixer la cible

- Date : 2026-12-06
- But : recueillir les décisions de William sur la cible du parcours.
- Fait : cinq décisions prises dans la conversation du projet. Seules la langue et l'ordre entrent dans le dépôt ; les trois autres réponses sont personnelles et restent dans le projet.
- Langue : français d'abord, anglais seulement pour proposer un module à walkinglabs.
- Ordre : m00 Entrée sans code, m01 Sécurité des agents, m06 Agents hors du code (remonté de la 7e à la 3e place), puis m02, m03, m04, m05, m07, m08, m09. Les identifiants des modules ne changent pas ; seul le champ `priority` change.
- Contrôles lancés : `npm ci`, `npm run anchors:check`, `npm run docs:build` (résultats dans la demande de fusion).
- Preuve : sans objet (aucun module).
- Risque ou question ouverte : les autres propositions de la grille du marché (module « relire le code », sécurité élargie à la conformité) restent à décider par William.
- Étape suivante : écrire le module 0, en définissant sa preuve avant la leçon.

### Session 003 — Écrire le module 0

- Date : 2026-12-06
- But : écrire le module 0, « Comment rendre un agent fiable sur mon propre dépôt quand je ne lis pas le code ? ».
- Preuve définie avant la leçon : audit avant et après (7 / 7 critiques), même tâche faite deux fois avec un tableau d'observation, reprise dans une session neuve qui cite le fichier de reprise. Montrée dans la conversation du projet, jamais dans le dépôt.
- Fait : `docs/fr/parcours/index.md` et `docs/fr/parcours/module-00-entree-sans-code/` (présentation, leçon, projet, cinq exercices avec corrigé, grille ; durée estimée 8 h). Entrée « Parcours » dans le menu français de `docs/.vitepress/config.mts`. m00 passe à `in_progress` dans `feature_list.json`.
- Essayé sur un dépôt jetable (Linux) : `audit-harness.sh` avant (2 / 7 critiques) et après (7 / 7), `create-harness.mjs --agent-file CLAUDE.md`, les commandes `git` du projet. Non essayé : les sessions Claude Code elles-mêmes, macOS, WSL.
- Constats sur les outils du cours : l'audit cherche des mots anglais (un `CLAUDE.md` en français échoue au contrôle « what is this system? » sans un titre `Overview`) ; `create-harness.mjs` écrit `progress.md` alors que l'audit cherche `PROGRESS.md` (sans effet sur macOS, échec sous Linux). Les deux sont expliqués dans les exercices 1 et 3.
- Contrôles lancés : `npm ci`, `npm run anchors:check`, `npm run docs:build` (résultats dans la demande de fusion).
- Relecture par un second fil (une passe, 16 remarques dont 2 bloquantes) : les 16 sont corrigées, aucune écartée. Principales : la phrase « All CRITICAL… » n'est pas la dernière ligne de l'audit ; le contrôle critique « fichier de verrouillage des dépendances » n'était pas expliqué (un dépôt sans dépendances reste à 6 / 7, accepté par la grille) ; mots techniques non définis.
- Risque ou question ouverte : le sélecteur de langue du site propose des pages `parcours` dans les autres langues, qui n'existent pas.
- Étape suivante : relecture, puis William fait le module sur son dépôt et montre la preuve.

### Session 004 — Grille du marché

- Date : 2026-12-05
- But : relever les compétences demandées par les offres à distance « AI engineer », « AI architect », « AI automation engineer » et les rattacher aux modules.
- Fait : `parcours/grille-marche.md` (44 pages lues, 19 offres gardées, 12 échecs, 13 écartées ; grille compétences vers modules ; trois propositions). `feature_list.json` non modifié.
- Contrôles lancés : `npm ci`, `npm run anchors:check`, `npm run docs:build` (résultats dans la demande de fusion).
- Preuve : sans objet (aucun module).
- Risque ou question ouverte : les sites d'offres sont bloqués pour les commandes du terminal ; seul l'outil de lecture web passe, parfois sur une copie de quelques jours. Python et TypeScript (13 et 10 offres sur 19) ne sont couverts par aucun module.
- Étape suivante : la proposition 2 (remonter m06) est déjà appliquée par la session 002 ; William décide des propositions 1 et 3 de `grille-marche.md`, une à la fois, sans ouvrir de nouveau module avant la preuve du module 0.
