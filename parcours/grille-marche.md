# Grille du marché

Relevé du 2026-12-05. Question : quelles compétences demandent les offres à distance « AI engineer », « AI architect » et « AI automation engineer », et quel module du parcours couvre chacune ?

## Trois propositions (William décide)

`feature_list.json` n'a pas été modifié. Ce sont des propositions, classées de la plus forte à la plus faible.

1. **Ajouter un module « Comment relire le code qu'un agent écrit pour moi ? »**. Python est demandé par 13 offres sur 19, TypeScript ou JavaScript par 10 sur 19, et aucun module du parcours ne le couvre. Le but n'est pas de devenir développeur. C'est de savoir lire un changement, poser les bonnes questions à l'agent et refuser un résultat douteux. Place suggérée : juste après le module 0.
2. **Remonter le module 6 « Agents hors du code » juste après le module 1 « Sécurité »** (décidé par William le 2026-12-06 : m06 est désormais 3e). Les agents (un modèle qui enchaîne plusieurs actions seul, avec des outils) sont la compétence la plus demandée : 15 offres sur 19. Les automatisations métier avec n8n, Make, Zapier ou Power Automate (des outils pour relier des logiciels sans coder) apparaissent dans 6 offres, dont 4 des 5 offres « AI automation engineer », le profil le plus proche du point de départ de William.
3. **Élargir le module 1 « Sécurité » à la conformité** (RGPD, règlement européen sur l'IA, gouvernance des données). Elle est citée par 9 offres sur 19, et 11 offres demandent des garde-fous ou des droits minimaux pour les agents. C'est le terrain de William : c'est là qu'il peut se distinguer.

Aucun module à retirer : chaque module du parcours est rattaché à au moins 8 offres sur 19.

## Comment le relevé a été fait

- **Essai d'accès.** Les commandes du terminal vers les sites d'offres sont refusées par le filtre réseau de l'environnement (code 403 sur remotive.com, himalayas.app, remoteok.com, weworkremotely.com, jobicy.com, arbeitnow.com). L'outil de lecture web de Claude, lui, a ouvert les pages de remotive.com, himalayas.app et remoterocketship.com. weworkremotely.com lui refuse ses pages.
- **Recherche.** Moteur de recherche web, avec les intitulés demandés. Aucune donnée personnelle n'a été envoyée : pas de compte, pas de profil, seulement des recherches par intitulé de poste.
- **Pages lues : 44.** Gardées : 19. Échecs de lecture : 12. Écartées : 13 (détail plus bas).
- **Règle de date.** Gardée si publiée le 2026-10-06 ou après (moins de 60 jours). Quand la page ne donne qu'un âge (« posted 3wks ago »), la date est estimée à partir du jour de lecture et marquée « vers ».
- **Limite.** Plusieurs pages ont été lues dans une copie gardée par l'outil web, datée de quelques jours ou semaines. Une offre gardée peut donc avoir fermé depuis.
- **Limite.** Seules 3 offres sur 19 sont des missions (contrats à durée fixe). Les pages de missions freelance trouvées ne donnaient pas de date et ont été écartées.
- **Limite.** Seules 2 offres sur 19 sont ouvertes à un candidat installé en France (Awesome Motive, KDCI). Les autres sont réservées à un pays.

## Les 19 offres gardées

| N° | Poste | Employeur | Date | Contrat | Lien |
|---|---|---|---|---|---|
| 1 | AI Engineer | Awesome Motive | vers le 2026-11-14 | CDI | [remotive](https://remotive.com/remote/jobs/artificial-intelligence/ai-engineer-6539494) |
| 2 | AI Engineer (agents, LLM) | Device Insight | vers le 2026-11-21 | CDI | [remotive](https://remotive.com/remote/jobs/artificial-intelligence/ai-engineer-6620142) |
| 3 | Applied AI-Agent Engineer | Sapience AI | vers le 2026-11-03 | CDI | [remotive](https://remotive.com/remote/jobs/artificial-intelligence/applied-ai-agent-engineer-6304735) |
| 4 | AI Automation Engineer | KDCI | 2026-10-22 | CDI | [himalayas](https://himalayas.app/companies/kdci/jobs/ai-automation-engineer) |
| 5 | Senior AI Automation Engineer | Helpware | 2026-10-27 | CDI | [himalayas](https://himalayas.app/companies/helpware/jobs/senior-ai-automation-engineer) |
| 6 | AI Engineer (AI & Automation) | ISI Enterprises | 2026-11-17 | Mission 6 mois | [himalayas](https://himalayas.app/companies/isi-enterprises/jobs/ai-engineer-ai-automation-contract) |
| 7 | Applied AI Architect | OpenAI | 2026-11-16 | CDI | [remoterocketship](https://www.remoterocketship.com/us/company/openai/jobs/applied-ai-architect-united-states-remote/) |
| 8 | Applied AI Architect | Workday | 2026-12-02 | CDI | [himalayas](https://himalayas.app/companies/workday/jobs/applied-ai-architect) |
| 9 | Applied AI Architect | Talkdesk | 2026-11-20 | CDI | [himalayas](https://himalayas.app/companies/talkdesk/jobs/applied-ai-architect) |
| 10 | Senior Agentic AI Engineer | RTX | 2026-12-02 | CDI | [himalayas](https://himalayas.app/companies/rtx/jobs/senior-agentic-ai-engineer) |
| 11 | AI Automation Engineer | Applaudo Studios | vers le 2026-11-06 | Mission 3 mois | [remotive](https://remotive.com/remote/jobs/artificial-intelligence/ai-automation-engineer-6503616) |
| 12 | AI Solutions Architect | Cast AI | vers le 2026-10-12 | CDI | [remotive](https://remotive.com/remote/jobs/artificial-intelligence/ai-solutions-architect-6169493) |
| 13 | AI Engineer | Committedstaff | 2026-10-17 | Mission | [himalayas](https://himalayas.app/companies/committedstaff/jobs/ai-engineer) |
| 14 | AI Engineer | EvolutionIQ | vers le 2026-11-07 | CDI | [remotive](https://remotive.com/remote/jobs/artificial-intelligence/ai-engineer-6503174) |
| 15 | AI Automation Engineer (junior) | Cybix | 2026-12-02 | CDI | [himalayas](https://himalayas.app/companies/cybix/jobs/ai-automation-engineer-junior) |
| 16 | AI Automation Engineer, Finance & Ops | Apptegy | 2026-10-17 | CDI | [himalayas](https://himalayas.app/companies/apptegy/jobs/ai-automation-engineer-finance-operations) |
| 17 | AI Architect | European Dynamics | 2026-10-08 | CDI | [himalayas](https://himalayas.app/companies/european-dynamics/jobs/ai-architect) |
| 18 | AI Solutions Architect | Viseven | 2026-12-03 | CDI | [himalayas](https://himalayas.app/companies/viseven/jobs/ai-solutions-architect) |
| 19 | Solution Architect, Agentic AI | NVIDIA | 2026-10-14 | CDI | [himalayas](https://himalayas.app/companies/nvidia/jobs/solution-architect-agentic-ai) |

Répartition : 7 « AI engineer », 5 « AI automation engineer », 7 « AI architect ».

## La grille

Une ligne par compétence, de la plus demandée à la moins demandée. Le seuil d'un quart des offres est de 5 offres sur 19 : toutes les lignes au-dessus du trait sont rattachées à un module ou marquées « aucun ».

| Compétence (en mots simples) | Offres | N° des offres | Module qui la couvre |
|---|---|---|---|
| Agents : un modèle qui enchaîne plusieurs actions seul, avec des outils | 15 | 2, 3, 5, 6, 7, 8, 9, 10, 11, 13, 14, 16, 17, 18, 19 | m06 Agents hors du code |
| Python : le langage le plus utilisé pour les outils d'IA | 13 | 1, 3, 4, 6, 7, 9, 10, 13, 14, 15, 16, 18, 19 | aucun |
| RAG : faire répondre le modèle à partir de documents, avec recherche dans ces documents | 13 | 1, 2, 3, 6, 7, 8, 9, 10, 13, 14, 17, 18, 19 | m04 RAG |
| Brancher des logiciels entre eux (API, webhooks, CRM, ERP) | 12 | 1, 4, 5, 6, 7, 9, 10, 11, 12, 16, 17, 18 | m03 Outils et MCP |
| Cloud (AWS, Azure, Google Cloud) | 12 | 1, 2, 3, 6, 7, 10, 11, 13, 14, 17, 18, 19 | m07 Mise en production |
| Évaluations : un jeu de cas pour mesurer si les réponses restent bonnes | 11 | 2, 3, 6, 7, 9, 10, 11, 12, 14, 17, 18 | m02 Évaluations |
| Sécurité des agents : garde-fous, droits minimaux, validation humaine | 11 | 3, 5, 6, 7, 8, 9, 10, 11, 14, 18, 19 | m01 Sécurité des agents |
| Cadrer avec le client : besoins, cas d'usage prioritaires, retour sur investissement | 11 | 2, 4, 6, 7, 8, 9, 12, 13, 16, 18, 19 | m09 Étude de cas, offre ; m08 en partie |
| TypeScript ou JavaScript : le langage des applications web | 10 | 2, 3, 4, 6, 7, 9, 11, 14, 16, 19 | aucun |
| Surveillance : journaux, traces, alertes | 10 | 2, 3, 4, 5, 6, 10, 11, 14, 17, 18 | m07 Mise en production |
| MCP : le protocole qui donne des outils à un modèle | 9 | 2, 8, 9, 10, 11, 14, 16, 18, 19 | m03 Outils et MCP |
| Coût, délai de réponse, choix et aiguillage des modèles | 9 | 2, 3, 6, 8, 10, 12, 14, 18, 19 | m05 Coût et choix du modèle |
| Conformité et gouvernance (RGPD, règlement IA, données) | 9 | 5, 6, 7, 9, 10, 12, 17, 18, 19 | m01 en partie (voir proposition 3) |
| Bibliothèques d'agents (LangChain, LangGraph, LlamaIndex) | 9 | 1, 2, 3, 10, 13, 14, 17, 18, 19 | aucun ; m08 apprend seulement à choisir |
| Livraison automatique et passage en production (CI/CD) | 8 | 2, 3, 5, 6, 10, 13, 14, 17 | m07 Mise en production |
| Concevoir l'architecture, écrire ses choix et leurs compromis | 8 | 7, 8, 9, 10, 14, 17, 18, 19 | m08 Décisions d'architecture |
| Maquette, preuve de concept, passage du pilote à la production | 8 | 7, 8, 9, 12, 13, 15, 18, 19 | m09 Étude de cas, offre |
| Documenter, transmettre, animer des ateliers | 8 | 4, 5, 6, 8, 9, 11, 18, 19 | m09 Étude de cas, offre |
| Données : bases, SQL, flux de données | 8 | 1, 5, 10, 11, 14, 16, 17, 18 | aucun ; m04 en partie |
| Agents qui codent (Claude Code, Cursor, Copilot, Codex) | 7 | 1, 2, 6, 11, 13, 14, 16 | m00 Entrée sans code |
| Appel d'outils et réponses au format imposé | 7 | 2, 3, 6, 9, 10, 14, 18 | m03 Outils et MCP |
| Conteneurs (Docker, Kubernetes) | 7 | 1, 2, 3, 6, 10, 13, 19 | m07 Mise en production |
| Relire le code, écrire des tests | 7 | 2, 4, 5, 6, 10, 11, 14 | m00 et m02 en partie ; voir proposition 1 |
| Écrire les consignes et le contexte du modèle | 6 | 2, 6, 9, 10, 11, 17 | m00 Entrée sans code |
| Automatisation sans code (n8n, Make, Zapier, Power Automate, Copilot Studio) | 6 | 4, 5, 15, 16, 18, 19 | m06 Agents hors du code |
| — sous le seuil d'un quart — | | | |
| Repérer les tâches à automatiser, analyser un processus métier | 4 | 4, 5, 15, 16 | m06 Agents hors du code |
| Apprentissage automatique classique, ajustement d'un modèle | 3 | 1, 10, 12 | aucun |
| Lecture automatique de documents (factures, formulaires) | 2 | 6, 13 | m04 en partie |
| Une langue en plus de l'anglais (allemand, français…) | 2 | 2, 9 | sans objet |

## Pages lues sans être gardées

Échecs de lecture (12) :
- weworkremotely.com refuse ses pages à l'outil web : Toptal (AI Engineer, AWS Bedrock AgentCore), GitLab (AI Engineer), Talkspace (Senior AI Engineer), Lemon.io (Senior AI Engineer).
- Page d'offre introuvable, remplacée par une page de liste sans contenu d'offre : NTT DATA, Guidehouse, DaCodes, Trinzic, F5 (himalayas.app).
- Erreur du site : Jobgether (himalayas.app), Devsu (himalayas.app), Clera (remotive.com).

Écartées (13) :
- Publiées avant le 2026-10-06 : Remote Office (2026-10-02), Diversified (2026-09-19), ARIS (2026-09-20), Robots & Pencils (2026-09-04), Global Channel Management (2026-09-06), Teciem (2026-09-08), webook.com (2026-08-14), Provectus (2026-08-23), KATBOTZ (7 avril), Softgic (« il y a 2 mois », trop proche de la limite pour être sûr).
- Sans date : Huzzle (jobs.workable.com).
- Retirée par l'employeur : Experian (retirée le 2026-11-09).
- Pas à distance : Navigator HR (annoncée à distance, mais le texte donne un bureau et des horaires sur place).
