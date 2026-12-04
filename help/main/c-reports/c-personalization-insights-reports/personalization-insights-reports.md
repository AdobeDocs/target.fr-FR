---
keywords: Ciblage;rapports AP;rapports de personnalisation automatisée;ciblage automatique;rapport ciblage automatique;personnalisation;informations;segments automatisés;faq;forum aux questions;attributs importants
description: Découvrez comment utiliser les rapports spécialisés pour les activités Automated Personalization (AP) et de ciblage automatique (AT) - Segments automatisés et attributs importants.
title: Comment utiliser les rapports Personalization Insights ?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=fr#premium newtab=true" tooltip="Voir ce qui est inclus dans Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: 89295d95-f179-4277-ae63-453350e1bba8
TQID: 'https://experienceleague.adobe.com/qDaIhyfV-m3oHJArqg8TKMAe-k5QwjEUjGzhZrPSTEI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
subfeature_v2:
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '2045'
ht-degree: 19%
---

# Prise en main des [!UICONTROL rapports Personalization Insights] {#get-started-personalization-insights}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez ce que les **[!UICONTROL rapports Personalization Insights]** affichent, quand ils sont disponibles, comment y accéder et comment interpréter les attributs qu’ils affichent.

>[!ENDSHADEBOX]

Deux rapports spécialisés sont disponibles pour les utilisateurs des activités **[!UICONTROL Automated Personalization]** (AP) et **[!UICONTROL Ciblage automatique]** (AT) : le rapport [**[!UICONTROL Segments automatisés &#x200B;]**](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md) et le rapport [**[!UICONTROL Attributs importants]**](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md). Ensemble, ils fournissent plus d’informations sur la manière dont les modèles de personnalisation [!DNL Target] derrière vos activités AP et AT personnalisent le trafic des visiteurs. L&#39;algorithme [Forêt aléatoire](/help/main/c-activities/t-automated-personalization/algo-random-forest.md) est la base de ces modèles.

Deux rapports **[!UICONTROL Personalization Insights]** sont disponibles :

| Rapport | Détails |
|--- |--- |
| **[!UICONTROL Segments automatisés]** | Les différents visiteurs réagissent différemment aux offres et aux expériences dans votre activité AP ou AT. Ce rapport montre comment différents segments automatisés définis par les modèles de personnalisation [!DNL Target] ont répondu aux offres et aux expériences dans l’activité. |
| **[!UICONTROL Attributs importants]** | Dans les différentes activités, différents attributs sont plus ou moins importants dans la manière dont le modèle décide de personnaliser. Ce rapport indique les attributs principaux qui ont influencé le modèle et leur importance relative. |

Les rapports expliquent comment les modèles de personnalisation [!DNL Target] ont décidé d’envoyer un visiteur à un élément de contenu. Pour cette raison, ils ne reflètent qu’un sous-segment de tout le trafic diffusé par votre activité AP ou AT : le trafic qui a utilisé le modèle de personnalisation. Les rapports ne prennent pas en compte le trafic de contrôle ou le trafic fourni par le modèle gagnant global.

## Considérations

Tenez compte des points suivants lors de l’utilisation des rapports **[!UICONTROL Personalization Insights]** :

* Les activités AP et AT sont disponibles dans le cadre de la [[!DNL Target Premium] solution](/help/main/c-intro/intro.md#premium). Elles ne sont pas incluses dans [!DNL Target Standard] sans licence [!DNL Target Premium].

* Les rapports **[!UICONTROL Personalization Insights]** sont disponibles uniquement pour les activités AP et AT configurées comme suit :

  * Rapports [!DNL Target] > **[!UICONTROL Conversion]**

    Par exemple :

    ![Rapports Target > Conversion](/help/main/c-reports/assets/conversion.png)

  * Rapports [!DNL Analytics] > [!DNL Conversion]

    Par exemple :

    ![Rapports Analytiques > Conversion](/help/main/c-reports/assets/analytics-reporting-conversion.png)

  * Rapports [!DNL Analytics] > **[!UICONTROL Utiliser une mesure Analytics]** > **[!UICONTROL Maximiser le taux de conversion des visites]**

    Par exemple :

    ![Utiliser une mesure Analytics > Maximiser le taux de conversion des visites](/help/main/c-reports/assets/maximize-visit-conversion-rate.png)

* Les activités passées d’un objectif d’optimisation des revenus à un objectif d’optimisation de la conversion, alors qu’elles étaient déjà actives, ne sont pas non plus prises en charge.

* Les rapports **[!UICONTROL Personalization Insights]** ne sont disponibles que si l’**[!UICONTROL Objectif de Principal]** est sélectionné dans la liste déroulante **[!UICONTROL Mesure du rapport]**.

* Les rapports **[!UICONTROL Personalization Insights]** sont pris en charge dans l’[environnement par défaut](/help/main/administrating-target/hosts.md) uniquement.

* Les rapports **[!UICONTROL Personalization Insights]** sont générés uniquement pour les activités dont le statut est **[!UICONTROL Actif]** et qui ont été activées et reçoivent du trafic depuis au moins 15 jours.

## Accéder aux rapports {#access-the-reports}

Les deux rapports sont disponibles à partir de l’onglet **[!UICONTROL Rapports]** de l’activité, 15 jours après l’activation de l’activité.

1. Cliquez sur **[!UICONTROL Activités]**, puis sur l’activité [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview) ou [Ciblage automatique](/help/main/c-activities/auto-target/auto-target-to-optimize.md) souhaitée dans la liste.

   Pour filtrer une longue liste d&#39;activités, consultez [Afficher un rapport](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B).

1. Cliquez sur **[!UICONTROL Rapports]**.

   ![Rapports Target > Conversion](/help/main/c-reports/assets/personalize_report.png)

1. Le rapport [Résumé Automated Personalization](/help/main/c-reports/personalization-reports/reports-ap.md) ou [Résumé du ciblage automatique](/help/main/c-reports/personalization-reports/auto-target-summary-report.md) s’affiche, lequel fournit des informations sur les performances de vos activités, représentées par l’icône du premier écran. Les deux icônes supplémentaires représentent les deux rapports **[!UICONTROL Personalization Insights]** : **[!UICONTROL Segments automatisés]** ( ![Rapport de segments automatisés](/help/main/assets/icons/AutomatedSegment.svg) ) et **[!UICONTROL Attributs importants]** ( ![icône Attributs importants](/help/main/assets/icons/ViewList.svg) ). Le **[!UICONTROL ciblage automatique]** comporte une icône de graphique supplémentaire pour la vue graphique du rapport **[!UICONTROL Résumé]**.

   >[!IMPORTANT]
   >
   >Les rapports **[!UICONTROL Personalization Insights]** ne sont disponibles que 15 jours au moins après l’activation de votre activité. Pendant cette période initiale, vous ne pouvez pas accéder aux rapports ni cliquer sur leurs icônes. Une fois les 15 jours écoulés, les rapports sont disponibles, en supposant qu’il y ait suffisamment de trafic personnalisé dans votre activité.

   ![Rapports Target > Conversion](/help/main/c-reports/assets/personalize_report_2.png)

1. 15 jours après l’activation de l’activité, cliquez sur l’icône du rapport que vous souhaitez afficher.

1. Sélectionnez la plage de dates désirée.

   Contrairement au rapport **[!UICONTROL Résumé]** (rapport de performances), **[!UICONTROL Personalization Insights]** est disponible uniquement pour les périodes fixes, auxquelles vous pouvez accéder à partir de la liste déroulante **[!UICONTROL Période prédéfinie]**. Ces plages de dates fixes permettent à **[!UICONTROL Informations sur la personnalisation]** d’utiliser une plage de données assez vaste pour limiter les probabilités que vous retiriez des informations d’un modèle à courte durée de vie dans votre activité.

   Vous pouvez choisir deux paramètres pour votre période : la **Date de fin** et la **Durée**. La date de **Début** est grisée, car elle change automatiquement en fonction de vos sélections pour la date de fin et la durée.

1. Examinez les données du rapport.

1. (Facultatif) Cliquez sur l’icône **[!UICONTROL Télécharger]** ( ![Icône Télécharger](/help/main/assets/icons/Download.svg) ) pour [télécharger le rapport au format CSV](/help/main/c-reports/c-report-settings/report-settings.md#report-toolbar) à des fins d’analyse dans Excel et d’autres outils.

   Le rapport dans l’interface utilisateur contient des informations de sélection, tandis que le téléchargement CSV contient des détails supplémentaires. Les détails de chaque rapport sont décrits sur sa propre page.

## Interprétation des attributs dans [!UICONTROL Personalization Insights] {#section_B5C45E723EC941BDA2A7A642EEB30E4D}

Deux types d’attributs sont représentés dans les rapports **[!UICONTROL Personalization Insights]** utilisés dans vos modèles AP ou AT :

* **Attributs automatiquement collectés par Target :** [!DNL Target] utilise un jeu de données de base pour créer ses algorithmes de personnalisation dans les activités AP et AT qui sont reflétés dans **[!UICONTROL Personalization Insights]**. Consultez [Collecte de données pour les algorithmes Personalization de Target](/help/main/c-activities/t-automated-personalization/ap-data.md) pour les types de données, les exemples d’attributs et leur convention de nommage **[!UICONTROL Personalization Insights]**. Bien que ces attributs soient pris en compte, les modèles d’une activité individuelle peuvent ne pas tous les utiliser dans le modèle final.
* **Attributs transmis à Target :** Consultez [Chargement des données pour les algorithmes Personalization Target](/help/main/c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md).

[!DNL Target] offre de nombreuses façons de transmettre des données supplémentaires pour enrichir le jeu de données de base utilisé pour créer ses algorithmes de personnalisation dans les activités AP et AT :

| Type de données | Description | Convention de dénomination des types de données |
|--- |--- |--- |
| Attributs de profil, y compris scripts de profil, API de mise à jour des profils et attributs de profil internes à la page | Toute information que vous avez décidé d&#39;inclure dans le profil utilisateur [!DNL Target].<br>Ces informations peuvent provenir de scripts de profil, d’informations chargées à l’aide de l’API de mise à jour du profil, ou des paramètres de profil in-mbox précédés de « profile ». | `Custom - Profile - [parameter name]` |
| Paramètres de page (également appelés « paramètres de mbox ») | Paires nom/valeur transmises directement via le code de page qui ne sont pas stockées dans le profil du visiteur pour une utilisation future. | `Custom - Mbox Parameter - [parameter name]` |
| Attributs du client | Les attributs du client permettent de télécharger les données des profils de visiteur vers Experience Cloud par FTP. Une fois le chargement effectué, vous pouvez utiliser les données dans [!DNL Adobe Analytics] et [!DNL Adobe Target]. | `Custom - Customer Attributes - [parameter name]` |
| Audiences partagées ([!DNL Adobe Audience Manager] ou [!DNL Adobe Analytics]) | Audiences créées via [!DNL Adobe Audience Manager] ou [!DNL Adobe Analytics] et partagées avec [!DNL Target]. | `Custom - Experience Cloud Segment - [segment name]` |
| Audiences Partagées ([!DNL Adobe Experience Platform]/[!DNL Real-time CDP]) | Audiences créées via [!DNL Adobe Experience Platform]/[!DNL Real-time CDP] et partagées avec [!DNL Target] via les destinations. | `Custom - Adobe Experience Platform Segment - [segment name]` |
| Attributs Partagés ([!DNL Adobe Experience Platform]/[!DNL Real-time CDP]) | Attributs créés via [!DNL Adobe Experience Platform]/[!DNL Real-time CDP] et partagés avec [!DNL Target] via les destinations. Cette fonctionnalité est actuellement disponible dans Beta. | `Custom - Adobe Experience Platform Attribute - [attribute name]` |
| Audiences/Segments Du Compte Rendu Des Performances En Activité | Audiences définies dans votre activité AP ou AT lors de la configuration dans « Objectifs et mesures ». | `Custom - Reporting Segment - [segment name]` |

## Questions fréquentes

Les questions suivantes s’appliquent aux deux rapports **[!UICONTROL Personalization Insights]**.

+++ Pourquoi les rapports Personalization Insights ne sont-ils pas encore disponibles pour mon activité ?

Plusieurs raisons peuvent expliquer pourquoi les rapports **[!UICONTROL Personalization Insights]** ne sont pas encore disponibles pour votre activité :

* Moins de 15 jours se sont écoulés depuis l’activation de l’activité.
* Votre activité n’a pas présenté assez de trafic au cours de la période spécifiée. Au bout de 15 jours, les rapports sont disponibles s’il y a [suffisamment de trafic personnalisé](/help/main/c-activities/auto-target/auto-target-to-optimize.md#section_BA4D83BE40F14A96BE7CBC7C7CF2A8FB) dans votre activité pour créer les modèles de personnalisation.
* Votre activité a un objectif d’optimisation des revenus. Pour l’instant, **[!UICONTROL Informations sur la personnalisation]** est uniquement disponible pour les activités d’objectif d’optimisation des conversions. Adobe ajoutera la prise en charge des activités d’objectif d’optimisation du chiffre d’affaires dans une version ultérieure.

+++

+++ Qu’est-ce qu’un attribut ?

Un attribut correspond aux informations sur un visiteur ou sa visite spécifique que les algorithmes de personnalisation utilisent pour apprendre à personnaliser le trafic. Par exemple, un attribut peut être le type de navigateur, l’emplacement ou l’heure de la journée de la visite.

Pour plus d’informations sur les attributs utilisés par [!DNL Target] dans ses modèles de personnalisation, voir [Collecte de données pour les algorithmes de personnalisation de Target](/help/main/c-activities/t-automated-personalization/ap-data.md). Pour plus d’informations sur la manière de charger de nouveaux attributs dans [!DNL Target] pour les utiliser dans ses modèles de personnalisation, voir [Méthodes de transfert de données dans Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=fr){target=_blank}.

+++

+++ Les informations contenues dans les rapports sont-elles identiques à celles du téléchargement d’un fichier CSV ?

Non, le rapport d’interface utilisateur contient des informations sélectionnées. Le téléchargement CSV contient des détails supplémentaires. Le téléchargement de rapports **[!UICONTROL Segments automatisés]** inclut des segments automatisés supplémentaires au-delà des principaux segments inclus dans l’interface utilisateur, ainsi que la manière dont ces segments se comportent par rapport à vos offres ou expériences. Le téléchargement de rapports **[!UICONTROL Attributs importants]** inclut les 100 principaux attributs du visiteur et leur importance relative, tandis que l’interface utilisateur inclut uniquement les 10 principaux attributs du visiteur.

+++

+++ Puis-je afficher des informations sur Personalization pour une période personnalisée ?

Non. Le compte rendu des performances de **[!UICONTROL Personalization Insights]** (les **[!UICONTROL segments automatisés]** et les **[!UICONTROL attributs importants]**) est disponible uniquement pour des périodes fixes. Ces plages de dates fixes permettent à **[!UICONTROL Informations sur la personnalisation]** d’utiliser une plage de données assez vaste pour limiter les probabilités que vous retiriez des informations d’un modèle à courte durée de vie dans votre activité. Vous pouvez sélectionner ces durées pour n&#39;importe quelle date de fin, lorsqu&#39;il y a suffisamment de données dans l&#39;activité pour satisfaire la durée.

+++

+++ Comment Personalization Insights est-il créé ?

**[!UICONTROL Informations sur la personnalisation est créé à l’aide d’une technique Adobe en attente de brevet appelée MAGIX (Model Agnostic Globally Interpretable Explanations).]** Pour en savoir plus sur MAGIX, consultez l’article publié par l’équipe de recherche Adobe sur le [site web arXiv.org](https://arxiv.org/abs/1706.07160).

+++

+++ Pourquoi les offres ou expériences présentant un taux de conversion inférieur reçoivent-elles plus de trafic pour un certain segment automatisé ?

Il existe plusieurs raisons potentielles pour lesquelles vous pouvez voir davantage de visites sur une offre ou une expérience à conversion inférieure dans un segment automatisé :

* Un petit nombre de vues pour une partie ou la totalité des offres ou expériences d’un segment automatisé.
* Activités de volume inférieur dans lesquelles certaines offres ou expériences n’ont pas de modèles créés.
* Activités à faible volume dans lesquelles les modèles ont été créés plus tôt pour certaines offres ou expériences que d’autres. Supposons, par exemple, qu’un modèle supplémentaire ait été créé le jour 22 et que vous examiniez les données des jours 10 à 24.
* Les règles de ciblage sur une offre spécifique qui limitent les visiteurs et visiteuses qui peuvent voir quelles offres ou expériences.
* Les rapports d’informations ne comportent aucun intervalle de confiance. Cependant, si les taux de conversion sont suffisamment proches, le modèle peut diffuser le trafic de sorte qu’il soit plus élevé en termes de nombre de points, mais il ne s’agit pas de nombres statistiquement différents.

Chaque individu est servi en fonction de son profil total. Cependant, les rapports **[!UICONTROL Personalization Insights]** généralisent ce comportement pour le rendre plus interprétable par un être humain. Par conséquent, les segments ne s’excluent pas mutuellement, ce qui peut entraîner l’affichage de ce type de comportement dans des segments individuels, car la même personne peut apparaître dans plusieurs segments.

+++

+++ Comment utiliser les informations dans Personalization Insights ?

* Découvrez de nouvelles audiences à cibler : si un segment automatisé particulier s’avère performant, vous pouvez envisager de créer une audience afin de pouvoir réutiliser ce segment dans d’autres rapports.
* Testez vos hypothèses sur le type de visiteurs qui répond à l’une de vos expériences.
* Déduire insight en fonction du contenu qui a fonctionné pour quel type de visiteurs : quelles offres ont été responsables de l’effet élévateur pour chaque visiteur.
* Identifiez le contenu peu efficace.
* Identifiez les attributs les plus essentiels dans la manière dont le modèle a appris.
* Identifiez quels attributs sont utilisés dans les modèles de personnalisation et leur importance.
* Identifiez les opportunités de points de données supplémentaires que vous pouvez transmettre à [!DNL Target] pour informer davantage votre personnalisation.

+++

+++ Quelle est la durée de conservation des données pour les modèles Automated Personalization (AP) et de ciblage automatique ?

Les modèles **[!UICONTROL Automated Personalization]** (AP) et **[!UICONTROL de ciblage automatique]** sont entraînés sur les 45 derniers jours du comportement de l’utilisateur (profils utilisateur, événements d’impression et événements de conversion) pour l’activité.

Les modèles AP et AT conservent le comportement des utilisateurs, les enregistrements de formation et les données de décision du modèle pendant 90 jours pour produire des rapports **[!UICONTROL Insights]**. Au bout de 90 jours, les enregistrements de formation et les décisions de modèle sont ignorés. Les modèles AP et AT conservent également des données agrégées d’expérience et d’impression et de conversion au niveau de l’offre à des fins de création de rapports pendant deux ans. Ces données sont des données de niveau agrégé uniquement et ne contiennent aucune donnée de profil au niveau individuel.

+++

## Vidéo de formation : utilisation des rapports Personalization Insights ![Badge du tutoriel](/help/main/assets/tutorial.png)

>[!VIDEO](https://video.tv.adobe.com/v/328088?captions=fre_fr)

Pour plus d&#39;informations, voir [Utilisation des rapports Personalization Insights dans Adobe Target](https://helpx.adobe.com/target/kt/using/personalization-insights-report-feature-video-use.html).

## blogs Adobe

* Partie 1 : [Sortir du mystère de la magie du Personalization piloté par l’IA](https://theblog.adobe.com/taking-mystery-magic-ai-driven-personalization-part-1/)
* Partie 2 : [Un aperçu derrière le rideau de l’IA pour Personalization dans Adobe Target](https://theblog.adobe.com/a-peek-behind-the-curtain-of-ai-for-personalization-in-adobe-target/)
* Partie 3 : [MAGIX — la solution au problème de la boîte noire du Personalization piloté par l&#39;IA](https://theblog.adobe.com/magix-the-solution-to-the-black-box-issue-of-ai-driven-personalization/)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-personalization-insights-reports.md}}
