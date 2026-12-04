---
keywords: Présentation et référence;types d’activité;introduction
description: Apprenez les bases d’Adobe Target. Cet article vous présente Target, ses types d’activité, ainsi que d’autres fonctionnalités.
title: Concepts clés de Target
feature: Overview
role: User
level: Beginner
exl-id: c9555d79-d505-41ff-ba4b-ab94793f9efa
TQID: 'https://experienceleague.adobe.com/l4bZ9esCTiZNakTrNp89n5mAeFci5dp0HCLZYV-GleA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: b077c1f1-7e5f-4dbf-a193-70e9fe784bb2
    internal-label: Analytics data
  - id: b6f5758b-84f7-4943-8b05-1297a046943c
    internal-label: Experience target
  - id: c2923fce-066f-4e68-bc28-ac56b57ccb5c
    internal-label: Custom segments
  - id: ca2e0bf6-f9f8-4b6b-a630-a3c4b1455817
    internal-label: Reusable audiences
  - id: db15a02f-03cd-46fe-a53e-02064cdeadfa
    internal-label: Auto target
  - id: e73b329c-f712-4a22-abe7-bfbf3be6d0f9
    internal-label: Multivariate test
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
  - id: f2d0aafb-18af-41a0-a32e-2788eafacc2b
    internal-label: Auto-allocate
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '1365'
ht-degree: 20%
---

# Concepts clés de Target {#target-key-concepts}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez les concepts clés de [!DNL Adobe Target] : activités, emplacements, expériences, offres et audiences.

>[!ENDSHADEBOX]

Ces concepts sont les blocs de création de chaque test et personnalisation dans [!DNL Adobe Target]. Comprendre ce que chacun d’eux décrit facilite la planification des activités et l’analyse de leur fonctionnement conjoint.

## Activités et tests {#activities-and-tests}

Une activité détermine les expériences qu’un visiteur de site peut rencontrer.

Par exemple, une activité peut tester deux pages de destination : l’une qui met en évidence les chaussures d’été pour femmes et l’autre qui met en évidence les vêtements d’été plus généraux. L’activité détermine les conditions qui contrôlent le moment où chaque page apparaît et les mesures qui déterminent quelle page réussit le mieux. L’activité commence et se termine lorsque des conditions spécifiques, telles que des dates spécifiques, sont remplies, ou lorsque l’activité est approuvée et désactivée ultérieurement.

La planification est une étape importante du processus de conception d’une activité. Déterminez le moment où l’activité commence et sa durée, puis répertoriez les offres et attribuez une audience cible à chacune d’elles.

### Types d’activités {#activity-types}

[!DNL Target] comprend plusieurs types d&#39;activités. Le tableau suivant présente un aperçu de chaque type, avec des liens pour en savoir plus. Pour vous aider à choisir le meilleur type d’activité, l’équipe [!DNL Target] a également créé le [Guide des activités Adobe Target](/help/main/c-activities/target-activities-guide.md).

