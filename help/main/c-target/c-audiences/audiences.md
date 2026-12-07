---
keywords: audience;règles d’audience;créer une audience;création d’une audience;audience ciblée;audience avec création de rapports;audience avec rapport;segment;paramètres de profil personnalisés;définition de l’audience;liste d’audiences
description: Découvrez comment utiliser les audiences dans [!DNL Adobe Target].
title: Comment utiliser la liste d’audiences ?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 7af7f101-f550-4fdc-bcd9-90e4107b0415
TQID: https://experienceleague.adobe.com/nILXQc8jdwte7CL1S0v7NDmyeh72N8yeI-gwBP2wz8g
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1022'
ht-degree: 10%
---
# Prise en main de la liste des Audiences {#get-started-audiences-list}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez le fonctionnement des audiences dans [!DNL Adobe Target], comment utiliser la liste **[!UICONTROL Audiences]** et comment afficher les définitions et l’utilisation des audiences.

>[!ENDSHADEBOX]

Les audiences dans [!DNL Adobe Target] déterminent qui voit le contenu et les expériences d’une activité ciblée. Les audiences sont utilisées partout où le ciblage est disponible. Lors du ciblage d&#39;une activité, les options suivantes sont disponibles :

* Select une audience réutilisable de la liste **[!UICONTROL Audiences]**.
* [Créez une audience spécifique à une activité](/help/main/c-target/creating-activity-only-audience.md) et ciblez-la.
* [Combinez plusieurs audiences](/help/main/c-target/combining-multiple-audiences.md#combine-audiences) pour créer une audience ad hoc.

Les données d’audience collectées par [!DNL Adobe Analytics] peuvent également être utilisées pour le ciblage et la personnalisation en temps réel dans [!DNL Target] et d’autres applications [!DNL Adobe Experience Cloud]. Pour plus d’informations, voir [Audiences Experience Cloud](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=fr).

Il existe deux types d&#39;audiences dans [!DNL Target] :

* **Ciblage des audiences** : diffusez un contenu différent à différents types de visiteurs.
* **Création de rapports d’audiences** : déterminez comment différents types de visiteurs réagissent au même contenu, afin que les résultats des tests puissent être analysés.

Dans [!DNL Target], les audiences de création de rapports ne peuvent être configurées que si [!DNL Target] est la source de création de rapports. Si [Adobe Analytics est la source de création de rapports](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T), les audiences de création de rapports doivent être configurées dans [!DNL Analytics].

Les paramètres de profil personnalisés et les paramètres `user.` peuvent également être ciblés. Lors de la création d’une audience, faites glisser les attributs à utiliser pour cibler l’activité dans la fenêtre du créateur d’audiences. Si l’attribut souhaité ne s’affiche pas, il n’a pas été déclenché par une mbox. D’autres paramètres mbox personnalisés sont disponibles dans la liste déroulante **[!UICONTROL Paramètres personnalisés]**.

## Utiliser la liste des audiences {#use-list}

Pour accéder à la liste **[!UICONTROL Audiences]**, cliquez sur **[!UICONTROL Audiences]** dans la barre de menus supérieure.

![[!UICONTROL Liste des audiences]](assets/audiences_list.png)

La liste **[!UICONTROL Audiences]** contient les audiences qui peuvent être utilisées dans les activités. Utilisez-le pour créer, modifier, dupliquer, copier ou combiner des audiences. Vous pouvez modifier n’importe quelle audience, y compris celles créées avec l’API [!DNL Adobe Target] ou le [[!DNL Adobe Target] serveur MCP](/help/main/c-integrating-target-with-mac/mcp/target-mcp.md). La liste affiche également la source dans laquelle l’audience a été créée :

* [!DNL Adobe Target]
* API [!DNL Adobe Target]
* [!DNL Adobe Target] Serveur MCP
* [!DNL Adobe Target Classic]
* [!DNL Experience Cloud]
* [!DNL Adobe Experience Platform]

  >[!NOTE]
  >
  >La source [!DNL Adobe Experience Platform] est disponible pour tous les clients [!DNL Target] qui utilisent le [SDK Web Adobe Experience Platform](https://experienceleague.corp.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=fr){target=_blank}. Les audiences disponibles à partir de [!DNL Adobe Experience Platform] peuvent être utilisées telles quelles ou [&#x200B; combinées avec des audiences existantes](/help/main/c-target/combining-multiple-audiences.md).
  >
  >Les utilisateurs doivent disposer du statut **[!UICONTROL Approbateur]** ou supérieur dans [!DNL Target] pour configurer les [!DNL Target] **[!UICONTROL cartes de destinations]** dans AEP/RTCDP ([!DNL Real-time Customer Data Platform]).
  >
  >Pour plus d&#39;informations, consultez [Utilisation des audiences de Adobe Experience Platform](#aep).

Les audiences prédéfinies, telles que **[!UICONTROL Nouveaux visiteurs]** et **[!UICONTROL Visiteurs récurrents]**, ne peuvent pas être renommées.

Lorsque vous travaillez avec des audiences créées à l’origine dans [!DNL Experience Cloud] ou [!DNL Adobe Experience Platform], [!DNL Target] affiche une alerte si une activité fait référence à une audience qui a été supprimée depuis dans [!DNL Experience Cloud] ou [!DNL Adobe Experience Platform] :

* Une icône d’avertissement s’affiche à la fois dans la liste **[!UICONTROL Audience]** et dans le sélecteur d’audience. Une info-bulle dans l’interface utilisateur [!DNL Target] indique également que l’audience a été supprimée dans [!DNL Experience Cloud] ou [!DNL Adobe Experience Platform].
* Un message d’avertissement s’affiche lorsque vous tentez de combiner plusieurs audiences avec une audience supprimée ou d’enregistrer une activité qui fait référence à une audience supprimée.

## Rechercher des audiences dans la liste {#find}

Utilisez les options suivantes pour localiser une audience dans la liste **[!UICONTROL Audiences]** :

* **Filtre :** Utilisez le bouton **[!UICONTROL Filtres]** pour filtrer la liste par source : [!DNL Adobe Target], [!DNL Adobe Target Classic], [!DNL Experience Cloud] et [!DNL Adobe Experience Platform].

  Option ![Filtres dans la liste [!UICONTROL Audiences]](assets/filters.png)

* **Rechercher :** Utilisez la zone de recherche **[!UICONTROL Audiences]** pour effectuer une recherche dans la liste. Recherchez n’importe quelle partie d’un nom d’audience ou placez une chaîne spécifique entre guillemets.
* **Trier :** Cliquez sur l’en-tête de colonne pour trier la liste par nom d’audience ou par date de sa dernière modification, puis sélectionnez un ordre croissant ou décroissant.

## Utiliser un collègue dans la liste Audiences {#coworker}

Si votre organisation a accès à [!DNL Coworker], la liste **[!UICONTROL Audiences]** fournit un menu **[!UICONTROL Demander à un collègue]** en regard de chaque audience créée dans [!DNL Target]. Le menu n’est pas disponible pour les audiences importées, les audiences d’activité uniquement ou le sélecteur d’audience d’une activité.

![Menu Collègue pour la liste Audiences](assets/audience_coworker.png){zoomable="yes"}

Sélectionnez l’un des éléments suivants pour ouvrir [!DNL Coworker] avec une question sur cette audience :

* **[!UICONTROL Expliquez les règles de cette audience]** : demandez à [!DNL Coworker] d’expliquer les règles de l’audience en langage clair.
* **[!UICONTROL Créer une copie améliorée]** : demandez à [!DNL Coworker] de créer une nouvelle audience basée sur celle sélectionnée, avec les améliorations suggérées. Cet élément n’est disponible que si les audiences peuvent être modifiées et dupliquées.
* **[!UICONTROL Rechercher les audiences en double ou qui se chevauchent]** : demandez à [!DNL Coworker] de comparer les règles de l’audience avec les autres audiences de la bibliothèque et de recommander s’il faut les fusionner, les conserver ou les supprimer.
* **[!UICONTROL Vérifiez où cette audience est utilisée]** : demandez à [!DNL Coworker] de répertorier les activités qui utilisent l’audience et de marquer les activités actives qu’une modification de l’audience affecterait.
* **[!UICONTROL Demandez à un collègue des informations sur cette audience]** : ouvrez [!DNL Coworker] avec l’audience comme contexte, puis posez votre propre question.

Pour plus d&#39;informations, voir [Compétences de collègues pour Adobe Target](/help/main/c-intro/coworker-skills.md).

## Affichage des définitions d’audience {#section_11B9C4A777E14D36BA1E925021945780}

Les détails de la définition de l’audience peuvent être affichés sur une carte pop-up à différents endroits dans l’interface utilisateur [!DNL Target] sans ouvrir l’audience. Cette fonctionnalité s&#39;applique aux audiences créées dans [!DNL Target Standard/Premium] et aux audiences importées depuis [!DNL Target Classic] ou créées avec l&#39;API.

Par exemple, la carte de définition d’audience suivante est accessible en cliquant sur l’icône **[!UICONTROL Afficher les détails]** de l’audience souhaitée :

![Activités > Définition d’audience](assets/audience_definition_list.png)

Pour accéder à la carte de définition d’audience suivante, cliquez sur l’icône **[!UICONTROL Afficher les détails]** sur la page **[!UICONTROL Aperçu]** d’une activité :

![Activités > Définition d’audience](assets/view-details-activity-overview.png)

La carte de définition de l’audience affiche le type, la source et les attributs de l’audience. Cliquez sur **[!UICONTROL Afficher les détails complets]** pour afficher d’autres activités qui font référence à cette audience, le cas échéant. Sur la page **[!UICONTROL Aperçu]** d’une activité, cliquez plutôt sur **[!UICONTROL Utilisation de l’audience]**.

Les informations d’utilisation des audiences permettent d’éviter tout impact accidentel sur d’autres activités lors de la modification des audiences. Les informations incluent les **[!UICONTROL activités en direct]**, les **[!UICONTROL activités inactives]**, les **[!UICONTROL activités archivées]** et les **[!UICONTROL activités de synchronisation]**. Cette fonctionnalité est disponible pour toutes les audiences (audiences de bibliothèque et [audiences d’activité uniquement](/help/main/c-target/creating-activity-only-audience.md#activity-only-audience)).

Si une audience est [&#x200B; combinée avec une autre audience](/help/main/c-target/combining-multiple-audiences.md) et que l’audience combinée est utilisée pour créer une activité, les informations d’utilisation des deux audiences répertorient cette activité nouvellement créée.

<!--
The following audience definition card is for an audience imported from the Adobe Experience Cloud. In this instance, the audience was imported from Adobe Audience Manager (AAM).

![Usage tab on Audience Definition card](assets/audience_definition_mc.png)

The following details are available for these imported audience types:

| Audience Type | Details |
|--- |--- |
|Mobile audience|Marketing Name, Vendor, and Model.<br>The `matches | does not match` operator displays instead of `equals | does not equal`<br>![Imported Mobile Audience](/help/main/c-target/c-audiences/assets/imported_mobile_audience.png).|
|Visitor-behavior audience|**user.categoryAffinity:** `categoryAffinity` with `FAVORITE` parameter.<br>![Imported Category Affinity](/help/main/c-target/c-audiences/assets/imported_category_affinity.png)<br>**Monitoring:** Monitoring service equals true.<br>**No Monitoring Service:** Monitoring service equals false.<br>![Imported Monitoring](/help/main/c-target/c-audiences/assets/imported_monitoring.png)|
|Audiences using the NOT operator|**Single Rule:** Target displays the audience in the format `[All Visitor AND [NOT [rule]`. Single NOT rule displays with AND with `AllVisitor` audience.<br>![Imported Not Audience](/help/main/c-target/c-audiences/assets/imported_not_audience.png)|

Keep the following points in mind as you work with imported audiences:

* Expression target audiences are no longer supported in Target Standard/Premium. 
* Target Standard/Premium does not support some deprecated audiences or has improved operators for ease of use. Because of this, the definition of an imported audience, although working as per definition, does not mean that same is now available for creation in the Standard/Premium interface. For example, Social Audiences are visible with their rules but Target Standard/Premium does not allow social audiences to be created.
-->

## Utiliser des audiences d’[!DNL Adobe Experience Platform] {#aep}

Les audiences créées dans [!DNL Adobe Experience Platform] fournissent des données client plus riches et permettent d’offrir une personnalisation plus poussée. Pour plus d&#39;informations, voir [Utiliser les audiences de [!DNL Adobe Experience Platform]](/help/main/c-integrating-target-with-mac/integrating-with-rtcdp.md#aep).

## Vidéo de formation {#training-video}

+++ Utilisation des audiences

Cette vidéo contient des informations sur l’utilisation des audiences :

* Explication du terme « audience »
* Explication des deux façons d’utiliser les audiences pour l’optimisation
* Recherche d’audiences dans la liste des audiences
* Ciblage d’une activité sur une audience
* Utilisation d’audiences à des fins de création passive de rapports dans une activité

>[!VIDEO](https://video.tv.adobe.com/v/30143?captions=fre_fr)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-audiences.md}}
