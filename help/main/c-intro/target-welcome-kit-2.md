---
keywords: kit de bienvenue;kit de bienvenue target;présentation;introduction;prise en main
description: Obtenez un aperçu d’Adobe Target. Découvrez les activités, les canaux, l’implémentation et les intégrations disponibles, et bien plus encore.
title: 'Chapitre 2 : Principales caractéristiques de Target'
feature: Overview
role: User
level: Beginner
exl-id: 19238d4c-b7e1-418d-96e5-c46a3769f7bf
TQID: 'https://experienceleague.adobe.com/nPXW07lMjkfeUeuElqoTVYd7-JG7N7uVVZ-m9cOKE8w'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f599e456-545c-47e5-8e50-b7dfe3579517
    internal-label: Governance and control
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: a94ced60-8199-4549-b453-ede2acb4101e
    internal-label: Hybrid implementation
  - id: b06652e6-189f-46a9-90c5-677f6d9cc699
    internal-label: Adobe Admin Console for Enterprise
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '2464'
ht-degree: 17%
---

# Chapitre 2 : Principales caractéristiques de Target {#welcome-kit-2}

>[!BEGINSHADEBOX]

**Sur cette page :** Obtenez un aperçu général de [!DNL Adobe Target] : ses fonctionnalités, ses canaux, ses options d’implémentation, ses éléments d’activité, ses outils de création d’activités, ses fonctionnalités de gouvernance et ses intégrations.

>[!ENDSHADEBOX]

Ce chapitre donne une vue d&#39;ensemble de [!DNL Adobe Target] : ses fonctionnalités clés, les points de contact de la marque où elle peut être utilisée, les options d&#39;implémentation, les fonctionnalités et workflows importants de l&#39;interface utilisateur, les fonctionnalités de gouvernance et son rôle dans [!DNL Adobe Experience Cloud].

>[!NOTE]
>
>Sauf s’ils sont présentés comme une fonctionnalité d’[!DNL Adobe Target Premium], les éléments décrits dans ce chapitre sont disponibles avec [!DNL Adobe Target Premium] et [!DNL Adobe Target Standard]. Pour plus d’informations, consultez [Présentation de Target](/help/main/c-intro/intro.md).

## Capacités et activités

Les tests et la personnalisation sont les deux grands types de fonctionnalités que [!DNL Target] offre lors de la création d&#39;une « activité ». Le terme « test » est parfois utilisé de manière interchangeable avec « optimisation » et « personnalisation » avec « ciblage ».

Dans une activité de test, une variation d’une expérience digitale est comparée à une ou plusieurs autres variations afin de découvrir celle qui incite le plus de visiteurs à effectuer l’action souhaitée. [!DNL Target] offre les fonctionnalités de test suivantes : test A/B, Multivariate testing (MVT) et affectation automatique.

Une activité de personnalisation offre une expérience digitale adaptée à un groupe spécifique ou à chaque visiteur. [!DNL Target] offre les fonctionnalités de personnalisation suivantes : ciblage d’expérience, ciblage automatique, Automated Personalization et Recommandations.

