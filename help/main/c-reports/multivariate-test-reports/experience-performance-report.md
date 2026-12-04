---
keywords: test multivarié, mvt, rapport de performance de l’expérience
description: Découvrez comment utiliser le rapport Performances d’expérience pour les activités de ciblage d’expérience [!DNL Target] d’Adobe, qui montre les performances de chaque expérience de l’activité.
title: Comment utiliser le rapport de performance d’expérience pour les tests multivariés ?
feature: Reports
role: User
level: Intermediate
exl-id: 83ca691c-4392-42f5-9251-f374bf28cc4b
TQID: 'https://experienceleague.adobe.com/H9FsCRlv9l2tdooTn2KWjTRP84XR6lthSJZd59KtBbg'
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
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '407'
ht-degree: 13%
---
# Rapport [!UICONTROL Performances d’expérience] (MVT) {#experience-performance-report}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment lire le rapport **[!UICONTROL Performances d’expérience]** d’un test multivarié, y compris son graphique, son tableau et les filtres d’expérience.

>[!ENDSHADEBOX]

Le rapport **[!UICONTROL Performances de l’expérience]** montre les performances de chaque expérience dans une activité de test multivarié (MVT). Il comprend des informations sur le nombre d’entrées, le taux de conversion, l’effet élévateur et le degré de confiance.

Pour afficher le rapport, cliquez sur l’icône **[!UICONTROL Performances de l’expérience]** ( ![Icône Performances de l’expérience](/help/main/assets/icons/Experience.svg) ) dans l’onglet **[!UICONTROL Rapports]** de l’activité. Pour les autres vues et rapports, voir [Afficher un rapport](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B).

## Eléments de rapport

Le tableau suivant décrit les éléments du rapport, de haut en bas :

| Élément | Détails |
|--- |--- |
| Haut du rapport | Affiche la mesure, les dates de début et de fin, ainsi que l’audience utilisée dans le rapport. Vous pouvez modifier n’importe lequel de ces facteurs.<br>Les sélecteurs d’audience et de mesure ne sont disponibles que si [!DNL Analytics] est utilisé comme source de création de rapports. |
| Graphique linéaire | Fournit une comparaison visuelle de chaque expérience à des intervalles de temps spécifiques. Ce graphique vous permet de consulter les performances des expériences ainsi que la manière dont le moment de la journée affecte les performances. |
| Tableau | Indique le nombre de participants ayant vu chaque expérience, ainsi que d’autres informations pertinentes pour votre mesure de succès. |
| Expériences | Select une ou plusieurs expériences à comparer. Cliquez sur une expérience et sélectionnez **[!UICONTROL Aperçu]** pour ouvrir l’expérience dans un onglet du navigateur. |

## Les cinq meilleures, les cinq pires ou toutes les expériences

Vous pouvez afficher les cinq meilleures, les cinq pires ou toutes les expériences dans le graphique. Les cinq meilleurs et les pires sont déterminés par effet élévateur et incluent une sixième expérience qui montre le contrôle à des fins de comparaison.

Affichez les cinq meilleurs et les pires afin de déterminer le succès de vos expériences. L’affichage de toutes les expériences rend difficile l’extraction des informations souhaitées. Certaines expériences ne peuvent pas s’afficher dans le graphique. Utilisez l’option Afficher tout si vous souhaitez consulter une expérience spécifique qui ne figure pas dans les cinq meilleures ou les cinq pires.

>[!NOTE]
>
>Les rapports de test multivarié n’affichent aucune expérience exclue lorsque le filtre des cinq meilleurs ou des cinq pires est sélectionné.

## Vidéo de formation : créer un test MVT ![Badge de tutoriel](/help/main/assets/tutorial.png)

Cette vidéo montre comment créer un test multivarié à l’aide du workflow guidé en trois étapes [!DNL Target]. Le rapport **[!UICONTROL Performances de l’expérience]** est décrit à partir de 8 h 20.

>[!VIDEO](https://video.tv.adobe.com/v/30144?captions=fre_fr)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-multivariate-test-reports-experience-performance-report.md}}
