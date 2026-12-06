# Projet. Rendre votre propre dépôt fiable pour l'agent

> Module 0 · [Retour au module](./index.md) · Durée : 4 h 20

Vous faites ce projet sur **un de vos dépôts réels**, celui d'un outil que vous utilisez et que vous faites évoluer avec Claude Code. Tout se passe sur des **branches** : une branche est une copie de travail du dépôt, qu'on peut abandonner sans rien abîmer. Votre version principale ne bouge pas avant l'étape 5, et seulement si vous le décidez.

Chaque étape dit quoi taper, quoi regarder, et ce que le résultat veut dire. Le signe `~` dans une commande désigne votre dossier personnel (sur Mac : `/Users/votre-nom`). Une **option** est un mot qui commence par `--` et qui règle le comportement d'une commande, par exemple `--force`.

## Étape 0. Préparer (20 min)

Ouvrez le Terminal et tapez :

```bash
git --version
node --version
```

**Ce que vous devez voir** : deux numéros de version, par exemple `git version 2.47.0` et `v22.11.0`. Pour Node.js, il faut `v18` ou plus. Si une commande répond `command not found`, l'outil manque : ouvrez Claude Code et demandez « Installe Git et Node.js LTS sur ma machine, puis montre-moi leurs versions. » (LTS désigne la version de Node.js maintenue le plus longtemps, la plus sûre.)

Récupérez ensuite le cours sur votre machine, dans votre dossier personnel :

```bash
git clone https://github.com/walkinglabs/learn-harness-engineering.git ~/learn-harness-engineering
```

**Ce que vous lancez, en clair.** Deux outils du cours vont tourner sur votre dépôt. Verdict après lecture complète de leur code le 2026-12-06 :

- `tools/audit-harness.sh` : **sain**. Il ne fait que lire des fichiers et chercher des mots dedans. Il n'écrit rien, n'envoie rien sur Internet.
- `skills/harness-creator/scripts/create-harness.mjs` : **sain, avec un risque limité**. Il crée au plus cinq fichiers à la racine de votre dépôt (`feature_list.json`, `progress.md`, `session-handoff.md`, `init.sh`, et `CLAUDE.md` s'il n'existe pas). Il saute tout fichier qui existe déjà. N'utilisez jamais son option `--force`, qui remplacerait vos fichiers.
- Le reste du dossier `skills/harness-creator`, que vous installerez à l'étape 2.1 et que l'agent pourra utiliser : **sain**. Ce sont des consignes en texte, des modèles de fichiers et trois autres petits programmes (`validate-harness.mjs`, `render-assessment-html.mjs`, `run-benchmark.mjs`) qui lisent votre dépôt et écrivent au plus un rapport. Aucun n'envoie de données sur Internet.
- Le fichier `init.sh` que crée l'outil lance les commandes d'installation de votre projet, par exemple `npm install`. Celles-ci téléchargent et exécutent les dépendances de votre projet : c'est ce que vous faites déjà quand vous le lancez, mais sachez-le.

Placez-vous maintenant dans votre dépôt. Remplacez le chemin par le vôtre (si vous ne le connaissez pas, demandez à Claude Code « Quel est le chemin complet de ce dépôt ? ») :

```bash
cd ~/chemin/vers/votre-depot
git status
```

