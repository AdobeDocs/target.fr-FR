---
keywords: mvt, test multivarié, rapport contribution des emplacements
description: Découvrez comment utiliser le rapport Contribution de l’emplacement pour les activités [!DNL Target] [!UICONTROL Ciblage d’expérience] d’Adobe qui affichent les performances de chaque élément et de chaque offre.
title: Comment utiliser le rapport [!UICONTROL Contribution de l’emplacement] pour les activités de [!UICONTROL test multivarié] ?
feature: Reports
role: User
level: Intermediate
exl-id: 2fb7d2b3-d981-44fd-9bb2-021903605a09
TQID: 'https://experienceleague.adobe.com/oS9GtjO8wG2bcAWQWj3IWtwAgtfGHnHMYwPd-8u0zjc'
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
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '370'
ht-degree: 10%
---
# Rapport [!UICONTROL Contribution de l’emplacement] (MVT) {#location-contribution-report}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment lire le rapport **[!UICONTROL Contribution de l’emplacement]** d’un test multivarié, y compris sa table d’éléments et sa table d’offres.

>[!ENDSHADEBOX]

Le rapport **[!UICONTROL Contribution de l’emplacement]** présente les performances de chaque élément et de chaque offre d’une activité de test multivarié (MVT). La partie supérieure du rapport affiche la mesure, les dates de début et de fin, ainsi que l’audience utilisée dans le rapport. Vous pouvez modifier n’importe lequel de ces facteurs.

Pour afficher le rapport, cliquez sur l’icône **[!UICONTROL Contribution de l’emplacement]** ( ![icône Contribution de l’emplacement](/help/main/assets/icons/LocationContribution.svg) ) dans l’onglet **[!UICONTROL Rapports]** de l’activité. Pour les autres vues et rapports, voir [Afficher un rapport](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B).

## Considérations

Gardez à l’esprit les informations suivantes lorsque vous utilisez le rapport **[!UICONTROL Contribution de l’emplacement]** :

* Les sélecteurs d’audience et de mesures ne sont disponibles que si [!DNL Analytics] est utilisé comme source de création de rapports (A4T).
* Les données du rapport sont extraites du serveur principal [!DNL Target], même si l’activité est configurée pour utiliser **[!UICONTROL Analytics comme source de création de rapports]** (A4T).
* Les données du rapport sont récupérées pour l’environnement « de production », même si un environnement par défaut différent est défini au niveau du compte [!DNL Target].

## Tableaux de rapports

Le rapport **[!UICONTROL Contribution de l’emplacement]** comprend deux tableaux.

### Table des éléments

Le premier tableau présente l’influence relative de chaque élément. Il indique lequel des éléments auxquels vous avez ajouté des offres génère le plus de conversions.

![Rapport Contribution des emplacements avec le graphique d&#39;influence et le tableau d&#39;éléments](/help/main/c-reports/assets/locationcontributiontop.png)

### Table des offres

Le deuxième tableau fournit un rapport au niveau de l’offre. Il affiche le taux de conversion, l’effet élévateur et le degré de confiance de chaque offre dans chaque élément. Ce tableau vous aide à déterminer les offres les plus réussies. La deuxième colonne affiche les valeurs de la mesure sélectionnée (taux de conversion, RPV, AOV, commandes ou mesures d’engagement) pour l’offre et une normalisation.

![Rapport Contribution des emplacements avec la table des offres](/help/main/c-reports/assets/locationcontributionbottom.png)

## Vidéo de formation : Création d’un test multivarié

Cette vidéo montre comment créer un test multivarié à l’aide du workflow guidé en trois étapes [!DNL Target]. Le rapport **[!UICONTROL Contribution de l’emplacement]** est décrit à partir de 8 h 45.

>[!VIDEO](https://video.tv.adobe.com/v/30144?captions=fre_fr)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-multivariate-test-reports-location-contribution-report.md}}
