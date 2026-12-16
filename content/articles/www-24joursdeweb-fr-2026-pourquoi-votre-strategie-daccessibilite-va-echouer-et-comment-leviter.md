---
title: "Pourquoi votre stratégie d’accessibilité va échouer (et comment l’éviter)"
date: 2026-12-14T23:00:00.000Z
source: "24 Jours de Web"
language: "fr"
link: "https://www.24joursdeweb.fr/2026/pourquoi-votre-strategie-daccessibilite-va-echouer-et-comment-leviter"
description: "Connaissez-vous ce paradoxe : votre produit a des métriques au beau fixe, votre équipe affiche fièrement un score Lighthouse à 100 % dans toutes les catégories, vos tests dans votre chaîne d’intégration continue sont au vert, et votre dette technique est affichée comme minime dans les outils de suiv..."
author: "Alex Palma"
image: "https://www.24joursdeweb.fr/media/pages/2026/pourquoi-votre-strategie-daccessibilite-va-echouer-et-comment-leviter/a04daef5ea-1795314451/shift-left-paris-web-1.png"
guid: "tag:www.24joursdeweb.fr,2024-10-10:/pourquoi-votre-strategie-daccessibilite-va-echouer-et-comment-leviter"
categories:
  - "web"
  - "accessibilité"
  - "écoconception"
draft: false
---

Connaissez-vous ce paradoxe : votre produit a des métriques au beau fixe, votre équipe affiche fièrement un score Lighthouse à 100 % dans toutes les catégories, vos tests dans votre chaîne d’intégration continue sont au vert, et votre dette technique est affichée comme minime dans les outils de suivi. Tout semble parfait, n’est-ce pas ? Et pourtant… Une fois que le produit passe en production et se heurte au monde réel, les retours d’accessibilité pleuvent. Ou alors, vous avez fait un audit, et il revient avec 130 pages de problèmes à résoudre.

Pourtant, vous avez bien 100 % en accessibilité dans Lighthouse, et votre SonarQube ne remonte aucune erreur… Vous ne l’aviez pas vu arriver, pas vrai ?

Alors à qui la faute ? Est-ce que les devs auraient dû mieux coder ? Est-ce que le Product Owner aurait dû remonter ce besoin ? Est-ce que le management aurait dû embarquer ce sujet dans la feuille de route ? Est-ce que l’équipe juridique et le marketing auraient dû alerter sur les risques légaux ?

Ou est-ce que c’est seulement la faute à « pas de chance » et personne n’est responsable ?

Ce scénario n’est pas un cas isolé. C’est même le mode par défaut pour de très nombreuses équipes. On aborde l’accessibilité comme des pompiers qui viendraient éteindre un incendie après avoir laissé une bougie allumée seule avec un chat, à côté d’une botte de foin bien sec… Difficile de crier à l’accident. C’est le résultat prévisible et mécanique de la façon dont la majorité des entreprises gèrent l’accessibilité aujourd’hui : en mode Shift Right. En ingénierie logicielle, où l'on représente chronologiquement un projet de gauche à droite (de l'idée jusqu’à la mise en production), cette approche consiste à repousser les vérifications tout à la fin du cycle. À l’inverse, le Shift Left (« décalage vers la gauche ») consiste à intégrer ces exigences dès la conception, au moment où les problèmes sont les plus simples et les moins coûteux à corriger.

Donc dans ce paradigme réactif, on ne conçoit pas pour inclure : on développe, on livre, et on croise les doigts. Quand la non-conformité et les obligations légales éclatent au grand jour, on rafistole une base de code qui n’a pas été prévue pour être accessible. C’est long, c’est laborieux, c’est approximatif parfois… et c’est cher. 

Une fois qu’on a rafistolé et que tout est enfin conforme, les équipes reprennent le rythme habituel en reproduisant les mêmes erreurs. Le produit est conforme, on en a sué mais c’est fait ! C'est malheureusement la « stratégie » d’accessibilité de bon nombre d'entreprises aujourd’hui encore... Mais cette illusion de pilotage est un risque métier réel : il ne faut pas confondre la conformité ponctuelle d'un livrable avec la maturité réelle de l’organisation à intégrer et maintenir l’accessibilité dans le temps. 

Parce que ça aussi, ça peut coûter cher : 

risques légaux, selon la typologie de l’entreprise

instabilité des équipes

risques pour l’image de l’entreprise

