---
keywords: compositeur d’expérience d’après les formulaires, compositeur basé sur les formulaires, ajustements
description: Découvrez comment utiliser le compositeur d’expérience d’après les formulaires [!DNL Target] Adobe pour la création d’expériences non visuelles. Utilisez ce compositeur lorsque le compositeur d’expérience visuelle n’est pas disponible ou n’est pas pratique à utiliser.
title: Comment utiliser le compositeur d’expérience d’après les formulaires ?
feature: Form-based Experience Composer
role: User
level: Intermediate
exl-id: d06a271b-f058-4c83-af75-da2a29774967
TQID: 'https://experienceleague.adobe.com/X67IwQIWaOUNZECFjyXCAFsxEr3-FunVIhlRugKsWm8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c3941678-bb9e-4bea-bdba-ce89c7d01eba
    internal-label: Activity tools
subfeature_v2:
  - id: b39680ca-97f2-4fca-8fdd-bea7ed8010de
    internal-label: Form based Experience Composer
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '891'
ht-degree: 4%
---
# Compositeur d’expérience d’après les formulaires {#form-experience-composer}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer des expériences et des offres pour une activité avec le [!DNL Adobe Target] **[!UICONTROL compositeur d’expérience d’après les formulaires]**.

>[!ENDSHADEBOX]

Le **[!UICONTROL compositeur d’expérience d’après les formulaires]** est une interface non visuelle permettant de créer les expériences et les offres d’une activité. Utilisez-le pour les activités de **[!UICONTROL test A/B]**, **[!UICONTROL ciblage d’expérience]**, **[!UICONTROL Automated Personalization]** et **[!UICONTROL Recommendations]** lorsque le **[!UICONTROL compositeur d’expérience visuelle]** (VEC) n’est pas disponible ou n’est pas pratique, par exemple pour diffuser des expériences et des offres dans des e-mails, des kiosques et des assistants vocaux.

Une activité **[!UICONTROL Recommendations]** ne contient aucune expérience. Sélectionnez plutôt les critères et la conception. Lorsque plusieurs critères ou conceptions sont sélectionnés, [!DNL Target] génère automatiquement les expériences.

## Ouvrez le compositeur

Démarrez à partir de la boîte de dialogue de création d’activité pour ouvrir le **[!UICONTROL Compositeur d’expérience d’après les formulaires]**.

1. Cliquez sur **[!UICONTROL Créer une activité]**, puis sélectionnez le type d’activité : **[!UICONTROL Test A/B]**, **[!UICONTROL Ciblage d’expérience]**, **[!UICONTROL Automated Personalization]** ou **[!UICONTROL Recommandations]**.

1. Dans la boîte de dialogue **[!UICONTROL Créer une activité]**, sélectionnez **[!UICONTROL Formulaire]**.

   ![](assets/form_1.png)

