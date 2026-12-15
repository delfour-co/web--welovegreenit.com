---
title: "6 choix d’OVHcloud qui ont guidé la conception des LLM Olala"
date: 2026-12-14T07:09:17.000Z
source: "Silicon.fr"
language: "fr"
link: "https://www.silicon.fr/data-ia-1372/ovhcloud-olala-choix-231088"
description: "1,16 GWh : c&rsquo;est ce qu&rsquo;a consommé l&rsquo;entraînement complet d&rsquo;Olala 1.0 mini.  OVHcloud a utilisé trois supercalculateurs EuroHPC. JUPITER pour le préentraînement et le recuit. Jean Zay et MeluXina pour le fine-tuning supervisé (SFT) et l&rsquo;apprentissage par renforcement (RL..."
author: "Clément Bohic"
image: "https://www.silicon.fr/wp-content/uploads/2026/12/OVHcloud-Olala-conception.jpg"
guid: "https://www.silicon.fr/?p=231088"
categories:
  - "Data & IA"
  - "olala"
  - "OVHcloud"
draft: false
---

1,16 GWh : c&rsquo;est ce qu&rsquo;a consommé l&rsquo;entraînement complet d&rsquo;Olala 1.0 mini.

OVHcloud a utilisé trois supercalculateurs EuroHPC. JUPITER pour le préentraînement et le recuit. Jean Zay et MeluXina pour le fine-tuning supervisé (SFT) et l&rsquo;apprentissage par renforcement (RL).

Un schéma hybride séquentiel

Pour rendre le modèle plus frugal à l&rsquo;entraînement comme à l&rsquo;inférence, une architecture hybride a été retenue. Elle entrelace 29 couches d&rsquo;attention linéaire (Mamba-3) et 7 couches d&rsquo;attention globale. Elles sont réparties uniformément sur toute la profondeur – c&rsquo;est la meilleur option en termes de perte.

Le modèle de génération précédente (Dragon-3B, développé lorsque OVHcloud n&rsquo;avait pas encore acheté Dragon LLM) suivait le style Hymba, où l&rsquo;attention et le mélangeur linéaire fonctionnent en parallèle au sein de chaque couche.

L&rsquo;alternative désormais dominante est séquentielle. La plupart des couches ne contiennent qu&rsquo;un mélangeur linéaire et une minorité de couches ne contiennent que de l&rsquo;attention globale.

OVHcloud a comparé l&rsquo;agencement séquentiel, l&rsquo;approche Hymba et une variante parallèle qui maintient le mélangeur actif dans les couches d&rsquo;attention globale. À paramètres égaux, les trois schémas atteignent globalement la même perte. Mais les agencements parallèles sont 20 % plus lents à entraîner de bout en bout. L&rsquo;agencement séquentiel est par ailleurs plus simple à implémenter et à paralléliser à grande échelle.

Une conception LatentMoE

Sur la gestion des experts, l&rsquo;amélioration la plus importante provient de l&rsquo;incorporation de LatentMoE.

Dans un réseau MLP (Multi-Layer Perceptron) classique, la couche cachée interne doit être 2 à 4 fois plus large que son entrée. Cela permet de projeter les données dans un espace de plus grande dimension pour séparer et traiter des caractéristiques fines avant de les recompresser. Dans un MoE standard à fine granularité, on découpe la couche cachée en une multitude de petits experts tout en continuant à alimenter chacun avec l&rsquo;intégralité du flux résiduel. Ils doivent alors compresser l&rsquo;information.

Avec LatentMoE, chaque expert reçoit une version du flux projetée linéairement à une dimension réduite (on réduit le signal d&rsquo;entrée d&rsquo;un facteur 4). Cela redonne à chaque expert les proportions idéales d&rsquo;un MLP dense.

Comme chaque expert reçoit un vecteur d&rsquo;entrée 4 fois plus petit, ses matrices de poids contiennent 4 fois moins de paramètres et exigent 4 fois moins d&rsquo;opérations. Pour un même budget de calcul par token et une même taille de modèle, on peut donc multiplier par 4 le nombre d&rsquo;experts actifs simultanément. Avantage collatéral : la communication en parallélisme d&rsquo;experts transfère 4 fois moins de données par token.

Pour l&rsquo;entraînement, les maths plutôt que le multilinguisme

Le préentraînement d&rsquo;Olala 1.0 mini a mobilisé environ 10 400 milliards de tokens. Le recuit, 2380 milliards. Une troisième phase sur quelque 45 milliards de tokens a étendu la fenêtre de contexte de 32k à 256k.