impacts sur la confiance des utilisateurices

perte invisible d’utilisateurices (par défaut d’accessibilité)

retards sur les délais et les livraisons

dette technique qui s’accumule…

Illustration issue de l’atelier « Pourquoi votre stratégie d’accessibilité va échouer - et comment l’éviter » - Alex Palma
Dans cet article, nous allons voir : 

Pourquoi vos outils de mesure actuels peuvent vous induire en erreur

Le véritable coût de la non-qualité

Comment parler le langage des décisionnaires

Comment évaluer la maturité de votre organisation en termes d’accessibilité

La méthode pour convaincre de mettre en place une vraie gouvernance dans vos équipes.

1. Vos scores vous mentent

Tout est au vert dans vos pipelines et votre monitoring ? D’un point de vue purement technique, la livraison est un succès ? Pourtant, d’un point de vue produit, elle peut s’avérer être un échec total. Mais comment une application peut-elle cocher toutes les cases de la validation interne et s’avérer inutilisable pour des personnes handicapées ?

C’est simple : les chiffres ne sont pas les bons. La vraie question est : « comment on aurait pu savoir que le produit n’est pas accessible » ? En somme, quelles sont les métriques que vous suivez, et surtout… Quelles sont les métriques que vous ne suivez pas (et que vous devriez suivre, donc !). Car le problème se situe bien souvent ici : il est extrêmement difficile de se rendre compte de ce qu’on ne sait pas.

Alors comment s’assurer que nos chiffres sont pertinents, que nos tests mesurent réellement l’accessibilité de notre produit ? Il faut commencer par regarder au bon endroit. Vos tableaux de bord surveillaient la santé de votre code, et non la viabilité de votre expérience utilisateur ni la conformité RGAA (Référentiel Général d'Amélioration de l'Accessibilité).

Avez-vous suivi, par exemple : 

le pourcentage de parcours critiques accessibles ? Mesurer des pages isolées n’a pas de sens si la personne ne peut pas finaliser son inscription, payer sa commande ou accéder à son compte.

Le nombre de critères RGAA bloquants ? Une seule rupture d’accessibilité sur un élément clé suffit à exclure définitivement une catégorie entière d’utilisateurices.

Le feedback des utilisateurices de technologies d’assistance ? Aucune suite de tests ne remplace le test d’utilisabilité par des personnes concernées. Avez-vous a minima lancé vous-même un lecteur d’écran sur votre produit ?

En réalité, plusieurs leviers d’anticipation auraient pu être activés à chaque niveau de l’organisation : on aurait pu auditer le code au fur et à mesure des développements avec des outils comme Axe, Wave, des tests automatisés en intégration continue correctement configurés… Tout ceci est insuffisant et représente le niveau zéro de l’accessibilité. Mais cela donne une première base qui permet d’avoir des informations capitales : avoir 100 % n’est pas une garantie d’accessibilité, mais si on n’a pas 100 %, on a un problème d’accessibilité monumental qu’il faut résoudre, et faire un audit est vraiment prématuré.

Une fois qu’on a résolu toutes les non-conformités remontées par les outils automatisés, on aurait également pu faire un auto audit avec l’outil ARA ou le diagnostic flash1, deux outils mis en place par DesignGouv (une équipe de la DINUM : Direction Interministérielle du Numérique), ou faire réaliser un audit RGAA par des prestataires spécialisés, pour avoir une évaluation de l’accessibilité de notre produit à l’instant T. On aurait enfin pu mener une veille des lois et des besoins, et mettre en place des bonnes pratiques d’accessibilité commune aux équipes…

Vous l’aurez compris, ce qu’il manque ici, ce ne sont pas forcément des compétences. Ce sont des métriques pertinentes et une vraie gouvernance sur le sujet. Et bien souvent, on regarde certes, mais on regarde au mauvais endroit. Si vous surveillez que votre casserole ne déborde pas en regardant l’évier plutôt que la plaque de cuisson, vous risquez de louper la catastrophe en vous disant « jusqu’ici, tout va bien ». Regarder l’évier ne vous protège pas.

Il faut donc vous assurer que vous monitorez les bonnes métriques, et que vous serez avertis au plus tôt en cas de non-conformité pour pouvoir la traiter dans le flux de développement, et non plus après la catastrophe. Pourquoi ? Parce que c’est plus facile, et que ça coûte beaucoup moins cher de reprendre une petite contribution inaccessible avant qu’elle ne soit mergée que de réparer toute la base de code à la fin du développement.

