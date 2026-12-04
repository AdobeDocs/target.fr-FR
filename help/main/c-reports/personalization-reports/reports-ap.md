---
keywords: Ciblage;rapports AP;rapports automated personalization;rapport de niveau activité;rapport de niveau offre;rapport des détails de l’offre;questions fréquentes
description: Découvrez comment interpréter le rapport de synthèse Automated Personalization dans Adobe Target. Vous pouvez passer aux rapports Segments automatisés et Attributs importants à partir de ce rapport.
title: Comment utiliser les rapports récapitulatifs d’Automated Personalization ?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=fr#premium newtab=true" tooltip="Voir ce qui est inclus dans Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: 2708eba4-72d5-4e6b-b01b-d27de03463b2
TQID: 'https://experienceleague.adobe.com/Gj9Jo0NHnSxGE4BpvFbd0SudYjbkP4yrV3GFHWHNPjw'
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
source-wordcount: '758'
ht-degree: 7%
---
# Rapports de synthèse d’Automated Personalization {#ap-summary-reports}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment afficher et interpréter les rapports de synthèse de **[!UICONTROL niveau d&#39;activité]** et de **[!UICONTROL niveau d&#39;offre]** d&#39;une activité **[!UICONTROL Automated Personalization]**.

>[!ENDSHADEBOX]

Des rapports de synthèse spécialisés sont disponibles pour les utilisateurs des activités **[!UICONTROL Automated Personalization]** dans [!DNL Adobe Target]. Ils comparent les performances de l’algorithme de personnalisation avec le contenu diffusé de manière aléatoire, au niveau de l’activité et au niveau de chaque offre.

