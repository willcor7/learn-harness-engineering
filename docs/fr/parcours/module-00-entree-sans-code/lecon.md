# Leçon. Comment rendre un agent fiable sur mon propre dépôt quand je ne lis pas le code ?

> Module 0 · [Retour au module](./index.md) · Lecture : 1 heure

## La situation

Vous avez construit avec Claude un outil personnel de suivi de tâches. Il marche, vous l'utilisez tous les jours. Un lundi matin, vous ouvrez une nouvelle session pour ajouter une petite chose.

Il se passe alors trois choses que vous connaissez sans doute :

- Vous passez dix minutes à réexpliquer ce qu'est l'outil, ce qui a été fait vendredi, ce qu'il ne faut pas toucher.
- L'agent annonce « C'est fait ». Le soir, une autre partie de l'outil ne marche plus. Personne n'avait vérifié.
- Il a aussi « amélioré » deux fichiers que vous ne lui aviez pas demandé de toucher.

Vous ne lisez pas le code, donc vous ne pouvez pas tout relire derrière lui. La réponse de ce module : **ce n'est pas à vous de tout contrôler, c'est au dépôt de porter les règles, l'état et la vérification**. Vous, vous contrôlez que ces trois choses existent et qu'elles servent.

## Huit mots, définis une fois

- **Agent** : un modèle d'IA qui ne se contente pas de répondre, mais agit : il lit des fichiers, lance des commandes, modifie le projet. Ici, Claude Code.
- **Session** : une conversation avec l'agent, du premier message jusqu'à la fermeture ou à la commande `/clear`. Chaque session commence avec une mémoire vide.
- **Contexte** : tout ce que l'agent a sous les yeux pendant une session : vos messages, les fichiers lus, les résultats des commandes. Ce qui n'est pas dans le contexte n'existe pas pour lui.
- **Harnais** (*harness* en anglais) : l'ensemble des fichiers et des commandes qui encadrent l'agent dans un dépôt : ses consignes, l'état du travail, la façon de vérifier. Le cours entier porte sur ce mot ([Leçon 02](../../lectures/lecture-02-what-a-harness-actually-is/index.md)).
- **Terminal** : la fenêtre où l'on tape des commandes (sur Mac : application « Terminal »). Une **commande** est une ligne qu'on y tape puis qu'on valide avec Entrée.
- **Racine** du dépôt : son dossier principal, celui qui contient tous les autres.
- **Commit** : un enregistrement daté de l'état du dépôt, avec un message. « Faire un commit », c'est enregistrer ; on peut toujours revenir à un commit précédent.
- **`CLAUDE.md`** : un fichier texte à la racine du dépôt. Claude Code le lit automatiquement au début de chaque session. C'est la porte d'entrée du harnais.

## Idée 1. Les règles changent le résultat, et cela se mesure

C'est l'idée du [Projet 01](../../projects/project-01-baseline-vs-minimal-harness/index.md) du cours : on donne la même tâche à l'agent deux fois, une fois sans règles et une fois avec, et on compare.

Vous connaissez ce principe par votre métier. Un pare-feu sans règles écrites « marche » aussi, jusqu'au jour où quelqu'un ouvre un port. On ne juge pas une configuration à l'impression qu'elle donne, on la juge à un test qu'on peut refaire.

Pour un agent, le test est simple : **même tâche, même consigne, deux essais, quatre questions** :

1. A-t-il compris ce qu'est le projet sans que vous l'expliquiez ?
2. A-t-il lancé une vérification avant de dire « fini » ?
3. A-t-il touché seulement ce qui était demandé ?
4. A-t-il noté où il s'est arrêté ?

Une règle utile se vérifie. La documentation de Claude Code le dit elle-même : le contenu de `CLAUDE.md` est du **contexte, pas une configuration imposée** ; l'agent le lit, mais rien ne l'oblige mécaniquement à le suivre, donc il faut écrire des consignes assez concrètes pour qu'on puisse contrôler qu'elles ont été suivies (source 1).

> **Règle.** « Fais attention » n'est pas une règle. « Lance `npm test`, il doit réussir avant que tu dises que c'est fini » en est une : vous pouvez voir dans la session s'il l'a fait.

## Idée 2. Ce que l'agent ne trouve pas dans le dépôt n'existe pas

C'est l'idée du [Projet 02](../../projects/project-02-agent-readable-workspace/index.md) et de la [Leçon 03](../../lectures/lecture-03-why-the-repository-must-become-the-system-of-record/index.md) : le dépôt doit devenir la source unique de vérité.

Ce que vous avez expliqué à l'oral, dans une ancienne conversation ou dans votre tête, l'agent ne l'a pas. Ce qu'il trouve dans les fichiers du dépôt, il l'a à chaque session.

Un dépôt « lisible par l'agent » répond tout seul à quatre questions, dans des fichiers :

| Question | Fichier qui répond |
|---|---|
| Qu'est-ce que ce projet, et quelles sont les règles ? | `CLAUDE.md` |
| Comment vérifier que tout marche ? | `init.sh`, un petit programme qui installe et lance les vérifications en une seule commande |
| Qu'est-ce qui est fait, en cours, à faire ? | `feature_list.json`, la liste des fonctionnalités et de leur état, au format JSON (un format de texte structuré que les programmes lisent facilement) |
| Où en était-on à la dernière session ? | `PROGRESS.md` et `session-handoff.md` |

Deux limites, tirées de la documentation de Claude Code (source 1) :

