---
keywords: ciblage;sources de trafic;cibler des sources de trafic;cibler un moteur de recherche;moteur de recherche;page de destination;cibler une page de destination;page de destination de référence
description: Découvrez comment créer des audiences dans Adobe Target qui ciblent les visiteurs et visiteuses en fonction du moteur de recherche ou de la page de destination qui les renvoie au site.
title: Sources de trafic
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
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '261'
ht-degree: 12%
---
# Sources de trafic {#traffic-sources}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer des audiences qui ciblent les visiteurs en fonction du moteur de recherche ou de la page de destination qui les renvoie au site.

>[!ENDSHADEBOX]

La catégorie [!UICONTROL Sources de trafic] du créateur d’audiences dans [!DNL Adobe Target] cible les visiteurs en fonction du moteur de recherche ou de la page de destination de référence qui les dirige vers le site. La page de destination de référence est la page à partir de laquelle le visiteur a cliqué pour accéder au site actuel au cours de cette session. Par exemple, si le visiteur a cliqué sur une annonce sur Google et qu’elle mène à la page d’accueil `adobe.com`, la page de destination de référence est `google.com`.

Plusieurs sources de trafic peuvent être combinées pour créer une règle de ciblage complexe.

1. Dans l’interface [!DNL Target], cliquez sur **[!UICONTROL Audiences]** > **[!UICONTROL Créer une audience]**.
1. Nommez l’audience et ajoutez une description facultative.
1. Faites glisser **[!UICONTROL Sources de trafic]** dans le volet du créateur d’audiences.

   ![Catégorie de sources de trafic dans le créateur d’audiences](assets/target_traffic_source.png)

1. Cliquez sur **[!UICONTROL Select]**, puis sélectionnez l&#39;une des options suivantes :

   * **[!UICONTROL De Baidu]**
   * **[!UICONTROL De Bing]**
   * **[!UICONTROL À Partir De Google]**
   * **[!UICONTROL De Yahoo]**
   * **[!UICONTROL Page De Destination De Référence : URL]**
   * **[!UICONTROL Page De Destination De Référence : Domaine]**
   * **[!UICONTROL Page De Destination De Référence : Requête]**

   Selon la sélection, des informations supplémentaires (évaluateur et valeurs) peuvent être nécessaires.

   ![Catégorie de sources de trafic dans le créateur d’audiences](assets/target_traffic_source_2.png)

1. (Facultatif) Configurez des règles supplémentaires pour l’audience.
1. Cliquez sur **[!UICONTROL Done]** (Terminé).

## Vidéo de formation {#training-video}

+++ Création d’audiences

Cette vidéo contient des informations sur l’utilisation des catégories d’audience :

* Créer des audiences
* Définir des catégories d’audiences

>[!VIDEO](https://video.tv.adobe.com/v/3507772?captions=fre_fr)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-traffic-sources.md}}
