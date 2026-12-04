---
keywords: Target Standard;Recommandations;Target Premium;Automated Personalization;ciblage automatique;ciblage auto;autorisations;qu’est-ce qu’Adobe Target
description: Découvrez les principes de base d’Adobe [!DNL Target] Standard et d’Adobe [!DNL Target] Premium.[!DNL Target] Premium inclut des fonctionnalités avancées qui ne sont pas disponibles dans le produit standard.
landing-page-description: Personnalisez l’expérience client afin de maximiser les recettes de vos sites web et mobiles, de vos applications, de vos médias sociaux et de vos autres canaux digitaux.
short-description: Personnalisez l’expérience client afin de maximiser les recettes de vos sites web et mobiles, de vos applications, de vos médias sociaux et de vos autres canaux digitaux.
title: Qu’est-ce que Target ?
feature: Overview
role: User, Leader
level: Beginner
exl-id: 0e729c71-618b-4ab8-93a3-d37e73ec2740
TQID: 'https://experienceleague.adobe.com/Mr8fwY1FNfJShSezC50YX1QeBagmuovUySsQUO8jPqo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1635'
ht-degree: 47%
---
# Présentation de [!DNL Target] {#intro-target}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez ce qu’est [!DNL Adobe Target], en quoi [!DNL Target Standard] et [!DNL Target Premium] diffèrent, et où trouver le kit de bienvenue et les ressources de formation.

>[!ENDSHADEBOX]


>[!CONTEXTUALHELP]
>id="target_sample_size_ab_daily_traffic"
>title="Trafic quotidien"
>abstract="Nombre d’utilisateurs et d’utilisatrices participant à votre expérience chaque jour. Si vous ne connaissez pas votre trafic quotidien, choisissez \« Volume de trafic\ » ci-dessus et le calculateur le résoudra à l’aide de vos autres entrées."

>[!CONTEXTUALHELP]
>id="target_sample_size_setup"
>title="Configurer le test"
>abstract="Ces champs définissent votre test A/B, ce que vous prévoyez de voir et le degré de confiance que vous devez avoir dans les résultats. Le champ lié à ce que vous avez sélectionné ci-dessus sera renseigné automatiquement. Renseignez le reste avec vos valeurs attendues."

>[!CONTEXTUALHELP]
>id="target_sample_size_number_experiences"
>title="Nombre d’expériences"
>abstract="Nombre de variantes dans votre expérience, contrôle compris. Un test A/B comporte 2 variantes. Cinq variantes plus un contrôle égale 6. Plus de variantes nécessitent proportionnellement plus de trafic pour maintenir la puissance statistique."

>[!CONTEXTUALHELP]
>id="target_sample_size_duration"
>title="Durée du test A/B"
>abstract="Nombre de jours d’exécution de l’expérience. Des durées plus longues donnent à votre expérience plus de temps pour collecter des données, ce qui vous permet de détecter de manière fiable des effets plus petits. Des durées plus courtes nécessitent des effets plus importants ou davantage de trafic quotidien pour obtenir un résultat fiable."

>[!CONTEXTUALHELP]
>id="target_sample_size_minimum_detectable_effect"
>title="Effet détectable minimal"
>abstract="La plus petite amélioration qui vaille la peine d’être détectée, c’est-à-dire la modification minimale de votre mesure sur laquelle vous agiriez. Il s’agit de la taille de l’effet élévateur en points de pourcentage, et non du changement en pourcentage par rapport à votre ligne de base. Par exemple, si votre ligne de base est de 5 % et qu’un effet élévateur de 1 point de pourcentage est important, saisissez 1."

>[!CONTEXTUALHELP]
>id="target_sample_size_expected_improvement"
>title="Amélioration attendue"
>abstract="Amélioration attendue de l’expérience."

>[!CONTEXTUALHELP]
>id="target_sample_size_variance"
>title="Variance"
>abstract="Dispersion des valeurs de votre mesure, et non leur moyenne. Une mesure telle qu’un CTR (principalement des 0 et des 1) présente une faible variance, tandis qu’une mesure telle que le chiffre d’affaires par utilisateur ou utilisatrice (quelques personnes qui dépensent beaucoup et beaucoup d’autres qui dépensent peu) peut présenter une variance beaucoup plus élevée. Si vous ne savez pas, laissez la valeur par défaut de 1."

