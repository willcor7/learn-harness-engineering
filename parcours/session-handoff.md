# Reprise de session

D'après le modèle `docs/en/resources/templates/session-handoff.md`.

## Vérifié maintenant

- Le registre du parcours existe : `parcours/feature_list.json`, `claude-progress.md`, ce fichier, `README.md`.
- Module 0 écrit dans `docs/fr/parcours/module-00-entree-sans-code/` et listé dans le menu français ; m00 est `in_progress`.
- Contrôles passés le 2026-12-06 : `npm ci`, `npm run anchors:check`, `npm run docs:build`.

## Changé à la dernière session

- Ajout de `docs/fr/parcours/` (page d'accueil du parcours et module 0), entrée « Parcours » dans le menu français de `docs/.vitepress/config.mts`, m00 à `in_progress` avec sa preuve et sa durée (8 h).

## Cassé ou non vérifié

- Les sessions Claude Code du projet, macOS et WSL n'ont pas pu être essayés : seul William peut le faire.
- Le sélecteur de langue du site pointe vers des pages `parcours` qui n'existent qu'en français.

## Prochaine étape

- Relecture faite et corrigée. Fusion de la demande dans `parcours` : décision de William.
- Ensuite, aider William à faire le module. Aucun autre module ne s'écrit avant sa preuve.
- Ce qui compte comme acquis : la preuve fournie par William et la grille réussie ; alors m00 passe à `passing` avec « preuve fournie le <date> ».
- Grille du marché : `parcours/grille-marche.md`. Propositions restantes à décider par William : 1 (ajouter un module « relire le code qu'un agent écrit ») et 3 (élargir m01 à la conformité). La proposition 2 (remonter m06) est faite.
- À ne pas changer : la branche `main`, et les leçons existantes du cours.

## Commandes

- Démarrage : lire les trois fichiers de `parcours/`.
- Vérification : `npm ci --replace-registry-host=always --registry=https://registry.npmjs.org/ && npm run anchors:check && npm run docs:build`.