Les outils de tests automatisés permettent de dégrossir le terrain, mais soyons lucides : ils ne couvrent que 25 à 30 % des critères du RGAA. Ils pourront vérifier la présence d’une alternative textuelle, mais pas sa pertinence. Ils ne pourront pas vérifier que l’ordre de la navigation a du sens, ou si le libellé de votre bouton est suffisamment clair. Cela vous protège des erreurs de base. Pour le reste, il faudra se remonter les manches et faire des tests manuels. Utiliser un lecteur d’écran. Tester la navigation au clavier. Et intégrer ces vérifications essentielles dans le travail quotidien de vos équipes.

2. Shift right : la fabrique de la dette

Quand le produit se heurte à la réalité du terrain et que la non-conformité devient problématique, le premier réflexe d’une équipe non préparée peut parfois être de chercher les responsables. Qui a mal fait son travail ? L’équipe de dev a codé ce qu’on leur a demandé, ils n’ont souvent pas été formés, et l’accessibilité n’a jamais été abordée. Elle n’a souvent même pas été incluse dans le temps prévu pour le design ou le développement. Les délais sont les délais, on n’a pas le temps pour ça… ou pas le budget, ou les deux. En revanche, on a des excuses !

Illustration issue de l’atelier « Pourquoi votre stratégie d'accessibilité va échouer - et comment l'éviter » - Alex Palma
L’accessibilité est le parent pauvre du développement logiciel : on s’en préoccupe quand la patrouille nous rattrape et qu’on est tenus de se mettre en conformité. Et ce jour-là, personne n’est responsable. Chacun a travaillé de bonne foi dans son périmètre. Pourtant, le résultat final est un service qui exclut ses utilisateurices. L’accessibilité est l’affaire de toutes et tous, nous le savons… mais l’appliquons-nous ?

Dans la plupart des équipes que j’ai côtoyées, l’approche était de faire l’autruche et de rafistoler quand on n’avait plus le choix. J’ai souvent fait de l’accessibilité « invisible », sans le dire, parce que c’est ma manière de travailler par défaut. Mais cela implique d’être responsable de toute la chaîne : éduquer dans les revues de code, ne pas laisser passer des contributions non accessibles, et être le ou la « relou » de service sur le sujet, avec un impact relativement modeste… Car la vision d’une seule personne n’a que peu d’impact si elle n’est pas partagée par le reste de l’équipe. Et dans beaucoup d’équipes, il n’y a personne pour porter ce sujet.

Que se passe-t-il alors ? L’accessibilité est reléguée tout au bout de la chaîne de livraison, au moment de la recette finale. Voire après les premiers retours sur les problèmes d’accessibilité. Voire après l’audit qui va afficher « non conforme » sur notre page d’accueil. Ou carrément après la mise en demeure de l’ARCOM de se mettre en conformité. Bien trop tard, donc. 

Dans ce mode réactif permanent, le scénario est malheureusement assez prévisible : 

On subit la crise, le bad buzz, la mise en demeure… Une dégradation de l’image de marque et de la confiance des utilisateurices (pensez à Auchan, Carrefour, E.Leclerc et Picard, épinglés pour l’inaccessibilité de leur service de drive2, alors que ce même service serait tellement utile pour tant de personnes handicapées…).

On doit réparer : gérer les réclamations client, compter les abandons de panier ou de formulaires, perdre des clients3. Alors on somme l’équipe de faire les modifications nécessaires au plus vite pour limiter les dégâts.

On rafistole à la hâte : les équipes de développement greffent des rustines de code dans l’urgence sur un produit qui n’a jamais été conçu pour être accessible. On empile de la dette technique sur des fondations instables, en espérant que le château de cartes va tenir. Parfois, il est même totalement impossible de réparer, et il faut recoder la fonctionnalité de zéro, au grand bonheur de l’équipe de développement, évidemment, qui commence possiblement à regarder s’il n’y a pas de challenges plus intéressants ailleurs…

Ce scénario est le pire qui puisse arriver à votre produit, car il détruit sa rentabilité. Selon les études de référence en ingénierie logicielle, comme celle du NIST4, corriger un problème une fois le produit livré coûterait 30 fois plus cher que de le traiter en amont, dès la conception. Voilà une des sources de cette légende qui raconte que « l’accessibilité, ça coûte cher » : on la gère beaucoup trop tard.

