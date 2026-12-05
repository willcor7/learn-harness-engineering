# Reprise de session

D'après le modèle `docs/en/resources/templates/session-handoff.md`.

## Vérifié maintenant

- Le registre du parcours existe : `parcours/feature_list.json` (dix modules, tous `not_started`), `claude-progress.md`, ce fichier, `README.md`.
- Contrôles passés le 2026-12-05 : `npm ci`, `npm run anchors:check`, `npm run docs:build`.

## Changé à la dernière session

- Ajout du dossier `parcours/` uniquement. Aucune leçon écrite, aucun fichier du cours modifié.

## Cassé ou non vérifié

- Aucun module n'a encore de preuve attendue ni de durée.
- L'ordre des modules est celui de l'audit du 2026-12-05 ; William peut le changer.

## Prochaine étape

- Grille du marché écrite le 2026-12-05 (`parcours/grille-marche.md`) : trois propositions attendent la décision de William (ajouter un module « relire le code qu'un agent écrit », remonter le module 6, élargir le module 1 à la conformité). Rien n'est reporté dans `feature_list.json` tant qu'il n'a pas décidé.

- Fixer la cible avec William (ordre des trois premiers modules, langue), puis relever la grille du marché.
- Ensuite : écrire le module 0, « Comment rendre un agent fiable sur mon propre dépôt quand je ne lis pas le code ? », en définissant sa preuve avant la leçon.
- Ce qui compte comme acquis : la preuve fournie par William et la grille réussie.
- À ne pas changer : la branche `main`, et les leçons existantes du cours.

## Commandes

- Démarrage : lire les trois fichiers de `parcours/`.
- Vérification : `npm ci && npm run anchors:check && npm run docs:build`.
