---
keywords: intégration;rôles; autorisations utilisateur;admin console
description: Découvrez comment accorder aux intégrations Adobe I/O existantes l’accès à tous les espaces de travail avec le rôle souhaité dans Adobe Target.
title: Octroi aux espaces de travail de l’accès aux intégrations Adobe I/O et affectation de rôles
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="Voir ce qui est inclus dans Target Premium."
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 62f6399f-c590-470c-ac3b-e0c84db63112
TQID: 'https://experienceleague.adobe.com/8WUCeb4ztjDdWUEtawLYeC-4FDgn1SiGarmS1hqGNgI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '397'
ht-degree: 16%
---
# Octroi aux espaces de travail de l’accès aux intégrations Adobe I/O et affectation de rôles {#grant-io-access}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment accorder aux intégrations Adobe I/O existantes l’accès aux espaces de travail d’une organisation et comment leur attribuer un rôle dans [!DNL Target Premium].

>[!ENDSHADEBOX]

**[!UICONTROL Les autorisations d’entreprise]** permettent aux clients [!DNL Target] d’utiliser une seule organisation, mais de la diviser en espaces de travail pour leurs différentes équipes ou workflows. La fonctionnalité facilite la mise à l’échelle efficace des programmes d’optimisation entre les équipes.

>[!NOTE]
>
>La fonctionnalité Propriétés et autorisations est disponible dans le cadre de la solution [Target Premium](/help/main/c-intro/intro.md#premium). Elle n’est pas disponible dans [!DNL Target Standard] sans une licence [!DNL Target Premium].

## Action nécessaire {#action-needed}

Les clients qui utilisent actuellement des API pour les opérations CRUD sur les ressources (activités, audiences, offres et rapports) dans tous les espaces de travail doivent accorder à leur intégration Adobe I/O existante l’accès à tous les espaces de travail avec le rôle souhaité, en fonction du cas d’utilisation. Pour ce faire, sélectionnez chaque [!DNL Target] **[!UICONTROL profil de produit]** dans le [!DNL Adobe Admin Console] et ajoutez les intégrations dans l’onglet **[!UICONTROL Intégration]**. Avant la version de septembre, toutes les intégrations fonctionnaient avec un accès de **[!UICONTROL approbateur]**, quel que soit le choix effectué dans la liste déroulante **[!UICONTROL Rôle de produit]**. Le rôle souhaité peut maintenant être choisi.

>[!NOTE]
>
>Si cette action n’est pas effectuée, après la version [!DNL Target] de septembre 2019, les contrôles d’accès s’activent et l’accès est limité à l’espace de travail par défaut, si l’organisation est actuellement configurée de cette manière. La configuration préalable des intégrations n’entraîne aucune réaction indésirable. Plus vite ce changement sera effectué, mieux ce sera. En fonction du nombre d’espaces de travail dans l’organisation, ce processus ne prend que quelques clics pour ajouter une intégration existante aux espaces de travail avec le rôle souhaité.

## Accorder l’accès et affecter des rôles {#grant-access}

1. Ouvrez le **[Adobe Admin Console](https://adminconsole.adobe.com)**.

1. Cliquez sur l&#39;onglet **[!UICONTROL Produits]**, puis sélectionnez le nom du produit souhaité.

   ![Sélection du produit dans Adobe Admin Console](/help/main/administrating-target/c-user-management/property-channel/assets/io-choose-product.png)

1. Sélectionnez l’espace de travail souhaité (profil produit).

   ![Sélection du profil produit](/help/main/administrating-target/c-user-management/property-channel/assets/io-select-product-profile.png)

1. Cliquez sur l’onglet **[!UICONTROL Intégrations]**.

1. (Conditionnel) Pour ajouter une nouvelle intégration, cliquez sur **[!UICONTROL Ajouter une intégration]**, sélectionnez l’intégration souhaitée, puis cliquez sur **[!UICONTROL Enregistrer]**.

1. Dans la liste déroulante **[!UICONTROL Rôle de produit]**, sélectionnez le rôle souhaité pour cet espace de travail. Pour la description de chaque rôle, voir [Termes et définitions](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms).

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-configure-adobe-io-integration.md}}