Et une fois qu’on a réussi à « passer l’audit » et qu’on a enfin un produit « partiellement conforme » ou « conforme », on range l’accessibilité dans son placard et on recommence exactement la même chose à l’itération suivante : on crée une dette qui va finir par exiger qu’on la rembourse, avec les intérêts. Et s’il y avait une autre manière d’aborder cette problématique ?

Si la fatigue des équipes à gérer les incendies dans l’urgence, et le gaspillage de temps et d’argent ne suffisaient pas à tirer la sonnette d’alarme, le contexte légal devrait clore le débat. Pendant des années, beaucoup d’entreprises ont abordé le sujet avec un haussement d’épaules : « le RGAA c’est pour les grosses boites et le public ». J’ai entendu nombre de fois « ce n’est pas notre cible, on n’a pas d’utilisateurs handicapés », « on n’a pas besoin, c’est un produit interne » (c’est pire : le risque est pénal si notre produit interne bloque une personne handicapée dans la réalisation de son métier5). 

J’ai une bonne et une mauvaise nouvelle, selon qui la lira : cette époque est révolue. Avec l’entrée en application de la directive européenne sur l’accessibilité (l’EAA, pour “European Accessibility Act”)6, les choses ont changé. Le périmètre a été élargi à de très nombreux services du secteur privé (services bancaires, commerce en ligne, transports, médias…), qui sont désormais soumis à des obligations d’accessibilité.

Même si votre entreprise ne vend rien au grand public, vos clients, eux, y sont parfois soumis. Cet effet de cascade oblige de nombreuses entreprises, petites ou grandes, à se préoccuper enfin du sujet.

Je prends l’exemple d’un logiciel de newsletter utilisé par un groupe bancaire, si le logiciel en lui-même n’est pas soumis à obligation d’accessibilité, le client l’est. Et si le prestataire ne se met pas en conformité, le client risque fort d’en changer pour ne pas être impacté. D’ailleurs, les appels d'offres intègrent bien souvent des clauses d’accessibilité7. Donc si votre brique logicielle ou votre solution SaaS n’est pas accessible, vous perdez des marchés avant même d’en avoir fait la démonstration ! Ce n’est plus une lointaine projection, c’est un fait.

Aujourd’hui, les contrôles et les sanctions sont bien réels : en France, des autorités comme l’ARCOM ou la DGCCRF disposent désormais de leviers contraignants. Entre les amendes administratives pouvant atteindre 50 000 € par service non conforme et les sanctions prévues par le Code de la consommation pour l'EAA (injonctions sous astreinte financière, amendes cumulables, et jusqu’à l’interdiction de mise sur le marché ou l’obligation de retirer le service), le risque est plutôt concret8.

Traiter l’accessibilité en bout de chaîne n’est donc plus seulement un non-sens technique, humain et financier, mais un vrai risque métier à ne pas négliger.

3. Comment parler le langage des décisionnaires

Tout ça est bien beau, mais quand on est la seule personne convaincue d’avancer sur ce sujet, on ne va pas bien loin. Si vous êtes comme moi, vous avez sans doute tenté de donner des coups d’épée dans l’eau en parlant d’inclusion ou de justice sociale. Et vous avez sans doute remarqué que si tout le monde ou presque valide poliment, personne ne suit. On vous oppose des arguments qui ressemblent davantage à un évitement du sujet qu’à une réelle réflexion: « ça coûte cher », « on n’a pas le temps », « ce n’est pas prioritaire » ou encore « les personnes handicapées n’utilisent pas notre produit » (notez que le seul moyen de s’assurer de la véracité de cette affirmation est d’avoir une application totalement inaccessible qui rend de fait impossible l’usage par des personnes handicapées, je les crois donc sur parole).

Pourquoi ? Parce que l’entreprise se fiche profondément de l’inclusion. L’entreprise voit la rentabilité, le bénéfice, la gestion des risques et des coûts. Ce n’est pas en leur parlant de morale, de bienveillance ou de « devoir citoyen » que nous convaincrons les décisionnaires. Les valeurs morales et les bonnes intentions sont louables, mais ce sont les premières variables d’ajustement lorsque le planning et le budget se resserrent.

