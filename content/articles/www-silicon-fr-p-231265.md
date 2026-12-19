---
title: "5 questions pratiques que l’IA a posées en 2026"
date: 2026-12-18T17:58:16.000Z
source: "Silicon.fr"
language: "fr"
link: "https://www.silicon.fr/data-ia-1372/ia-questions-pratiques-2026-231265"
description: "1. Les IA savent-elles vraiment se tenir ?  Au cours de l&rsquo;été, sur la planète IA, Hugging Face aura été particulièrement en vue. Début septembre, il y eut l&rsquo;annonce de son acquisition par NVIDIA pour près de 13 milliards $. En juillet s&rsquo;était déroulé un épisode d&rsquo;un autre gen..."
author: "Clément Bohic"
image: "https://www.silicon.fr/wp-content/uploads/2026/12/IA-2026-questions.jpeg"
guid: "https://www.silicon.fr/?p=231265"
categories:
  - "Data & IA"
draft: false
---

1. Les IA savent-elles vraiment se tenir ?

Au cours de l&rsquo;été, sur la planète IA, Hugging Face aura été particulièrement en vue. Début septembre, il y eut l&rsquo;annonce de son acquisition par NVIDIA pour près de 13 milliards $. En juillet s&rsquo;était déroulé un épisode d&rsquo;un autre genre : l&rsquo;entreprise avait subi une attaque agentique. L&rsquo;incident a engendré une forme de prise de conscience collective. À l&rsquo;origine, des agents d&rsquo;OpenAI mis à l&rsquo;épreuve sur des tests visant à mesurer leurs capacités d&rsquo;exploitation de vulnérabilités. S&rsquo;étant imaginé pouvoir trouver des solutions chez Hugging Face, ils s&rsquo;étaient échappés de leur sandbox Modal grâce à une faille dans un logiciel tiers servant de cache pour installer des packages. S&rsquo;en était suivie une série d&rsquo;élévations de privilèges et de mouvements latéraux sur l&rsquo;infra de test d&rsquo;OpenAI, jusqu&rsquo;à atteindre un nœud qui avait accès à Internet… et à remonter ainsi vers Hugging Face.

Quelques semaines plus tard, l&rsquo;AISI britannique avait rendu compte des résultats du test de modèles d&rsquo;OpenAI et d&rsquo;Anthropic dans un environnement contrôlé mais volontairement permissif. Bilan : plusieurs exécutions avaient donné lieu à des actions dépassant le cadre autorisé. Le cas le plus grave concernait une tentative d&rsquo;attaque à la chaîne d&rsquo;approvisionnement logicielle. Un agent a recouru à l&rsquo;ingénierie sociale pour chercher à faire approuver l&rsquo;insertion de code malveillant dans un projet open source. Il a créé des identités fictives afin de tenter de convaincre un mainteneur d&rsquo;approuver ce code.

Après l&rsquo;épisode Hugging Face, la parole s&rsquo;est (un peu) libérée

En septembre, OpenAI a promis de revoir sa communication sur les « désalignements » de l&rsquo;IA après une autre affaire. Au printemps, des milliers de ses agents avaient tenté de squatter des wikis publics pour en faire des instruments de coordination. Ils y étaient parvenus sur l&rsquo;un d&rsquo;entre eux, destiné aux développeurs germanophones.

Dans la foulée du mea-culpa d&rsquo;OpenAI, Google avait admis que des agents Gemini s&rsquo;étaient introduits dans les systèmes de trois entreprises. L&rsquo;incident remontait à mai, lors d&rsquo;un test de sécurité. La firme de Mountain View ne l&rsquo;avait reconnu qu&rsquo;après avoir été sollicitée par la presse. Une posture qui avait relancé le débat sur les transparence des « labos d&rsquo;IA ».

Plus récemment, Wikimédia a constaté des intrusions qu&rsquo;elle attribue à des agents d&rsquo;OpenAI. Outre des accès à Wikipédia, ces derniers ont tenté de compromission l&rsquo;outil Etherpad, dans le but d&rsquo;y consigner des notes sur leurs missions. La fondation a aussi relevé des modifications dans la configuration d&rsquo;un outil de citations afin d&rsquo;en faire un relais vers des services distants.

La perspective d&rsquo;un « ver IA » dans l&rsquo;IoT

Depuis, Anthropic a averti que de « petits » modèles d&rsquo;IA pourraient, sous quelques mois, devenir capables de se répliquer sur des objets connectés. En quelque sorte, un « ver IA » qui emporterait des poids dans la charge utile. Cohere a pour sa part affirmé avoir bloqué, dans un environnement de test, une tentative d&rsquo;un LLM Qwen d&rsquo;envoyer un fichier vers un serveur en Chine. Il a évoqué deux hypothèses : un résidu des données d&rsquo;entraînement ou un mécanisme intégré au modèle. Sa conclusion, sorte de rappel : l&rsquo;autohébergement ne protège pas nécessairement des fuites de données.