| Type d’activité | Détails |
|---|---|
| Tests A/B | Compare plusieurs variations d’expériences ou d’offres sur un site web ou un autre point de contact numérique du client afin de déterminer la variation qui améliore le plus les mesures commerciales clés au cours d’une période de test prédéfinie. Les tests A/B sont adaptés aux modifications importantes, telles que les nouvelles dispositions de page web, les différentes approches de navigation sur le site ou les traitements radicalement différents des éléments individuels d’une expérience digitale, telles que les boutons de copie, d’image et de call-to-action. [En savoir plus](/help/main/c-activities/t-test-ab/test-ab.md). |
| Affectation automatique | Identifie l’expérience la plus performante parmi plusieurs expériences et réaffecte automatiquement davantage de trafic au gagnant afin d’augmenter les conversions pendant que le test continue à s’exécuter et à apprendre. Utilise l’intelligence artificielle proposée par [!DNL Adobe AI]. [En savoir plus](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md). |
| Ciblage automatique<br> (Premium) | Utilise [!DNL Adobe AI] dans [!DNL Target] pour déterminer et offrir la meilleure de plusieurs expériences à chaque visiteur, en fonction du profil client individuel et du comportement des visiteurs précédents avec des profils similaires. Le ciblage automatique permet une personnalisation à grande échelle. [En savoir plus](/help/main/c-activities/auto-target/auto-target-to-optimize.md). |
| Automated Personalization<br> (Premium) | Utilise des algorithmes de machine learning et une automatisation avancés optimisés par [!DNL Adobe AI] pour examiner différentes combinaisons d’images, de copies et d’autres éléments dans une offre et fournir la meilleure combinaison à chaque visiteur, en fonction de ceux qui atteignent le mieux les objectifs commerciaux, tels que l’augmentation des conversions ou les recettes par visiteur. [En savoir plus](/help/main/c-activities/t-automated-personalization/automated-personalization.md). |
| Ciblage d’expérience (XT) | Diffuse du contenu à une audience spécifique, selon un ensemble de règles et de critères définis par l’utilisateur ou l’utilisatrice. Le **[!UICONTROL ciblage d’expérience]** est utile pour cibler une expérience ou un contenu spécifique sur une audience particulière lorsque l’audience est reconnue comme précieuse et que vous connaissez l’expérience qui correspond à cette audience. [En savoir plus](/help/main/c-activities/t-experience-target/experience-target.md). |
| Multivariate Testing (MVT) | Compare toutes les combinaisons possibles de variations d’éléments sur une page ou une expérience digitale, par exemple trois images d’arrière-plan différentes, deux variations de copie et deux couleurs de bouton différentes. Le test multivarié détermine la combinaison la plus performante pour une audience spécifique et les éléments qui affectent le plus les résultats. [En savoir plus](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md). |
| Recommandations<br> (Premium) | Utilise [!DNL Adobe AI] pour suggérer automatiquement des produits ou du contenu susceptibles d&#39;intéresser les clients, en fonction de leur activité précédente et de celle des autres clients. [En savoir plus](/help/main/c-recommendations/recommendations.md). |

Pour mieux comprendre quand et comment utiliser chaque fonctionnalité, consultez [Types d’activités Target](/help/main/c-activities/target-activities-guide.md).

## Canaux

[!DNL Target] peut tester et personnaliser des expériences digitales sur des points de contact numériques traditionnels tels qu’un site web, un site mobile et une application mobile, ainsi que sur des points de contact tels que des kiosques, des e-mails, des appareils IoT, des consoles de jeux et des assistants vocaux tels qu’Alexa et Cortana. De nombreuses entreprises démarrent sur leur site web. Cependant, des recherches récentes indiquent que plus de personnes visitent les marques à partir de leurs appareils mobiles, donc l’optimisation des canaux mobiles est désormais essentielle. Idéalement, les expériences d’un visiteur ou d’une visiteuse sont connectées à tous les points de contact afin de fournir une expérience homogène et cohérente.

| Canal | Détails |
|---|---|
| Site web | [!DNL Target] peut exécuter des activités de test A/B, de Multivariate Testing, de ciblage d’expérience, d’affectation automatique, de ciblage automatique, d’Automated Personalization et de recommandations sur des pages de sites web comportant plusieurs pages, applications de page unique (SPA) et sites web mobiles afin d’améliorer l’engagement des visiteurs et des clients, d’augmenter les conversions et les recettes. |
| Web mobile | [!DNL Target] peut exécuter sur les pages de sites mobiles les mêmes types d’activités que sur un site web, afin d’améliorer de manière similaire l’engagement des visiteurs et des clients, d’augmenter les conversions et les recettes. |
| Applications mobiles | [!DNL Target] peut tester et personnaliser les expériences d&#39;applications mobiles en fonction du comportement de l&#39;utilisateur et du contexte mobile. Il fournit des interactions qui entrent en contact et convertissent via des tests itératifs, le ciblage d’expérience et une personnalisation optimisée par l’IA. L&#39;utilisation de [!DNL Target] sur une application mobile nécessite le SDK Adobe Mobile Services. |
| IoT/Partout | [!DNL Target] offre une implémentation côté serveur afin que les mêmes fonctionnalités de test et de personnalisation utilisées sur un site web, un site mobile et des applications mobiles traditionnels puissent être utilisées dans les e-mails et sur les points de contact qui ne disposent pas de navigateur ou qui n’utilisent pas de code JavaScript, par exemple pour tester et personnaliser les kiosques, les décodeurs, les consoles de jeux, les assistants vocaux et d’autres points de contact non traditionnels. |

## Implémentations

[!DNL Target] peut tester et personnaliser de nombreux points de contact numériques, y compris les points de contact web et mobiles traditionnels et les points de contact qui ne disposent pas de navigateur ou n’utilisent pas de code JavaScript. Dans certains cas, la politique interne ou externe nécessite des niveaux de contrôle et de sécurité supplémentaires, et certains processus doivent s’exécuter sur un serveur principal pour des raisons de performances. Pour répondre à cette variété d&#39;utilisations, [!DNL Target] peut être implémenté de différentes manières : côté client, côté serveur ou une combinaison des deux.

