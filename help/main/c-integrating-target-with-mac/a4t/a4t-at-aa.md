---
keywords: a4t;A4T;Analytics comme source de création de rapports pour Target;Analytics for Target
description: Découvrez comment créer des activités d’[!UICONTROL affectation automatique] et de [!UICONTROL ciblage automatique] dans [!DNL Target] qui utilisent [!DNL Analytics] comme source de création de rapports (A4T).
title: Prise en charge d’A4T pour les activités d’[!UICONTROL affectation automatique] et de [!UICONTROL ciblage automatique]
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 3302f26d-c445-4779-8435-be142d5cea8c
TQID: 'https://experienceleague.adobe.com/VVbjMp7jYDyslZ8ubn8ntPufLK8nKGI9k3ZGh1DLWWs'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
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
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1372'
ht-degree: 4%
---
# Prise en charge d’A4T pour les activités d’[!UICONTROL affectation automatique] et de [!UICONTROL ciblage automatique] {#a4t-auto-allocate-auto-target}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment configurer des activités d’**[!UICONTROL affectation automatique]** et de **[!UICONTROL ciblage automatique]** qui utilisent [!DNL Analytics] comme source de création de rapports (A4T), quelles mesures d’objectif sont prises en charge et quelles limites s’appliquent.

>[!ENDSHADEBOX]

L’intégration [!DNL Adobe Target] à [!DNL Adobe Analytics], connue sous le nom d’[Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T), prend en charge les activités d’**[!UICONTROL affectation automatique]** et de **[!UICONTROL ciblage automatique]**. L’intégration A4T permet d’effectuer les opérations suivantes :

* La fonctionnalité de bandit à plusieurs bras [Affectation automatique](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) oriente le trafic vers des expériences gagnantes.
* L’algorithme de machine learning d’ensemble de [ciblage automatique](/help/main/c-activities/auto-target/auto-target-to-optimize.md) choisit la meilleure expérience pour chaque visiteur. Le **[!UICONTROL ciblage automatique]** choisit la meilleure expérience en fonction du profil, du comportement et du contexte de chaque utilisateur, tout en utilisant une mesure d’objectif [!DNL Adobe Analytics] et les fonctionnalités de création de rapports et d’analyse de [!DNL Adobe Analytics].

## Avant de commencer {#before-you-begin}

A4T doit être [implémenté pour être utilisé avec les activités de test A/B et de ciblage d’expérience](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md). Lorsque `analyticsLogging = client_side` est utilisé, la valeur `sessionId` doit également être transmise à [!DNL Analytics]. Pour plus d’informations, voir [Rapports Analytics for Target (A4T)](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/integration/a4t-reporting.html?lang=fr){target=_blank}.

## Configurer l’activité {#set-up-activity}

Les étapes suivantes créent une activité **[!UICONTROL Affectation automatique]** ou **[!UICONTROL Ciblage automatique]** qui utilise [!DNL Analytics] comme source de création de rapports.

