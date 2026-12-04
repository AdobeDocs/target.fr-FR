---
keywords: ajouter un utilisateur;projet;groupe d’utilisateurs;propriétés;espace de travail;gérer la propriété;propriété;at_property;rôles;autorisations
description: Découvrez comment ajouter des utilisateurs à Adobe Target, créer des espaces de travail, des groupes d’utilisateurs et des propriétés, mettre à jour l’implémentation et spécifier des rôles et des autorisations.
title: Configuration des autorisations d’Enterprise
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=fr#premium newtab=true" tooltip="Voir ce qui est inclus dans Target Premium."
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 6494fc86-d2d3-4382-9d2e-63be435ba935
TQID: https://experienceleague.adobe.com/hMnPeT5NMMeNPLRdTtgcikwXWxcEjuMtycy1RNBi0Q4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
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
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1396'
ht-degree: 20%
---
# Configuration des autorisations d’Enterprise {#configure-enterprise-permissions}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment ajouter des utilisateurs, créer des espaces de travail, des groupes d&#39;utilisateurs et des propriétés, mettre à jour l&#39;implémentation avec le paramètre `at_property` et spécifier les rôles et autorisations pour [!DNL Target Premium].

>[!ENDSHADEBOX]

La création de propriétés et l’attribution de rôles utilisateur et d’autorisations implique des tâches dans l’interface utilisateur [!DNL Adobe Admin Console for Enterprise] et [!DNL Target]. Le tableau suivant répertorie ces tâches dans l’ordre dans lequel elles sont effectuées. Les sections suivantes décrivent chaque tâche.

