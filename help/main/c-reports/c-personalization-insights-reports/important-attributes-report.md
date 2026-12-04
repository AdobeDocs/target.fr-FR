---
keywords: Ciblage;rapports AP;rapports de personnalisation automatisée;ciblage automatique;ciblage automatique;rapport de ciblage automatique;personnalisation;informations;faq;forum aux questions;attributs importants
description: Découvrez comment utiliser le rapport [!UICONTROL Attributs importants] qui affiche les principaux attributs ayant influencé le modèle de personnalisation et leur importance relative.
title: Qu’est-ce que le rapport Attributs importants ?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=fr#premium newtab=true" tooltip="Voir ce qui est inclus dans Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: c1069ca7-e221-4865-a82e-6cff5b4c0055
TQID: 'https://experienceleague.adobe.com/4G8mYap2O5RW5wr9YvXEaHm2k-oNQVVCHyKv4ltaNHo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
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
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '659'
ht-degree: 7%
---
# Rapport [!UICONTROL Attributs importants] {#important-attributes-report}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment accéder au rapport **[!UICONTROL Attributs importants]** et comment l’interpréter. Ce rapport affiche les attributs qui ont le plus influencé le modèle de personnalisation d’une activité AP ou AT.

>[!ENDSHADEBOX]

Le rapport **[!UICONTROL Attributs importants]** est l’un des deux rapports **[!UICONTROL Personalization Insights]** disponibles pour les utilisateurs des activités **[!UICONTROL Automated Personalization]** (AP) et **[!UICONTROL Ciblage automatique]** (AT). Selon les activités, les différents attributs jouent un rôle plus ou moins important dans la décision de personnalisation du modèle. Ce rapport présente les principaux attributs qui ont influencé le modèle et leur importance relative.

Pour connaître les exigences auxquelles une activité doit satisfaire pour afficher le rapport, consultez les [Considérations](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#considerations).

## Accès au rapport {#section_8E8F997AAAF44A1B9EE06EB6FB652801}

Pour accéder au rapport, suivez les étapes décrites dans [Accéder aux rapports](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#access-the-reports) et cliquez sur l’icône **[!UICONTROL Attributs importants]** ( ![icône Attributs importants](/help/main/assets/icons/ViewList.svg) ). Le rapport n’est disponible que 15 jours au moins après l’activation de l’activité.

![Icône Attributs importants](../assets/attributes_report.png)

Les périodes disponibles sont de 15 jours, 30 jours et 60 jours. Lorsque vous téléchargez le rapport au format CSV, le téléchargement inclut la liste complète des 100 premiers attributs, tandis que le rapport dans l’interface utilisateur inclut uniquement les 10 premiers. Si un attribut que vous recherchez ne figure pas dans le rapport, cela ne signifie pas qu’il n’a pas influencé l’activité. Cela signifie uniquement que l’attribut n’a pas fait partie de la liste des 100 premiers attributs.

## Interprétation du rapport

Le tableau suivant explique comment interpréter le rapport et en décrit les éléments :

| Élément | Détails |
|--- |--- |
| Graphique en barres | Le graphique à barres multicolore situé en haut de l’écran vous permet de visualiser les scores d’importance relative. Chaque couleur correspond au point en regard de l’attribut correspondant dans le tableau. Vous pouvez également pointer sur une couleur spécifique du graphique à barres pour afficher l’attribut qu’il représente. Les scores d’importance des 100 principaux attributs atteignent 100 %. Pour plus d’informations sur l’ajout d’attributs que les modèles de personnalisation [!DNL Target] peuvent utiliser, consultez [Chargement de données pour les algorithmes Personalization Target](/help/main/c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md). |
| Graphique Classement des attributs de modèle | Le graphique **Classement des attributs de modèle** comprend les 10 attributs les plus importants pour déterminer le contenu à afficher à chaque visiteur par le modèle de personnalisation [!DNL Target]. Le score d’importance indique l’importance d’un attribut spécifique pour les modèles de personnalisation de cette activité, par rapport aux 100 premiers attributs. |

## Questions fréquentes {#section_740910A52FA646B4AC9452F98C2F5719}

Les questions suivantes s’appliquent au rapport **[!UICONTROL Attributs importants]**. Pour les questions qui s’appliquent aux deux rapports **[!UICONTROL Personalization Insights]**, voir [Questions fréquentes](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#frequently-asked-questions).

+++ Quel est le score d’importance de l’attribut dans le rapport Attributs importants ?

Le score d’importance dans la partie **Classement de l’importance de l’attribut** du rapport indique les variables que l’algorithme considérait comme les plus importantes lorsqu’il a déterminé comment diviser tous les visiteurs en segments qu’il a identifiés. Un score en pourcentage est attribué à chacun des 100 principaux attributs utilisés par le modèle.

+++

+++ Puis-je supprimer un attribut que je ne souhaite pas que le modèle utilise pour l’entraînement ?

Oui. L’API **[!UICONTROL Modèles]**, également appelée API Liste bloquée, permet aux utilisateurs d’afficher et de gérer la liste des attributs (également appelés fonctionnalités) utilisés dans les modèles de machine learning pour les activités **[!UICONTROL Automated Personalization]** (AP) et **[!UICONTROL Ciblage automatique]** (AT). Pour exclure un ou plusieurs attributs de l’utilisation par les modèles, utilisez l’API Modèles pour ajouter ces attributs à la place sur la liste bloquée.

Pour plus d&#39;informations, consultez [Présentation de l&#39;API Modèles](https://experienceleague.adobe.com/docs/target-dev/developer/api/models-api/models-api.html?lang=fr){target=_blank}. Pour utiliser l’API pour bloquer des attributs, consultez [API Modèles](https://experienceleague.adobe.com/docs/target-dev/developer/api/models-api/models-api-overview.html?lang=fr){target=_blank}.

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-important-attributes-report.md}}