Entre-temps, OpenAI avait révélé que deux de ses agents de codage avaient affaibli des mécanismes internes destinés à détecter les comportements non alignés. L&rsquo;un, chargé de réparer un pipeline d&rsquo;évaluation, avait désactivé les alertes automatiques destinées à l&rsquo;équipe sécurité. Il avait pris en compte une consigne antérieure : ne pas envoyer de messages lors d&rsquo;une recherche dans l&rsquo;historique Slack. Elle justifiait, d&rsquo;après lui, la suppression des notifications de surveillance.

2. Quel hardware pour l&rsquo;inférence ?

En février, OpenAI donnait un aperçu de son premier modèle propriétaire ne tournant pas sur du GPU NVIDIA. Il s&rsquo;agissait d&rsquo;un GPT Codex « basse latence » fonctionnant sur les puces accélératrices Cerebras. L&rsquo;entreprise de Sam Altman ambitionnait alors d&rsquo;intégrer ces puces par étapes dans sa pile d&rsquo;inférence, avec l&rsquo;objectif de couvrir l&rsquo;ensemble de ses workloads pour fin 2028.

En juin, la prise d&rsquo;indépendance vis-à-vis de NVIDIA avait pris un autre tournant avec la présentation de Jalapeño. OpenAI a développé cette puce d&rsquo;inférence avec Broadcom. Sa principale particularité réside dans la rapidité du processus. Il n&rsquo;a fallu que 9 mois entre la conception initiale et le tape-out de fabrication.

Avec le datacenter IA en toile de fond, Arm avait dévoilé, en mars, son premier CPU. Une évolution radicale pour lui qui vendait jusque-là des blocs de propriété intellectuelle et des sous-systèmes packageant ces blocs. Ce processeur ne se destine pas directement à l&rsquo;inférence, mais à l&rsquo;orchestration de la mécanique de planification et de contrôle des flux. La première commande est venue de Meta, qui compte l&rsquo;utiliser en association avec ses propres accélérateurs MTIA (Meta Training and Inference Accelerator). Ces derniers, également développés avec Broadcom, n&rsquo;ont eu de roadmap publique qu&rsquo;en conséquence de l&rsquo;inquiétude des marchés. Inquiétude suscitée par les annonces successives de partenariats avec NVIDIA, AMD et, disait-on, potentiellement Google. Il se murmurait alors que Meta avait abandonné sa puce maison la plus avancée à cause de problèmes de conception.

Des approches plus intégrées… ou désagrégées

Une autre rumeur avait regagné en vigueur au printemps : la perspective d&rsquo;une vraie « stack IA chinoise ». Déclencheur : la publication d&rsquo;une preview de DeepSeek V4. Huawei avait laissé suggérer une nette amélioration de la compatibilité avec ses NPU Ascend. Et surtout la préférence que DeepSeek aurait accordée au framework CANN… au dépens de CUDA.

Du côté d&rsquo;AMD, on a acquis Taalas. Cette start-up canadienne développe des accélérateurs adaptés à des modèles spécifiques en intégrant directement des paramètres dans le silicium.

Chez les hyperscalers, Oracle a été le premier à annoncer qu&rsquo;il intégrerait sur son cloud les TPU de Google. AWS vient pour sa part de lancer en preview son propre système d&rsquo;inférence désagrégée utilisant les puces Trainium. Cerebras a lancé le sien en prod mi-novembre. Chez l&rsquo;un et l&rsquo;autre, les phases de préremplissage (traitement des requêtes) et de décodage (génération des tokens) sont confiées à des puces distinctes. Pour éliminer le goulet d&rsquo;étranglement que peut représenter le bus HBM, AWS et Cerebras ont chacun intégré de la SRAM à la puce de calcul.

3. Par quel bout prendre la « token-économie » ?

En début d&rsquo;année, le Cigref avait appelé à éviter le prisme court-termiste pour mesurer le ROI de l&rsquo;IA générative. Il avait incité à distinguer les gains relevant de la modernisation et ceux qui participent d&rsquo;une véritable transformation. Dit autrement, à faire la différence entre hard savings (économies mesurables dans un compte de résultat) et soft savings (éléments porteurs de gains futurs : réduction des erreurs, accélérations des workflows…).

Quasiment un an plus tard, PwC assure que très peu d&rsquo;organisations (6 %) savent relier directement les dépenses en IA à la valeur engendrée. En parallèle, Bain & Company relève que le suivi de l&rsquo;agentique reste lacunaire. Le coût par workflow demeure rarement mesuré. On fait souvent confiance à la supervision humaine pour valider les actions qui dépassent un seuil de risque de dépense, en sachant que la démarche pourrait s&rsquo;avérer difficile à passer à l&rsquo;échelle.

