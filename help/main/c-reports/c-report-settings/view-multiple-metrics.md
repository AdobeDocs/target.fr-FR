---
keywords: Cible;rapports;paramètres des rapports;mesures multiples;mesures;mesures affichées;mesures masquées
description: Découvrez comment sélectionner plusieurs mesures à afficher dans un rapport à l’aide d’Adobe Target.
title: Comment afficher plusieurs mesures dans un rapport ?
feature: Reports
role: User
level: Beginner
exl-id: 8d8aedd8-4583-4131-8ae0-df14e071940a
TQID: 'https://experienceleague.adobe.com/mXLlrS1wwfISfxWxq2c-sMDJP1vqxQjbqM-DsLJK9bY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '488'
ht-degree: 17%
---
# Affichage de plusieurs mesures dans un rapport {#view-multiple-metrics}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment sélectionner plusieurs mesures à afficher dans un rapport et comment les afficher dans les vues tableau et graphique.

>[!ENDSHADEBOX]

Vous pouvez sélectionner plusieurs mesures à afficher dans un rapport [!DNL Adobe Target]. Les mesures sélectionnées s’affichent dans la **[!UICONTROL Vue Tableau]** et la **[!UICONTROL Vue Graphique]** du rapport.

## Considérations

Tenez compte des informations suivantes lorsque vous utilisez plusieurs mesures dans les rapports :

* La possibilité d’afficher plusieurs mesures est disponible pour les activités de [test A/B](/help/main/c-activities/t-test-ab/test-ab.md), [affectation automatique](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md), [ciblage automatique](/help/main/c-activities/auto-target/auto-target-to-optimize.md) et [ciblage d’expérience](/help/main/c-activities/t-experience-target/experience-target.md) (XT) uniquement.
* Vous ne pouvez pas ajouter plus de 20 mesures à un rapport pour une activité qui utilise [Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T). Pour les activités qui *n’utilisent pas* A4T, vous pouvez ajouter aux rapports autant de mesures que vous en avez dans votre activité.
* Vous ne pouvez pas utiliser l’option [Télécharger](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md) pour télécharger les rapports au format CSV si vous avez sélectionné plusieurs mesures. Vous devez sélectionner une seule mesure pour activer l’option **[!UICONTROL Télécharger]**.
* Vous ne pouvez pas afficher plusieurs mesures pour les activités créées avant la version de juillet 2015 [!DNL Target] (30 juillet 2015).

## Select des mesures {#select-multiple-metrics}

Les mesures à afficher sont sélectionnées dans la liste déroulante **[!UICONTROL Mesure du rapport]** du rapport.

1. Pour afficher un rapport, cliquez sur **[!UICONTROL Activités]**, sélectionnez une activité dans la liste, puis cliquez sur l’onglet **[!UICONTROL Rapports]**.
1. Cliquez sur la liste déroulante **[!UICONTROL Mesure du rapport]** pour afficher les listes **[!UICONTROL Mesures affichées]** et **[!UICONTROL Mesures masquées]**.

   Vous pouvez utiliser la zone **[!UICONTROL Rechercher]** pour trouver rapidement les mesures disponibles à ajouter à la liste **[!UICONTROL Mesures affichées]**. Vous pouvez sélectionner plusieurs mesures dans la **[!UICONTROL Vue Tableau]** et la **[!UICONTROL Vue Graphique]** du rapport.

   ![Liste déroulante Mesure du rapport avec les listes Mesures affichées et Mesures masquées](/help/main/c-reports/c-report-settings/assets/multiple_metrics.png)

1. Déplacez les mesures souhaitées de la liste **[!UICONTROL Mesures masquées]** vers les **[!UICONTROL Mesures affichées]**.

1. (Facultatif) Faites glisser et déposez les mesures de la liste **[!UICONTROL Mesures affichées]** dans l’ordre souhaité. L’ordre sélectionné est reflété dans la **[!UICONTROL vue Tableau]** et la **[!UICONTROL vue Graphique]**. Pour supprimer une mesure de la liste **[!UICONTROL Mesures affichées]**, placez le pointeur de la souris sur la mesure, puis cliquez sur l’icône **X**.

1. Lorsque vous avez terminé, cliquez sur **[!UICONTROL Enregistrer]**.

## Affichage des mesures {#view-the-metrics}

Une fois la sélection enregistrée, le rapport affiche les mesures sélectionnées. La façon dont vous travaillez avec eux dépend de la vue.

### Vue Tableau

Lors de l’affichage du rapport dans la **[!UICONTROL Vue Tableau]**, placez le pointeur de la souris sur l’en-tête de colonne d’une mesure pour afficher une flèche bleue. Cliquez sur la flèche pour développer le tableau afin d’afficher l’**[!UICONTROL effet élévateur]** et le **[!UICONTROL degré de confiance]** de cette mesure. Vous ne pouvez développer qu’une seule mesure (colonne) à la fois.

### Vue graphique

Lors de l’affichage du rapport dans la vue **[!UICONTROL Graphique]**, vous pouvez sélectionner les mesures individuelles à afficher dans la liste déroulante.

![Vue Graphique avec la liste déroulante des mesures](/help/main/c-reports/c-report-settings/assets/multiple_metrics_graph.png)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-view-multiple-metrics.md}}