>[!CONTEXTUALHELP]
>id="target_sample_size_confidence_level"
>title="Degré de confiance"
>abstract="Degré de confiance dont vous avez besoin pour affirmer qu’un résultat n’est pas le fruit du hasard avant de le considérer comme réel : seuil de signification statistique. Un degré de confiance de 95 % signifie qu’il y a au maximum 5 % de chances d’obtenir un faux positif. Des valeurs plus élevées réduisent le nombre de faux positifs, mais requièrent davantage de données."

>[!CONTEXTUALHELP]
>id="target_sample_size_statistical_power"
>title="Puissance statistique"
>abstract="Probabilité de détecter un effet s’il existe réellement, c’est-à-dire la sensibilité de l’expérience. Une puissance de 80 % signifie qu’il y a 80 % de chances de détecter un effet réel. Une puissance plus élevée réduit les faux négatifs, mais nécessite plus de trafic ou une exécution plus longue."

>[!CONTEXTUALHELP]
>id="target_sample_size_traffic_mode"
>title="Mode de trafic"
>abstract="Comment les utilisateurs et utilisatrices rejoignent votre expérience. Continu : les utilisateurs et utilisatrices la rejoignent quotidiennement pendant la durée de l’expérience. Le trafic est automatiquement redirigé vers les variantes les plus performantes au fur et à mesure des résultats."

>[!CONTEXTUALHELP]
>id="target_sample_size_metric_type"
>title="Type de mesure"
>abstract="Type de mesure que vous mesurez. Pourcentage : utilisez-le pour les résultats binaires tels que les clics ou les conversions, où chaque personne fait ou ne fait pas quelque chose. Nombre : utilisez-le pour des mesures telles que le chiffre d’affaires ou les pages vues, où la valeur peut varier considérablement d’une personne à l’autre."

>[!CONTEXTUALHELP]
>id="target_sample_size_auto_daily_traffic"
>title="Trafic quotidien"
>abstract="Nombre d’utilisateurs et d’utilisatrices participant à votre expérience chaque jour. Utilisé pour des expériences continues s’étendant sur plusieurs jours, avec un trafic automatiquement réorienté vers des variantes plus performantes au fur et à mesure des résultats."

>[!CONTEXTUALHELP]
>id="target_sample_size_baseline_metric_rate"
>title="Taux de mesure de référence"
>abstract="Votre performance actuelle avant le début de l’expérience, soit la moyenne du groupe témoin. Toujours requis. Pour les mesures en pourcentage, saisissez un pourcentage : si 5 % des visiteurs et visiteuses cliquent sur S’abonner, saisissez 5. Pour les mesures de comptage, saisissez la valeur décimale brute."


[!DNL Adobe Target], qui fait partie de [!DNL Adobe Experience Cloud], fournit des outils pour personnaliser les expériences client sur le web, les sites mobiles, les applications, les médias sociaux et d’autres canaux numériques. [!DNL Target] permet de maximiser le chiffre d’affaires et peut être sous licence en tant que [!DNL Target Standard] ou [!DNL Target Premium].

Le diagramme suivant résume les caractéristiques des deux licences :

![Présentation d’Adobe Target : fonctionnalités de Target Standard et Target Premium](/help/main/c-intro/assets/target-overview.png)

## [!UICONTROL Target Standard] {#section_ACD5EFF17AAB4E979CBEFA0145CCD905}

[!DNL Target Standard] est le front-end de [!DNL Adobe Target]. Il permet la création visuelle et la gestion de tests A/B et d’activités de ciblage basées sur des règles. [!DNL Target] prend en charge l’insertion de code personnalisé dans et en dehors du workflow du [**[!UICONTROL compositeur d’expérience visuelle]**](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC). [!DNL Target Standard] offre une stratégie d’implémentation simplifiée pour vos propriétés numériques, avec une seule ligne de code sur chaque page qui gère toutes les communications entre votre site et [!DNL Target].

Les bonnes pratiques du secteur sont intégrées dans [!DNL Target Standard], ce qui le rend adapté aux utilisateurs nouveaux et expérimentés. Vous pouvez partager des données et des résultats et collaborer avec les membres de l’équipe à l’aide de [!DNL Adobe Experience Cloud].

## [!DNL Target Premium] {#premium}

[!BADGE Premium]{type=Positive}

[!DNL Target Premium] est une offre avancée qui nécessite une licence pour ajouter des fonctionnalités premium à [!DNL Target Standard]. Tous les articles [!DNL Target Premium] des guides [!DNL Target] incluent le badge **[!UICONTROL Premium]** en haut de chaque page ou en ligne près du texte concerné. Vous pouvez cliquer sur le badge **[!UICONTROL Premium]** et accéder à cette section.