| Type d’activité | Description |
|---|---|
| [Test A/B](/help/main/c-activities/t-test-ab/test-ab.md) | Compare plusieurs versions du contenu du site web afin de déterminer celle qui améliore le mieux les conversions au cours d’une période de test prédéfinie. |
| [Affectation automatique](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Identifie un gagnant parmi plusieurs expériences et réaffecte automatiquement davantage de trafic au gagnant pour augmenter les conversions, tandis que le test continue à s’exécuter et à apprendre. |
| [Ciblage automatique](/help/main/c-activities/auto-target/auto-target-to-optimize.md)<br>![Target Premium](/help/main/assets/premium.png) | Utilise le machine learning avancé pour identifier plusieurs expériences hautement performantes définies par les spécialistes marketing. Les activités de ciblage automatique proposent à chaque visiteur l’expérience la plus adaptée, en fonction du profil client individuel et du comportement des visiteurs précédents présentant des profils similaires, afin de personnaliser le contenu et de générer des conversions. |
| [Utilisation des données Analytics](/help/main/c-activities/t-test-ab/t-test-create-ab/create-a4t.md) (A4T) | Configure une activité pour utiliser [!DNL Adobe Analytics] comme source de création de rapports. Ce type d’activité nécessite que le compte [!DNL Adobe Experience Cloud] soit lié à la fois à [!DNL Analytics] et à [!DNL Target]. |
| [Test multivarié](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Multivariate Testing (MVT) compare les combinaisons d’offres dans les éléments d’une page afin de déterminer la combinaison la plus performante pour une audience spécifique. Il identifie l’élément qui affecte le plus le succès de l’activité. |
| [Ciblage d’expérience](/help/main/c-activities/t-experience-target/experience-target.md) | Le ciblage d’expérience (XT) diffuse du contenu à une audience spécifique, selon un ensemble de règles et de critères définis par les responsables marketing. |
| [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<br>![Target Premium](/help/main/assets/premium.png) | Automated Personalization (AP) associe des offres ou des messages et utilise le machine learning avancé pour faire correspondre différentes variations pour chaque visiteur, en fonction du profil client individuel, afin de personnaliser le contenu et de générer des conversions. |
| [Recommandations](/help/main/c-recommendations/recommendations.md)<br>![Target Premium](/help/main/assets/premium.png) | Détermine comment un produit est suggéré à un visiteur ou une visiteuse du site Web, en fonction des activités de ce visiteur ou de cette visiteuse sur le site.<br>Par exemple, pour encourager les personnes qui achètent un sac à dos à envisager d&#39;acheter des chaussures de randonnée et des bâtons de randonnée, une recommandation peut afficher les articles qui sont souvent achetés ensemble, à l&#39;aide de l&#39;algorithme « Les personnes qui ont acheté ceci ont également acheté cela ». Pour encourager les visiteurs à passer plus de temps sur un site de média, une recommandation peut suggérer des vidéos similaires à celle regardée, à l’aide de l’algorithme « Les personnes qui ont vu ceci ». |

>[!NOTE]
>
>Les recommandations peuvent désormais être incluses dans les tests A/B (y compris les activités d’affectation automatique et de ciblage automatique) et les activités de ciblage d’expérience. [Recommandations en tant qu’offre](/help/main/c-recommendations/recommendations-as-an-offer.md). Cette fonctionnalité nécessite une licence [Target Premium](/help/main/c-intro/intro.md#premium).

## Emplacements {#locations}

Il s’agit principalement d’une page d’un site web. Un emplacement peut également être un emplacement dans une application mobile, un e-mail ou tout autre emplacement où une optimisation s’exécute.

Les emplacements sont essentiels aux activités et expériences. Chaque emplacement peut effectuer l’une des opérations suivantes, les deux, ou aucune des opérations suivantes :

* Afficher et permuter le contenu pour les visiteurs.
* Consigner le comportement des visiteurs.

Dans [!DNL Target Standard], un emplacement peut être n’importe quel élément d’une page, à condition que chaque page à suivre contienne une seule ligne de code dans la section `<head>` qui active [!DNL Target]. Cette ligne de code appelle les bibliothèques JavaScript nécessaires pour collecter des informations et fournir des expériences ciblées aux visiteurs.

La combinaison des emplacements avec les audiences offre un nombre presque illimité d’options pour les informations de ciblage. Par exemple, un visiteur qui ne s’est jamais rendu sur le site auparavant peut voir un coupon de remise pour les nouveaux clients, tandis que la page peut afficher des offres plus optimisées pour les clients récurrents pour les visiteurs qui se sont rendus sur le site auparavant.

Les emplacements peuvent également suivre la progression d’un visiteur sur un site web et déterminer s’il réalise une mesure de succès spécifique, telle que l’ajout d’un article dans son panier ou l’exécution d’un achat.

## Expériences et conceptions de page {#experiences}

Une expérience, parfois appelée « recette », définit le contenu qui s’affiche sur une page et d’autres éléments de la page, tels que les liens.

Une expérience détermine l’offre qui s’affiche à un emplacement donné lorsque des données de ciblage spécifiques sont réunies. Par exemple, une expérience peut afficher une offre d’expédition de deux jours en haut de la page pour un visiteur récurrent et une remise de 10 % au même emplacement pour un nouveau visiteur.

Une expérience se compose d’offres, de ressources d’image ou d’autres éléments HTML (tels que des liens) qui apparaissent sur la page afin d’orienter le visiteur vers le résultat souhaité. [!DNL Target] combine des emplacements, des offres et des expériences pour déterminer le contenu qui s’affiche sur un site au cours d’un test spécifique.

Une expérience peut également être une conception de page différente. Par exemple, une expérience peut comporter un ensemble de liens dans la partie supérieure de la page tandis qu’une autre expérience comporte différents liens ou les mêmes liens dans un ordre différent. Un test peut également déterminer si une image offre plus d’effet élévateur qu’une autre, ou si une publicité est plus susceptible d’être cliquée en haut d’une page ou à un autre emplacement.

[!DNL Target] optimise les expériences de chaque visiteur sur les points de contact numériques et teste différentes expériences pour déterminer celle qui réussit le mieux. Le ciblage minutieux des expériences garantit que les visiteurs et visiteuses du site voient les offres les plus pertinentes aux bons emplacements sur la page, ce qui améliore les chances de réussite de leur visite.

## Offres {#offers}

Une offre est le contenu affiché sur les pages web lors de campagnes ou d’activités. Lorsque les pages web sont testées, le succès de chaque expérience est mesuré avec différentes offres dans les emplacements.

Une offre peut contenir différents types de contenu, notamment :

* Image
* Texte
* HTML
* Lien
* Bouton

Par exemple, une page web peut afficher l’une des deux offres, selon que le visiteur a déjà consulté le site.

## Audiences {#audiences}

Les audiences définissent la cible d’une activité et sont utilisées partout où le ciblage est disponible. Ils optimisent le contenu ciblé pour les participants à l’activité qui répondent à des critères spécifiques.

[!DNL Target] Les audiences cibles sont un jeu défini de critères de visiteurs. Les offres peuvent être ciblées sur des audiences (ou segments) spécifiques et seuls les visiteurs et visiteuses appartenant à cette audience voient l’expérience qui leur est ciblée. Par exemple, une activité peut cibler une audience composée de visiteurs et visiteuses qui utilisent un navigateur ou un système d’exploitation spécifique, de personnes issues d’une zone géographique ou qui accèdent à la page à partir d’un certain moteur de recherche.

Les audiences peuvent être enregistrées pour réutilisation dans plusieurs activités ou elles peuvent être créées pour une activité spécifique.

| Type d’audience | Description |
|---|---|
| Audiences réutilisables | Peut être sélectionné pour n’importe quelle activité. La modification d’une de ces audiences la modifie pour toutes les activités qui l’utilisent. |
| Segments personnalisés | Également appelés segments spécifiques à une campagne. Spécifique à une campagne dans Target Classic. Créé dans le cadre de la campagne et ne peut pas être réutilisé dans d’autres campagnes. |
| Audiences partagées | Peut être partagé entre les solutions [!DNL Adobe Experience Cloud]. Consultez [Audiences](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=fr) pour voir des exemples. |

Pour plus d’informations sur la manière dont le profil du visiteur suit les informations sur les visiteurs d’un site, voir [Profils de visiteur](/help/main/c-target/c-visitor-profile/visitor-profile.md).

## Vidéos de formation {#training-videos}

Les vidéos suivantes contiennent davantage d’informations sur les concepts abordés sur cette page.

+++ Types d&#39;activités (9:03)

Cette vidéo explique les types d’activités disponibles dans [!DNL Target Standard/Premium].

* Décrire les types d’activités inclus dans [!DNL Adobe Target]
* Sélectionner le type d’activité approprié pour atteindre vos objectifs
* Décrire le processus assisté en trois étapes qui s’applique à tous les types d’activités

>[!VIDEO](https://video.tv.adobe.com/v/29340?captions=fre_fr)

+++

+++ Utilisation des audiences dans Adobe Target (6:21)

Cette vidéo explique de quelle façon utiliser les audiences dans [!DNL Target Standard/Premium].

* Explication du terme « audience »
* Explication des deux façons d’utiliser les audiences pour l’optimisation
* Recherche d’audiences dans la liste des audiences
* Ciblage d’une activité sur une audience
* Utilisation d’audiences à des fins de création passive de rapports dans une activité

>[!VIDEO](https://video.tv.adobe.com/v/30143?captions=fre_fr)

+++

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-key-concepts.md}}