Il faut donc amener le sujet par un prisme différent, changer de lunette pour voir avec celles de la direction. Et leur langage est légèrement différent, entre arbitrages budgétaires, objectifs de rentabilité, délais à tenir et gestion des risques opérationnels. Pour être entendus, il faut donc cesser de présenter l’accessibilité comme une valeur morale, et la présenter pour ce qu’elle est réellement en termes de business : un levier de performance économique, d’excellence opérationnelle et de maîtrise des risques9.

Voici trois arguments intéressants pour s’aligner avec les besoins de l’entreprise :

L’argument économique : le coût réel du défaut de qualité

Le premier réflexe des personnes décisionnaires face à l’accessibilité est de demander combien ça va coûter. Mais la question qu’il faut amener à se poser est plutôt « combien notre inaccessibilité nous coûte déjà ? ».

Dans son rapport de référence3, le Cigref insiste sur la perte de clientèle liée au défaut d’accessibilité. On estime par ailleurs qu’au moins un milliard de personnes (15 % de la population mondiale) présente un handicap reconnu10. Globalement, le marché étendu est estimé à 2,3 milliards de personnes qui contrôlent un revenu annuel de 6,9 mille milliards de Dollars, en croissance11.

Si votre service est inaccessible, ces personnes ne vous enverront pas un mail courtois. Elles vont simplement partir chez la concurrence qui est accessible. Cette fuite de la clientèle ne remonte jamais dans les statistiques classiques. Elle est donc bien souvent invisible (c'est ce qu'on appelle le “churn”).

L’inaccessibilité de votre service peut aussi représenter un surcoût opérationnel : appels téléphoniques au support, réclamations et tickets d’assistance qui saturent les équipes de service client. Et la perte éventuelle de gros clients tenus à l’obligation d’accessibilité, qui sont donc impactés dans leurs audits par l’inaccessibilité de votre produit. S’ajoute également le coût et le temps passé à remettre techniquement en conformité un produit qui n’a pas été conçu dans cette optique, par une équipe souvent non formée. On l’a vu précédemment, corriger après coup coûte 30 fois plus cher que d’anticiper lors de la conception. 

L’argument d’efficience : rentabilité et vélocité d’équipe

La légende raconte qu’intégrer l’accessibilité ralentirait la livraison. Et si je vous disais que c’est exactement l’inverse qui se produit réellement ? Vous allez probablement livrer la première version un peu plus vite si vous ne gérez pas l’accessibilité, en effet (et encore... ça dépend du niveau de maturité sur le sujet). Mais si vous devez refondre entièrement cette première version avant de pouvoir attaquer les nouvelles fonctionnalités de votre feuille de route, vous allez tout simplement paralyser vos équipes. Pourquoi ? Parce qu’en production, corriger une simple erreur de syntaxe exige de rouvrir le ticket, de mobiliser à nouveau une personne sur le sujet, de repasser toute la chaîne de test, refaire une recette, redéployer et risquer des régressions. En amont, cela ne prend que quelques minutes, facilement intégrables dans le flux de travail quotidien.

Embarquer l’accessibilité dès la conception et dans toutes les phases du projet avec des critères clairs préserve donc la vélocité et évite d’avoir à mobiliser les équipes de développement sur de la gestion de bug et de retours clients (ce qui a une fâcheuse tendance à les démotiver, en prime). 

Les retours d’expérience du Cigref (notamment chez CACD2 et iMSA) montrent que la formation continue des équipes et l’intégration de critères clairs dès le cadrage permettent d’assainir considérablement le cycle de livraison et de réduire significativement les temps de conception et de développement12.

L’analogie stratégique : le précédent du RGPD

Pour mettre l’accent sur l’urgence du sujet, l’analogie avec le RGPD est plus que parlante. À l’époque, de nombreuses entreprises ont attendu le tout dernier moment pour se mettre en conformité à la va-vite, souvent avec des prestataires payants. Celles qui avaient anticipé ont pu aborder la transition avec sérénité et en ont fait un véritable argument de confiance client.

L’entrée en vigueur du European Accessibility Act représente la même bascule réglementaire et culturelle. Et le coût de l’inaction ne se mesure plus seulement à la hauteur des amendes administratives. Il implique également la perte d’appels d’offres ou de contrats face à des clients B2B exigeant des garanties, ainsi que la dégradation de l’image de marque en cas de contentieux public, comme nous avons pu l’expérimenter lors de l'atelier que j’ai animé pour Paris Web et A11Y Ouest « Pourquoi votre stratégie d’accessibilité va échouer, et comment l’éviter », dont cet article est une prolongation. 

