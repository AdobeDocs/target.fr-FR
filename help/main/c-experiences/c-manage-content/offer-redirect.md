---
keywords: offre de redirection;créer une offre de redirection;ajouter une offre HTML;Transmettre tous les paramètres d’URL dans la redirection
description: Découvrez comment créer des offres de redirection qui envoient les visiteurs vers une autre page et comment les appliquer à des activités.
title: Création d’offres de redirection
feature: Experiences and Offers
role: User
level: Intermediate
exl-id: b7b960cb-5057-455b-8fab-86dd37343a04
TQID: 'https://experienceleague.adobe.com/-kFkgCCbzb34aNAxW-Q1CqmyK9rETL0qVMQeEP9JtrY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1076'
ht-degree: 1%
---
# Création d’offres de redirection {#create-redirect-offers}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer des offres de redirection qui envoient des visiteurs vers une autre page et comment les appliquer à des activités.

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>Consultez le consultant en implémentation avant de lancer des tests qui utilisent des offres de redirection.

Une offre de redirection envoie les visiteurs vers une autre page au lieu de modifier des éléments de contenu dans une page. Il convient à la comparaison de deux pages complètement différentes, où un test A/B compare la page A à la page B. L’activité de test **[!UICONTROL A/B]** a deux expériences : l’une pointe vers la page A par défaut et l’autre utilise une offre de redirection pour envoyer le visiteur à la page B.

L’offre de redirection exécute le code JavaScript qui redirige le navigateur. Le code utilise la méthode `window.location.replace();`, de sorte que la page depuis laquelle le visiteur est redirigé n’est pas stockée dans l’historique du navigateur. Les visiteurs peuvent donc toujours utiliser le bouton Précédent du navigateur. Pour transmettre la valeur référente de la landing page, utilisez une offre HTML au lieu d&#39;une offre de redirection.