Dans le mix, OVHcloud a donné la priorité aux mathématiques, qui n&rsquo;étaient pas le fort de Dragon-3B. Il leur a dédié un compartiment de préentraînement et en a fait le plus gros bucket du recuit (36,3 %).

Bien que le web multilingue ait représenté 41 % du préentraînement, les performances d&rsquo;Olala 1.0 mini restent en retrait. Le score en compréhension multilingue a stagné autour de 25 % tout au long du préentraînement. Il n&rsquo;a progressé que pendant la phase de recuit, lorsque des sources triées ont rejoint le mélange (notamment FineWeb-2 ainsi que Wikipédia et son augmentation Active Reading).

Les données non anglophones n&rsquo;ont pas les mêmes niveaux de qualité que ce que le dataset Nemotron-CC offre pour l&rsquo;anglais, reconnaît OVHcloud. Il admet aussi que les tokens multilingues ont été tirés aléatoirement de FineWeb-2, sans filtrage fondé sur la qualité (simplement une légère préférence pour les documents longs).

Le dataset de préentraînement :

Bucket
Tokens (milliards)
Part

Web multilingue (FineWeb-2, 36 langues)
4331,6
41,1 %

Anglais (Nemotron-CC v2)
4299,5
40,8 %

Code
933
8,9 %

Mathématiques
557,4
5,3 %

Traduction
408,3
3,9 %

Total
10 529,8
100 %

Le dataset de recuit :

Bucket
Tokens (milliards)
Part

Mathématiques
865,2
36,3 %

Multilinguisme (38 langues)
547,5
23 %

Code
450,2
18,9 %

Anglais
299,2
12,6 %

Instructions
198,5
8,3 %

Traductions
20
0,8 %

Total
2380,5
100 %

Une conservation sélective des traces de raisonnement

Olala 1.0 mini gère 4 niveaux de raisonnement (disabled, low, medium, high).

En principe, ce paramètre permet de contrôler le nombre de tokens qu&rsquo;un modèle consacre à une tâche. Dans la pratique, très peu de jeux de données incluent des annotations d&rsquo;effort de raisonnement… et lorsqu&rsquo;ils en comportent, elles décrivent plus probablement la difficulté des questions qu&rsquo;une véritable contrainte de budget.

Une alternative consiste à générer de nouvelles réponses, à ne conserver que les correctes et à étiqueter chacune selon la longueur du raisonnement ou la difficulté du problème. Une approche toutefois coûteuse : elle nécessite au moins une génération par niveau d&rsquo;effort et il faut vérifier l&rsquo;exactitude de chaque réponse pour ne pas risquer de polluer l&rsquo;entraînement.

OVHcloud a préféré une heuristique simple, peu coûteuse à calculer, fondée sur le nombre de paragraphes dans la trace de raisonnement :

Pas de trace = disabled

Moins de 5 paragraphes = low

Moins de 15 paragraphes = medium

Au-delà = high

Cette heuristique est appliquée uniquement au dernier message de l&rsquo;assistant. Or, dans une conversation à plusieurs tours, les messages précédents peuvent aussi contenir des traces de raisonnement. Par défaut, cependant, elles sont supprimées du contexte et ne sont pas utilisées pour l&rsquo;entraînement. Les conserver est effectivement peu pratique en règle générale. Le modèle doit donc apprendre à raisonner même sans raisonnement antérieur à sa disposition. Dans ce contexte, on ne peut utiliser que son dernier message pour l&rsquo;entraîner. Utiliser les précédents lui apprendrait à ignorer l&rsquo;étape de raisonnement.

Supprimer les traces précédentes élimine cependant aussi toute information qui n&rsquo;apparaît que dans le raisonnement. C&rsquo;est fréquent dans les contextes agentiques, où un modèle peut planifier plusieurs étapes à l&rsquo;avance et conserver des résultats intermédiaires.

Préserver les traces est également important pour l&rsquo;apprentissage par renforcement à plusieurs tours. Lors de cette phase, les tokens utilisés pour calculer la perte d&rsquo;entraînement doivent être exactement ceux que le modèle a vus et générés lors du déploiement. Si on supprime à chaque tour les traces précédentes, la conversation ne constitue plus une séquence unique. Il faut reformater chaque tour avec le template de dialogue et les traiter comme des échantillons d&rsquo;entraînement distincts. Lente, la procédure peut aussi déstabiliser le RL en introduisant de légères différences entre les tokens générés et ceux issus de la retokenisation.

OVHcloud a donc ajouté un paramètre preserve_thinking au template de dialogue. Son activation conserve les traces de raisonnement dans le contexte. Il n&rsquo;est utilisé que pour les échantillons à plusieurs tours dans lesquels chaque message de l&rsquo;assistant contient une trace de raisonnement – ce qui est rare dans les jeux de données publics.

