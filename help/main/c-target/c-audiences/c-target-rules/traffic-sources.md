---
keywords: ciblage;sources de trafic;cibler des sources de trafic;cibler un moteur de recherche;moteur de recherche;page de destination;cibler une page de destination;page de destination de référence
description: Découvrez comment créer des audiences dans Adobe [!DNL Target] pour cibler les visiteurs en fonction du moteur de recherche ou de la page de destination qui les renvoie à votre site.
title: Puis-je cibler les visiteurs et visiteuses en fonction du moteur de recherche ou du site de référence ?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 61902d29-36ea-4d9a-8650-f6f6690a545b
TQID: https://experienceleague.adobe.com/rRGb2gG1f43Y3lapuZlQMdVYx7cc-fe1IMCjLS2km5I
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: b432211b33d700e8a06c8433734f465fd80481e2
workflow-type: tm+mt
source-wordcount: '268'
ht-degree: 51%
---
# Sources de trafic

Créez des audiences dans [!DNL Adobe Target] pour cibler les visiteurs en fonction du moteur de recherche ou de la page de destination qui les renvoie à votre site.

Par exemple, vous pouvez cibler en fonction du navigateur, du moteur de recherche ou de la page de destination référente du visiteur. La page de destination de référence est la page sur laquelle le visiteur a cliqué pour atteindre le site actif pendant cette session. (Par exemple, si le visiteur clique sur une publicité dans Google et que cela le mène à la page d’accueil de `adobe.com`, la page de destination de référence est `google.com`.)

Vous pouvez combiner plusieurs sources de trafic pour créer une règle de ciblage complexe.

1. Dans l’interface [!DNL Target], cliquez sur **[!UICONTROL Audiences]** > **[!UICONTROL Créer une audience]**.
1. &#x200B;
   1. Nommez l’audience et ajoutez une description facultative.
1. Faites glisser **[!UICONTROL Sources de trafic]** dans le volet du créateur d’audiences.

   ![image target_traffic_source](assets/target_traffic_source.png)

1. Cliquez sur **[!UICONTROL Sélectionner]**, puis sélectionnez l’une des options suivantes :

   * **[!UICONTROL De Baidu]**
   * **[!UICONTROL De Bing]**
   * **[!UICONTROL À Partir De Google]**
   * **[!UICONTROL De Yahoo]**
   * **[!UICONTROL Page De Destination De Référence : URL]**
   * **[!UICONTROL Page De Destination De Référence : Domaine]**
   * **[!UICONTROL Page De Destination De Référence : Requête]**

   Selon votre sélection, vous devrez peut-être fournir des informations supplémentaires (évaluateur et/ou valeurs).

1. (Facultatif) Configurez des règles supplémentaires pour l’audience.
1. Cliquez sur **[!UICONTROL Done]** (Terminé).

Vous pouvez cibler des utilisateurs qui sont référencés sur votre site par un moteur de recherche spécifique ou depuis une page de destination spécifique.

## Vidéo de formation : création d’audiences ![Badge d’aperçu](/help/main/assets/overview.png)

Cette vidéo fournit des informations sur l’utilisation des catégories d’audiences.

* Créer des audiences
* Définir des catégories d’audiences

>[!VIDEO](https://video.tv.adobe.com/v/3507772?captions=fre_fr)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-traffic-sources.md}}