>[!NOTE]
>
>**[!UICONTROL Automated Personalization]** est disponible dans le cadre de la solution [!DNL Target Premium]. Il n’est pas inclus dans [!DNL Target Standard] sans [licence Target Premium](/help/main/c-intro/intro.md#premium).

## Affichage des rapports

Les rapports sont disponibles à partir de l’onglet **[!UICONTROL Rapports]** de l’activité.

1. Accédez au menu **[!UICONTROL Activités]** et sélectionnez l’activité **[!UICONTROL Automated Personalization]** souhaitée dans la liste.

1. Accédez au menu **[!UICONTROL Rapports]**.

1. (Facultatif) Cliquez sur l’icône **[!UICONTROL Télécharger]** ( ![Icône Télécharger](/help/main/assets/icons/Download.svg) ) pour télécharger la vue récapitulative (par exemple, la comparaison du trafic de contrôle et du trafic ciblé), ventilée par toutes les mesures de succès disponibles.

**[!UICONTROL Automated Personalization]** fournit les rapports suivants :

| Rapport | Détails |
|--- |--- |
| **[!UICONTROL Niveau D’Activité]** | Voir [Rapport Niveau d&#39;activité](#section_6F72FC5C790B4492B3DCECBFFA971337). |
| **[!UICONTROL Niveau D’Offre]** | Voir [Rapport Niveau d’offre](#section_CAA6409879E349C6906E2BE8156D87A1). |
| **[!UICONTROL Segments automatisés]** | Voir [Rapports Personalization Insights](#personalization-insights-reports). |
| **[!UICONTROL Attributs importants]** | Voir [Rapports Personalization Insights](#personalization-insights-reports). |

Les icônes qui ouvrent les rapports sont mises en surbrillance dans l’illustration suivante :

![Barre d&#39;outils de rapports d&#39;une activité Automated Personalization avec les icônes d&#39;affichage mises en surbrillance](/help/main/c-reports/assets/summary-report-ap.png)

## Rapport au niveau de l’activité {#section_6F72FC5C790B4492B3DCECBFFA971337}

Le rapport **[!UICONTROL Niveau d’activité]** compare les performances agrégées d’un algorithme **[!UICONTROL Automated Personalization]** avec celles d’un contenu diffusé de manière aléatoire (contrôle).

Les règles standard de l’interprétation des résultats des tests A/B s’appliquent toujours, notamment l’effet élévateur, la confiance, les tendances, la durée, etc. Pour plus d&#39;informations sur l&#39;interprétation des résultats, consultez [Calculs statistiques dans les tests A/B](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

## Rapport au niveau de l’offre {#section_CAA6409879E349C6906E2BE8156D87A1}

Le rapport **[!UICONTROL Niveau de l’offre]** pour l’expérience Forêt aléatoire compare les performances de chaque offre appliquée par un algorithme avec la même offre diffusée de manière aléatoire (contrôle). Pour cette raison, ne comparez pas les offres les unes par rapport aux autres dans cette vue.

Cliquez sur l’algorithme d’expérience (Forêt aléatoire ou contrôle) pour afficher le rapport **[!UICONTROL Niveau d’offre]**. Les icônes suivantes indiquent l’état du modèle d’algorithme :

| Icône | Signification |
|--- |--- |
| Horloge | Le modèle d’algorithme est toujours en cours de création. |
| Coche | L’algorithme de base a été établi. |

Les offres peuvent être affichées dans [groupes de rapports](/help/main/c-activities/t-automated-personalization/offer-reporting-groups-in-automated-personalization.md) et ces groupes de rapports peuvent être réduits et développés. Cliquez sur **[!UICONTROL Contrôle]** ou **[!UICONTROL Ciblé]** dans le tableau pour afficher les informations cumulées par groupe de rapports, plutôt que par offre.

## Rapports des informations de personnalisation {#personalization-insights-reports}

Les icônes **[!UICONTROL Segments automatisés]** et **[!UICONTROL Attributs importants]** ouvrent les deux rapports **[!UICONTROL Personalization Insights]**. Le rapport **[!UICONTROL Segments automatisés]** montre comment les segments automatisés définis par les modèles de personnalisation [!DNL Target] ont répondu aux offres et aux expériences dans l’activité. Le rapport **[!UICONTROL Attributs importants]** affiche les principaux attributs qui ont influencé le modèle et leur importance relative. Pour plus d’informations, consultez le [rapport Segments automatisés](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md) et le [rapport Attributs importants](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md).

## Différences entre les données Niveau d’activité et Niveau d’offre

Les données des deux rapports diffèrent, car chaque rapport compte un élément différent.

### Rapport au niveau de l’activité

Les visites enregistrées dans le rapport **[!UICONTROL Niveau d’activité]** correspondent au nombre de visites sur l’expérience (ou les expériences) de contrôle par rapport au trafic « ciblé ». Le trafic ciblé comprend un mélange de trafic d’exploration et de trafic personnalisé.

### Rapport au niveau de l’offre

Les impressions enregistrées dans le rapport **[!UICONTROL Niveau de l’offre]** correspondent au nombre d’impressions de chaque offre. Dans une activité ayant plusieurs emplacements, le nombre total de visites enregistrées dans le rapport **[!UICONTROL Niveau d’offre]** dans tous les groupes de rapports est donc égal au nombre de visites enregistrées pour le trafic de contrôle ou ciblé dans le rapport **[!UICONTROL Niveau d’activité]**, multiplié par le nombre total d’emplacements dans l’activité.

Les impressions de contenu par défaut qui se produisent aux emplacements où le contenu par défaut était une option disponible sont enregistrées dans le groupe d’offres « Contenu par défaut ». Les impressions d’offres qui n’ont pas été affectées à un groupe de génération de rapports sont enregistrées dans le groupe d’offres « Dissocié ».

>[!NOTE]
>
>Le nombre d’impressions enregistrées dans le rapport **[!UICONTROL Niveau d’offre]** peut ne pas être un multiple entier exact du nombre de visites enregistrées dans le rapport **[!UICONTROL Niveau d’activité]**. Cela est dû à des écarts mineurs qui se produisent dans la capture du trafic de données de rapport sur Internet (le taux d’écart type est inférieur à 5 %). Le nombre d’impressions n’est pas non plus un multiple exact lorsque le nombre d’emplacements disponibles dans l’activité a changé après l’activation de l’activité.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-personalization-reports-reports-ap.md}}