### Côté client

Avec une implémentation côté client, [!DNL Target] fournit les expériences directement associées à une activité dans le navigateur client. Le navigateur décide de l’expérience à afficher et l’affiche. Les expériences peuvent être créées avec un éditeur WYSIWYG, le **[!UICONTROL compositeur d’expérience visuelle]** (VEC), ou une interface non visuelle, le **[!UICONTROL compositeur d’expérience basé sur les formulaires]**. [En savoir plus](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/at-js/how-atjs-works.html?lang=fr){target=_blank}.

### Côté serveur

Dans une implémentation côté serveur, un appareil client émet une demande d’expérience par l’intermédiaire du serveur. Le serveur envoie cette demande à [!DNL Target], [!DNL Target] renvoie la réponse au serveur et celui-ci décide quelle expérience diffuser à l’appareil client pour qu’il la restitue. L’expérience n’a pas besoin de s’afficher dans un navigateur. Il peut s’afficher dans un e-mail ou kiosque, par l’intermédiaire d’un assistant vocal ou d’une autre expérience non visuelle ou sur un appareil non basé sur un navigateur. Étant donné que le serveur se trouve entre le client et [!DNL Target], ce type d’implémentation est également idéal lorsqu’un contrôle et une sécurité accrus sont nécessaires ou lorsque des processus complexes d’arrière-plan doivent s’exécuter sur le serveur. [En savoir plus](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/server-side-overview.html?lang=fr){target=_blank}.

### Implémentation hybride

Dans une implémentation hybride, l’approche qui fonctionne le mieux pour un cas d’utilisation donné est choisie. Par exemple, une implémentation côté client peut tester une offre A/B dans une bannière principale sur la page d’accueil, tandis qu’une implémentation côté serveur détermine les résultats de recherche interne à afficher sur un navigateur client, l’expérience à afficher sur un tableau de bord de voiture intelligente ou la réponse vocale à fournir à partir d’un assistant vocal.

## Éléments d’activité

Dans [!DNL Target], il est possible de créer une activité de personnalisation, une activité d&#39;optimisation ou une activité qui optimise une approche de personnalisation. Chaque activité comporte des éléments clés : les expériences ou offres testées ou personnalisées, les audiences ou les personnes auxquelles une expérience est diffusée, les mesures qui mesurent l’impact de l’activité et les rapports qui affichent visuellement cet impact.

| Type d’élément | Détails |
|---|---|
| Expériences | Offre, image, texte, bouton, vidéo, combinaison de ces éléments sur une page, une page web entière ou un ensemble de pages qui forme peut-être un funnel d’achat ou une autre séquence logique de pages. Il peut également s’agir de la réponse d’un assistant vocal, d’un script de service clientèle ou même d’une saveur personnalisée provenant d’un distributeur de boissons. Les expériences sont testées ou personnalisées dans les activités [!DNL Target]. [En savoir plus](/help/main/c-experiences/experiences.md). |
| Offres | Un bloc de contenu pouvant contenir des images, du texte, du code HTML, des liens, des vidéos, un bouton d’appel à l’action, une réponse d’assistant vocal ou tout autre type de contenu. Une offre peut concerner une remise, la livraison gratuite, etc. Une offre peut être affichée sur une page web, mais peut également être expérimentée sur n’importe quel point de contact client, tel qu’un assistant vocal ou une console de jeux. Lorsqu’une offre est testée, son succès est mesuré par rapport à d’autres offres ou à aucune offre. [En savoir plus](/help/main/c-experiences/c-manage-content/manage-content.md). |
| Audiences | Groupe de personnes ayant les mêmes caractéristiques, telles qu’un nouveau visiteur, un visiteur récurrent ou des visiteurs récurrents du Midwest. La fonctionnalité Audience cible différents contenus et expériences selon les audiences afin d’optimiser le marketing numérique en affichant les messages adéquats aux personnes appropriées et au bon moment. Si un visiteur est identifié comme faisant partie d’une audience cible, [!DNL Target] détermine l’expérience à afficher, en fonction des critères définis lors de la création de l’activité. [En savoir plus](/help/main/c-target/target.md). |
| Mesures de succès | Les mesures commerciales clés qui déterminent le succès d’une expérience ou d’une offre donnée dans une activité [!DNL Target]. Par exemple, une mesure de succès peut indiquer si une nouvelle offre augmente le chiffre d’affaires par visiteur ou invite les visiteurs à ajouter un article dans leur panier. Les mesures de succès peuvent s’avérer utiles pour identifier des problèmes liés à l’enregistrement, à la commande ou aux tunnels de vente, ainsi qu’à l’engagement des visiteurs ou des clients. [En savoir plus](/help/main/c-activities/r-success-metrics/success-metrics.md). |
| Rapports | Informations sur la progression et les résultats des activités permettant de prendre des décisions basées sur les données. Les données des rapports peuvent vous aider à décider à quel moment terminer un test, montrer quelle expérience ou offre est gagnante et fournir les informations ou les enseignements nécessaires pour déterminer les actions suivantes. [En savoir plus](/help/main/c-reports/reports.md). |

