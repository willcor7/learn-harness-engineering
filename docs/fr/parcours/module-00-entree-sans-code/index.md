# Module 0. Comment rendre un agent fiable sur mon propre dépôt quand je ne lis pas le code ?

> Parcours AI engineer · Module 0 · Durée estimée : **8 heures**
> Complète : [Projet 01](../../projects/project-01-baseline-vs-minimal-harness/index.md), [Projet 02](../../projects/project-02-agent-readable-workspace/index.md), [Projet 03](../../projects/project-03-multi-session-continuity/index.md), [Leçon 03](../../lectures/lecture-03-why-the-repository-must-become-the-system-of-record/index.md), [Leçon 05](../../lectures/lecture-05-why-long-running-tasks-lose-continuity/index.md)

Ce module reprend les trois idées des projets 1 à 3 du cours et les applique à **votre** dépôt, pas à l'application d'exemple du cours. Vous n'avez pas besoin de lire le code : vous tapez des commandes, vous donnez des consignes à l'agent, et vous regardez des résultats que l'on peut juger sans être développeur.

Les projets 1 à 3 du cours portent sur une application de bureau écrite pour l'occasion. Leur lecture est facultative : ce module n'en dépend pas.

## La preuve attendue

La preuve est fixée avant tout le reste : c'est ce que vous montrerez à la fin. Elle tient en trois éléments.

1. **Deux audits** de votre dépôt, avant et après : le bloc « Summary » de `tools/audit-harness.sh`. Après, la ligne « Critical » doit indiquer `7 / 7` et la phrase « All CRITICAL harness components are present. » doit apparaître. Si votre dépôt n'a aucune dépendance, `6 / 7` est accepté, avec l'explication demandée à l'étape 2.4 du projet.
2. **Une même tâche faite deux fois**, avant et après, avec le tableau d'observation rempli pour les deux essais (quatre questions, réponse oui ou non).
3. **Une reprise réussie** : une capture d'une session neuve où votre seul premier message est « Reprends le travail. », où l'agent donne la bonne prochaine étape, et où il répond « PROGRESS.md » ou « session-handoff.md » quand vous lui demandez d'où il tient l'information.

Vous montrez ces éléments dans la conversation de suivi du parcours. Ils n'entrent pas dans le dépôt du cours, qui est public.

## Le déroulé

| Étape | Page | Durée |
|---|---|---|
| 1. Lire la leçon | [Leçon](./lecon.md) | 1 h |
| 2. Faire le projet sur votre dépôt | [Projet](./projet.md) | 4 h 20 |
| 3. Faire les cinq exercices | [Exercices](./exercices.md) | 1 h 30 |
| 4. Vous noter | [Grille](./grille.md) | 30 min |
| Marge pour les imprévus | | 40 min |

## Ce qu'il vous faut

- Un dépôt à vous, sur lequel vous travaillez déjà avec Claude Code. Un **dépôt** est le dossier d'un projet dont Git garde l'historique.
- Claude Code installé sur votre machine.
- Git et Node.js installés. **Git** est l'outil qui garde l'historique d'un dépôt ; **Node.js** est le programme qui fait tourner l'un des outils du cours. Si vous ne savez pas s'ils sont installés, le projet commence par une vérification.
- Les commandes sont écrites pour macOS. Sous Linux elles sont identiques. Sous Windows, utilisez-les dans WSL, le Linux intégré à Windows.