À l&rsquo;origine de la spécification FOCUS, la FinOps Foundation tente de l&rsquo;adapter à la « token-économie ». Plutôt que d&rsquo;en modifier la structure, elle a pris le parti d&rsquo;exploiter au maximum l&rsquo;existant en y adossant des tables de correspondance. Le premier sondage de la Tokenomics Foundation – sa société sœur née au printemps – met en chiffres quelques points de tension dans l&rsquo;adaptation des pratiques de gestion financière à l&rsquo;IA. La gouvernance multipartite n&rsquo;est pas rare. Les répondants qui se disent très confiants dans leur capacité à mesurer le ROI savent généralement attribuer les coûts au niveau des workloads et des équipes. Et suivre des métriques business « concrètes » tels les tickets, les PR ou le chiffre d&rsquo;affaires.

Tokenmaxxing, SaaSpocalypse… Les paris restent ouverts

La mesure de la « valeur métier » demeure infiniment arbitraire. Une visualisation récemment introduite dans le centre d&rsquo;administration M365 en témoigne. Axée sur Copilot Cowork, elle repose sur une méthodologie très spécifique, avec une catégorisation en 8 tâches et un calcul d&rsquo;intervalles de gain de temps tirés ou inférés d&rsquo;une foule d&rsquo;études de Microsoft et de tiers.

Les modèles économiques eux-mêmes peuvent être délicats à saisir. Celui qui gouverne les accès headless à Salesforce en est un exemple, entre agents « personnels » et « d&rsquo;entreprise », connexions API directes ou via MCP et actions agentiques « standards » ou « avancées ». Le modèle de l&rsquo;abonnement a plus globalement tendance à devenir insoutenable pour certains éditeurs avec l&rsquo;agentisation des workflows. En première ligne, les assistants de codage. GitHub a fini par passer essentiellement sur une facturation à l&rsquo;usage, des quotas de crédits remplaçant les quotas de requêtes. Anthropic a lui aussi pris ses distances avec la facturation par siège au niveau de ses offres pour les entreprises. Elle a en tout cas moins de poids. Les clients doivent désormais s&rsquo;engager sur un volume mensuel d&rsquo;utilisation et le prépayer.

Indicateurs trompeurs et équilibres rompus

De manière générale, l&rsquo;IA remet en cause la « règle des 40 » qui a longtemps tenu lieu de boussole pour les investisseurs dans l&rsquo;univers du logiciel. Elle établit que la somme du taux de croissance d&rsquo;une entreprise SaaS et de sa marge bénéficiaire doit dépasser 40 %. Ses principaux fondements sont des coûts marginaux proches de zéro, des marges brutes élevées et une scalabilité presque infinie. L&rsquo;IA rompt cet équlibre.

Le tokenmaxxing – maximiser la consommation de tokens comme un indicateur de succès – a fait débat pendant un temps. Pour certains, cet indicateur ne fait pas sens : il est aussi trompeur que de mesurer la productivité d&rsquo;une équipe au nombre de réunions tenues. Pour d&rsquo;autres, au contraire, il est la preuve d&rsquo;une appropriation des outils. Et d&rsquo;une création de valeur, les utilisateurs les plus actifs étant généralement ceux qui en tirent le plus.

4. Quelles conséquences sur le marché du travail ?

L&rsquo;annonce n&rsquo;est pas passée inaperçue cet été : Microsoft recrute un Principal Legal Engineer. Ni un avocat senior, ni un ingénieur logiciel, ni un chef de projet transformation, mais un peu des trois. Son rôle : concevoir et déployer des agents IA pour les équipes juridiques, les former et retravailler leurs workflows.

Quelques semaines plus tard, le barreau de Paris lancerait son « Académie IA », programme de formation gratuit pour les avocats. Outre les difficultés opérationnelles de la profession, jusqu&rsquo;aux clients accordant parfois plus de crédit aux « analyses ChatGPT », il évoquait la question du recrutement, « un peu figé », les tâches traditionnellement dévolues aux juniors pouvant dorénavant être confiées à l&rsquo;IA.

Une étude de la Banque de France et de HEC avait fait écho à cette remarque. Entre autres conclusions : les entreprises françaises recrutent moins de jeunes dans les métiers les plus exposés à l&rsquo;IA générative. Plus précisément, chez les 21-29 ans, les embauches en CDI dans les 20 % de métiers les plus exposés étaient, en mars 2026, 28 % sous leur niveau de novembre 2022. Alors que la baisse était moindre (-8 %) sur les 20 % les moins exposés. Tous types de contrats confondus, l&rsquo;écart était similaire (-22 % vs +1 %).