Investir sur l’accessibilité n’est donc pas une dépense vaine : c’est une assurance sur la viabilité commerciale et la pérennité des produits. 

4. Ne plus confondre conformité produit et maturité d’organisation

Dans la grande majorité des équipes que j’ai côtoyées, l’accessibilité se résumait à une question (quand elle est posée, ce qui n’est malheureusement même pas toujours le cas) : « quel est notre taux de conformité RGAA ? ». C’est selon moi une erreur de diagnostic. Un audit de conformité technique évalue un livrable précis, sur un échantillon de pages données, à un instant T. C’est une photographie du produit. Et c’est là que le bât blesse : une photo n’est pas un film, et le développement logiciel n’est pas une nature morte. C’est un flux continu : on livre de nouvelles fonctionnalités, on intègre des composants tiers, on refond certains parcours, de nouvelles personnes rejoignent l’équipe avec leurs forces et leurs axes d’amélioration…

Le produit peut afficher fièrement 92 % de conformité le 24 décembre, et régresser silencieusement à un niveau catastrophique quelques mois plus tard. Tester la conformité du produit ne dit absolument rien de la capacité de l’organisation à produire et maintenir de l’accessibilité dans la durée, car cela ne repose pas sur un audit ponctuel, mais sur la gouvernance du sujet dans votre organisation.

Et c’est le piège dans lequel beaucoup d’entreprises tombent : on agit après un audit, puis on reprend nos vieilles habitudes sans les remettre en question. On a l’illusion d’agir, mais sur le plan économique, ce n’est pas vraiment un bon calcul ! Au final, on paye indéfiniment des audits pour corriger a posteriori les mêmes erreurs, parce que rien n’a changé dans notre flux de production. On a corrigé la base de code, d'accord, mais on n’a transformé ni les compétences, ni le processus de travail... Pour rompre ce cycle néfaste, il va falloir passer de la simple évaluation du produit à une réelle gouvernance de l’accessibilité. Et ça commence avec la mesure de la maturité actuelle de l’organisation.

Pour évaluer le niveau de maturité de votre entreprise sur le sujet, il existe plusieurs modèles. Le standard de référence est le Accessibility Maturity Model (AMM)13 du W3C, un cadre d’architecture organisationnelle extrêmement complet. Il fournit des spécifications et une grille d’évaluation et s’adresse plutôt aux grandes organisations, aux référents accessibilité et aux DSI qui cherchent à évaluer leurs processus internes en profondeur pour mettre en place une gouvernance globale. Il ne s’agit toutefois pas d’une norme technique contraignante comme les WCAG, mais d’un cadre de référence méthodologique et organisationnel (plus précisément, une “group note”), publié en 2022, et passé en version stable en 2025.

Si la grille du W3C vous paraît trop intimidante, vous pouvez vous pencher sur le DAMM de AbilityNet14, un autre modèle open source plus rapide et pragmatique. Pensé pour être utilisé en ateliers afin de diagnostiquer la maturité de l’entreprise, il visera plutôt les équipes produit, les managers et les organisations qui veulent faire un état des lieux rapide et identifier leurs trois priorités immédiates.

Je citerais également le DAMM de Level Access15, pionniers en la matière, mais qui n’est pas open source. En revanche, ils proposent un questionnaire simplifié16 pour avoir une première idée et un aperçu de leur modèle.

Le principe de ces outils est simple, mais essentiel : l'accessibilité n’est pas uniquement liée au code. Elle s’évalue au travers de plusieurs dimensions transversales : 7 pour le modèle du W3C, 5 pour celui d’AbilityNet. 

L’AMM du W3C va ainsi évaluer les dimensions suivantes :

Communications

Connaissances et compétences

Support

Cycle de vie de développement produit et technique

Personnel / Ressources humaines

Achats & prestataires

Culture.

Chaque dimension sera évaluée selon son stade de progression :

Inactif : absence totale de prise de conscience, aucune démarche structurée.

Lancement : prise de conscience ponctuelle, actions ad hoc (rien à voir avec le capitaine) souvent déclenchées par l’urgence ou un audit isolé.

Intégré : feuille de route formalisée, outillage dans la chaîne de production, responsabilités distribuées dans les équipes.

