---
keywords: profil du visiteur, profil du visiteur target
description: Découvrez comment créer des audiences dans [!DNL Adobe Target] pour cibler les visiteurs qui respectent des paramètres de profil spécifiques tels que les nouveaux visiteurs ou les visiteurs récurrents, l’affinité catégorielle, etc.
title: Profil du visiteur
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: aca45b80-660d-4b8e-a0d7-84627b8fd77b
TQID: https://experienceleague.adobe.com/lGNJLzHHa7aBUY3ZzJUU-9I8aPNsZgye1zmnN2mGHc4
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
source-wordcount: '285'
ht-degree: 16%
---
# Profil du visiteur {#visitor-profile}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer des audiences qui ciblent les visiteurs qui respectent des paramètres de profil spécifiques.

>[!ENDSHADEBOX]

La catégorie [!UICONTROL Profil du visiteur] du créateur d’audience dans [!DNL Adobe Target] cible les visiteurs qui répondent à des paramètres de profil spécifiques, tels que les visiteurs nouveaux ou récurrents, l’affinité catégorielle, etc. Les paramètres de profil du visiteur sont transmis via la mbox (profil).

1. Dans l’interface [!DNL Target], cliquez sur **[!UICONTROL Audiences]** > **[!UICONTROL Créer une audience]**.

1. Nommez l’audience et ajoutez une description facultative.

1. Faites glisser **[!UICONTROL Profil du visiteur]** dans le volet du créateur d’audiences.

   ![Catégorie de profil du visiteur dans le créateur d’audiences](assets/target_visitor_profile.png)

1. Cliquez sur **[!UICONTROL Select]**, puis sélectionnez l&#39;une des options suivantes. Les nouveaux visiteurs et les visiteurs récurrents peuvent être ciblés, ou tous les utilisateurs peuvent être inclus.

   * **[!UICONTROL Nouveau visiteur]**
   * **[!UICONTROL Visiteur récurrent]**
   * **[!UICONTROL Dans D&#39;Autres Tests]**
   * **[!UICONTROL Pas Dans Les Autres Tests]**
   * **[!UICONTROL Première page de la session]**
   * **[!UICONTROL Pas la première page de la session]**
   * **[!UICONTROL Affinité catégorielle]**

   Un profil du visiteur est créé en local dans la mémoire périphérique pour chaque appel mbox comportant de nouvelles données `mboxPC`. Après 30 minutes d&#39;inactivité, le profil est enregistré dans la base de données [!DNL Target] et est accessible à partir d&#39;autres périphéries.

   Lorsqu’un visiteur du site se connecte en milieu de session et obtient un `3rdpartyId`, tous les attributs de profil précédemment chargés liés à `3rdPartyId` sont immédiatement disponibles.

   Les paramètres de profil personnalisés et les paramètres `user.` peuvent également être ciblés. Sélectionnez le paramètre à utiliser pour cibler l’activité. Si le paramètre souhaité ne s’affiche pas, il n’a pas été déclenché par une mbox.

   ![Catégorie de profil du visiteur dans le créateur d’audiences](assets/target_visitor_profile_2.png)

1. (Facultatif) Configurez des règles supplémentaires pour l’audience.
1. Cliquez sur **[!UICONTROL Done]** (Terminé).

## Vidéo de formation {#training-video}

+++ Création d’audiences

Cette vidéo contient des informations sur l’utilisation des catégories d’audience :

* Créer des audiences
* Définir des catégories d’audiences

>[!VIDEO](https://video.tv.adobe.com/v/3507772?captions=fre_fr)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-visitor-profile.md}}
