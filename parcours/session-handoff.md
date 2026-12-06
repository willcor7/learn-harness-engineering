# Reprise de session

D'après le modèle `docs/en/resources/templates/session-handoff.md`.

## Vérifié maintenant

- Le registre du parcours existe : `parcours/feature_list.json` (dix modules, tous `not_started`), `claude-progress.md`, ce fichier, `README.md`.
- Contrôles passés le 2026-12-05 : `npm ci`, `npm run anchors:check`, `npm run docs:build`.

## Changé à la dernière session

- `feature_list.json` : ordre des modules (champ `priority`) ; m06 passe 3e. Journal : langue et ordre notés. Aucun fichier du cours modifié.

## Cassé ou non vérifié

- Aucun module n'a encore de preuve attendue ni de durée.
- Ordre fixé par William le 2026-12-06 : m00, m01, m06, puis m02 à m05, m07 à m09. Il peut encore le changer.

## Prochaine étape

- Cible fixée (langue : français d'abord ; ordre ci-dessus). Propositions restantes de la grille du marché : à décider par William.
- Grille du marché : `parcours/grille-marche.md`. Propositions restantes : 1 (ajouter un module « relire le code qu'un agent écrit ») et 3 (élargir m01 à la conformité). La proposition 2 (remonter m06) est faite.
- Ensuite : écrire le module 0, « Comment rendre un agent fiable sur mon propre dépôt quand je ne lis pas le code ? », en définissant sa preuve avant la leçon.
- Ce qui compte comme acquis : la preuve fournie par William et la grille réussie.
- À ne pas changer : la branche `main`, et les leçons existantes du cours.

## Commandes

- Démarrage : lire les trois fichiers de `parcours/`.
- Vérification : `npm ci && npm run anchors:check && npm run docs:build`.
