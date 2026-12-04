---
keywords: ajout utilisateur;gérer utilisateur;autorisations utilisateur
description: Découvrez comment utiliser [!DNL Adobe Admin Console] pour gérer les utilisateurs, leurs autorisations et leurs droits dans [!DNL Adobe Target Standard].
title: Gérer les utilisateurs et les utilisatrices
feature: Administration & Configuration
role: Admin
level: Beginner, Intermediate
exl-id: 535c28c7-179d-4edc-b140-880b9dfe1d59
TQID: https://experienceleague.adobe.com/DdNQ81TpmyIRuPkmy4OIOq43CXwaMtm-uH2HtPjdx10
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: cd7b6938-5837-4ee0-9790-5840997133d9
    internal-label: User management
  - id: cf6b8469-14d0-4c0e-90ee-fb54066a035e
    internal-label: Roles and permissions
  - id: faed1c89-faf7-4df1-910d-a88263e03b15
    internal-label: Target UI
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc950ec2e0a310083200c85bfbfa5a8c977b094a
workflow-type: tm+mt
source-wordcount: '1007'
ht-degree: 19%
---
# Gérer les utilisateurs et les utilisatrices {#manage-users}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment indiquer quelles instructions de gestion des utilisateurs s&#39;appliquent à l&#39;organisation et comment ajouter des utilisateurs, créer des groupes d&#39;utilisateurs et attribuer des rôles et des autorisations pour [!DNL Target Standard] dans le [!DNL Adobe Admin Console].

>[!ENDSHADEBOX]

Les utilisateurs sont ajoutés et leurs autorisations gérées dans le [!DNL Adobe Admin Console]. Les instructions dépendent de la licence de l’organisation : [!DNL Target Standard] gère les utilisateurs, tandis que [!DNL Target Premium] gère les **[!UICONTROL propriétés]** et les **[!UICONTROL autorisations]** de l’entreprise.

{{permissions-update}}

>[!NOTE]
>
>La fonctionnalité **[!UICONTROL Propriétés]** et **[!UICONTROL Autorisations]** est disponible dans le cadre de la solution [!DNL Target Premium]. Elles ne sont pas disponibles dans [!DNL Target Standard] sans une licence [!DNL Target Premium]. Pour plus d&#39;informations sur les fonctionnalités avancées de [!DNL Target] Premium, consultez [Target Premium](/help/main/c-intro/intro.md#premium).

## Quelles instructions s’appliquent {#license}

Pour savoir si l’entreprise dispose d’une licence Standard ou Premium, cliquez sur le lien **[!UICONTROL Administration]** en haut de l’interface utilisateur de [!DNL Target] :

| Licence | Onglets de l’interface utilisateur [!DNL Target] | Instructions |
|---|---|---|
| [!DNL Target Standard] | L’onglet **[!UICONTROL Utilisateurs]** apparaît (**[!UICONTROL Administration]** > **[!UICONTROL Utilisateurs]**). L’onglet **[!UICONTROL Propriétés]** n’apparaît pas (**[!UICONTROL Administration]** > **[!UICONTROL Propriétés]**). | Suivez les instructions des sections suivantes de cette page pour ajouter des utilisateurs et attribuer des autorisations dans [!DNL Adobe Admin Console]. |
| [!DNL Target Premium] | L’onglet **[!UICONTROL Propriétés]** apparaît (**[!UICONTROL Administration]** > **[!UICONTROL Propriétés]**). L’onglet **[!UICONTROL Utilisateurs]** n’apparaît pas (**[!UICONTROL Administration]** > **[!UICONTROL Utilisateurs]**). | Suivez les instructions des sections [Autorisations des utilisateurs d’entreprise](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) et [Configurer les autorisations d’entreprise](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md) pour ajouter des utilisateurs et attribuer des autorisations dans [!DNL Adobe Admin Console]. |

L’illustration suivante présente la page **[!UICONTROL Administration]** d’un compte [!DNL Target Premium] :

![Onglet Administration](/help/main/administrating-target/assets/premium.png)

## Utilisateurs dans [!DNL Target Standard] {#standard-users}

Les utilisateurs et autorisations d’un compte [!DNL Target Standard] sont gérés dans le [!DNL Adobe Admin Console]. L’interface utilisateur [!DNL Target] répertorie les utilisateurs actuels, mais les utilisateurs sont ajoutés et gérés dans Admin Console.