>[!NOTE]
>
>La fonctionnalité Propriétés et autorisations est disponible dans le cadre de la solution [Target Premium](/help/main/c-intro/intro.md#premium). Elle n’est pas disponible dans [!DNL Target Standard] sans une licence [!DNL Target Premium].

| Tâche | Effectué en |
|---|---|
| [Étape 1 : ajouter des utilisateurs (facultatif)](#add-users) | [!DNL Adobe Admin Console for Enterprise] |
| [Étape 2 : créer un espace de travail (profil de produit)](#create-workspace) | [!DNL Adobe Admin Console for Enterprise] |
| [Étape 3 : créer des groupes d&#39;utilisateurs (facultatif)](#create-user-groups) | [!DNL Adobe Admin Console for Enterprise] |
| [Étape 4 : créer des propriétés](#create-properties) | Interface utilisateur [!DNL Target] |
| [Étape 5 : mettre à jour l’implémentation pour inclure le paramètre `at_property`](#update-implementation) | Interface utilisateur [!DNL Target], fonctions at.js ou balises dans [!DNL Adobe Experience Platform] |
| [Étape 6 : spécifier les rôles et autorisations](#specify-roles) | [!DNL Adobe Admin Console for Enterprise] |

## Accès à Admin Console {#access-console}

Les tâches effectuées dans le [!DNL Adobe Admin Console for Enterprise] nécessitent l&#39;accès à la console :

1. Utilisez l’une des méthodes suivantes :
   * Dans [!DNL Adobe Target], cliquez sur **[!UICONTROL Administration]** > **[!UICONTROL Propriétés]** > **[!UICONTROL Attribuer des propriétés aux espaces de travail]**.
   * Accédez à [https://adminconsole.adobe.com/enterprise](https://adminconsole.adobe.com/enterprise/), puis connectez-vous avec Adobe ID si ce n’est pas déjà fait.
1. Si l&#39;accès à [!DNL Admin Console for Enterprise] existe pour plusieurs organisations, cliquez sur l&#39;avatar en haut à droite de la barre de navigation supérieure, puis sélectionnez l&#39;organisation souhaitée.

## Étape 1 : ajouter des utilisateurs (facultatif) {#add-users}

Lorsque la nouvelle fonctionnalité **[!UICONTROL Properties]** est utilisée, toute la gestion des utilisateurs doit être effectuée dans [!DNL Adobe Admin Console for Enterprise]. Tous les utilisateurs existants dans [!DNL Target] seront migrés de [!DNL Target] vers [!DNL Admin Console for Enterprise].

1. [Dans Admin Console](#access-console), cliquez sur l’onglet **[!UICONTROL Utilisateurs]** en haut de la page > **[!UICONTROL Ajouter des utilisateurs]** pour créer des utilisateurs ou modifier des utilisateurs existants.
1. Suivez les instructions de la section [Gestion des utilisateurs et des groupes dans Experience Cloud](https://helpx.adobe.com/fr/enterprise/using/users.html).

## Étape 2 : créer un espace de travail (profil de produit) {#create-workspace}

Un espace de travail (profil de produit) permet à une organisation d’affecter un ensemble spécifique d’utilisateurs à un ensemble spécifique de propriétés. Un espace de travail peut être comparé à une suite de rapports dans [!DNL Analytics].

Les organisations peuvent commencer à tirer parti de la fonctionnalité Autorisations d’Enterprise en créant de nouveaux espaces de travail dans [!DNL Admin Console], en attribuant des propriétés [!DNL Target] à ces espaces de travail et en déplaçant les utilisateurs de la configuration « Workspace par défaut » vers ces nouveaux espaces de travail à accès limité. Les clients peuvent utiliser ces espaces de travail pour séparer l’accès des différentes équipes par région, par unité opérationnelle, par section de site ou par toute autre méthode de leur choix. Les utilisateurs peuvent appartenir à plusieurs espaces de travail et différents rôles peuvent même leur être attribués dans chaque espace de travail.

1. Dans [!DNL Admin Console], cliquez sur **[!UICONTROL Produits]**, puis sélectionnez le nom du produit souhaité.

   ![espace de travail](/help/main/administrating-target/c-user-management/c-user-management/assets/workspace-new.png)

1. Créez l’espace de travail souhaité (profil produit) :

   * **Accès par défaut** : toutes les activités sont fusionnées dans un seul projet ainsi nommé. Cela n’a aucune incidence sur les clients. Tous les rôles d’utilisateur et les fonctionnalités restent identiques à ce qu’ils étaient avant ce changement.

     Toutes les activités créées dans [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] et [!DNL Target Classic] font elles aussi partie de l’espace de travail « Accès par défaut ». Les projets ne peuvent actuellement pas être déplacés de « l’accès par défaut » vers un autre projet.

   * **Nouveaux espaces de travail (profils de produit) :** Pour commencer à tirer parti de la nouvelle fonctionnalité d’autorisations, créez de nouveaux espaces de travail dans [!DNL Admin Console for Enterprise] et attribuez les propriétés [!DNL Target] aux espaces de travail.

1. Suivez les instructions de la section [Créer et gérer des configurations de produit](https://helpx.adobe.com/fr/enterprise/help/manage-products-and-configurations.html).

>[!NOTE]
>
>Consultez les vidéos de formation à la fin de cet article pour plus d’informations sur la configuration des espaces de travail.

### Obtention de l’identifiant de l’espace de travail {#workspace-id}

L’ID de l’espace de travail doit être transmis pour utiliser les autorisations d’Enterprise dans les [API Target](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/server-side-overview.html?lang=fr){target=_blank}.

1. Dans [Adobe Admin Console](https://adminconsole.adobe.com), cliquez sur l’onglet **[!UICONTROL Produits]**, puis cliquez sur le produit dans le menu de gauche pour afficher la liste d’automates (espace de travail).
1. Cliquez sur l’API (espace de travail) de votre choix, puis recherchez l’identifiant « profiles » dans l’URL, comme illustré ci-dessous.

   ![workspaceID](/help/main/administrating-target/c-user-management/property-channel/assets/workspace-id-newest.png)

## Étape 3 : créer des groupes d’utilisateurs (facultatif) {#create-user-groups}

Il est possible de créer des groupes d’utilisateurs, tels que Développeurs, Analystes, Spécialistes du marketing, Dirigeants, etc., et d’attribuer ensuite des privilèges à plusieurs produits et espaces de travail Adobe. L’affectation d’un nouveau membre de l’équipe avec tous les privilèges appropriés sur différents produits Adobe peut être aussi simple que l’ajout du membre de l’équipe à un groupe d’utilisateurs spécifique.

1. Dans Admin Console, cliquez sur l’onglet **[!UICONTROL Utilisateurs]** en haut de la page > **[!UICONTROL Groupes d’utilisateurs]** pour créer des groupes d’utilisateurs ou modifier des groupes existants.
1. Suivez les instructions de la section [Gestion des utilisateurs et des groupes d’une configuration de produit](https://helpx.adobe.com/fr/enterprise/help/manage-products-and-configurations.html).

## Étape 4 : créer des propriétés {#create-properties}

Les propriétés sont activées en ajoutant une paire nom/valeur spécifique en tant que paramètre avec tout appel ([!DNL Target] appel, appel API, etc.) à [!DNL Target]. Les propriétés appartiennent à des canaux spécifiques (Web, Mobile, E-mail et API/Autre).

1. Dans [!DNL Target], cliquez sur **[!UICONTROL Administration]** > **[!UICONTROL Propriétés]** pour afficher la liste **[!UICONTROL Propriétés]**.
1. Cliquez sur **Créer une propriété**, puis renseignez les champs suivants :

   * **Nom de la propriété (obligatoire) :** spécifiez un nom explicite pour la propriété.
   * **Description** : décrivez la propriété (facultatif).
   * **Canal** : Sélectionnez le canal souhaité pour la propriété : web, application mobile, courrier électronique ou autre/API (un décodeur ou une console PlayStation, par exemple).

1. Cliquez sur **[!UICONTROL Copier]** pour copier le code dans le presse-papiers. Le code est utilisé à l’[Étape 5 : mettez à jour l’implémentation pour inclure le paramètre at_property](#update-implementation).
1. Cliquez ensuite sur **[!UICONTROL Enregistrer]**.

>[!NOTE]
>
>Consultez les vidéos de formation à la fin de cet article pour plus d’informations sur la création de propriétés.

## Étape 5 : mettre à jour l’implémentation pour inclure le paramètre at_property {#update-implementation}

Pour utiliser la fonctionnalité d’autorisations d’utilisateur [!DNL Target], le paramètre `at_property` doit être ajouté à tout appel qui atteint [!DNL Target] ([!DNL Target] appel, appel API, etc.).

Pour obtenir le code de paramètre `at_property` :

1. Utilisez le code d’implémentation qui a été copié dans le presse-papiers à l’[Étape 4 : créer des propriétés](#create-properties). Si ce code n’est pas disponible, récupérez-le :

   1. Dans [!DNL Target], cliquez sur **[!UICONTROL Administration]** > **[!UICONTROL Propriétés]** pour afficher la liste **[!UICONTROL Propriétés]**.
   1. Placez le pointeur de la souris sur la colonne **[!UICONTROL Dernière mise à jour]** pour afficher la propriété souhaitée, puis cliquez sur l’icône **[!UICONTROL Code]** ( ![Icône de code](/help/main/assets/icons/Code.svg) ).

      ![Code de survol de propriété](/help/main/administrating-target/c-user-management/property-channel/assets/code_property_new.png)

   1. Cliquez avec le bouton droit sur le code d’implémentation mis en surbrillance pour le copier dans le presse-papiers.

1. Mettez à jour l’implémentation [!DNL Target] avec le code d’implémentation obtenu à l’étape précédente. Il existe plusieurs façons de mettre à jour l’implémentation de [!DNL Target]. Par exemple, utilisez les méthodes suivantes pour les pages web :

   * **Via un « paramètre personnalisé » dans les balises dans [!DNL Adobe Experience Platform] :** Pour plus d’informations, voir [Ajouter des paramètres de mbox](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/target/overview.html?lang=fr#add-mbox-params).
   * **Via la fonction targetPageParamsAll() :** Placez le code suivant dans les balises `<head>`, au-dessus de la référence at.js.

     ```javascript
     <script>
      function targetPageParamsAll() {
       return {
        "at_property": "5f8bd98b-1456-a84c-2a96-11s9b8e2b112"
       };
      }
     </script>
     ```

     Pour plus d’informations sur la façon de procéder avec at.js, consultez [targetPageParamsAll](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/targetpageparamsall.html?lang=en){target=_blank}.

## Étape 6 : spécifier les rôles et autorisations {#specify-roles}

1. Dans Admin Console, cliquez sur **[!UICONTROL Produits]**, puis sélectionnez le nom du produit souhaité.

   ![Espace de travail](/help/main/administrating-target/c-user-management/c-user-management/assets/workspace-new.png)

1. Cliquez sur le nom du profil souhaité (par exemple, Workspace par défaut).

   ![Espace de travail par défaut](/help/main/administrating-target/c-user-management/c-user-management/assets/default-workspace-new.png)

1. Cliquez sur **[!UICONTROL Utilisateurs]**. L’onglet **[!UICONTROL Utilisateurs]** affiche tous les utilisateurs dans cet espace de travail.

   ![configuration des utilisateurs](/help/main/administrating-target/c-user-management/c-user-management/assets/configuration_users-new-publisher.png)

1. Select le rôle d’autorisations souhaité (approbateur, éditeur, observateur ou éditeur) à l’aide de la liste déroulante pour chaque utilisateur de la colonne **[!UICONTROL Rôle de produit]**. Pour la description de chaque rôle, voir [Termes et définitions](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms).

Pour plus d&#39;informations, consultez [Gestion des autorisations et des rôles de produit dans Admin Console](https://helpx.adobe.com/fr/enterprise/using/manage-permissions-and-roles.html).

## Vidéos de formation {#training-videos}

Les vidéos suivantes contiennent davantage d’informations sur les concepts abordés dans cet article.

>[!NOTE]
>
>L’interface utilisateur du menu [!DNL Target] **[!UICONTROL Administration]** (anciennement **[!UICONTROL Configuration]**) a été repensée afin d’améliorer les performances, de réduire le temps de maintenance requis lors de la publication de nouvelles fonctionnalités et d’améliorer l’expérience utilisateur sur l’ensemble du produit. Les informations contenues dans les vidéos suivantes sont généralement correctes, mais les options peuvent se trouver à des emplacements légèrement différents. Des vidéos mises à jour seront bientôt publiées.

+++ Configuration des espaces de travail Adobe Target (6:55)

Cette vidéo explique comment créer des espaces de travail :

* Accès à Adobe Admin Console depuis l’interface Adobe Target (3 manières)
* Configuration d’un espace de travail dans le Adobe Admin Console :
  * Ajout d’utilisateurs à des espaces de travail
  * Ajout de propriétés à des espaces de travail
* Utilisation des espaces de travail par défaut

>[!VIDEO](https://video.tv.adobe.com/v/3421731?captions=fre_fr)

+++

+++ Création de propriétés dans Adobe Target (3:05)

Cette vidéo aborde les sujets suivants :

* Comment créer une propriété dans l’interface [!DNL Adobe Target]
* Comment générer un jeton de propriété à inclure dans l’implémentation de la propriété
* Les trois méthodes de mise en œuvre :
  * Web
  * Application mobile
  * E-mail, décodeur ou appels API

>[!VIDEO](https://video.tv.adobe.com/v/18990/)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-properties-overview.md}}
