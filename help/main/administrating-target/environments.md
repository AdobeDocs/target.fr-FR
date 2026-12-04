---
keywords: environnement;dépannage;bonnes pratiques;ubox;redirections;redirection;liste blanche;liste bloquée;
description: Découvrez comment utiliser des environnements dans Adobe [!DNL Target] pour organiser les sites et les environnements de pré-production afin de faciliter la gestion et la création de rapports séparés.
title: Environnements
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: 820a116a-15f9-4ba0-94f3-8e35aa0f90da
TQID: 'https://experienceleague.adobe.com/ve3zhtylLWwRv890FaptsA9shmINkioM6-Yrq-nmmm0'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '712'
ht-degree: 9%
---
# Environnements {#environments}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment ajouter, renommer et supprimer des environnements, définir l’environnement par défaut pour la création de rapports et filtrer les collections et exclusions de Recommendations par environnement.

>[!ENDSHADEBOX]

Organisez les sites et les environnements de pré-production pour une gestion facile et des rapports séparés.

Les hôtes sont regroupés dans des environnements afin d’en faciliter la gestion. Par exemple, des dizaines d’hôtes peuvent être regroupés dans deux ou trois environnements. Les environnements prédéfinis sont **[!UICONTROL Production]**, **[!UICONTROL Évaluation]** et **[!UICONTROL Développement]**. Vous pouvez ajouter de nouveaux environnements et renommer les environnements existants.

Un environnement, l’environnement par défaut, est prénommé **[!UICONTROL Production]**. Cet environnement par défaut ne peut pas être supprimé, même s’il est renommé. [!DNL Target] suppose que c’est là que les activités et tests finaux approuvés sont réalisés.

Lorsqu’une requête [!DNL Target] est reçue d’un nouveau site web ou d’un nouveau domaine, le domaine apparaît toujours dans l’environnement de **[!UICONTROL Production]**. Les paramètres de l’environnement de **[!UICONTROL Production]** ne peuvent pas être modifiés. Il est donc garanti que les sites inconnus ou nouveaux ne verront que le contenu actif et prêt. La gestion des hôtes garantit également la qualité des nouvelles activités et du nouveau contenu dans les environnements de test, d’évaluation et de développement avant l’activation des activités.

{{permissions-update}}

Pour gérer les environnements, cliquez sur **[!UICONTROL Administration]** > **[!UICONTROL Environnements]**.

## Gestion des environnements {#manage-environments}

>[!NOTE]
>
>L’environnement de production **[!UICONTROL Production]** ne peut pas être supprimé, mais il peut être renommé.

Les nouveaux environnements regroupent les hôtes au-delà des environnements **[!UICONTROL de production]**, **[!UICONTROL d’évaluation]** et **[!UICONTROL de développement]** prédéfinis, pour une gestion plus facile et des rapports séparés. Les environnements peuvent également être renommés ou supprimés lorsqu’ils ne sont plus nécessaires.

Pour ajouter un environnement :

1. Dans la liste **[!UICONTROL Environnements]**, cliquez sur **[!UICONTROL Ajouter un environnement]**.

   ![](assets/env_create_1.png)

1. Attribuez un nom explicite à l’environnement.

1. Spécifiez le mode actif souhaité pour l’environnement : **[!UICONTROL Activités actives]** ou **[!UICONTROL Activités actives et inactives]**.

   Lorsque **[!UICONTROL Activités actives et inactives]** sont spécifiées, les hôtes de cet environnement affichent également les activités inactives.

   ![](assets/env_create_2.png)

1. Cliquez sur **[!UICONTROL Enregistrer]**.

1. Pour gérer l’**[!UICONTROL environnement]** créé, cliquez sur l’icône **[!UICONTROL Modifier]**.

   ![](assets/env_create_3.png)

1. Pour supprimer un environnement lorsqu’il n’est plus nécessaire, cliquez sur l’icône **[!UICONTROL Supprimer]**.

1. Cliquez sur **[!UICONTROL Supprimer]** pour confirmer la suppression.

## Définir l’environnement par défaut pour le reporting {#default-environment}