1. (Conditionnel) Pour les clients [!DNL Target Premium], sélectionnez un [espace de travail](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) dans la liste déroulante **[!UICONTROL Choisir Workspace]**.

   L’option **[!UICONTROL Choisir Workspace]** est une fonctionnalité [[!DNL Target Premium]](/help/main/c-intro/intro.md#premium) et peut ne pas s’afficher avec une licence [!DNL Target Standard].

1. Sélectionnez une propriété.

1. Cliquez sur **[!UICONTROL Créer]**.

   Le compositeur s’ouvre. L’écran diffère pour une activité **[!UICONTROL Recommendations]**, car ce type d’activité ne comporte aucune expérience.

## Configurer l’activité

Chaque activité a besoin d’un nom, d’au moins un emplacement et des audiences qui y sont qualifiées.

1. Cliquez sur l’icône **[!UICONTROL Renommer]** ( ![Renommer l’icône](/help/main/assets/icons/MoreSmallListVert.svg) ), cliquez sur **[!UICONTROL Renommer]**, saisissez un nom pour l’activité, puis cliquez sur **[!UICONTROL Enregistrer]**.

   {{activity-name-rules}}

1. Dans la liste déroulante **[!UICONTROL Sélectionner l’emplacement]**, sélectionnez un emplacement dans la liste des emplacements disponibles.

   Il est également possible de saisir un emplacement non répertorié, par exemple lorsque la mbox n’a pas encore été créée ou consultée sur une page. Saisissez le nom de l’emplacement avec précaution : si l’orthographe ou la casse diffère de l’appel de mbox, l’activité ne sera pas diffusée. Un emplacement saisi manuellement est enregistré dans la liste des emplacements de cette activité, afin qu’il puisse être sélectionné à nouveau dans la liste déroulante **[!UICONTROL Sélectionner l’emplacement]**.

   >[!NOTE]
   >
   >Un emplacement saisi manuellement n’est enregistré que dans le contexte de l’activité. Il est créé lorsqu’un appel de diffusion de contenu est effectué. Ensuite, il est disponible dans d’autres activités, dans les audiences et dans d’autres listes déroulantes d’emplacements.

   ![](assets/form_2.png)

1. Cliquez sur **[!UICONTROL Ajouter des ajustements d’audience]**, sélectionnez une ou plusieurs [audiences](/help/main/c-target/target.md#concept_A782F8481A5041EBA75103CB26376522), puis cliquez sur **[!UICONTROL Terminé]**.

   Dans le **[!UICONTROL compositeur d’expérience d’après les formulaires]**, les fonctionnalités complètes de l’audience ont remplacé les perfectionnements. Les perfectionnements des activités existantes ont été migrés vers des [audiences d’activité uniquement](/help/main/c-target/creating-activity-only-audience.md#concept_A6BADCF530ED4AE1852E677FEBE68483).

## Ajouter du contenu à un emplacement {#add-content}

Dans le menu avancé ( ![Icône de menu avancé](/help/main/assets/icons/MoreSmallList.svg) ) de la section **[!UICONTROL Contenu]**, sélectionnez le type de contenu à diffuser à l’emplacement, puis spécifiez ce contenu. Les options disponibles dépendent du type d’activité.

![](assets/form_3.png)

### Sélectionner le contenu existant

Utilisez ces options pour diffuser du contenu existant dans [!DNL Target].

* **[!UICONTROL Modifier l’offre HTML]** : sélectionnez une offre HTML existante.
* **[!UICONTROL Modifier l’offre JSON]** : sélectionnez une offre JSON existante.
* **[!UICONTROL Offre Modifier l&#39;image]** : sélectionnez une image enregistrée dans la bibliothèque de contenu [!DNL Target]. Pour ajouter un lien vers l’image (clic publicitaire, destination, page de destination, etc.) :

  1. Cliquez sur **[!UICONTROL Modifier l’offre d’image]**.
  1. Sélectionnez l’image, puis cliquez sur **[!UICONTROL Modifier les liens]**.
  1. Saisissez l&#39;URL ou sélectionnez la page du site, puis cliquez sur **[!UICONTROL Mettre à jour]**.

* **[!UICONTROL Modifier le fragment d’expérience]** : sélectionnez un fragment d’expérience. Voir [Fragments D’Expérience](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md).
* **[!UICONTROL Modifier le fragment de contenu]** : sélectionnez un fragment de contenu. Voir [Fragments De Contenu](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md).
* **[!UICONTROL Modifier l&#39;offre de redirection]** : sélectionnez une offre de redirection existante. Voir [Création d’offres de redirection](/help/main/c-experiences/c-manage-content/offer-redirect.md).
* **[!UICONTROL Modifier l&#39;offre distante]** : sélectionnez une offre distante existante. Voir [Création d’offres distantes](/help/main/c-experiences/c-manage-content/about-remote-offers.md).

### Créer du contenu

Utilisez ces options pour créer une offre de code pour l’emplacement.

**Création d’une offre HTML :**

1. Dans le menu avancé ( ![Icône de menu avancé](/help/main/assets/icons/MoreSmallList.svg) ) de la section **[!UICONTROL Contenu]**, cliquez sur **[!UICONTROL Créer une offre HTML]**.
1. Saisissez un nom d&#39;offre.
1. Saisissez ou collez le code HTML dans la zone **[!UICONTROL Code]**.
1. Cliquez sur **[!UICONTROL Enregistrer]**.

**Créer une offre JSON :**

1. Dans le menu avancé ( ![Icône de menu avancé](/help/main/assets/icons/MoreSmallList.svg) ) de la section **[!UICONTROL Contenu]**, cliquez sur **[!UICONTROL Créer une offre JSON]**.

1. Saisissez un nom d&#39;offre.

1. Saisissez ou collez le code JSON dans la zone **[!UICONTROL Code]**.

1. Cliquez sur **[!UICONTROL Enregistrer]**.

### Ajouter une recommandation ou une décision d’offre

* **[!UICONTROL Ajouter une recommandation]** : disponible pour les activités **[!UICONTROL Recommendations]**. Sélectionnez le type de page, puis suivez les étapes de l’interface . La carte des critères sélectionnés comprend également un lien direct pour modifier ces critères. Voir [Créer une activité Recommendations](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md#create-recs-activity).
* **[!UICONTROL Ajouter une décision d’offre]** : disponible sur la page **[!UICONTROL Ciblage]** du workflow guidé en trois étapes, pour les activités **[!UICONTROL Test A/B]** et **[!UICONTROL Ciblage d’expérience]** (XT) manuelles uniquement. Ajoute une offre créée dans [!DNL Adobe Journey Optimizer] à l&#39;activité, pour offrir la meilleure offre dynamique et la meilleure expérience avec Offer Decisioning. Voir [Utilisation des décisions d’offre](/help/main/c-integrating-target-with-mac/ajo/offer-decision.md).

## Terminer l’activité

Une fois le contenu défini, ajoutez d’autres emplacements si nécessaire et poursuivez le workflow de l’activité.

1. (Facultatif, pour les activités **[!UICONTROL Test A/B]**, **[!UICONTROL Automated Personalization]** et **[!UICONTROL Ciblage d’expérience]**) Pour diffuser du contenu à des emplacements supplémentaires, cliquez sur **[!UICONTROL Ajouter un emplacement]**, puis configurez l’emplacement et le contenu.

1. Cliquez sur **[!UICONTROL Suivant]**, puis effectuez les étapes restantes pour le type d’activité :

   * [Création d’un test A/B](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)
   * [Création d’une activité de ciblage d’expérience](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md#create-xt-activity)
   * [Création d’une activité de recommandations](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md#create-recs-activity)

## Vidéo de formation : compositeur basé sur les formulaires ![Badge du tutoriel](/help/main/assets/tutorial.png)

Cette vidéo présente les sujets suivants :

* Créez une activité avec le **[!UICONTROL Compositeur d’expérience d’après les formulaires]**.
* Découvrez quand utiliser le **[!UICONTROL compositeur d’expérience d’après les formulaires]** au lieu du **[!UICONTROL compositeur d’expérience visuelle]**.
* Utilisez des améliorations pour cibler un emplacement.

>[!VIDEO](https://video.tv.adobe.com/v/3507882?captions=fre_fr)

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-form-experience-composer.md}}
