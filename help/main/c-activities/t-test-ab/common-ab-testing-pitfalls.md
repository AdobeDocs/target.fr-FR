---
keywords: AB;A/B;AB...n;erreurs;écueils;erreur;écueil;pertinence;gagnant;différence statistique;statistique;puissance statistique;affectation du trafic;affectation;
description: Découvrez comment éviter les écueils et les erreurs les plus courants que font les entreprises lors de l’exécution de tests A/B dans [!DNL Adobe Target] et d’autres solutions de test.
title: Comment éviter les erreurs courantes des tests A/B ?
feature: A/B Tests
role: User
level: Intermediate, Experienced
exl-id: db085819-1a85-4936-bdc9-7501cf9b26ce
TQID: 'https://experienceleague.adobe.com/w5ICZthuuhm1Czd2-xKv6Ud4CZR9rhSKNPCBgchB-QQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ab2570eb-4844-49aa-8334-e91a345525e5
    internal-label: A/B Tests
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '4341'
ht-degree: 75%
---
# Dix écueils courants des tests A/B et comment les éviter {#common-ab-testing-pitfalls}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez les dix écueils les plus significatifs des tests A/B, tels que l’ignorance du niveau de pertinence, la surveillance des tests ou leur arrêt précoce, et comment éviter chacun d’eux.

>[!ENDSHADEBOX]

Les tests A/B dans [!DNL Adobe Target] constituent la colonne dorsale de la plupart des programmes d’optimisation de marketing digital. Ils permettent aux spécialistes marketing de proposer à leur clientèle et aux visiteurs et visiteuses des contenus optimisés et ciblés. Cet article décrit dix des écueils les plus significatifs que rencontrent les entreprises qui exécutent des tests A/B. Elle décrit également des moyens de les éviter, de sorte que votre entreprise puisse accroître son retour sur investissement au moyen de tests et optimiser le degré de confiance des résultats des tests A/B.

Les pièges sont les suivants :

