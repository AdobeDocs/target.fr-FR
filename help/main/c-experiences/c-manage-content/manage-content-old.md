---
keywords: contenu;ressources;gestion du contenu;offres;gérer les ressources;accès au mode de sélection;mode de sélection
description: Découvrez comment gérer les offres de code et d’images à l’aide de la bibliothèque des offres dans Adobe Target.
title: Comment gérer les offres de code et d’image ?
feature: Experiences and Offers
role: User
level: Beginner
exl-id: d8c24656-64d6-4a4b-a5f2-bcde57180007
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
source-git-commit: 227570cabfbc788a00fff746867b0ddb01569605
workflow-type: tm+mt
source-wordcount: '471'
ht-degree: 16%
---
# Offres

Utilisez la bibliothèque [!UICONTROL Offres] dans [!DNL Adobe Target] pour gérer votre offre de code et le contenu de votre offre d’image.

1. Pour ouvrir la bibliothèque, cliquez sur **[!UICONTROL Offres]**.

   La bibliothèque contient les offres qui ont été configurées par l’intermédiaire de [!DNL Target Standard/Premium], [!DNL Target Classic], [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] (AMS) et les API. Les offres créées dans [!DNL Target Standard/Premium] ou d’autres solutions sont modifiables dans [!DNL Target Classic].

   La page [!UICONTROL Offres] comporte deux onglets sur le côté droit : [!UICONTROL Offres de code] et [!UICONTROL Offres d’image] qui vous permettent d’afficher les offres par type.

   ![Page Offres affichant les onglets Offres de code et Offres d&#39;image](/help/main/c-experiences/c-manage-content/assets/offers-page.png)

1. (Facultatif) Cliquez sur la liste déroulante **[!UICONTROL Type]** pour filtrer les offres par type (offre HTML, [Fragments d’expérience](/help/main/c-experiences/c-manage-content/aem-experience-fragments.md), [Offre de redirection](/help/main/c-experiences/c-manage-content/offer-redirect.md), [Offre distante](/help/main/c-experiences/c-manage-content/about-remote-offers.md), [Offres JSON](/help/main/c-experiences/c-manage-content/create-json-offer.md) et [Dossiers](/help/main/c-experiences/c-manage-content/create-content-folder.md)).

   ![image offer_filter](assets/offers_filter.png)

1. (Facultatif) Cliquez sur la liste déroulante **[!UICONTROL Source]** pour filtrer les offres par source (Adobe Target, Adobe Target Classic et Adobe Experience Manager).

1. (Facultatif) Effectuez des tâches supplémentaires en pointant sur l’offre ou le dossier souhaité dans l’onglet [!UICONTROL Offres de code], puis en cliquant sur l’icône souhaitée.

   ![Options d’offres de code](assets/offer-picker-large.png)

   Les options incluent :

   * Afficher (pour plus d&#39;informations, voir [Affichage des définitions d&#39;offre](#section_6B059DD121434E6292CAB393507D010E) ci-dessous.)
   * Modifier
   * Copier
   * Déplacer (par exemple, pour déplacer un ou plusieurs éléments dans un dossier, cliquez sur l&#39;icône **[!UICONTROL Déplacer]** pour l&#39;élément souhaité, cliquez sur le dossier souhaité, puis cliquez sur **[!UICONTROL Déposer]**.)
   * Supprimer

   Selon vos autorisations, il se peut que vous ne voyiez pas d’icônes pour toutes les options. Par exemple, un utilisateur disposant des autorisations [!UICONTROL Observateur] ne dispose pas des droits d’utilisation de l’option [!UICONTROL Copier].

   Pour plus d’informations sur les tâches que vous pouvez effectuer sur les offres et les dossiers, consultez [Utilisation du contenu de la bibliothèque de ressources](/help/main/c-experiences/c-manage-content/assets-working.md).

1. (Facultatif) Effectuez des tâches supplémentaires en pointant sur l’offre d’image ou le dossier de votre choix sur l’onglet [!UICONTROL Offres d’image], puis en cliquant sur l’icône de votre choix.

   ![Options d’offres d’image](/help/main/c-experiences/c-manage-content/assets/image-offers-icons.png)

   Les options incluent :

   * Sélectionner
   * Télécharger
   * Afficher les propriétés
   * Modifier
   * Annoter
   * Copier

   Pour plus d’informations sur les tâches que vous pouvez effectuer sur les offres et les dossiers, consultez [Utilisation du contenu de la bibliothèque de ressources](/help/main/c-experiences/c-manage-content/assets-working.md).

   >[!NOTE]
   >
   >Les offres d’image ne font pas partie du modèle [Autorisations des utilisateurs d’entreprise](/help/main/administrating-target/c-user-management/property-channel/property-channel.md).


## Affichage des définitions d&#39;offre {#section_6B059DD121434E6292CAB393507D010E}

Vous pouvez afficher les détails de la définition de l’offre sur une carte pop-up dans la bibliothèque [!UICONTROL Offres] sans ouvrir l’offre.

Par exemple, la carte de définition d’offre ci-dessous pour une offre HTML est accessible en cliquant sur l’icône d’information :

![image offer-card-html](assets/offer-card-html-new.png)

Les informations suivantes sont disponibles :

* Nom
* ID d’offre
* Type
* Dernière modification

Cliquez sur le lien [!UICONTROL Afficher tous les détails] pour afficher le contenu de l&#39;offre et les activités qui font référence à une offre codée. Vous pouvez ainsi éviter toute répercussion sur les autres activités lorsque vous modifiez les offres. Les informations incluent les [!UICONTROL activités actives] et les [!UICONTROL activités inactives].

Les informations disponibles sur chaque carte varient en fonction du type d’offre : offre HTML, [fragments d’expérience](/help/main/c-experiences/c-manage-content/aem-experience-fragments.md), [offre de redirection](/help/main/c-experiences/c-manage-content/offer-redirect.md), [offre distante](/help/main/c-experiences/c-manage-content/about-remote-offers.md) ou [offres JSON](/help/main/c-experiences/c-manage-content/create-json-offer.md).

La fonctionnalité Détails de l’offre ne s’applique pas aux offres d’image.

<!--

## Training video: The Content Repository ![Overview badge](/help/main/assets/overview.png)

This video includes information about managing offers.

* Connection between the [Experience Cloud Asset Library](https://experienceleague.adobe.com/docs/core-services/interface/assets/creative-cloud.html) and the Target Content Library 
* Custom HTML Offers 
* Custom HTML Offer in the [!UICONTROL Visual Experience Composer]

>[!VIDEO](https://video.tv.adobe.com/v/3507954?captions=fre_fr)

-->