1. Lors de la [création d’une activité de **[!UICONTROL test A/B]**](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md), cliquez sur la commande **[!UICONTROL Affectation du trafic]** sur la page **[!UICONTROL Ciblage]**, puis choisissez **[!UICONTROL Affectation automatique pour une meilleure expérience]** ou **[!UICONTROL Ciblage automatique pour les expériences personnalisées]** dans le volet de droite.

   ![Paramètres de la méthode d&#39;affectation du trafic](/help/main/c-activities/assets/auto-target.png)

   Pour plus d’informations sur les méthodes, consultez la présentation de l’[[!UICONTROL affectation automatique]](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) et la présentation du [ciblage automatique](/help/main/c-activities/auto-target/auto-target-to-optimize.md). Pour obtenir des instructions détaillées, voir [Création d’une activité d’affectation automatique](/help/main/c-activities/automated-traffic-allocation/create-auto-allocate-activity.md) et [Création d’une activité de ciblage automatique](/help/main/c-activities/auto-target/create-auto-target.md).

1. Sur la page **[!UICONTROL Objectifs et paramètres]**, sélectionnez **[!UICONTROL Adobe Analytics]** pour le **[!UICONTROL Source de création de rapports]**, puis sélectionnez la société et la suite de rapports correspondant à l’objectif d’optimisation.

   ![Section Reporting Source sur la page Objectifs et paramètres](/help/main/c-integrating-target-with-mac/a4t/assets/a4t-select.png)

1. Spécifiez le serveur de suivi et le sandbox.

1. Choisissez une mesure **[!UICONTROL Objectif de Principal]**. Pour connaître les types de mesures, voir [Mesures d’objectif prises en charge](#supported).

   * Pour utiliser [!DNL Adobe Target] pour spécifier l’objectif d’optimisation, choisissez **[!UICONTROL Conversion]**.
   * Pour utiliser une mesure [!DNL Analytics] comme objectif d’optimisation, choisissez **[!UICONTROL Utiliser une mesure Analytics]**, puis sélectionnez une mesure dans [!DNL Analytics]. Il est possible d’utiliser une mesure de conversion [!DNL Analytics] prête à l’emploi ou un événement personnalisé [!DNL Analytics].

1. Enregistrez et activez l’activité.

   L’**[!UICONTROL affectation automatique]** utilise la mesure sélectionnée pour optimiser l’activité, orientant les visiteurs vers l’expérience qui optimise la mesure d’objectif. Le **[!UICONTROL ciblage automatique]** utilise la mesure sélectionnée pour optimiser l’activité, offrant ainsi aux visiteurs une expérience optimale et personnalisée.

1. Utilisez l’onglet **[!UICONTROL Rapports]** pour afficher les rapports de l’activité selon les mesures [!DNL Adobe Analytics] sélectionnées. Cliquez sur **[!UICONTROL Afficher dans Analytics]** pour analyser plus en détail les données et segmenter les données de rapport.

## Mesures d’objectif prises en charge {#supported}

**[!UICONTROL A4T]** pour **[!UICONTROL l’affectation automatique]** et **[!UICONTROL le ciblage automatique]** autorise l’un des types de mesures suivants en tant que mesure d’objectif principale pour l’optimisation :

* [!DNL Adobe Target] mesures de conversion
* [!DNL Adobe Analytics] mesures de conversion
* [!DNL Adobe Analytics] événements personnalisés

>[!NOTE]
>
>Une fois que **[!UICONTROL Utiliser une mesure Analytics]** est sélectionné, sélectionnez **[!UICONTROL Maximiser le taux de conversion des visiteurs uniques]** pour afficher les [!DNL Adobe Analytics] mesures de conversion disponibles, et **[!UICONTROL Maximiser la valeur de la mesure par visiteur]** pour explorer [!DNL Adobe Analytics] événements personnalisés.

[!DNL Target] autorise les mesures basées sur des événements binomiaux ou sur des événements continus lorsque **[!UICONTROL A4T]** est utilisé pour les activités d’**[!UICONTROL affectation automatique]** et de **[!UICONTROL ciblage automatique]**.

| Type de mesure | Description | Exemples |
|---|---|---|
| Mesures basées sur des événements binomiaux | Un événement binomial se produit ou non. Ces événements sont également appelés événements Bernoulli, binaires ou discrets. | Un clic, une conversion, une commande |
| Mesures basées sur des événements continus | Ces mesures sont également appelées mesures non binomiales ou mesures non Bernoulli. | Chiffre d’affaires, nombre de produits commandés, durée de la session, nombre de pages vues dans la session |

### Mesures non prises en charge {#unsupported-metrics}

>[!IMPORTANT]
>
>À compter de la version [!DNL Adobe Target Standard/Premium] 22.15.1 (8 et 9 mars 2023), [!DNL Target] continue à prendre en charge les activités existantes avec les mesures qui ne sont désormais pas prises en charge (répertoriées dans les tableaux suivants). Après le 9 septembre 2023, ces mesures ne seront plus prises en charge dans les activités existantes et toutes les activités qui utilisent des mesures non prises en charge seront interrompues, afin de forcer la migration des activités existantes vers le nouveau comportement.

+++ Impact sur les activités d’[!UICONTROL affectation automatique]

| Nom de mesure | n’est plus pris en charge dans : |
| --- | --- |
| **[!UICONTROL averagepagedepth]** | Taux De Conversion, Maximiser La Valeur De La Mesure |
| **[!UICONTROL averagetimespentonsite]** | Taux De Conversion, Maximiser La Valeur De La Mesure |
| **[!UICONTROL bouncerate]** | Taux De Conversion, Maximiser La Valeur De La Mesure |
| **[!UICONTROL bounces]** | Taux De Conversion, Maximiser La Valeur De La Mesure |
| **[!UICONTROL entrées]** | Taux De Conversion, Maximiser La Valeur De La Mesure |
| **[!UICONTROL sorties]** | Taux De Conversion, Maximiser La Valeur De La Mesure |
| **[!UICONTROL pages vues]** | Maximiser la valeur de la mesure |
| **[!UICONTROL rechargements]** | Maximiser la valeur de la mesure |
| **[!UICONTROL visiteurs]** | Taux De Conversion, Maximiser La Valeur De La Mesure |
| **[!UICONTROL visites]** | Maximiser la valeur de la mesure |

+++

+++ Impact sur les activités de [!UICONTROL ciblage automatique]

| Nom de mesure | n’est plus pris en charge dans : |
| --- | --- |
| **[!UICONTROL cartremovals]** | Maximiser la valeur de la mesure |
| **[!UICONTROL pages vues]** | Maximiser la valeur de la mesure |
| **[!UICONTROL visiteurs]** | Taux De Conversion, Maximiser La Valeur De La Mesure |
| **[!UICONTROL visites]** | Maximiser la valeur de la mesure |

+++

## Restrictions et notes {#limitations}

Certaines limites et notes s’appliquent à la fois aux activités d’**[!UICONTROL affectation automatique]** et de **[!UICONTROL ciblage automatique]**. D’autres restrictions et notes s’appliquent à un type d’activité ou à l’autre.

### Affectation automatique et ciblage automatique {#both}

* Lorsque [!DNL Adobe Analytics] est la source de création de rapports pour l’**[!UICONTROL affectation automatique]** ou le **[!UICONTROL ciblage automatique]**, les rapports doivent toujours être affichés dans [!DNL Analytics].
* La source de création de rapports ne peut pas être modifiée de [!DNL Analytics] en [!DNL Target], ou l&#39;inverse, après l&#39;activation d&#39;une activité.
* Les mesures calculées ne sont pas prises en charge en tant que mesures d’objectif principales, mais le résultat escompté peut souvent être atteint en sélectionnant un événement personnalisé en tant que mesure d’objectif principale à la place. Par exemple, pour optimiser une mesure telle que « fin de formulaire par visiteur », sélectionnez un événement personnalisé qui correspond à « fin de formulaire » en tant que mesure d’objectif principale. [!DNL Target] normalise automatiquement les mesures de conversion sur une base par visite pour tenir compte de la répartition inégale du trafic. Aucune mesure calculée n’est donc nécessaire pour effectuer la normalisation.

### Affectation automatique {#aa}

+++ Fréquence d’apprentissage

**[!UICONTROL Les modèles d’affectation automatique]** continuent de s’entraîner toutes les heures, comme d’habitude.

+++

+++ Modèles d’attribution

[!DNL Target] utilise le modèle d’attribution par défaut [!DNL Adobe Analytics] pour les activités d’**[!UICONTROL affectation automatique]** qui utilisent A4T.

+++

+++ Confiance

La formule de confiance que les activités d’**[!UICONTROL Affectation automatique]** utilisent est différente de la formule affichée par défaut dans le panneau [!DNL Adobe Analytics] **[!UICONTROL A4T]**. [Comme décrit ici](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md), l’**[!UICONTROL affectation automatique]** utilise des intervalles de confiance plus conservateurs que les activités de **[!UICONTROL test A/B]** normales. Ces niveaux de confiance conservateurs compensent les évaluations répétées (aperçus) des données. Par conséquent, le rapport par défaut dans [!DNL Adobe Analytics] affiche des intervalles de confiance plus étroits que les intervalles utilisés par l’algorithme d’**[!UICONTROL affectation automatique]**. L’expérience privilégiée par les algorithmes peut toujours être déterminée à partir de l’expérience qui reçoit le plus de visiteurs uniques.

+++

+++ Statut de gagnant

Actuellement, les badges [&#x200B; « Pas encore de gagnant » et « Gagnant »](/help/main/c-activities/automated-traffic-allocation/determine-winner.md) ne sont pas disponibles dans le panneau **[!UICONTROL A4T]** dans [!DNL Analysis Workspace]. Ces badges ne sont pas disponibles non plus lorsque le même rapport est affiché dans [!DNL Target]. Le badge « étoile » gagnant affiché dans un rapport [!DNL Target] pour une activité **[!UICONTROL Affectation automatique]** qui utilise A4T doit être ignoré. Ce badge reflète les calculs de confiance standard, et non les calculs utilisés par l’**[!UICONTROL Affectation automatique]**.

+++

### Ciblage automatique {#at}

+++ Fréquence d’apprentissage et délai des données

**[!UICONTROL Les modèles de ciblage automatique]** continuent de s’entraîner toutes les 24 heures, comme d’habitude. Toutefois, les données d’événement de conversion provenant de [!DNL Analytics] sont retardées de six à 24 heures supplémentaires. Par conséquent, la répartition du trafic par [!DNL Target] suit les derniers événements enregistrés dans [!DNL Analytics]. Ce délai a le plus grand effet dans les 48 premières heures suivant l’activation initiale d’une activité. Au bout de cinq jours, les performances de l’activité reflètent plus fidèlement le comportement de conversion [!DNL Analytics].

Envisagez d’utiliser l’**[!UICONTROL Affectation automatique]** au lieu du **[!UICONTROL Ciblage automatique]** pour les activités de courte durée dans lesquelles la plupart du trafic se produit au cours des cinq premiers jours de l’activité.

+++

+++ Durée de la session

Lorsque [!DNL Analytics] est la source de données d’une activité de **[!UICONTROL ciblage automatique]**, les sessions se terminent après six heures. Les conversions qui se produisent après six heures ne sont pas comptabilisées.

Pour plus d’informations, voir [Modèles d’attribution et intervalles de recherche en amont](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/attribution/models.html?lang=fr).

+++

## Tutoriels {#tutorials}

[!DNL Adobe Analytics] **[!UICONTROL Analysis Workspace]** fournit des fonctionnalités d’analyse complètes, mais quelques modifications du panneau **[!UICONTROL Analytics for Target]** par défaut sont nécessaires pour interpréter correctement les activités d’**[!UICONTROL affectation automatique]** et de **[!UICONTROL ciblage automatique]**. Les modifications sont requises en raison des différences entre les activités d’expérimentation (A/B manuel et **[!UICONTROL Affectation automatique]**) et les activités de personnalisation (**[!UICONTROL Ciblage automatique]**). Chacun des tutoriels suivants décrit les modifications recommandées pour analyser les activités dans [!DNL Analysis Workspace].

| Type d’activité | Tutoriel |
|---|---|
| **[!UICONTROL Affectation automatique]** | [Comment configurer des rapports A4T dans Analysis Workspace pour les activités d’affectation automatique](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-allocate-activities.html?lang=fr){target=_blank} |
| **[!UICONTROL ciblage automatique]** | [Comment configurer des rapports A4T dans Analysis Workspace pour les activités de ciblage automatique](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-target-activities.html?lang=fr){target=_blank} |

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4t-at-aa.md}}