Optimisé : amélioration continue, implication directe d'utilisateurices handicapés, pilotage par les KPIs et exemplarité.

En commençant à évaluer ces différentes dimensions, vous commencez à regarder les indicateurs réels de la maturité de votre entreprise sur le sujet de l’accessibilité. Vous ne surveillez plus l’évier, vous avez le regard rivé sur la casserole. Il est probable que ces grilles révèlent des failles dans votre organisation, et ce sera positif car cela vous permettra de diagnostiquer la véritable source de la non-qualité, pour déplacer vos efforts là où ils ont le plus d’impact. Une mine d’or d’informations, donc !

5. Comment convaincre de mettre en place une gouvernance ?

Vous savez maintenant comment évaluer l’existant, où regarder pour avoir les bonnes métriques et les informations pertinentes, et pourquoi vous devriez le faire. C’est très bien, mais si vous êtes la seule personne convaincue, ça restera une belle intention sans aucun impact… Et on l’a vu plus tôt, parler de justice sociale ne débloque pas les budgets ni le sponsor de la direction.

Voilà donc l’étape la plus complexe : convaincre qu’il faut transformer la manière de produire pour commencer à piloter réellement l’accessibilité. Un point peut particulièrement vous aider : votre direction a besoin de visibilité et de maîtrise. Si vous amenez ce sujet sous ce prisme, vous avez donc toutes les chances d’attirer leur attention !

Pour cela, je vous recommande de traduire les enjeux dans un format que la direction maîtrise parfaitement : une matrice SWOT17 (Forces, Faiblesses, Opportunités, Menaces).

Préparer ses cadeaux le 23 décembre, bon plan ou pas ?

 Transcription de la matrice SWOT

 Forces : Gain de temps toute l’année, zéro charge mentale jusqu’au 22 au soir.

 Faiblesses : Stress maximal, choix par défaut, budget explosé sur les derniers articles en rayon.

 Opportunités : adrénaline garantie, test grandeur nature de sa résistance nerveuse en magasin.

 Menaces : Rupture de stock généralisée, cadeaux ratés, crise diplomatique au réveillon.

Cette matrice permet de dépersonnaliser le débat, de le recentrer sur les fragilités internes et la pression externe, tout en mettant en avant les forces et les opportunités de la proposition. En réalisant une matrice SWOT sur le Shift Right (le statu quo), et une sur le Shift Left (la gouvernance), vous mettez en lumière les forces et les faiblesses des deux modèles. L’objectif est de démontrer que même si la mise en place d’une gouvernance va demander un réel effort de démarrage, elle coûtera infiniment moins cher à moyen et long terme, et elle limite drastiquement les risques métier.

Avec ces deux tableaux devant les yeux, le statu quo deviendra assez difficile à défendre ! Bravo, vous venez de rendre un sujet abstrait tangible pour votre direction.

Et pour qu’on vous suive sur la mise en place de cette gouvernance, il va aussi falloir donner de la visibilité sur les évolutions, afin de permettre d’en mesurer le retour sur investissement. Pour maintenir l’effort sur la durée, il faudra donc remplacer les métriques de façade par un réel pilotage des indicateurs pertinents. Suivre uniquement un score d'audit ponctuel revient à piloter en regardant dans le rétroviseur... 

Alors plutôt que d’investir toute son énergie sur le seul taux de conformité RGAA, vous pouvez proposer de suivre les quatre familles de KPIs recommandées par le Cigref18 (et je vous invite vivement à aller lire ce document qui est d’une richesse incroyable sur le sujet, preuve en est le nombre de références qui lui sont liées dans cet article) :

Les KPIs de conformité

Les KPIs opérationnels

Les KPIs de gouvernance

Les KPIs de formation et d’acculturation

La force de ces indicateurs est de rendre impossible les angles morts et de voir en un coup d’œil si on sort de la fabrique de la dette technique, ou si on s’y enfonce tristement. Ils permettent de piloter l’accessibilité pour ce qu’elle est : un vrai sujet de qualité.

J'ajoute enfin dans votre boite à outils ce mémo que j’ai rédigé pour l'atelier, et qui propose des exemples d'indicateurs concrets à surveiller (ou en version PDF).

Conclusion : rangez les lances à incendie !