[!DNL Target Premium] comprend les fonctionnalités suivantes :

| Fonctionnalité | Détails |
|--- |--- |
| [**[!UICONTROL Automated Personalization]**](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview) (AP) | Utilise des algorithmes de machine learning avancés pour offrir des expériences personnalisées et améliorer les taux de conversion des interactions numériques. AP enregistre l’activité des visiteurs et crée des profils pour cibler le contenu vers des visiteurs similaires. Il effectue le suivi des réponses au contenu pour les individus et la population et utilise la modélisation pour cibler automatiquement chaque visiteur en fonction de tout ce qui est connu à son sujet. AP est entièrement automatisé et apprend en continu avec une analyse humaine minimale. Il crée des modèles qui déterminent les produits susceptibles d’intéresser un visiteur et collecte et stocke des informations dans les profils des visiteurs. Plusieurs algorithmes garantissent le meilleur modèle pour votre système. |
| [**[!UICONTROL ciblage automatique]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | Utilise le machine learning avancé pour identifier les expériences hautement performantes définies par les spécialistes marketing. Il offre ensuite à chaque visiteur l’expérience la plus adaptée, en fonction des profils individuels des clients et du comportement des visiteurs précédents présentant des profils similaires. Le **[!UICONTROL ciblage automatique]** permet de personnaliser le contenu et de générer des conversions. |
| [**[!UICONTROL Recommandations]**](/help/main/c-recommendations/recommendations.md) | Activités qui affichent automatiquement des produits ou du contenu susceptibles d’intéresser votre clientèle, en fonction de l’activité précédente de l’utilisateur ou de l’utilisatrice. **[!UICONTROL Recommandations]** aident à diriger les clients vers des éléments qu’ils ne connaîtraient pas autrement. Voir [Exemples de recommandations](#recommendations-examples). |
| [**[!UICONTROL Recommandations en tant qu’offre]**](/help/main/c-recommendations/recommendations-as-an-offer.md) | Vous permet d’inclure des recommandations dans les activités de **[!UICONTROL test A/B]**, **[!UICONTROL affectation automatique]**, **[!UICONTROL ciblage automatique]** et **[!UICONTROL ciblage d’expérience]** (XT). [Recommandations en tant qu’offre](#recommendations-as-an-offer). |
| [**[!UICONTROL Autorisations des utilisateurs d’Enterprise]**](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#enterprise-permissions) | Permet de créer différents projets et d’attribuer des autorisations différentes à un seul utilisateur pour chaque projet. Voir [Autorisations Des Utilisateurs D’Enterprise](#enterprise-user-permissions). |

### Exemples de recommandations {#recommendations-examples}

Une recommandation détermine la manière dont un produit est proposé à un client, en fonction des activités de ce client sur le site. Le tableau suivant présente des exemples :

| Objectif | Recommandation |
|--- |--- |
| Encouragez les utilisateurs qui achètent un sac à dos à envisager l’achat de chaussures ou de bâtons de randonnée. | Créez une recommandation qui affiche les éléments qui sont souvent achetés ensemble à l’aide du critère « Les personnes qui ont acheté ceci ont également acheté ». |
| Augmentez le temps que les visiteurs passent sur votre site multimédia en recommandant du contenu vidéo similaire à celui qu’ils regardent actuellement. | Créez une recommandation qui suggère d’autres vidéos en utilisant le critère « Les personnes qui ont consulté ceci ont également consulté ». |
| Suggérez aux clients qui ont consulté des informations sur les plans d’épargne de votre banque de lire également les informations relatives aux plans d’épargne retraite personnels. | Créez une recommandation qui affiche d’autres produits achetés après consultation d’un produit, sans afficher le premier produit dans les recommandations, selon le critère « Les personnes qui ont consulté ceci ont également acheté ». |

### Recommandations en tant qu’offre {#recommendations-as-an-offer}

[**[!UICONTROL Recommendations en tant qu’offre]**](/help/main/c-recommendations/recommendations-as-an-offer.md) vous permet d’inclure des recommandations dans les activités de **[!UICONTROL test A/B]**, **[!UICONTROL affectation automatique]**, **[!UICONTROL ciblage automatique]** et **[!UICONTROL ciblage d’expérience]** (XT). Il fournit les fonctionnalités suivantes :

* Testez et ciblez le contenu des recommandations et des non-recommandations dans la même activité.
* Testez le placement des recommandations sur la page, y compris l’ordre de plusieurs recommandations.
* Envoyez automatiquement le trafic vers l’expérience Recommendations la plus performante à l’aide de l’**[!UICONTROL affectation automatique]**.
* À l’aide du **[!UICONTROL ciblage automatique]**, affectez de manière dynamique les visiteurs à des expériences de recommandations personnalisées en fonction de profils individuels.

### Autorisations des utilisateurs d’Enterprise {#enterprise-user-permissions}

[**[!UICONTROL Les autorisations des utilisateurs d’Enterprise]**](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#enterprise-permissions) vous permettent de créer différents projets (appelés « Profils de produit » dans [!DNL Adobe Admin Console for Enterprise]). Vous pouvez attribuer des autorisations différentes à un seul utilisateur afin de définir les droits d’accès de cet utilisateur pour chaque projet.

Ces projets peuvent être comparés au fonctionnement des suites de rapports dans [!DNL Adobe Analytics]. À chacun d’eux peuvent appartenir des utilisateurs désignés avec des rôles spécifiques s’appliquant à une série de propriétés. Par conséquent, vous pouvez restreindre l’accès à l’affichage, à la modification, à l’approbation et à la publication de vos utilisateurs. Vous pouvez restreindre les utilisateurs et les utilisatrices en fonction de la zone géographique, de l’environnement (développement/test/production), du canal ou d’autres critères personnalisés.

## Fonctionnalités de Beta {#beta}

[!BADGE Beta]{type=Informative}

L’équipe [!DNL Adobe Target] active souvent de nouvelles fonctionnalités pour certains clients à des fins de test et de commentaires. Une fois la période de test terminée, ces fonctionnalités sont activées pour tous les clients dans les prochaines versions de [!DNL Target Standard/Premium] et annoncées dans les notes de mise à jour.

Les articles des guides [!DNL Target] qui décrivent les fonctionnalités de Beta incluent le badge Beta en haut de chaque page ou en ligne près du texte concerné. Vous pouvez cliquer sur le badge Beta et inclure un lien vers cette section.

## Recommandations Classic {#section_9554068100054D2DBDB298CBE5A0E413}

>[!IMPORTANT]
>
>[!DNL Recommendations Classic] est un ancien produit et n’est plus disponible sous licence pour les nouveaux clients. Pour une expérience [!DNL Recommendations] optimale, effectuez la mise à niveau vers les activités [!DNL Recommendations] disponibles dans [!DNL Adobe Target Premium], comme décrit dans la section [Target Premium](#premium).

[!DNL Recommendations Classic] affiche automatiquement les produits ou le contenu susceptibles d&#39;intéresser vos clients, en fonction de l&#39;activité précédente des utilisateurs sur votre site web. Recommendations permet d’orienter les clients vers des éléments qu’ils ne connaîtraient pas autrement, ce qui améliore les ventes générées sur votre site web.

Pour plus d’informations, consultez la [documentation sur Recommendations Classic](/help/main/assets/adobe-recommendations-classic.pdf).

## Experience League : Kit De Bienvenue Adobe [!DNL Target] {#kit}

Créez votre programme d’optimisation et de personnalisation sur [!DNL Adobe Target] avec le kit de bienvenue. Le kit de bienvenue comprend des informations clés, des outils et des ressources pour vous aider à préparer et à lancer votre première activité [!DNL Target], ainsi que des idées de gains rapides à court terme et de stratégies d’optimisation à long terme.

[Le kit de bienvenue Adobe Target](/help/main/c-intro/target-welcome-kit.md)

## Vidéo de formation : Types d’activités (9:03) ![Badge d’aperçu](/help/main/assets/overview.png)

La vidéo suivante décrit les types d’activités disponibles dans [!DNL Target Standard/Premium] et explique comment le workflow guidé en trois étapes de [!DNL Target] vous permet d’atteindre les objectifs fixés pour votre site. Après avoir visionné la vidéo, vous pouvez :

* Décrivez les types d&#39;activités inclus dans [!DNL Adobe Target].
* Sélectionnez le type d’activité approprié pour atteindre vos objectifs.
* Décrivez le workflow guidé en trois étapes qui s’applique à tous les types d’activité.

>[!VIDEO](https://video.tv.adobe.com/v/29340?captions=fre_fr)

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-intro.md}}
