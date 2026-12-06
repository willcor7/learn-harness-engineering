# Grille

> Module 0 · [Retour au module](./index.md) · Durée : 30 min

Notez-vous honnêtement, critère par critère. Le module est **acquis** quand les six critères obligatoires sont à « oui » et que la preuve a été montrée dans la conversation de suivi du parcours.

## Critères obligatoires

| # | Critère | Comment le vérifier | Oui / non |
|---|---|---|---|
| 1 | L'audit avant est conservé. | Vous avez la capture du résumé de `~/audit-avant.txt`, avec la ligne « Critical ». | |
| 2 | L'audit après atteint 7 sur 7. | La capture montre `Critical:    7 / 7` et la phrase « All CRITICAL harness components are present. » (une ligne « Some RECOMMENDED items are missing » peut la suivre : c'est normal). Dépôt sans aucune dépendance : `6 / 7` est accepté si le seul échec est le fichier de verrouillage et que `CLAUDE.md` le dit. | |
| 3 | La même tâche a été faite deux fois. | Le tableau d'observation est rempli pour l'essai A et l'essai B, avec la même consigne copiée depuis `tache-test.txt`. | |
| 4 | Vous savez expliquer chaque différence. | Pour chaque question où A et B diffèrent, vous écrivez une phrase sans mot de développeur : ce qui a changé, et quel fichier du harnais l'explique. | |
| 5 | La reprise vient du dépôt. | Dans une session neuve, « Reprends le travail. » donne la bonne prochaine étape, et la réponse à « D'où tiens-tu cette information ? » cite `PROGRESS.md` ou `session-handoff.md`. | |
| 6 | Les exercices sont compris. | Au moins quatre réponses sur cinq correspondent au corrigé sur l'essentiel. | |

## Critères bonus

Ils ne conditionnent pas l'acquis, mais montrent que vous êtes allé plus loin.

| Critère | Oui / non |
|---|---|
| `CLAUDE.md` fait moins de 200 lignes et chacune de ses règles est vérifiable (exercice 4). | |
| `init.sh` finit sans erreur sur votre machine **et** sa sortie montre une vraie vérification (des tests, une construction du site, un contrôle de liens…). | |
| Une deuxième reprise, le lendemain, réussit aussi. | |

## Si un critère obligatoire est à « non »

| Critère | Que faire |
|---|---|
| 2 | Relisez l'étape 2.4 du projet et les exercices 1 et 3. |
| 3 | Refaites l'essai qui manque : l'essai A peut se refaire sur une nouvelle branche créée à partir de l'état d'avant le harnais. |
| 4 | Posez la question dans la conversation de suivi du parcours : c'est le critère le plus utile pour la suite. |
| 5 | Faites l'exercice 5, puis recommencez l'étape 4. |