Pour plus d&#39;informations sur la gestion des utilisateurs et des autorisations, consultez [Gestion des produits et des profils](https://helpx.adobe.com/fr/enterprise/using/manage-products-and-profiles.html).

Lors de la prise en main de [!DNL Adobe Target], les identifiants (se terminant par Adobe.com) sont préremplis dans le compte [!DNL Adobe Experience Cloud]. Ces identifiants sont destinés aux membres des équipes [!DNL Adobe] afin qu’ils puissent vous aider à gérer le nouveau compte et à utiliser [!DNL Adobe Target]. Pour obtenir de l&#39;aide, contactez les équipes d&#39;Adobe de la manière habituelle.

Par défaut, tous les utilisateurs [!DNL Target] commencent avec des autorisations de **[!UICONTROL Observateur]**.

Les utilisateurs administrateurs sont identifiés dans la liste **[!UICONTROL Utilisateurs]**. Pour modifier un niveau d’accès, contactez l’un des utilisateurs administrateurs système.

## Afficher les informations utilisateur dans [!DNL Target] {#view-users}

L’interface utilisateur [!DNL Target] répertorie les utilisateurs actuels, y compris leurs rôles par espace de travail et adresses électroniques. Pour afficher la page **[!UICONTROL Users]**, cliquez sur **[!UICONTROL Administration]** > **[!UICONTROL Users]**.

>[!NOTE]
>
>Pour gérer les utilisateurs existants ou ajouter de nouveaux utilisateurs, utilisez le **[!UICONTROL Adobe Admin Console]**, comme expliqué dans les sections suivantes.

## Accéder à [!DNL Adobe Admin Console] {#access}

Les tâches qui gèrent les utilisateurs sont effectuées dans [!DNL Adobe Admin Console]. Pour accéder à la console :