## Outils de création d’activités

[!DNL Target] offre trois méthodes principales pour configurer des activités de test et de personnalisation : le **[!UICONTROL compositeur d’expérience visuelle]** (VEC), le **[!UICONTROL compositeur d’expérience basé sur les formulaires]** et le **[!UICONTROL compositeur d’expérience visuelle pour application d’une seule page (SPA)]**. Toutes ces étapes guident le processus de configuration des activités en trois étapes : définir les expériences, sélectionner ou définir les audiences et sélectionner les mesures de succès principales et secondaires en fonction desquelles les résultats de l’activité sont mesurés.

| Outil | Détails |
|---|---|
| **[!UICONTROL Compositeur d’expérience visuelle]** (VEC) | Interface utilisateur de WYSIWYG permettant de créer et de tester des expériences et des offres personnalisées dans le cadre du site. Les expériences et offres pour les activités [!DNL Target] sont créées en faisant glisser, en permutant et en modifiant la disposition et le contenu d’une page web (ou d’une offre) ou d’une page web mobile. [En savoir plus](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md). |
| **[!UICONTROL Compositeur d’expérience d’après les formulaires]** | Une interface de création d’offres et d’expériences non visuelles qui est utile pour créer des expériences pour les activités de tests A/B, de ciblage d’expérience, d’Automated Personalization et de recommandations lorsque le compositeur d’expérience visuelle n’est pas disponible ou pratique. Par exemple, le compositeur basé sur les formulaires peut créer des expériences et des offres à diffuser dans des e-mails, des kiosques et des assistants vocaux. [En savoir plus](/help/main/c-experiences/form-experience-composer.md). |
| **[!UICONTROL Compositeur d’expérience visuelle pour application d’une seule page (SPA)]** | Le compositeur d’expérience visuelle (VEC) pour applications d’une seule page (SPA) permet aux marketeurs de créer des tests et de personnaliser le contenu des SPA eux-mêmes, sans dépendances de développement continu. Il peut être utilisé pour créer des activités de test A/B et de ciblage d’expérience (XT) sur des frameworks populaires, tels que React et Angular. [En savoir plus](/help/main/c-experiences/spa-visual-experience-composer.md). |

## Gouvernance et contrôle

[!DNL Target] dispose d’une console d’administration pour fournir aux personnes appropriées les rôles adéquats et les niveaux d’accès et d’autorisations associés. Pour les utilisateurs de **[!UICONTROL Target Premium]**, les **[!UICONTROL autorisations d’entreprise]** offrent une gouvernance et un contrôle plus détaillés.

| Outil | Détails |
|---|---|
| **[!UICONTROL Adobe Admin Console for Enterprise]** | Ajoute des utilisateurs à Adobe Target et attribue des autorisations à partir de Adobe Admin Console. [En savoir plus](/help/main/administrating-target/c-user-management/c-user-management/user-management.md). |
| **[!UICONTROL Autorisations D’Enterprise]**<br>(Premium) | Moyen d’administrer formellement l’accès utilisateur à [!DNL Target] à l’échelle de l’entreprise. Les utilisateurs sont ajoutés à [!DNL Target], les autorisations sont attribuées en fonction des rôles et les espaces de travail sont créés pour les équipes en fonction de différents services, lieux globaux, canaux et autres regroupements logiques. Les utilisateurs peuvent se voir attribuer les rôles d’observateur, d’éditeur, ou d’approbateur. [En savoir plus](/help/main/administrating-target/c-user-management/property-channel/property-channel.md). |

## Intégrations

