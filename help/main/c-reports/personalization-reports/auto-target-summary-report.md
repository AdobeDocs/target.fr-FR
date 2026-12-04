---
keywords: rapports;ciblage automatique;ciblage automatique;AT;rapport
description: Découvrez comment interpréter le rapport de synthèse de ciblage automatique dans Adobe Target. Vous pouvez passer aux rapports Segments automatisés et Attributs importants à partir de ce rapport.
title: Comment utiliser le rapport de synthèse de ciblage automatique ?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=fr#premium newtab=true" tooltip="Voir ce qui est inclus dans Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: 098fcc0e-8e17-4898-ab2f-ec74472562ff
TQID: 'https://experienceleague.adobe.com/de9ST0undYRSL-BMmwEhvbU7PsfHgYieNAWY-qsQ-Z8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '699'
ht-degree: 5%
---
# [!UICONTROL Rapport de synthèse de ciblage automatique] {#auto-target-summary-report}

>[!BEGINSHADEBOX]

**Sur cette page :** découvrez comment afficher et interpréter le rapport **[!UICONTROL Résumé du ciblage automatique]**, qui compare les performances des expériences personnalisées et des expériences diffusées de manière aléatoire.

>[!ENDSHADEBOX]

Le rapport **[!UICONTROL Résumé de ciblage automatique]** montre les performances de l’algorithme de personnalisation d’une activité de **[!UICONTROL ciblage automatique]** par rapport aux expériences diffusées de manière aléatoire. Cela vous aide à évaluer les résultats de l’activité dans [!DNL Adobe Target].

>[!NOTE]
>
>Le **[!UICONTROL ciblage automatique]** est disponible dans le cadre de la solution [!DNL Target Premium]. Il n’est pas inclus dans [!DNL Target Standard] sans [licence Target Premium](/help/main/c-intro/intro.md#premium).

## Afficher le rapport

Le rapport est disponible à partir de l’onglet **[!UICONTROL Rapports]** de l’activité.

1. Sur la page **[!UICONTROL Activités]**, cliquez sur l’activité de **[!UICONTROL ciblage automatique]** souhaitée. Pour filtrer une longue liste d&#39;activités, consultez [Afficher un rapport](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B).
1. Cliquez sur l&#39;onglet **[!UICONTROL Rapports]**, puis sur l&#39;icône de la vue que vous souhaitez afficher :

   | Icône | Rapport |
   |--- |--- |
   | **[!UICONTROL Vue Tableau]** ( ![Icône Vue Tableau](/help/main/assets/icons/Table.svg) ) | Le rapport sous forme de tableau. Voir [Vue Tableau](#table-view). |
   | **[!UICONTROL Vue Graphique]** ( ![Icône Vue Graphique](/help/main/assets/icons/GraphTrend.svg) ) | Le rapport sous forme de graphique. Voir La [Vue Graphique](#graph-view). |
   | **[!UICONTROL Segments automatisés]** ( ![Rapport Segments automatisés](/help/main/assets/icons/AutomatedSegment.svg) ) | Le rapport [**[!UICONTROL Segments automatisés &#x200B;]**](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md). |
   | **[!UICONTROL Attributs importants]** ( ![Icône Attributs importants](/help/main/assets/icons/ViewList.svg) ) | Le rapport [**[!UICONTROL Attributs importants &#x200B;]**](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md). |

## Vue Tableau {#table-view}

Les sections suivantes fournissent des conseils et des considérations pour interpréter la **[!UICONTROL Vue Tableau]** d’un rapport de **[!UICONTROL ciblage automatique]**.

### Lignes et colonnes du tableau

Les lignes du tableau vous aident à comprendre les performances de l’activité :

* Les deux premières lignes affichent les résultats d’un test A/B entre les visiteurs affectés au contrôle (c’est-à-dire les expériences diffusées de manière aléatoire) et les visiteurs affectés à l’algorithme de personnalisation. Ces informations mesurent la façon dont l’algorithme de personnalisation s’est exécuté par rapport au contrôle diffusé aléatoirement.
* Les lignes restantes affichent les résultats au niveau de l’expérience. Pour chaque expérience, ils comparent la réponse moyenne des visiteurs auxquels cette expérience a été présentée comme contrôle servi de manière aléatoire à la réponse moyenne des visiteurs auxquels l’expérience a été présentée par l’algorithme de personnalisation.

Les colonnes du tableau indiquent le nombre de visites, le taux de conversion, l’effet élévateur moyen et le niveau de confiance, ainsi que le degré de confiance. Pour plus d&#39;informations, voir [Calculs statistiques dans les tests A/B](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

### Icônes de modèle

Une icône de vérification verte en regard d’une expérience indique qu’un modèle de machine learning personnalisé a été généré pour cette expérience. Une icône d’horloge indique que le trafic diffusé n’a pas été suffisant pour générer le modèle.

Le modèle est créé par expérience. Ainsi, certaines expériences peuvent afficher une coche verte et d’autres une icône d’horloge. Dans ce cas, du trafic supplémentaire est envoyé aux expériences avec des modèles non créés, afin d’accélérer la création de modèles pour toutes les expériences. Au moins deux expériences doivent avoir créé des modèles (vérification verte) pour que la personnalisation puisse commencer.

### Interprétation de l&#39;ascenseur

* Comparer le taux de conversion de l’expérience A à celui de l’expérience B n’est pas la bonne comparaison dans le **[!UICONTROL ciblage automatique]**. La question est de savoir si l’expérience A est plus performante lorsqu’elle est diffusée de manière intelligente que lorsqu’elle est diffusée de manière aléatoire (en d’autres termes, par rapport au contrôle). Soyez prudent lorsque vous interprétez l’effet élévateur des expériences individuelles, car l’algorithme de personnalisation tente d’optimiser la mesure de succès sur l’ensemble de l’activité, et non sur chaque expérience individuelle.
* Les expériences présentant l’effet élévateur le plus élevé peuvent être interprétées comme ayant la différenciation la plus élevée dans la population. En d’autres termes, l’algorithme a trouvé un segment qui préfère cette expérience particulière le plus.

## Vue graphique {#graph-view}

Utilisez les deux listes déroulantes du graphique pour choisir les mesures souhaitées, la méthodologie de comptage, etc. Pour plus d&#39;informations, voir [Prise en main des paramètres des rapports](/help/main/c-reports/c-report-settings/report-settings.md).

## Rapports des informations de personnalisation

Les icônes **[!UICONTROL Segments automatisés]** et **[!UICONTROL Attributs importants]** ouvrent les deux rapports **[!UICONTROL Personalization Insights]**. Le rapport **[!UICONTROL Segments automatisés]** montre comment les segments automatisés définis par les modèles de personnalisation [!DNL Target] ont répondu aux offres et aux expériences dans l’activité. Le rapport **[!UICONTROL Attributs importants]** affiche les principaux attributs qui ont influencé le modèle et leur importance relative. Pour plus d’informations, voir [Rapports Personalization Insights](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md).

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-personalization-reports-auto-target-summary-report.md}}