>[!NOTE]
>
>* Les offres de redirection peuvent être créées sur la page **[!UICONTROL Offres]** > **[!UICONTROL Offres de code]** ou dans le [Compositeur d’expérience d’après les formulaires](/help/main/c-experiences/form-experience-composer.md). Ils ne peuvent pas être créés ni appliqués dans le **[!UICONTROL compositeur d’expérience visuelle]** (VEC), car le contenu est injecté dans les [!DNL Target] emplacements de requête, qui ne sont probablement pas appropriés pour une requête [!DNL Target] globale.
>
>* Les offres de redirection ne peuvent pas être utilisées dans les mbox AJAX (`mboxUpdate`).
>
>* Les offres de redirection dans les activités qui utilisent [**[!UICONTROL Analytics comme source de création de rapports]**](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T) nécessitent une implémentation qui répond aux exigences minimales. D’autres informations importantes s’appliquent. Voir la FAQ sur les [offres de redirection - A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md).
>
>* Pour configurer une expérience qui redirige, voir [Rediriger vers une URL](/help/main/c-experiences/c-visual-experience-composer/redirect-offer.md#redirect-to-url).


## URL de redirection et options {#redirect-url-and-options}

L’URL et les options d’une offre de redirection définissent où les visiteurs sont envoyés et quelles informations sont transmises à la page de destination. Les deux procédures de création de cette page les utilisent.

L’URL de redirection doit être une URL absolue.

>[!NOTE]
>
>Une offre de redirection entraîne une boucle infinie si l’URL de redirection qualifie également le visiteur pour la même activité. Pour empêcher la boucle, ajoutez un paramètre de requête à l’URL de redirection (par exemple, `?redirect=true`), puis vérifiez dans l’audience de l’activité ou dans la règle de modèle que ce paramètre n’est pas présent. Le visiteur ne se qualifie pas à nouveau pour l’activité après la redirection.

Les options suivantes personnalisent une offre de redirection :

* **[!UICONTROL Inclure tous les paramètres d’URL]:** Propage tous les paramètres d’URL présents sur la page précédente vers la page redirigée.

  Par exemple, une redirection depuis une page pour hommes vers une page de catégorie chemises pour hommes peut conserver les paramètres dynamiques de l’URL, qui effectuent le suivi pour savoir si les visiteurs ont accédé au site par e-mail, bannière publicitaire, publicité de recherche ou de manière organique. Lorsque cette option est activée, l’offre de redirection sur la page `https://www.mycompany.com/mens.html?emailId=123` devient automatiquement `https://www.mycompany.com/mensShirts.html?emailId=123` lorsque seul `https://www.mycompany.com/mensShirts.html` a été saisi dans la zone d’URL.

* **[!UICONTROL Transmettre l’ID de session mbox] :** inclut automatiquement l’élément `sessionId` dans la redirection. Cette option est nécessaire pour effectuer une redirection vers un autre domaine, mais uniquement lors du test des clics depuis un e-mail ou des clics d’un domaine à un autre. `sessionId` correspond au cookie du visiteur, de sorte que ce dernier continue à faire l’objet d’un suivi et que le contenu approprié s’affiche.

  Avec la configuration des cookies propriétaires et tiers, l’ID de session de mbox n’a pas besoin d’être transmis lors du changement de domaine. L’ID persiste sur le cookie tiers ; il n’est donc pas nécessaire dans l’URL.

## Créez une offre de redirection à partir de la page [!UICONTROL Offres de code] {#create-from-code-offers}

Une offre de redirection créée sur la page **[!UICONTROL Offres de code]** envoie les visiteurs vers une page différente, par exemple pour comparer deux pages complètement différentes dans un test A/B.

1. Cliquez sur **[!UICONTROL Offres]**, puis sélectionnez l’onglet **[!UICONTROL Offres (code)]**.

1. Cliquez Sur **[!UICONTROL Créer Une Offre]** > **[!UICONTROL Offre De Redirection]**.

   ![Onglet Coder les offres de la page Offres avec le menu Créer une offre ouvert et Rediriger l’offre en surbrillance](assets/offer_redirect_1.png)

1. Saisissez un nom explicite pour l’offre.

   Un nom explicite permet aux utilisateurs de localiser rapidement l’offre dans la bibliothèque **[!UICONTROL Assets]**.

1. (Conditionnel) Pour un [[!DNL Target Premium] compte](/help/main/c-intro/intro.md#premium), sélectionnez l’[espace de travail](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#create-workspace).

1. Saisissez l’URL absolue du contenu ou de la destination vers lequel effectuer la redirection.

1. Sélectionnez les options de personnalisation de l’offre de redirection. Voir [URL de redirection et options](#redirect-url-and-options).

   ![Boîte de dialogue Créer une offre de redirection avec les champs Nom, Workspace et URL de redirection, et les boutons Inclure tous les paramètres d’URL et Transmettre l’ID de session de la mbox mis en surbrillance](assets/offer_redirect_2.png)

1. Cliquez sur **[!UICONTROL Créer]**.

## Créez une offre de redirection dans le [!UICONTROL Compositeur d’expérience d’après les formulaires] {#create-from-form-composer}

Une offre de redirection peut également être créée lorsqu’une activité est créée dans le [Compositeur d’expérience d’après les formulaires](/help/main/c-experiences/form-experience-composer.md), pour envoyer les visiteurs d’un emplacement de cette activité sur une autre page.

1. Lors de la création de l’activité, sélectionnez l’emplacement d’affichage de la section **[!UICONTROL Contenu]**.

1. Cliquez sur la liste déroulante **[!UICONTROL Contenu]**, sur l&#39;icône **[!UICONTROL Plus d&#39;actions]** ( ![Icône Plus d&#39;actions](/help/main/assets/icons/MoreSmallList.svg) ), puis sur **[!UICONTROL Modifier l&#39;offre de redirection]**.

   ![Menu Contenu d’un emplacement dans le compositeur d’expérience d’après les formulaires avec l’option Modifier l’offre de redirection mise en surbrillance](assets/offer_redirect_3.png)

1. Cliquez Sur **[!UICONTROL Créer Une Offre]** > **[!UICONTROL Offre De Redirection]**.

   ![Boîte de dialogue Modifier l’offre de redirection avec le menu Créer une offre ouvert et Offre de redirection en surbrillance](assets/offer_redirect_4.png)

1. Saisissez un nom explicite pour l’offre.

   Un nom explicite permet aux utilisateurs de localiser rapidement l’offre dans la bibliothèque **[!UICONTROL Assets]**.

1. Saisissez l’URL absolue du contenu ou de la destination vers lequel effectuer la redirection.

1. Select permet de personnaliser l’offre de redirection. Voir [URL de redirection et options](#redirect-url-and-options).

   ![Boîte de dialogue Créer une offre de redirection avec les champs Nom, Workspace et URL de redirection, et les boutons Inclure tous les paramètres d’URL et Transmettre l’ID de session de la mbox mis en surbrillance](assets/offer_redirect_2.png)

1. Cliquez sur **[!UICONTROL Créer]**.

## Utilisation des offres de redirection dans les activités {#use-redirect-offers}

Les offres de redirection sont appliquées avec le [[!UICONTROL Compositeur d’expérience d’après les formulaires]](/help/main/c-experiences/form-experience-composer.md), une interface non visuelle pour la création d’expériences et d’offres. Le compositeur est utile dans les activités de **[!UICONTROL tests A/B]**, **[!UICONTROL ciblage d’expérience]** (XT), **[!UICONTROL Automated Personalization]** (AP) et **[!UICONTROL recommandations]** lorsque le **[!UICONTROL compositeur d’expérience visuelle]** n’est pas disponible ou pratique, par exemple pour créer des expériences qui utilisent des offres de redirection. Les offres de redirection ne peuvent actuellement pas être appliquées dans le **[!UICONTROL compositeur d’expérience visuelle]** (VEC).

1. Créez ou modifiez une activité dans le **[!UICONTROL Compositeur d’expérience d’après les formulaires]**.

   Consultez [Compositeur d’expérience d’après les formulaires](/help/main/c-experiences/form-experience-composer.md) pour obtenir des instructions détaillées.

1. Spécifiez l’emplacement et ajoutez les ajustements d’audience nécessaires.

1. Cliquez sur la liste déroulante **[!UICONTROL Contenu]**, sur l&#39;icône **[!UICONTROL Plus d&#39;actions]** ( ![Icône Plus d&#39;actions](/help/main/assets/icons/MoreSmallList.svg) ), puis sur **[!UICONTROL Modifier l&#39;offre de redirection]**.

   ![Menu Contenu d’un emplacement dans le compositeur d’expérience d’après les formulaires avec l’option Modifier l’offre de redirection mise en surbrillance](assets/offer_redirect_3.png)

1. Select l&#39;offre de redirection dans la boîte de dialogue **[!UICONTROL Modifier l&#39;offre de redirection]**, puis cliquez sur **[!UICONTROL Ajouter]**.

   ![Boîte de dialogue Modifier l’offre de redirection avec une offre de redirection sélectionnée et le bouton Ajouter](assets/offer_redirect_5.png)

1. Terminez la configuration de l’activité.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-offer-redirect.md}}