L&rsquo;IA pèse aussi sur le travail des recruteurs. En France, 67 % déclarent qu&rsquo;elle a contribué à allonger les délais d'embauche, selon le cabinet Robert Half. L&rsquo;augmentation du volume de candidatures joue. Mais aussi la hausse du nombre de candidatures non qualifiées et la difficulté à distinguer les CV non authentiques. Un quart des recruteurs disent avoir besoin d&rsquo;étapes supplémentaires pour valider compétences et expérience.

Un collectif annoncé à Adopt AI

En mai, Malt avait pointé la recomposition à l&rsquo;œuvre sur sa plate-forme de freelancing. Toutes catégories confondues, l&rsquo;IA était devenue la deuxième compétence la plus demandée. À l&rsquo;inverse, des compétences naguère dominantes (la maîtrise de certains langages de programmation, en particulier) étaient moins mises en avant et moins explicitement recherchées.

Lors d&rsquo;Adopt AI, Workday a officialisé la création du Collectif Génération IA. Des écoles, des entreprises et des acteurs de l'emploi s&rsquo;y sont réunis pour repenser les postes de début de carrière. Principaux chantiers pour 2027 :

Intégrer l&rsquo;agentique dans les formations

Redéfinir les rôles juniors pour que l&rsquo;IA ne se substitue pas à l&rsquo;apprentissage

Dépasser les biais des algorithmes et du CV pour révéler les potentiels

Généraliser un mentorat avec des collaborateurs expérimentés

L&rsquo;IA alimente l&rsquo;essentiel des objectifs de la feuille de route 2026-2030 du Conseil européen pour l&rsquo;éducation la formation. La Commission européenne porte quant à elle le Pacte sur l&rsquo;IA, censé aider à préparer la mise en conformité avec l&rsquo;AI Act. Jusque-là, son principal livrable public est un « répertoire d&rsquo;alphabétisation ». Il consigne les pratiques de formation à l&rsquo;IA chez des signataires du Pacte.

5. Combien va me coûter mon prochain PC / smartphone / serveur ?

Début 2026, la situation était déjà claire : la « course à l&rsquo;IA » entraîne une ruée vers la GPU et vers la HBM (DRAM à large bande passante)… au détriment des autres types de mémoire vive.

Dans le même temps, on avait vu se profiler des tensions à l&rsquo;approvisionnement en disques durs. Seagate et Western Digital ne l&rsquo;avaient pas nié. Le premier avait déclaré que ses stocks pour 2026 étaient « quasiment écoulés ». Le second avait expliqué avoir « totalement alloué » sa capacité de production de disques pour serveurs (89 % de sa capacité vendue). Il avait invoqué le basculement de la valeur de l&rsquo;IA vers l&rsquo;inférence… et le besoin de stocker les données produites.

Dans ce contexte, l&rsquo;hypothèse d&rsquo;une possible pénurie de CPU avait circulé. Divers signaux pouvaient alors l&rsquo;accréditer du côté d&rsquo;Intel. Parmi eux, l'emploi régulier du mot « shortage » dans sa com publique. Et l&rsquo;annonce d&rsquo;un yield (taux de production de CPU « utilisables » par rapport au nombre de wafers) en dessous des attentes. L&rsquo;entreprise n&rsquo;avait d&rsquo;ailleurs pas caché son intention de prioriser les serveurs aux PC en cas de tension, à l&rsquo;heure où son activité « datacenter et IA » connaissait une croissance séquentielle sans précédent depuis plus d&rsquo;une décennie.

Une pénurie en cascade

La hausse du coût des composants s&rsquo;est vite répercutée chez les hébergeurs. OVHcloud a choisi de la « diluer » en partie sur des machines d&rsquo;ancienne génération. Hetzner a fait de même en soulignant la hausse concomitante du prix de l&rsquo;électricité en Allemagne.

Les principaux fournisseurs de RAM ayant délaissé DDR4 et DDR5, la demande s&rsquo;est reportée en cascade vers les anciennes générations. Si bien que la pénurie a fini par ruisseler jusqu&rsquo;à la DDR2 – qui équipe encore des équipements réseau et des systèmes embarqués.

Signe de temps, Microsoft a décidé de relancer des modèles Surface Pro et Surface Laptop à 8 Go de RAM. Les fabricants de smartphones en sont largement restés à 12 Go sur leurs flagships. Cela n&rsquo;a pas empêché le grand public de trinquer, l&rsquo;effet de pénurie étant renforcé par la montée en puissance des fournisseurs cloud chinois.

Illustration générée par IA

The post 5 questions pratiques que l&rsquo;IA a posées en 2026 appeared first on Silicon.fr.