1. Utilisez l’une des méthodes suivantes :
   * Dans [!DNL Target], cliquez sur **[!UICONTROL Administration]** > **[!UICONTROL Utilisateurs]** > **[!UICONTROL Gestion des utilisateurs]**.
   * Accédez à [https://adminconsole.adobe.com/enterprise/](https://adminconsole.adobe.com/enterprise/), puis connectez-vous avec Adobe ID si ce n’est pas déjà fait.
1. Si l&#39;accès à [!DNL Admin Console for Enterprise] existe pour plusieurs organisations, cliquez sur l&#39;avatar en haut à droite de la barre de navigation supérieure, puis sélectionnez l&#39;organisation souhaitée.

## Ajout d’utilisateurs {#add-users}

L’ensemble de la gestion d’utilisateur doit être effectué dans [!DNL Adobe Admin Console for Enterprise]. Tous les utilisateurs existants dans [!DNL Target] seront migrés de [!DNL Target] vers [!DNL Admin Console for Enterprise].

1. [Dans Admin Console](#access), cliquez sur **[!UICONTROL Utilisateurs]** > **[!UICONTROL Utilisateurs]** pour créer des utilisateurs ou modifier des utilisateurs existants.
1. Suivez les instructions de la section [Gestion des utilisateurs et des groupes dans Experience Cloud](https://helpx.adobe.com/fr/enterprise/using/users.html).

## Création de groupes d’utilisateurs {#user-groups}

Des groupes d&#39;utilisateurs, tels que les développeurs, les analystes, les spécialistes du marketing, les cadres, etc., peuvent être créés, et des privilèges peuvent ensuite être attribués à plusieurs produits et espaces de travail [!DNL Adobe]. L&#39;affectation d&#39;un nouveau membre de l&#39;équipe avec tous les privilèges appropriés sur différents produits [!DNL Adobe] peut être aussi simple que l&#39;ajout du membre de l&#39;équipe à un groupe d&#39;utilisateurs spécifique.

1. [Dans Admin Console](#access), cliquez sur **[!UICONTROL Utilisateurs]** > **[!UICONTROL Groupes d’utilisateurs]** pour créer des groupes d’utilisateurs ou modifier des groupes existants.
1. Suivez les instructions de la section [Gestion des utilisateurs et des groupes dans Experience Cloud](https://helpx.adobe.com/fr/enterprise/using/users.html).

## Spécifier les rôles et autorisations {#roles-permissions}

Seuls les administrateurs système peuvent définir des rôles utilisateur dans [!DNL Target]. Par exemple, un utilisateur approbateur **[!UICONTROL Standard]** ne peut pas changer un observateur en approbateur s&#39;il ne dispose pas des droits d&#39;administrateur [!DNL Experience Cloud].

Les administrateurs système doivent ajouter des utilisateurs au système. Ceux-ci ne sont pas automatiquement ajoutés. Ils sont invités par courrier électronique depuis [!DNL Experience Cloud] et doivent confirmer leur adresse e-mail avant que leurs comptes ne soient enregistrés.

>[!NOTE]
>
>Pour afficher les activités dans [!DNL Target], les utilisateurs doivent être directement affectés à un espace de travail avec au moins le rôle **[!UICONTROL Observateur]**. L’affectation par le biais de groupes d’utilisateurs est insuffisante. Il est généralement recommandé d’accorder aux utilisateurs l’accès à l’espace de travail par défaut.

1. [Dans Admin Console](#access), cliquez sur **[!UICONTROL Produits]**, puis sélectionnez le nom du produit souhaité.
1. Cliquez sur l’espace de travail souhaité (par exemple, Espace de travail par défaut).

   L’onglet **[!UICONTROL Utilisateurs]** affiche tous les utilisateurs dans cet espace de travail.

1. Select du rôle d’autorisations souhaité (**[!UICONTROL Approbateur]**, **[!UICONTROL Éditeur]**, **[!UICONTROL Observateur]** ou **[!UICONTROL Éditeur]**) à l’aide de la liste déroulante pour chaque utilisateur de la colonne **[!UICONTROL Rôle de produit]**.

   | Rôle | Description |
   |---|---|
   | **[!UICONTROL Approbateur]** | Peut créer, modifier et activer ou arrêter les activités. |
   | **[!UICONTROL Éditeur]** | Peut créer et modifier des activités avant qu’elles ne soient activées, mais ne peut pas approuver le lancement d’une activité. |
   | **[!UICONTROL Observateur]** | Peut visualiser des activités mais ne peut pas les créer ni les modifier. |
   | **[!UICONTROL Éditeur]** | Similaire au rôle **[!UICONTROL Observateur]** (peut afficher des activités, mais ne peut pas les créer ni les modifier). Cependant, le rôle **[!UICONTROL Éditeur]** dispose de l’autorisation supplémentaire d’activer les activités. |

Pour plus d&#39;informations, consultez [Gestion des autorisations et des rôles de produit dans Admin Console](https://helpx.adobe.com/fr/enterprise/using/manage-permissions-and-roles.html).

## Résolution des problèmes liés à la gestion des utilisateurs {#troubleshoot-user-management}

Cette section décrit un problème qui peut se produire lors de la gestion des utilisateurs dans [!DNL Target], et pourquoi.

* **Un utilisateur invité ne s&#39;affiche pas dans la liste des utilisateurs.**

  Un utilisateur qui a été invité à [!DNL Target] ne s&#39;affiche pas dans la liste **[!UICONTROL Utilisateurs]** (**[!UICONTROL Administration]** > **[!UICONTROL Utilisateurs]**) tant que l&#39;utilisateur ne s&#39;est pas connecté avec son compte [!DNL Adobe Experience Cloud], puis ne s&#39;est pas connecté à [!DNL Target Standard] ou [!DNL Target Premium].

## Vidéo de formation {#training-video}

+++ Configuration des espaces de travail Adobe Target

Les sujets suivants sont abordés :

* Accès à Adobe Admin Console depuis l’interface Adobe Target (trois manières)
* Configuration d’un espace de travail dans le Adobe Admin Console :
  * Ajout d’utilisateurs à des espaces de travail
  * Ajout de propriétés à des espaces de travail
* Utilisation des espaces de travail par défaut

L’interface utilisateur du menu [!DNL Target] **[!UICONTROL Administration]** (anciennement **[!UICONTROL Configuration]**) a été repensée afin d’améliorer les performances, de réduire le temps de maintenance requis lors de la publication de nouvelles fonctionnalités et d’améliorer l’expérience utilisateur sur l’ensemble du produit. Les informations de la vidéo suivante sont généralement correctes, mais les options peuvent se trouver à des emplacements légèrement différents. Des vidéos mises à jour seront bientôt publiées.

>[!VIDEO](https://video.tv.adobe.com/v/3421731?captions=fre_fr)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-c-user-management-user-management.md}}