[!DNL Target] peut s’intégrer à de nombreux systèmes propriétaires, secondaires et tiers. Ces intégrations donnent accès aux données des visiteurs et des clients disponibles à partir de ces systèmes, afin de les utiliser pour créer des audiences à des fins de test et de personnalisation. Dans le cadre d’[!DNL Adobe Experience Cloud], [!DNL Target] s’intègre étroitement aux solutions [!DNL Experience Cloud] et à ses services principaux.

| Intégration | Détails |
|---|---|
| Adobe Experience Cloud | [!DNL Target] comporte des fonctionnalités intégrées avec d’autres solutions [!DNL Adobe Experience Cloud] pour personnaliser les expériences à grande échelle. [!DNL Target] peut être utilisé avec [Adobe Analytics](/help/main/c-integrating-target-with-mac/a4t/a4t.md), [les audiences Experience Cloud](/help/main/c-integrating-target-with-mac/mmp.md), [Adobe Campaign](/help/main/c-integrating-target-with-mac/campaign-and-target.md), [Adobe Audience Manager](/help/main/c-integrating-target-with-mac/audience-manager-target-integration.md) (AAM) et [Adobe Experience Manager](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md) (AEM). |
| API Target (Premium) | [!DNL Target] propose plus de 40 API pour intégrer [!DNL Adobe Target] aux systèmes propriétaires, secondaires et tiers. [En savoir plus](/help/main/api/api-overview.md). |

## Remarque

Avant de passer au [chapitre 3 : Développement de vos idées de test et de personnalisation](/help/main/c-intro/target-welcome-kit-3.md), prenez en compte les idées suivantes.

### Bonnes pratiques pour l’optimisation

* **Bonne stratégie :** L&#39;objectif et l&#39;hypothèse sont définis et alignés. Par exemple, pour augmenter les demandes de prêt, l’hypothèse est que la réduction du nombre de champs dans le formulaire de demande le fera.
* **Méthodologie disciplinée :** Les tests commencent aux bons endroits. Par exemple, les emplacements ont besoin de suffisamment de trafic et doivent avoir un impact sur les mesures importantes pour l’entreprise.
* **Configuration appropriée :** L’activité est configurée pour atteindre l’objectif. Par exemple, pour augmenter les demandes de prêt, ciblez les personnes intéressées par les prêts et mesurez les clics sur le bouton « Envoyer ».
* **Analyse approfondie :** L’activité de test s’est exécutée jusqu’à la fin et les résultats sont compris. Exécutez l’activité jusqu’à ce qu’elle atteigne un degré de confiance statistique compris entre 95 et 99 %. Documentez pourquoi l’expérience gagnante a gagné et appliquez les connaissances acquises ailleurs.
* **Tests itératifs :** chaque activité s’appuie sur les enseignements des activités précédentes. Si une tactique gagnante est trouvée, essayez de l’améliorer ou d’apporter des modifications qui contribuent à améliorer davantage la mesure de succès.

### Les opinions peuvent nuire aux résultats

* Des opinions telles que l&#39;opinion de la personne la plus payée (HIPPO), les attitudes et les préjugés peuvent avoir une incidence négative sur l&#39;efficacité. Par exemple, le PDG souhaite réduire la taille de la zone de recherche pour libérer plus de place sur chaque page. Un test indique s’il réduit le nombre de recherches.
* Agir sur les opinions ressemble à ça : « Je n&#39;aime pas l&#39;apparence de ce test. » « Le client n’appréciera pas du tout cette expérience. » Bien que l’intuition soit utile, les tests A/B ont prouvé à maintes reprises qu’elle n’est pas toujours parfaite.
* Voici à quoi ressemble un état d’esprit d’optimisation : « Je suis ravi de voir quelle expérience va gagner ». « Avons-nous suffisamment d’options à tester ? »

### Les suppositions peuvent également avoir une incidence négative sur les résultats.

* Des suppositions telles que la mentalité de troupeau (« c’est comme ça que font nos concurrents ») peuvent avoir un impact négatif sur l’efficacité. Par exemple, tous les concurrents utilisent des bannières principales avec des images rotatives, donc nous devrions en faire autant.
* Supposer que quelque chose fonctionne ou ne fonctionne pas, ou supposer que quelque chose n’a pas besoin d’être testé, a le même effet. Par exemple, les chambres d’hôtel sont toujours classées du prix le plus élevé au prix le plus bas par défaut.
* Agir sur des hypothèses ressemble à ceci : « Nous n’avons pas besoin de tester cela, nous avons vérifié les analyses. » Il y a peut-être plus dans cette histoire que ce que révèlent les analyses.
* Un état d’esprit d’optimisation ressemble à ceci : « Nous testons tout ».

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-welcome-kit-2.md}}