* [Écueil 1 : ignorer les effets du niveau de pertinence](#section_55F5577A13C6470BA1417C2B735C6B1D)
* [Écueil 2 : déclarer les gagnants de plusieurs tests d’offre sans aucune différence statistiquement significative](#section_FA83977C71DB4F69B3D438AF850EF3B6)
* [Écueil 3 : ignorer les effets de l’efficacité statistique](#section_0D517079B7D547CCAA75F80981CBE12A)
* [Écueil 4 : utiliser des tests unilatéraux](#section_8BB136D1DD6341FA9772F4C31E9AA37C)
* [Écueil 5 : surveillance des tests](#section_EA42F8D5967B439284D863C46706A1BA)
* [Écueil 6 : interrompre les tests de manière prématurée](#section_DF01A97275E44CA5859D825E0DE2F49F)
* [Écueil 7 : modifier l’affectation du trafic au cours de la période de test](#allocation)
* [Écueil 8 : ne pas tenir compte des effets de nouveauté](#section_90F0D24C40294A8F801B1A6D6DEF9003)
* [Écueil 9 : ne pas tenir compte des différences pendant le délai de réflexion](#section_B166731B5BEE4E578816E351ECDEA992)
* [Écueil 10 : utiliser des mesures qui ne reflètent pas les objectifs de l’entreprise](#section_F0CD6DC7993B4A6F9BEEBB31CD1D9BEE)

## Écueil 1 : ignorer les effets du niveau de pertinence {#section_55F5577A13C6470BA1417C2B735C6B1D}

### Niveau de pertinence et niveau de confiance

Quelle est la probabilité que votre test signale une différence significative du taux de conversion entre deux offres alors qu’il n’y a en réalité aucune différence ? C’est ce que le *niveau de pertinence* d’un test permet de déterminer. Ces résultats trompeurs sont souvent appelés faux positifs et, dans le monde des statistiques, sont appelés erreur de type I (si vous rejetez à tort l’hypothèse nulle qui est, en fait, vraie).

Lorsque vous spécifiez le niveau de pertinence d’un test A/B, vous effectuez un compromis entre votre tolérance consistant à accepter qu’une expérience est meilleure que l’autre lorsqu’elle ne l’est vraiment pas (erreur de type I ou « faux positif ») et le fait de ne voir aucune différence statistique entre les expériences lorsqu’il existe réellement une différence réelle (erreur de type II ou « faux négatif »). Le *degré de confiance* est déterminé avant l’exécution du test.

L’*intervalle de confiance*, qui est déterminé une fois le test terminé, est affecté par trois facteurs clés :

* Taille de l’échantillon du test
* Niveau de pertinence
* Écart type sur la population

Le spécialiste du marketing sélectionne le niveau de pertinence avant la conception du test et l’écart type de la population ne peut pas être impacté, de sorte que le seul facteur « contrôlable » est la taille de l’échantillon. La taille d’échantillon requise pour un intervalle de confiance qui vous convient, ainsi que le temps nécessaire pour l’atteindre, sont des éléments clés qui doivent être déterminés pendant la conception du test.

L’approche du *degré de confiance*, un autre terme directement lié, est plus positive. Plutôt que de stipuler la probabilité que vous obteniez un faux positif, comme le fait le niveau de pertinence, le degré de confiance représente la probabilité que votre test ne commette pas cette erreur.

Les niveaux de confiance et de signification sont directement liés car :

100 % - degré de confiance = niveau de pertinence

Dans les tests A/B, les marketeurs appliquent souvent des niveaux de confiance de 95 %. D’après l’équation ci-dessus, cela correspond visiblement à un niveau de pertinence de 5 %. Un test avec un niveau de confiance de 95 % signifie que vous avez 5 % de chances de détecter une augmentation statistiquement significative, même lorsqu’en réalité, il n’y a aucune différence entre les offres.

Comme l’illustre le graphique ci-dessous, plus vous exécutez de tests, plus il est probable qu’au moins un de ces tests génère un faux positif. Si, par exemple, vous exécutez 10 tests avec un degré de confiance de 95 %, il y a environ 40 % de chances que vous détectiez un ou plusieurs faux positifs (étant donné qu’il n’y a aucun effet élévateur réel : Pr(au moins un faux positif) = 1 - Pr(aucun faux positif) = 1 - 0,95^10 = 40 %).

![Graphique à barres de la probabilité d’au moins un faux positif : 5 % pour 1 test, environ 40 % pour 10 tests et environ 64 % pour 20 tests, avec un niveau de confiance de 95 %](assets/pitfalls1.png)

Pour les services marketing, 95 % constitue généralement un compromis raisonnable entre le risque de faux positifs et de faux négatifs.

### Quand prêter une attention particulière

Toutefois, deux situations demandent de s’intéresser de près au niveau de pertinence et à ses implications dans les résultats du test : la segmentation post-test et le test de plusieurs offres.

#### Segmentation post-test

Les marketeurs découpent souvent les résultats d’un test en fonction des segments de visiteurs une fois le test A/B terminé. Les segments courants comprennent le type de navigateur, le type d’appareil, les zones géographiques, l’heure de la journée et les nouveaux visiteurs par rapport aux visiteurs récurrents. Cette pratique, appelée segmentation post-test, permet d’obtenir d’excellentes informations sur les segments de visiteurs. Les spécialistes marketing peuvent alors utiliser ces informations pour créer un contenu différencié mieux ciblé et plus approprié.

Si le taux de conversion ne présente aucune réelle différence, la probabilité d’un faux positif équivaut au niveau de pertinence chaque fois que vous testez un segment. Comme nous l’avons mentionné, la probabilité d’obtenir au moins un faux positif augmente avec chaque nouveau test exécuté. Par essence, chaque segment post-test représente un test distinct. Avec un niveau de pertinence de 5 %, vous risquez d’obtenir un faux positif chaque fois que vous examinez 20 segments post-test, en moyenne. Le graphique ci-dessus illustre de quelle façon cette probabilité augmente.

La probabilité d’obtenir au moins un faux positif augmente avec chaque nouveau test exécuté. Par essence, chaque segment post-test représente un test distinct, ce qui augmente la probabilité d’un faux positif. Cette augmentation peut être encore plus importante si les segments sont corrélés.

Suffirait-il alors de ne pas procéder à une segmentation post-test ? Non. Les segments post-test sont utiles. Au lieu de cela, pour éviter ce problème cumulatif de faux positifs avec la segmentation post-test, une fois que vous avez identifié un segment post-test, envisagez de le tester dans un nouveau test. Vous pouvez également appliquer la correction Bonferroni, présentée ci-dessous.

#### Test de plusieurs offres

Les spécialistes marketing testent fréquemment plus de deux offres (ou expériences) l’une par rapport à l’autre. C’est pourquoi des solutions de test A/B appelées tests A/B/n s’affichent parfois, où n correspond au nombre d’offres que vous testez simultanément.

Il est important de noter que *chaque* offre testée présente un taux de faux positifs égal au niveau de signification, comme décrit ci-dessus. Là encore, vous exécutez en fait plusieurs tests quand plusieurs offres sont comparées les unes aux autres au sein d’un seul environnement de test. Si, par exemple, vous comparez cinq offres dans un test A/B/C/D/E, vous composez quatre comparaisons : contrôle à B, contrôle à C, contrôle à D et contrôle à E. Avec un degré de confiance de 95 %, vous obtenez en fait un résultat de 18,5 %, plutôt que la probabilité de 5 % d’un faux positif.

Pour que votre degré de confiance global reste à 95 % et afin d’éviter ce problème, vous appliquez ce qu’on appelle la correction Bonferroni. À l’aide de cette correction, vous divisez le niveau de signification par le nombre de comparaisons pour obtenir le niveau de signification que vous devez atteindre avec un niveau de confiance de 95 %.

Pour appliquer la correction Bonferroni à l’exemple ci-dessus, vous utiliseriez un niveau de pertinence de 5 %/4 = 1,25 %, ce qui revient à un degré de confiance de 98,75 % pour un test individuel (100 % - 1,25 % = 98,75 %). Cette correction permet de maintenir le degré de confiance réel à 95 % avec quatre tests, comme dans l’exemple décrit.

## Écueil 2 : déclarer les gagnants de plusieurs tests d’offre sans aucune différence statistiquement significative {#section_FA83977C71DB4F69B3D438AF850EF3B6}

En cas de test de plusieurs offres, les marketeurs désignent généralement l’offre ayant l’effet élévateur le plus élevé comme gagnante du test, même s’il n’existe aucune différence statistiquement significative entre le gagnant et l’expérience venant juste après. Cette situation se produit quand la différence entre les alternatives est inférieure à la différence entre les alternatives et l’expérience de contrôle. La figure ci-dessous illustre ce concept ; les marges d’erreur (traits noirs) représentent des intervalles de confiance d’effet élévateur de 95 %. L’effet élévateur réel pour chaque offre par rapport à l’offre de contrôle est 95 % susceptible d’être inclus dans l’intervalle de confiance (la marge représentée par les traits d’erreur).

![Graphique à barres de l’effet élévateur des offres A, B et C avec intervalles de confiance : les intervalles de A et B se chevauchent, l’intervalle de C ne se chevauche pas](assets/pitfalls2.png)

Les offres A et B ont l’effet élévateur observé le plus élevé durant le test. Il est peu probable que l’offre C puisse surpasser ces offres dans un test ultérieur, puisque l’intervalle de confiance de C n&#39;approche même pas des intervalles de confiance de A ou B. Toutefois, même si l’offre A présente l’effet élévateur le plus élevé observé durant le test, il est tout à fait possible que l’offre B surpasse l’offre A dans un test ultérieur, puisque les intervalles de confiance se chevauchent.

On peut conclure ici que les offres A et B doivent être toutes deux considérées comme des gagnantes du test.

Il n’est généralement pas possible d’exécuter le test suffisamment longtemps pour identifier les performances relatives réelles des alternatives. En outre, la différence de performance entre les alternatives est souvent trop faible pour avoir un impact substantiel sur le taux de conversion. Dans de tels cas, vous pouvez interpréter les résultats comme un match nul et faire intervenir d’autres critères, tels que la stratégie ou l’alignement avec d’autres éléments de la page, afin de déterminer quelle offre mettre en œuvre. Avec plusieurs tests, vous devez accepter l’éventualité d’avoir plusieurs gagnants, ce qui, dans certains cas, élargit considérablement les possibilités quant à l’orientation à prendre en matière de développement du site web.

Si vous ne souhaitez pas identifier l’offre ayant le taux de conversion le plus élevé, vous comparez alors toutes les offres les unes aux autres. Dans l’exemple ci-dessus, vous avez n = 5 offres - vous devez effectuer n(n-1)/2 comparaisons, soit 5 &#42; (5-1)/2 = 10 comparaisons. Dans ce cas, la correction de Bonferroni exige que le niveau de pertinence du test soit de 5 %/10 = 0,5 %, ce qui correspond à un degré de confiance de 99,5 %. Toutefois, un tel degré de confiance peut exiger que vous exécutiez le test pendant une période exagérément longue.

## Écueil 3 : ignorer les effets de l’efficacité statistique {#section_0D517079B7D547CCAA75F80981CBE12A}

L’efficacité statistique vient de la probabilité qu’un test détecte une différence réelle du taux de conversion des offres. Un test peut ne pas montrer une différence statistiquement significative, même lorsqu’il existe une différence réelle dans le taux de conversion entre deux offres à la fin, en raison de la nature aléatoire, ou, comme les statisticiens aiment l’appeler, « stochastique », des événements de conversion. Hasard ou coïncidence ? On appelle faux négatif ou erreur de type II l’incapacité à détecter une différence réelle du taux de conversion.

Deux facteurs principaux déterminent la robustesse d’un test. Le premier est la taille de l’échantillon, c’est-à-dire le nombre de visiteurs inclus dans le test. Le second est la magnitude de la différence de taux de conversion que vous souhaitez que votre test détecte. C’est peut-être intuitif, mais si vous souhaitez détecter uniquement des différences de taux de conversion importantes, il y a une plus grande probabilité que le test détecte réellement de telles différences. De même, plus la différence que vous souhaitez détecter est faible, plus la taille de l’échantillon dont vous aurez besoin est importante et plus il faudra de temps pour l’atteindre.

Aujourd’hui, les marketeurs tendent à sous-estimer un nombre non négligeable de tests. En d’autres termes, ils utilisent une taille d’échantillon trop petite, ce qui signifie qu’ils risquent de ne pas détecter de vrais positifs, même si les taux de conversion présentent une différence substantielle. En fait, si vous sous-estimez continuellement la taille d’échantillon des tests que vous exécutez, le nombre de faux positifs peut être comparable au nombre de vrais positifs, voire le dominer. Il en résulte bien souvent la mise en œuvre de changements neutres sur un site (une perte de temps), voire de changements qui réduisent les taux de conversion.

![Tableau des quatre résultats possibles d&#39;un test : vrai positif, faux positif (contrôlé par le niveau de signification), faux négatif (contrôlé par le niveau de puissance) et vrai négatif](assets/pitfalls3.png)

Afin d’éviter cela, partez du principe qu’un test bien conçu comprend généralement un degré de confiance de 95 % et une efficacité statistique de 80 %. Avec un tel test, il est probable à 95 % que vous évitiez un faux positif et à 80 % que vous évitiez un faux négatif.

## Écueil 4 : utiliser des tests unilatéraux {#section_8BB136D1DD6341FA9772F4C31E9AA37C}

Avec les tests unilatéraux, la différence observée des taux de conversion des offres n’a pas à être très importante pour pouvoir désigner un gagnant à un certain niveau de pertinence. Cette approche peut sembler tentante, puisqu’elle permet de désigner des gagnants plus rapidement et plus souvent qu’avec des tests bilatéraux. Mais comme le veut l&#39;adage, «  il n&#39;y a pas de repas gratuit  », les tests unilatéraux ont un coût.

Lors d’un test unilatéral, vous évaluez si l’offre B est plus performante que l’offre A. L’orientation du test doit être déterminée au préalable – ou « a priori » dans le jargon statistique. En d’autres termes, vous devez choisir d’évaluer si l’offre B est plus performante que l’offre A ou vice versa *avant* de lancer le test. Si toutefois, en observant les résultats du test A/B, vous constatez que l’offre B est plus performante que l’offre A *puis* décidez d’exécuter un test unilatéral afin de déterminer si cette différence est significative sur le plan statistique, vous dérogez aux hypothèses sous-jacentes du test statistique. Cela signifie que vos intervalles de confiance ne sont pas fiables et que le test présente un taux de faux positifs plus élevé que prévu.

Un test unilatéral reviendrait à faire le procès d’une offre devant un juge qui a déjà pris sa décision : Dans un test unilatéral, vous avez déjà décidé quelle est l&#39;offre gagnante et vous souhaitez la prouver, plutôt que de donner à chaque expérience une chance égale de se prouver comme gagnante. Utilisez des tests unilatéraux uniquement dans les rares cas où vous cherchez seulement à déterminer si une offre est plus performante que l’autre et non l’inverse. Afin d’éviter les inconvénients d’un test unilatéral, exécutez plutôt une solution de tests A/B (tests bilatéraux), telle qu’[!DNL Adobe Target].

## Écueil 5 : surveillance des tests {#section_EA42F8D5967B439284D863C46706A1BA}

Les marketeurs surveillent fréquemment les tests A/B jusqu’à ce qu’ils en obtiennent un résultat significatif. Après tout, pourquoi effectuer des tests après avoir atteint la signification statistique ?

Malheureusement, ce n&#39;est pas si simple. Il s’avère en fait que le fait de surveiller les résultats impacte négativement la signification statistique efficace du test, Cela augmente grandement la probabilité d’obtenir des faux positifs et nuit à la fiabilité des intervalles de confiance.

Cela peut sembler déroutant. On dirait que nous disons qu&#39;en examinant vos résultats à mi-parcours, vous pouvez les faire perdre leur signification statistique. Ce n&#39;est pas exactement ce qui se passe. La raison est illustrée dans l’exemple suivant.

Supposons que vous simuliez 10 000 événements de conversion de deux offres, les deux offres ayant des taux de conversion de 10 %. Les taux de conversion sont identiques. Vous ne devriez donc détecter aucune différence dans l’effet élévateur de conversion lorsque vous testez les deux offres l’une par rapport à l’autre. Avec un intervalle de confiance de 95 %, le test produit un taux prévu de 5 % de faux positifs au moment de son évaluation après avoir récupéré 10 000 observations. Ainsi, si nous exécutons 100 de ces tests, nous obtenons en moyenne cinq faux positifs (en réalité, tous les positifs dans cet exemple sont faux, les deux offres ayant le même taux de conversion). Si, en revanche, nous évaluons le test dix fois durant son exécution (toutes les 1 000 observations), le taux de faux positifs passe à 16 %. Ainsi, la surveillance du test a plus que triplé le risque de faux positifs. Comment cela s’explique-t-il ?

Pour comprendre pourquoi, vous devez tenir compte des différentes mesures prises lorsqu’un résultat significatif est détecté ou lorsqu’aucun résultat significatif n’est détecté. Si un test statistiquement significatif est détecté, il est interrompu et un gagnant est déclaré. Si, en revanche, le résultat n’est pas statistiquement significatif, nous le laissons se poursuivre. Cette situation favorise considérablement les résultats positifs et fausse donc le niveau de pertinence réel du test.

Pour éviter ce problème, vous devez déterminer une durée de test adéquate avant de lancer le test. Bien qu’il soit acceptable de regarder les résultats du test pendant celui-ci pour vous assurer que vous l’avez correctement mis en œuvre, ne tirez pas de conclusions et n’arrêtez pas le test avant d’avoir atteint le nombre requis de visiteurs et visiteuses. Autrement dit, patience !

## Écueil 6 : interrompre les tests de manière prématurée {#section_DF01A97275E44CA5859D825E0DE2F49F}

Il est tentant d’interrompre le test si une offre est beaucoup plus ou beaucoup moins performante que les autres dès les premiers jours. Cependant, lorsque le nombre d’observations est faible, il est très probable qu’une augmentation positive ou négative soit observée par hasard, car le taux de conversion est moyenné sur un faible nombre de visiteurs. Les taux de conversion convergent vers leurs valeurs réelles sur le long terme au fur et à mesure que le test collecte davantage de points de données.

L’illustration ci-dessous présente cinq offres ayant le même taux de conversion sur le long terme. Le taux de conversion de l’offre B était médiocre pour les 2 000 premiers visiteurs et est revenu à sa valeur réelle après une longue période.

![Graphique linéaire de la différence de taux de conversion entre cinq offres alternatives et le contrôle : les différences sont importantes pour les premiers milliers de visiteurs, par exemple moins 8 à moins 9 % pour l’offre B, et convergent vers zéro à mesure que le nombre de visiteurs augmente](assets/pitfalls4.png)

On parle alors de « retour à la moyenne », ce qui peut s’avérer décevant lorsqu’une offre qui était très performante durant les premiers jours du test n’a pas conservé ce niveau de performance sur le long terme. Elle peut également entraîner une perte de revenus lorsqu’une bonne offre n’est pas mise en œuvre, car elle s’est avérée sous-performante dans les premiers jours d’un test par hasard.

De même que pour la surveillance des tests, il convient pour éviter ces problèmes de déterminer un nombre adéquat de visiteurs et visiteuses avant d’exécuter le test, puis de laisser le test s’exécuter jusqu’à ce que ce nombre de visiteurs et visiteuses ait été exposé aux offres.

## Écueil 7 : modifier l’affectation du trafic au cours de la période de test {#allocation}

Nous vous recommandons de ne pas modifier les pourcentages d’affectation du trafic au cours de la période de test, car cela peut biaiser les résultats avant la normalisation des données.

Supposons, par exemple, que vous ayez un test A/B dans lequel 80 % du trafic est affecté à l’expérience A (contrôle) et 20 % du trafic à l’expérience B. Au cours de la période de test, vous affectez 50 % pour chaque expérience. Quelques jours plus tard, vous définissez l’affectation du trafic sur 100 % pour l’expérience B.

Dans ce scénario, comment les utilisateurs sont-ils affectés à des expériences ?

Si vous modifiez manuellement la répartition de l’affectation à 100 % pour l’expérience B, les visiteurs ayant été affectés, à l’origine, à l’expérience A (le contrôle) restent dans l’expérience initialement affectée (expérience A). Le changement de l’affectation du trafic n’affecte que les nouveaux entrants.

Si vous souhaitez modifier les pourcentages ou affecter considérablement le flux des visiteurs et visiteuses pour chaque expérience, nous vous recommandons de créer une activité ou de copier l’activité, puis de modifier les pourcentages d’affectation du trafic.

Si vous modifiez les pourcentages pour différentes expériences au cours de la période de test, la normalisation des données prendra quelques jours, en particulier si de nombreuses personnes acheteuses sont des visiteurs et visiteuses récurrents.

Autre exemple, si votre test AB est fondé sur une répartition 50/50 du trafic et que vous modifiez la répartition en 80/20, les résultats pourront être faussés au cours des jours qui suivront le changement. Si le temps de conversion moyen est élevé, autrement dit si un visiteur met plusieurs heures, voire plusieurs jours à concrétiser son achat, ces conversions différées peuvent affecter vos rapports. Ainsi, dans cette première expérience où la répartition était comprise entre 50 % et 80 % et où le temps moyen de conversion était de deux jours, 50 % seulement de la population s’est convertie le premier jour du test, même si aujourd’hui, 80 % de la population a participé à l’expérience. On a l’impression que le taux de conversion a chuté, mais celui-ci sera normalisé dès lors que 80 % des visiteurs auront converti à l’issue du deuxième jour.

## Écueil 8 : ne pas tenir compte des effets de nouveauté {#section_90F0D24C40294A8F801B1A6D6DEF9003}

D’autres événements inattendus peuvent se produire si nous n’accordons pas suffisamment de temps à l’exécution d’un test. Cette fois, le problème n’est pas un problème de statistiques ; il s’agit d’une réaction au changement par les visiteurs. Si vous modifiez une section bien établie de votre site web, les visiteurs récurrents peuvent au départ moins interagir avec la nouvelle offre car leurs habitudes sont bousculées. Ainsi, une nouvelle offre supérieure est temporairement moins performante, jusqu’à ce que les visiteurs et visiteuses récurrents s’y habituent. Un faible prix à payer comparé aux gains que produira l’offre supérieure sur le long terme.

Pour déterminer si les performances de la nouvelle offre sont inférieures en raison d’un effet de nouveauté ou parce qu’elle est vraiment inférieure, vous pouvez segmenter vos visiteurs en visiteurs nouveaux et récurrents et comparer les taux de conversion. Si l’effet de nouveauté est la seule cause, la nouvelle offre gagne avec de nouveaux visiteurs. Elle le sera aussi auprès des visiteurs et visiteuses récurrents une fois que ceux-ci s’y seront habitués.

L’effet de nouveauté peut aussi avoir l’effet inverse : Les visiteurs réagissent souvent positivement à une modification uniquement parce qu’elle introduit quelque chose de nouveau. Après un certain temps toutefois, le taux de conversion chute, une fois que l’effet de nouveauté s’estompe ou que le contenu devient moins enthousiasmant. Cet effet est plus difficile à identifier, mais peut être détecté en surveillant attentivement les changements du taux de conversion.

## Écueil 9 : ne pas tenir compte des différences pendant le délai de réflexion {#section_B166731B5BEE4E578816E351ECDEA992}

Le délai de réflexion correspond à la période commençant au moment où la solution de test A/B présente une offre à un visiteur et se terminant quand le visiteur convertit l’offre. Ceci peut s’avérer important dans le cas d’offres qui affectent considérablement le délai de réflexion (par exemple, une offre avec une échéance, telle qu’une « offre limitée dans le temps - Achetez avant dimanche »).

De telles offres, qui incitent les visiteurs à les convertir plus rapidement, sembleront plus performantes si le test est interrompu immédiatement une fois l’offre expirée, puisque l’offre alternative a une échéance plus longue ou n’a pas d’échéance – le délai de réflexion est donc plus long. L’offre alternative, d’un autre côté, engendrerait des conversions après la fin du test. Ainsi, si vous interrompez le test à la fin de l’échéance, les conversions ultérieures ne sont pas prises en compte dans le calcul du taux de conversion du test.

L’illustration ci-dessous montre deux offres que deux visiteurs distincts voient en même temps un dimanche après-midi. Le délai de réflexion pour l’offre A est court et le visiteur la convertit un peu plus tard dans la journée. Le délai de réflexion de l’offre B, en revanche, est plus long. Le visiteur qui a vu cette offre réfléchit un certain temps, puis la convertit le lundi matin. Si vous interrompez le test le dimanche soir, la conversion associée à l’offre A est prise en compte dans la mesure de conversion de l’offre A, tandis que la conversion associée à l’offre B n’est pas prise en compte dans la mesure de conversion de l’offre B. L’offre B est alors considérablement désavantagée.

![Chronologie du dimanche au lundi : l’offre A a une courte période de réflexion et le visiteur convertit le dimanche, l’offre B a une période de réflexion plus longue et le visiteur convertit le lundi](assets/pitfalls5.png)

Afin d’éviter cet écueil, laissez aux visiteurs exposés aux offres du test le temps de passer à la conversion après qu’une nouvelle entrée du test a été arrêtée. Ceci vous permet d’obtenir une comparaison équitable des offres.

## Écueil 10 : utiliser des mesures qui ne reflètent pas les objectifs de l’entreprise {#section_F0CD6DC7993B4A6F9BEEBB31CD1D9BEE}

Les marketeurs peuvent être tentés d’appliquer des mesures de conversion à fort trafic et à faible variance dans l’entonnoir supérieur (le taux de clics, par exemple) afin d’obtenir plus rapidement le nombre de conversions du test. Vous devez toutefois soigneusement déterminer si le taux de clics généré constitue un indicateur adéquat par rapport à l’objectif que vous cherchez à atteindre. Les offres avec des taux de clics plus élevés peuvent entraîner une baisse du chiffre d’affaires. Cela peut se produire lorsque les offres attirent des visiteurs ayant une plus faible propension à acheter ou lorsque l’offre elle-même, par exemple une offre de remise, entraîne une baisse des recettes.

![Funnel et mesures du taux de clics en haut au profit à vie en bas : trafic plus élevé et variance moindre en haut, plus proche des objectifs commerciaux en bas](assets/pitfalls6.png)

Observez l’offre de sports d’hiver ci-dessous. Elle génère un taux de clics plus élevé que l’offre cyclique, mais étant donné que les visiteurs et visiteuses dépensent en moyenne plus d’argent sur l’offre cyclique, le fait de présenter cette dernière au visiteur génère un revenu plus élevé. Par conséquent, un test A/B ayant pour mesure le taux de clics sélectionnerait une offre qui n’optimise pas le revenu, ce qui est pourtant l’objectif ultime de l’entreprise.

![Offre de ski avec un CTR de 20 % et un chiffre d&#39;affaires moyen de 50 $, donc un chiffre d&#39;affaires attendu de 10 $, par rapport à une offre de cyclisme avec un CTR de 10 % et un chiffre d&#39;affaires moyen de 250 $, donc un chiffre d&#39;affaires attendu de 25 $](assets/pitfalls7.png)

Afin d’éviter ce problème, surveillez soigneusement les mesures de votre entreprise afin d’identifier l’impact des offres pour l’entreprise ou, mieux encore, utilisez si possible une mesure mieux adaptée à l’objectif de l’entreprise.

## Conclusion : succès grâce aux tests A/B en reconnaissant et en évitant les écueils {#section_54D33248163A481EBD4421A786FE2B15}

Vous connaissez maintenant les écueils courants liés à l’utilisation des tests A/B. Nous espérons que vous saurez déterminer quand et où vous les avez rencontrés. Nous espérons également que vous comprenez mieux certaines des statistiques et certains des concepts de probabilité impliqués dans les tests A/B, qui semblent souvent être du seul ressort des diplômés de Polytechnique.

Suivez les étapes ci-dessous afin d’éviter ces écueils et d’obtenir de meilleurs résultats des tests A/B :

* Choisissez soigneusement la mesure du test en fonction des objectifs de l’entreprise.
* Décidez du degré de confiance avant le début du test et respectez-le lorsque vous évaluez les résultats une fois le test terminé.
* Calculez la taille de l’échantillon (nombre de visiteurs) avant le début du test.
* N’interrompez pas le test tant que la taille calculée de l’échantillon n’est pas atteinte.
* Adaptez le degré de confiance lorsque vous procédez à la segmentation post-test ou à l’évaluation de plusieurs alternatives, par exemple en appliquant la correction Bonferroni.

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-test-ab-common-ab-testing-pitfalls.md}}
