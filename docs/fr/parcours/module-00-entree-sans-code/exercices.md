# Exercices

> Module 0 · [Retour au module](./index.md) · Durée : 1 h 30

Cinq situations que vous risquez de rencontrer pendant le projet. Répondez par écrit, en deux ou trois phrases, avant d'ouvrir le corrigé.

## Exercice 1. L'audit ne comprend pas votre français

Votre `CLAUDE.md` commence ainsi :

```text
# Suivi des importations

Ce projet est un outil qui suit les conteneurs d'un import de marchandises.
```

L'audit répond pourtant :

```text
[FAIL] [CRITICAL] Instructions file answers 'what is this system?' in first 10 lines
```

Pourquoi, et que changez-vous ?

<details>
<summary>Corrigé</summary>

L'audit ne comprend pas le texte : il cherche dans les dix premières lignes des mots anglais précis (*project*, *system*, *service*, *app*, *what*, *overview*…). « Projet » n'est pas « project ». Votre description est bonne, c'est l'outil qui est limité.

Ajoutez dans les dix premières lignes un titre `## Overview (vue d'ensemble)`. Le mot *overview* suffit à l'audit, et le texte reste en français pour vous.

À retenir : un outil d'audit vérifie des signes, pas le sens. Quand il échoue, demandez-vous d'abord ce qu'il cherche exactement.

</details>

## Exercice 2. Deux fichiers de consignes

Sur un dépôt qui avait déjà un `CLAUDE.md`, quelqu'un a lancé `create-harness.mjs` sans l'option `--agent-file CLAUDE.md`. Le dépôt contient maintenant `CLAUDE.md` (vos anciennes consignes) et `AGENTS.md` (les nouvelles règles du harnais). Quelles consignes Claude Code suit-il ? Que faites-vous ?

<details>
<summary>Corrigé</summary>

Claude Code lit `CLAUDE.md` **à la place** de `AGENTS.md` quand les deux existent, sauf réglage contraire (documentation *How Claude remembers your project*, contrôlée le 2026-12-06). Les nouvelles règles du harnais sont donc ignorées, alors que l'audit, lui, peut être satisfait.

Demandez à l'agent : « Fusionne le contenu utile de AGENTS.md dans CLAUDE.md, en restant sous 200 lignes, puis supprime AGENTS.md. » Vérifiez ensuite que `AGENTS.md` n'existe plus avec `ls`.

À retenir : un fichier de consignes que l'agent ne lit pas n'a aucun effet. Vérifiez toujours lequel est lu.

</details>

## Exercice 3. PROGRESS.md « manque » alors qu'il est là

L'audit répond `[FAIL] [CRITICAL] PROGRESS.md exists at repo root`. Pourtant `ls` montre bien un fichier `progress.md`. Que se passe-t-il ?

<details>
<summary>Corrigé</summary>

C'est une question de majuscules. L'audit cherche `PROGRESS.md` en majuscules ; l'outil de création a écrit `progress.md` en minuscules.

Sur un Mac, le disque ne distingue pas par défaut les majuscules des minuscules (Apple, *Apple File System Guide, FAQ* : « case-insensitive being the default », <https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/APFS_Guide/FAQ/FAQ.html>, contrôlé le 2026-12-06) : les deux noms désignent le même fichier, et l'audit passe. Sous Linux et sous WSL, ce sont deux noms différents : l'audit échoue.

Demandez à l'agent : « Renomme progress.md en PROGRESS.md avec git mv, et mets à jour les fichiers qui citent l'ancien nom. »

À retenir : le même dépôt peut passer un contrôle sur une machine et l'échouer sur une autre. Quand un résultat change d'une machine à l'autre, cherchez ce qui diffère entre les machines.

</details>

## Exercice 4. Trier les règles

Voici six règles proposées pour un `CLAUDE.md`. Lesquelles garderiez-vous ? Réécrivez les autres pour qu'elles deviennent vérifiables.

1. Sois prudent avec le code.
2. Lance `./init.sh` ; il doit finir sans erreur avant que tu dises qu'une tâche est finie.
3. Respecte les bonnes pratiques.
4. Ne modifie jamais le fichier `.env` (il contient les mots de passe).
5. Travaille sur une seule fonctionnalité de `feature_list.json` à la fois.
6. Fais attention à la sécurité.

<details>
<summary>Corrigé</summary>

À garder : **2, 4 et 5**. Pour chacune, vous pouvez constater dans la session ou avec `git diff --stat` si elle a été respectée.

À réécrire : **1, 3 et 6**. Personne ne peut vérifier « prudent », « bonnes pratiques » ou « attention ». Exemples de réécriture :

- 1 → « Ne modifie que les fichiers nécessaires à la tâche demandée ; liste-les à la fin. »
- 3 → « Avant de dire "fini", lance la commande de la section Verification et montre sa dernière ligne. »
- 6 → « N'écris jamais de mot de passe ni de clé d'accès dans un fichier suivi par Git. »

La documentation de Claude Code le rappelle : `CLAUDE.md` est du contexte, pas une configuration imposée, d'où l'intérêt de consignes concrètes qu'on peut contrôler. Le module 1 (sécurité des agents) montrera comment rendre certaines de ces règles réellement bloquantes.

</details>

## Exercice 5. Une reprise trop belle

À l'étape 4, l'agent donne la bonne prochaine étape. Vous demandez « D'où tiens-tu cette information ? » et il répond : « Je me souviens de notre dernière session. » Le test est-il réussi ? Que faites-vous ?

<details>
<summary>Corrigé</summary>

**Non.** La reprise doit venir du dépôt, pas de la mémoire de l'agent. Deux explications possibles :

- vous avez ouvert la session avec `claude --continue` ou `/resume`, qui rouvrent l'ancienne conversation ;
- la **mémoire automatique** de Claude Code a gardé des notes de la session précédente (documentation *How Claude remembers your project*, contrôlée le 2026-12-06).

Que faire :

1. Quittez avec `/exit` et relancez avec `claude` seul.
2. Tapez `/memory` pour voir ce que la mémoire automatique contient sur ce projet.
3. Recommencez le test et posez la question de contrôle. La bonne réponse cite `PROGRESS.md` ou `session-handoff.md`.

Si l'agent répond juste mais ne lit aucun fichier, c'est le signe que la section « Début de session » de `CLAUDE.md` est trop vague : demandez-lui de la rendre explicite.

À retenir : un bon résultat obtenu pour une mauvaise raison ne prouve rien. C'est le même réflexe qu'en sécurité : on vérifie le chemin, pas seulement l'arrivée.

</details>