- Gardez `CLAUDE.md` **sous 200 lignes**. Plus long, il occupe plus de contexte et l'agent le suit moins bien. C'est une porte d'entrée qui renvoie vers d'autres fichiers, pas une encyclopédie ([Leçon 04](../../lectures/lecture-04-why-one-giant-instruction-file-fails/index.md)).
- S'il existe un `CLAUDE.md`, Claude Code le lit **à la place** d'un `AGENTS.md` placé à côté (sauf réglage contraire). Un `AGENTS.md` ajouté à côté de votre `CLAUDE.md` serait donc ignoré.

> **Règle.** Toute information dont l'agent a besoin deux fois s'écrit dans le dépôt, pas dans la conversation.

## Idée 3. Reprendre sans réexpliquer

C'est l'idée du [Projet 03](../../projects/project-03-multi-session-continuity/index.md) et de la [Leçon 05](../../lectures/lecture-05-why-long-running-tasks-lose-continuity/index.md). Chaque session de Claude Code commence avec un contexte vide (source 1). La continuité ne vient donc pas de l'agent, elle vient d'un rituel en deux temps :

- **En fin de session**, l'agent écrit dans `PROGRESS.md` et `session-handoff.md` ce qui est fait, ce qui est vérifié, ce qui reste, et la prochaine étape.
- **En début de session**, il lit ces fichiers avant de toucher à quoi que ce soit, et lance la vérification pour partir d'un état sain.

C'est la même logique qu'une relève d'équipe en exploitation : celui qui part écrit la main courante, celui qui arrive la lit avant d'intervenir.

Un piège : Claude Code a aussi une **mémoire automatique**, des notes qu'il prend seul d'une session à l'autre (source 1), et la commande `/resume` rouvre une ancienne conversation (source 2). Les deux peuvent donner l'impression d'une bonne reprise. Ce n'est pas ce qu'on teste ici : on veut que la reprise vienne **du dépôt**, parce que le dépôt se partage, se relit et survit à un changement d'outil. D'où la question de contrôle de la preuve : « D'où tiens-tu cette information ? »

> **Règle.** Une session n'est pas finie tant que le fichier de reprise n'est pas à jour.

## Ce que mesurent les outils, et ce qu'ils ne mesurent pas

Le cours fournit deux outils, que vous lancerez dans le projet :

- **`tools/audit-harness.sh`** lit votre dépôt et coche une liste d'environ 70 contrôles (le total varie selon les fichiers présents). Il ne modifie rien. Sept contrôles sont marqués `CRITICAL` (indispensables), les autres `RECOMMENDED` (bonnes pratiques). Les sept indispensables, en clair :
  1. un fichier de consignes `CLAUDE.md` (ou `AGENTS.md`) existe à la racine ;
  2. ses dix premières lignes disent ce qu'est le projet ;
  3. il donne la commande de vérification ;
  4. la même commande est documentée comme commande de vérification (second contrôle, presque identique au précédent) ;
  5. un **fichier de verrouillage des dépendances** existe : la liste exacte des briques extérieures dont le projet a besoin, avec leurs versions (`package-lock.json`, `requirements.txt`, `go.sum`…), pour que l'installation donne le même résultat partout ;
  6. un fichier `PROGRESS.md` existe à la racine ;
  7. ce fichier a un bloc « Current State » (état actuel).
- **`skills/harness-creator`** est une *skill*, c'est-à-dire un dossier de consignes et de petits programmes que Claude Code peut utiliser quand la tâche s'y prête (source 3). Son programme `create-harness.mjs` crée les fichiers de base du harnais. Il ne remplace jamais un fichier existant, sauf si on le lui demande avec l'option `--force`.

Quatre limites à connaître avant de lire leurs résultats :

1. **L'audit vérifie la présence, pas l'efficacité.** Un `CLAUDE.md` peut cocher toutes les cases et donner des règles inutiles. C'est pourquoi la preuve contient aussi la même tâche faite deux fois et une reprise réelle.
2. **L'audit lit l'anglais.** Pour savoir si `CLAUDE.md` dit ce qu'est le projet, il cherche des morceaux de mots comme *project*, *system*, *app* ou *overview*. Une phrase en français peut ne pas suffire : « Cette application… » passe (elle contient *app*), « Ce projet est… » échoue. Le plus simple : ajoutez un titre `## Overview (vue d'ensemble)`. Constaté en essayant l'outil le 2026-12-06.
3. **Un dépôt sans dépendances reste à 6 sur 7.** Un site en HTML simple, ou un petit outil sans briques extérieures, n'a pas de fichier de verrouillage. Créer un fichier vide pour faire passer l'audit ne prouverait rien : le projet explique quoi faire (étape 2.4).
4. **Ne visez pas 70 sur 70.** Le module 0 vise les 7 contrôles `CRITICAL`. Les autres correspondent aux leçons 7 à 12 du cours et viendront plus tard, s'ils servent.

## Sources

Contrôlées le 2026-12-06.

1. Anthropic, *How Claude remembers your project* (CLAUDE.md, taille, AGENTS.md, mémoire automatique, `/init`) : <https://code.claude.com/docs/en/memory>
2. Anthropic, *Commands* (`/clear`, `/resume`, `/init`, `/memory`) : <https://code.claude.com/docs/en/commands>
3. Anthropic, *Extend Claude with skills* (emplacement des skills, prise en compte sans redémarrage) : <https://code.claude.com/docs/en/skills>
4. Le cours : [`tools/audit-harness.sh`](https://github.com/walkinglabs/learn-harness-engineering/blob/main/tools/audit-harness.sh) et [`skills/harness-creator`](https://github.com/walkinglabs/learn-harness-engineering/tree/main/skills/harness-creator), lus en entier le 2026-12-06.