Un environnement peut être sélectionné par défaut pour tous les rapports d’activité. Lorsque **[!UICONTROL Production]** est la valeur par défaut, tous les hôtes inconnus y sont automatiquement ajoutés et les données de rapport de ces hôtes sont incluses dans la vue de rapport par défaut. La création d’un environnement « propre » garantit que seuls les sites principaux et les domaines sont inclus.

Pour définir l’environnement par défaut pour la création de rapports, dans la liste **[!UICONTROL Environnements]**, cliquez sur l’icône en forme d’étoile.

![](assets/env_create_4.png)

>[!NOTE]
>
>Les utilisateurs [!DNL Recommendations] doivent reconstruire leur base de données de comportement et leur base de données de produits si les hôtes changent de groupes d’hôtes.
>
>Lorsqu’un environnement [par défaut est spécifié dans un [!DNL Adobe Experience Platform] flux de données](https://experienceleague.adobe.com/docs/experience-platform/datastreams/configure.html?lang=fr#target){target=_blank}, ce paramètre remplace le paramètre dans [!DNL Target].

## [!BADGE Premium]{type=Positive url="/help/main/c-intro/intro.md#premium newtab=true" tooltip="Voir ce qui est inclus dans Target Premium."} Recommendations : filtrer les collections et exclusions par environnement (groupe d’hôtes) {#recs-environment}

{{premium-note}}

Vous pouvez prévisualiser le contenu des collections et exclusions de Recommendations pour un environnement sélectionné (groupe d’hôtes). Un environnement peut être utilisé pour séparer les éléments disponibles dans le catalogue pour différentes utilisations, par exemple les environnements **[!UICONTROL Développement]** et **[!UICONTROL Production]**, différentes marques ou différentes zones géographiques.

Par défaut, les résultats de la prévisualisation dans les sections, collections et exclusions du catalogue sont basés sur le groupe d’hôtes par défaut. Vous pouvez sélectionner un autre groupe d&#39;hôtes pour prévisualiser les résultats à l&#39;aide du filtre **[!UICONTROL Environnement]**. Après avoir modifié l’environnement sélectionné, cliquez sur **[!UICONTROL Rechercher]** pour mettre à jour les résultats renvoyés.

Par défaut, les nouveaux éléments ajoutés sont disponibles dans tous les groupes d’hôtes, sauf si un identifiant d’environnement est spécifié lors de la création ou de la mise à jour de l’élément.

>[!NOTE]
>
>Les recommandations diffusées dépendent du groupe d’hôtes ou de l’identifiant d’environnement spécifié dans la requête.

Lorsque les produits ne sont pas visibles, assurez-vous que le groupe d’hôtes correct est utilisé. Par exemple, lorsqu’une recommandation est configurée pour utiliser un environnement d’évaluation et que le groupe d’hôtes est défini sur Évaluation, les collections peuvent devoir être recréées dans l’environnement d’évaluation pour que les produits s’affichent. Pour voir quels produits sont disponibles dans chaque environnement, utilisez la recherche catalogue pour chaque environnement.

Le filtre **[!UICONTROL Environnement]** est disponible aux emplacements suivants dans l’interface utilisateur [!DNL Target] :

* Recherche Catalogue (**[!UICONTROL Recommendations]** > **[!UICONTROL Recherche Catalogue]**)
* Boîte de dialogue Créer une collection (**[!UICONTROL Recommendations]** > **[!UICONTROL Collections]** > **[!UICONTROL Créer]**)
* Boîte de dialogue Mettre à jour la collection (**[!UICONTROL Recommendations]** > **[!UICONTROL Collections]** > **[!UICONTROL Modifier]**)
* Boîte de dialogue Créer une exclusion (**[!UICONTROL Recommendations]** > **[!UICONTROL Exclusions]** > **[!UICONTROL Créer]**)
* Boîte de dialogue Mettre à jour l’exclusion (**[!UICONTROL Recommendations]** > **[!UICONTROL Exclusions]** > **[!UICONTROL Modifier]**)

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-environments.md}}