Une approche en cascade pour l&rsquo;apprentissage par renforcement

Plutôt que d&rsquo;entraîner le modèle sur toutes les tâches simultanément, OVHcloud a suivi la méthodologie Nemotron-Cascade. Il a enchaîné quatre étapes. Chacune cible une famille de tâches et est initialisée à partir du checkpoint final de l&rsquo;étape précédente.

Étape
Données

Suivi d&rsquo;instructions et mathématiques
Suivi d&rsquo;instructions, sorties structurées, mathématiques, culture générale et science, multilinguisme, sûreté

Code
Programmation compétitivte et problèmes à l&rsquo;échelle d&rsquo;une fonction

Comportement d&rsquo;assistant
Utilisation d&rsquo;outils, sûreté, honnêteté, qualité de conversation, un peu de maths et de code

Agentique
Tâches à plusieurs tours : appels d&rsquo;outils, recherche sur Wikipédia et sur le web, développement logiciel en bac à sable

L&rsquo;approche en cascade présente le risque qu&rsquo;une étape dégrade les apprentissages antérieurs. OVHcloud le contrôle de deux façons. D&rsquo;un côté, évaluer chaque checkpoint sur l&rsquo;ensemble des benchmarks. De l&rsquo;autre, faire ruisseler quelques tâches entre étapes. Par exemple, celle consacrée au comportement de l&rsquo;assistant contient encore des prompts de maths et de code.

Bilan carbone : la « méthode marché » pour amortir l'empreinte de l&rsquo;entraînement en Allemagne

L&rsquo;entraînement complet d&rsquo;Olala 1.0 mini a consommé 1,16 GWh.

Cela s&rsquo;est traduit, selon OVHcloud, par l&rsquo;émission d&rsquo;environ 40 tonnes d&rsquo;équivalent CO2. Si on rapporte cette valeur à la consommation électrique, l&rsquo;intensité carbone apparaît basse : 34,5 g CO2e/kWh. La méthode de comptabilité n&rsquo;y est pas étrangère. OVHcloud n&rsquo;a pas choisi celle dite location-based et fondée sur le mix du réseau électrique où se situent les installations. Il a préféré celle dite market-based, reposant sur les instruments contractuels tels que certificats d&rsquo;attributs énergétiques (REC) et les contrats d&rsquo;achat direct d&rsquo;électricité (PPA).

La « méthode marché » a un effet amortisseur sur l'empreinte en Allemagne, où se situe JUPITER. Le supercalculateur concentre environ 70 % des émissions liées à l&rsquo;entraînement d&rsquo;Olala 1.0 mini. Soit 28 tonnes d&rsquo;équivalent CO2. On peut surtout supposer qu&rsquo;il a représente l&rsquo;essentiel de la consommation électrique, ayant assuré préentraînement et recuit. Avec la méthode basée sur la localisation, les contrats d&rsquo;électricité verte n&rsquo;auraient pas compensé le mix fortement carboné du réseau électrique allemand (autour de 300 g CO2e/kWh sur la période de novembre 2025 à octobre 2026)…

OVHcloud communique aussi des estimations d'empreinte carbone à l&rsquo;inférence. Il s&rsquo;appuie sur la méthode Boavizta : électricité x intensité carbone du réseau français (0,098 kg CO2e/kWh) x 1,2 pour le PUE + la part de fabrication du matériel correspondant au temps d&rsquo;utilisation.

Machine
Charge
Grammes CO2e par million de tokens

Serveur avec un GPU H100
32 requêtes simultanées ou plus
12 (valeur estimée)

Ordinateur portable (MacBook M1 Pro)
Une requête à la fois
30 (valeur mesurée)

Serveur avec un GPU H100
4 requêtes simultanées
42 (valeur mesurée)

PC avec 8 Go de RAM, sans GPU (AMD Ryzen 7700)
Une requête à la fois
65 (valeur estimée)

Serveur avec un GPU L4
4 requêtes simultanées
101 (valeur mesurée)

Serveur avec un GPU H100
Une requête à la fois
140 (valeur estimée)

Dans le pire des scénarios, un million de tokens émet à peu près autant qu&rsquo;une voiture essence sur 1 km, résume OVHcloud. La charge compte davantage que le matériel, souligne-t-il. Un serveur H100 très sollicité émet environ 10 fois moins par token qu&rsquo;un serveur qui ne traite qu&rsquo;une requête. Et un serveur réservé mais inactif émet presque autant par heure qu&rsquo;un serveur occupé.

Illustration générée par IA

The post 6 choix d&rsquo;OVHcloud qui ont guidé la conception des LLM Olala appeared first on Silicon.fr.