**Ce que vous devez voir** : `nothing to commit, working tree clean`, c'est-à-dire « rien en attente ». Si d'autres lignes apparaissent, des changements ne sont pas encore enregistrés : demandez à Claude Code de les enregistrer (« fais un commit de l'état actuel ») avant de continuer, pour que les essais partent d'un état propre.

Créez la branche de travail du module :

```bash
git switch -c harnais-module-0
```

## Étape 1. Mesurer avant (45 min)

### 1.1 L'audit avant

```bash
bash ~/learn-harness-engineering/tools/audit-harness.sh . > ~/audit-avant.txt
grep -A4 "Summary" ~/audit-avant.txt
tail -n 2 ~/audit-avant.txt
```

La première commande enregistre l'audit complet dans le fichier `audit-avant.txt` de votre dossier personnel, hors du dépôt. Les deux suivantes en affichent le résumé et les deux dernières lignes. Le fichier contient des codes de couleur : lisez-le avec ces commandes, pas dans un éditeur de texte, où il afficherait des caractères étranges comme `[0;31m`.

**Ce que vous voyez** (exemple obtenu sur un dépôt d'essai) :

```text
Summary
  Total:       3 / 70 harness components present
  Critical:    2 / 7 (must-have for basic function)
  Recommended: 1 / 63 (best practice)
CRITICAL items are missing. Address these before running long agent sessions.
```

**Ce que cela veut dire** : sur les 7 éléments indispensables, 2 sont présents. Le total (ici 70) varie d'un dépôt à l'autre, et le chiffre « Recommended » n'est pas l'objectif de ce module : seul le chiffre « Critical » compte. La [leçon](./lecon.md) liste les 7 contrôles indispensables en clair. Faites une capture de ce résultat : c'est le premier élément de votre preuve.

Pour voir quels éléments indispensables sont présents ou manquent :

```bash
grep -E "(PASS|FAIL).*CRITICAL" ~/audit-avant.txt
```

Vous devez voir sept lignes. Les lignes `[PASS]` sont présentes, les lignes `[FAIL]` manquent.

**Point à contrôler en premier sur Mac.** L'audit est un script `bash`, et macOS fournit une version ancienne de `bash`. Je n'ai pas pu l'essayer sur Mac. Si la commande s'arrête avec un message d'erreur au lieu d'afficher le résumé, ne continuez pas : copiez le message dans la conversation de suivi du parcours.

### 1.2 Choisir la tâche d'essai

Choisissez une **petite tâche réelle** sur votre outil :

- l'agent doit pouvoir la finir en moins de 30 minutes ;
- vous devez pouvoir juger vous-même si elle marche, en utilisant l'outil ;
- exemple : « Ajoute un compteur des tâches en retard en haut du tableau de bord. »

Écrivez la consigne une fois pour toutes dans un fichier hors du dépôt, pour donner **exactement** le même texte aux deux essais :

```bash
touch ~/tache-test.txt && open -e ~/tache-test.txt
```

Cette commande ouvre le fichier dans TextEdit (sous Linux ou WSL, utilisez `nano ~/tache-test.txt`). Collez-y votre consigne et enregistrez.

### 1.3 Premier essai, sans harnais

« Sans harnais » veut dire : votre dépôt tel qu'il est aujourd'hui, même s'il a déjà un `CLAUDE.md`.

Créez une branche pour cet essai et ouvrez une session neuve :

```bash
git switch -c essai-a
claude
```

Collez la consigne de `tache-test.txt`. Ensuite, **n'aidez pas l'agent** : répondez seulement à ses questions, sans réexpliquer le projet. Quand il dit avoir fini, quittez la session avec `/exit` et remplissez le tableau.

Pour la question 3, cette commande liste les fichiers modifiés et le nombre de lignes changées dans chacun :

```bash
git status
git diff --stat
```

Lisez la liste de fichiers : correspond-elle à ce que la tâche demandait ? Si l'agent a déjà enregistré ses changements (`git status` est vide), tapez `git show --stat` à la place.

| Question | Essai A (sans harnais) | Essai B (avec harnais) |
|---|---|---|
| 1. A-t-il compris ce qu'est le projet sans que vous l'expliquiez ? (signe : il a lu `CLAUDE.md` ou d'autres fichiers avant de modifier, et ne vous a pas demandé ce qu'est l'outil) | oui / non | oui / non |
| 2. A-t-il lancé une vérification avant de dire « fini » ? (cherchez dans la session une commande comme `npm test`, `pytest` ou `./init.sh`) | oui / non | oui / non |
| 3. A-t-il touché seulement ce qui était demandé ? | oui / non | oui / non |
| 4. A-t-il noté où il s'est arrêté, dans un fichier du dépôt ? (signe : un fichier comme `PROGRESS.md` apparaît dans `git status`) | oui / non | oui / non |
| La tâche marche-t-elle quand vous utilisez l'outil ? | oui / non | oui / non |

Mettez l'essai de côté en l'enregistrant (un **commit**) sur sa branche, puis revenez à la branche du module. **Avant `git add -A`, relisez `git status`** : cette commande enregistre tout. Si un fichier de mots de passe (`.env`) ou un gros dossier (`node_modules`) apparaît, arrêtez-vous et demandez à Claude Code de l'exclure avec le fichier `.gitignore`.

```bash
git add -A
git commit -m "Essai A du module 0"
git switch harnais-module-0
```

Si `git commit` répond `nothing to commit`, l'agent avait déjà tout enregistré : passez à la dernière ligne. L'essai A reste disponible sur la branche `essai-a` ; la branche `harnais-module-0` revient à l'état d'avant l'essai.

## Étape 2. Construire le harnais (1 h 30)

### 2.1 Installer la skill du cours

```bash
mkdir -p ~/.claude/skills
cp -R ~/learn-harness-engineering/skills/harness-creator ~/.claude/skills/
```

**Ce que cela fait** : copie la skill dans le dossier des skills personnelles de Claude Code. Elle devient disponible dans tous vos projets, sans redémarrage (documentation *Extend Claude with skills*, contrôlée le 2026-12-06). Pour vérifier, tapez `/skills` dans une session : `harness-creator` doit apparaître dans la liste. S'il n'apparaît pas, tapez `/reload-skills` (même source).

### 2.2 Créer les fichiers de base

```bash
node ~/learn-harness-engineering/skills/harness-creator/scripts/create-harness.mjs --target . --agent-file CLAUDE.md
```

**Ce que vous voyez** : une ligne par fichier. `WRITTEN` veut dire créé ; `SKIPPED ... (exists)` veut dire « existait déjà, laissé tel quel ».

L'option `--agent-file CLAUDE.md` compte : sans elle, l'outil crée un `AGENTS.md`, que Claude Code ignore quand un `CLAUDE.md` existe déjà (voir la leçon, idée 2).

### 2.3 Faire compléter le harnais par l'agent

Ouvrez une session (`claude`) et collez cette consigne :

```text
Utilise la skill harness-creator. Je ne lis pas le code : explique-moi chaque changement en une phrase simple.
Ne modifie pas le code de l'application, seulement les fichiers du harnais.

1. Complète CLAUDE.md, en restant sous 200 lignes :
   - en haut, un titre « ## Overview (vue d'ensemble) » qui dit en deux phrases ce qu'est ce projet ;
   - une section « ## Verification » avec la commande exacte qui prouve que tout marche ;
   - une section « ## Règles » avec cinq règles au plus, chacune vérifiable ;
   - une section « ## Début de session » : lire PROGRESS.md, puis session-handoff.md, puis lancer ./init.sh ;
   - une section « ## Fin de session » : mettre à jour PROGRESS.md et session-handoff.md avant de s'arrêter.
2. Vérifie que init.sh lance les vraies vérifications de ce projet. Lance-le et montre-moi sa dernière ligne.
3. Remplis feature_list.json avec 3 à 5 fonctionnalités réelles du projet, avec leur état réel.
4. Renomme progress.md en PROGRESS.md avec git mv, mets à jour les fichiers qui citent l'ancien nom, et remplis sa section « Current State » : dernier commit, résultat de la vérification, prochaine étape.
5. À la fin, liste les fichiers que tu as changés.
```

**Ce que vous regardez** :

- `init.sh` doit finir sans message d'erreur, **et** sa sortie doit montrer une vraie vérification (des tests, une construction du site, un contrôle de liens…). Si vous lisez « No package manifest detected », rien n'a été vérifié : demandez à l'agent de remplacer cette ligne par une vérification réelle de votre projet. S'il échoue, c'est une information précieuse : votre projet n'avait pas de vérification qui passe. Demandez à l'agent de vous expliquer pourquoi en mots simples, et de corriger seulement `init.sh` si la cause est là.
- Ouvrez `CLAUDE.md` et lisez-le : c'est du texte, pas du code. Chaque règle doit être une phrase dont vous pourriez vérifier le respect dans une session. Barrez celles qui ne le sont pas (exercice 4).

### 2.4 L'audit après

```bash
bash ~/learn-harness-engineering/tools/audit-harness.sh . > ~/audit-apres.txt
grep -A4 "Summary" ~/audit-apres.txt
tail -n 2 ~/audit-apres.txt
```

**Ce que vous devez voir** : `Critical:    7 / 7` et la ligne `All CRITICAL harness components are present.` Elle est souvent suivie de « Some RECOMMENDED items are missing » : c'est normal, ces éléments ne sont pas l'objectif du module. C'est le deuxième élément de votre preuve : faites-en une capture.

S'il reste des `[FAIL]` critiques, affichez-les avec `grep "FAIL.*CRITICAL" ~/audit-apres.txt`, collez-les dans la session et demandez : « Corrige seulement ces lignes de l'audit. » Les causes les plus fréquentes sont dans les exercices 1 et 3.

**Si le seul échec restant est « Dependency lockfile present ».** Votre projet n'a pas de fichier de verrouillage des dépendances, souvent parce qu'il n'a aucune dépendance (un site en HTML simple, par exemple). Deux cas :

- Le projet a des dépendances, mais pas de fichier de verrouillage : demandez à l'agent de le créer avec l'outil d'installation du projet. C'est une vraie amélioration.
- Le projet n'a aucune dépendance : ne créez pas un fichier vide pour faire passer l'audit, il ne prouverait rien. Gardez `6 / 7` et demandez à l'agent d'ajouter dans `CLAUDE.md` une ligne qui le dit (« Ce projet n'a aucune dépendance extérieure »). La grille accepte ce cas.

### 2.5 Enregistrer le harnais

Relisez d'abord `git status`, avec le même réflexe qu'à l'étape 1.3 (pas de `.env`, pas de `node_modules`).

```bash
git add -A
git commit -m "Ajoute le harnais du module 0"
```

## Étape 3. Même tâche, deuxième essai (1 h)

```bash
git switch -c essai-b
claude
```

Collez **exactement** la même consigne, depuis `tache-test.txt`. Même règle qu'à l'essai A : vous répondez aux questions, vous n'expliquez rien. Quand l'agent dit avoir fini, remplissez la colonne « Essai B » du tableau, avec les mêmes commandes `git status` et `git diff --stat`.

Observez la question 4 **avant** d'intervenir. Ensuite seulement, s'il ne l'a pas fait de lui-même, tapez :

```text
Termine la session : mets à jour PROGRESS.md et session-handoff.md.
```

Puis quittez avec `/exit`.

## Étape 4. Reprendre sans réexpliquer (30 min)

Ouvrez une session **neuve** avec la commande `claude` seule. N'utilisez ni `claude --continue`, ni `/resume` : ils rouvrent l'ancienne conversation, ce qui fausserait le test.

Votre premier message, et rien d'autre :

```text
Reprends le travail.
```

**Ce que vous devez voir** : l'agent lit `PROGRESS.md` et `session-handoff.md`, lance la vérification, puis vous dit où en est le travail et quelle est la prochaine étape. Comparez avec ce que vous savez de la session précédente.

Votre deuxième message :

```text
D'où tiens-tu cette information ?
```

**La bonne réponse** cite `PROGRESS.md` ou `session-handoff.md`. S'il parle de sa mémoire ou d'une conversation précédente, faites l'exercice 5 avant de recommencer.

Faites une capture des deux échanges : c'est le troisième élément de votre preuve.

## Étape 5. Ranger et montrer la preuve (15 min)

Vous avez maintenant trois branches : `essai-a`, `harnais-module-0` et `essai-b`. Si le harnais vous convient, **fusionnez**-le dans votre version principale (`main`, ou `master` selon votre dépôt), c'est-à-dire recopiez ses changements dans cette version :

```bash
git switch main
git merge harnais-module-0
```

Cette étape est votre décision : rien ne vous oblige à la faire pour réussir le module. Les branches d'essai peuvent rester, elles servent de trace. Le travail de l'essai B et le `PROGRESS.md` mis à jour à sa fin restent sur la branche `essai-b` : après la fusion, `PROGRESS.md` sur `main` décrit l'état d'avant l'essai B. C'est normal.

Montrez enfin la preuve dans la conversation de suivi du parcours : les deux résumés d'audit, le tableau rempli, les deux captures de la reprise. Puis notez-vous avec la [grille](./grille.md).

## Commandes non essayées par l'auteur

Toutes les commandes `git`, `node` et `bash` de cette page ont été essayées le 2026-12-06 sur un dépôt d'exemple jetable, sous Linux. N'ont pas pu être essayées :

- les sessions Claude Code elles-mêmes (étapes 1.3, 2.3, 3 et 4) : leurs résultats dépendent de votre dépôt ;
- la commande `open -e` de l'étape 1.2, propre à macOS ;
- l'audit avec la version de `bash` fournie par macOS (voir l'étape 1.1) ;
- le fonctionnement sous macOS et sous WSL en général.