Au fond, la question n’est plus tellement de savoir si nous allons devoir traiter le sujet de l’accessibilité. Entre les évolutions légales, les exigences des clients B2B et le coût réel de la non-qualité, l’inaction est aujourd'hui devenue l’option la plus risquée et la plus coûteuse.

La seule question qui reste en suspens est donc de choisir quand et comment nous allons payer la facture. Il est possible de continuer en mode « pompier » : laisser les tableaux de bord au vert nous bercer d’illusions, et bricoler des rustines dans l’urgence à trente fois le prix, puis recommencer à zéro à la prochaine itération. Mais il est aussi possible de décider de reprendre le contrôle en mettant enfin en place une vraie gouvernance, comme un standard d’ingénierie qui permet de livrer durablement des produits de qualité et utilisables par tout le monde.

Alors, puisque c’est l'heure des bonnes résolutions, que fait-on pour 2027 ?

ARA et Diagnostic Flash ↩

Action en justice et mises en demeure contre les enseignes de la grande distribution (Auchan, Carrefour, E.Leclerc, Picard) pour défaut d’accessibilité de leurs sites e-commerce et drives - Communiqués de presse des associations Droit Pluriel et Intérêt à Agir (juillet 2025). Droit Pluriel, mise en demeure des entreprises Auchan, Carrefour, E.Leclerc et Picard surgelés

Intérêt à agir, Assignation en référé

Intérêt à agir, décision Carrefour ↩

Accessibilité numérique : Organiser, piloter et outiller le passage à l’échelle dans les grandes organisations (Section 1.2 : Un enjeu stratégique et économique : le coût du défaut d’accessibilité et la perte sèche estimée jusqu’à 20 % de clientèle), Cigref (Mai 2026).

Rapport Cigref - accessibilité numérique, organiser, piloter et outiller le passage à l’échelle dans les grandes organisations. ↩ ↩

Rapport NIST 2002 Table 5-1 (Relative Cost to Repair Defects When Found at Different Stages of Software Development), qui chiffre officiellement le ratio de coût pour réparer un bug à 1x à la conception, contre 30x après mise en production. ↩

Code du travail (Obligation d’adaptation du poste de travail et non-discrimination) : Loi n° 2005-102 du 11 février 2005 pour l’égalité des droits et des chances et Article 225-1 à 225-2 du Code pénal (Sanctions pénales en cas de discrimination liée au handicap au travail). Voir aussi le cadrage des applications internes/agents dans le rapport Cigref 2026. ↩

Directive (UE) 2019/882 relative aux exigences en matière d’accessibilité applicables aux produits et services (European Accessibility Act), transposée en droit français par la loi n° 2023-171 et le décret n° 2023-931 du 9 octobre 2023, en vigueur depuis le 28 juin 2025. ↩

Critères appliqués lors des processus d’achats IT (Grille AN-01 à AN-06) Retour d’expérience Groupe La Poste et clauses types de la Direction des Achats de l’État (DAE / DINUM), documenté dans le rapport Cigref 2026 (p. 44-45). ↩

Cadre de contrôle et de sanctions. Loi n° 2005-102 du 11 février 2005 (Art. 47, modifié par l’ordonnance n° 2023-859 du 6 septembre 2023) pour le contrôle de l'ARCOM et le plafond de 50 000 € ; Décret n° 2023-931 du 9 octobre 2023 et Code de la consommation (Art. L. 412-13 et D. 412-49 à D. 412-68) pour les contrôles et sanctions de la DGCCRF au titre de l'EAA. ↩

The Business Case for Digital Accessibility, W3C Web Accessibility Initiative (WAI). ↩

The World Bank (2018). ↩

Gaudiano, P. and Hunt, E.; Forbes.com (2016). ↩

Accessibilité numérique : Organiser, piloter et outiller le passage à l’échelle dans les grandes organisations, Cigref (Mai 2026), Retours d'expérience CACD2 (Crédit Agricole Conseil et Développement Digital), optimisation des cycles de développement et réduction par trois des besoins de pré-audits (p. 52). ↩

Accessibility Maturity Model du W3C. ↩

DAMM d'AbilityNet et son mode d'emploi. ↩

DAMM de Level Access. ↩

Questionnaire simplifié de Level Access. ↩

Matrice SWOT (Strengths, Weaknesses, Opportunities, Threats) : outil d’analyse stratégique. ↩

Section 3.2.3 - Suivi des KPIS et démonstration du ROI, rapport Cigref (Mai 2026), page 63 ↩