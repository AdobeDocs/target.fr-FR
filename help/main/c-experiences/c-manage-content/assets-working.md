---
keywords: contenu de la bibliothèque;ressources;annoter;copie;supprimer une ressource;télécharger une ressource;modifier du contenu;partager une carte;afficher les propriétés du contenu
description: Découvrez les tâches disponibles sur les offres de code, les offres d’image et les dossiers de la bibliothèque [!UICONTROL Offres] de [!DNL Adobe Target].
title: Utilisation du contenu de la bibliothèque
feature: Experiences and Offers
role: User
level: Intermediate
exl-id: 2668ba68-29c8-4c3f-bebc-ba62760a8a61
TQID: 'https://experienceleague.adobe.com/xETbt9jN1zca-gyeKLFVxPvcYEQVBJn-N1zoimiDJko'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 465cefb71c06567cdb9d1ec005f14704a5ecac20
workflow-type: tm+mt
source-wordcount: '1028'
ht-degree: 2%
---

# Utilisation du contenu de la bibliothèque {#work-with-offers}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez les tâches disponibles sur les offres de code, les offres d’image et les dossiers de la bibliothèque **[!UICONTROL Offres]** de [!DNL Adobe Target].

>[!ENDSHADEBOX]

Les offres de code, les offres d’images et leurs dossiers sont gérés dans la bibliothèque **[!UICONTROL Offres]** de [!DNL Adobe Target]. Les tâches disponibles incluent l’annotation, la copie, la suppression, le téléchargement, la modification, le partage et l’affichage des propriétés.

## Accès à la bibliothèque des offres

La bibliothèque donne accès à chaque offre de code et d’image, afin qu’elles puissent être organisées et gérées.

1. Cliquez sur **[!UICONTROL Offres]** > **[!UICONTROL Offres de code]** ou **[!UICONTROL Offres d’image]**.

   Pour plus d’informations sur la recherche dans la bibliothèque **[!UICONTROL Offres]**, consultez [Recherche et filtrage de contenu](/help/main/c-experiences/c-manage-content/filter-and-search-content.md).

1. (Conditionnel) Pour les offres d’image, pour basculer entre la **[!UICONTROL vue Carte]** et la **[!UICONTROL vue Liste]**, cliquez sur l’icône **[!UICONTROL Vue Carte]** ( ![icône Vue Carte](/help/main/assets/icons/ViewCard.svg) ) ou l’icône **[!UICONTROL Vue Liste]** ( ![icône Vue Liste](/help/main/assets/icons/ViewList.svg) ) dans le coin supérieur droit de la bibliothèque.

Les actions disponibles sont décrites dans les sections [Options d’offres de code](#code-offers-options) et [Options d’offres d’image](#image-offers-options).

## [!UICONTROL Offres de code] {#code-offers-options}

Sur la page **[!UICONTROL Offres de code]**, les actions sur une offre ou un dossier sont disponibles via l’icône **[!UICONTROL Informations rapides]** ( ![icône Informations rapides](/help/main/assets/icons/InfoOutline.svg) ) ou l’icône **[!UICONTROL Plus d’actions]** ( ![icône Plus d’actions](/help/main/assets/icons/MoreSmallList.svg) ) en regard de l’élément.

* **Informations** : l’icône **[!UICONTROL Informations rapides]** affiche les informations de l’offre et son lien **[!UICONTROL Afficher tous les détails]** affiche les attributs de l’offre et l’utilisation de l’activité. Voir [Infos Rapides](/help/main/c-experiences/c-manage-content/manage-content.md#section_6B059DD121434E6292CAB393507D010E).
* **[!UICONTROL Modifier]** : cliquez sur l’icône **[!UICONTROL Plus d’actions]** > **[!UICONTROL Modifier]** pour modifier le dossier ou l’offre.
* **[!UICONTROL Copier]** : cliquez sur l’icône **[!UICONTROL Plus d’actions]** > **[!UICONTROL Copier]** pour copier l’offre. Une copie qui est ensuite modifiée devient une nouvelle offre similaire.
* **[!UICONTROL Supprimer]** : cliquez sur l’icône **[!UICONTROL Plus d’actions]** > **[!UICONTROL Supprimer]** pour supprimer l’offre ou le dossier. Voir [Considérations lors de la suppression d&#39;éléments](#delete).
* **[!UICONTROL Déplacer]** : cliquez sur l’icône **[!UICONTROL Autres actions]** > **[!UICONTROL Déplacer]**, accédez à la destination de l’offre ou du dossier, puis cliquez sur **[!UICONTROL Déplacer]**. Par exemple, le déplacement d’un ou de plusieurs dossiers dans un autre dossier crée des sous-dossiers.

## Utilisation de Coworker à partir de la bibliothèque d’offres de code {#coworker}

Si vous avez accès à [!DNL Coworker] avec votre organisation, la page **[!UICONTROL Offres de code]** propose un menu **[!UICONTROL Demander à un collègue]** en regard de chaque offre. Le menu n’est pas disponible dans le sélecteur d’offres d’une activité, sur la page **[!UICONTROL Offres d’image]** ou pour [!DNL Visual] et [!DNL Offer Decisions] offres.

![Menu Collègue pour la liste Offres](assets/offers_coworker.png){zoomable="yes"}

Sélectionnez l’un des éléments suivants pour ouvrir [!DNL Coworker] avec une question sur cette offre :

* **[!UICONTROL Recherchez les erreurs dans cette offre]** : demandez à [!DNL Coworker] d’expliquer ce que l’offre affiche pour les visiteurs et de rechercher les HTML endommagées ou un JSON non valide, les liens manquants et les jetons de personnalisation qui ne sont pas résolus. Cet élément est disponible pour les offres HTML et JSON, y compris les offres AEM.
* **[!UICONTROL Écrire des variantes de test A/B]** : demandez à [!DNL Coworker] d’écrire trois variantes de l’offre pour un test A/B, chacune avec une hypothèse. Cet élément est disponible pour les offres HTML et JSON, à l’exception des offres AEM.
* **[!UICONTROL Personnaliser pour mes audiences]** : demandez à [!DNL Coworker] de suggérer les trois audiences qui correspondent le mieux à l’offre et d’écrire une version de l’offre pour chacune d’elles. Cet élément est disponible pour les offres HTML et JSON, à l’exception des offres AEM.
* **[!UICONTROL Copier dans un autre espace de travail]** : demandez à [!DNL Coworker] de copier l’offre dans un autre espace de travail où vous pourrez la modifier. Cet élément n’est disponible que si vous pouvez modifier l’offre et un autre espace de travail, et non pour les offres AEM.
* **[!UICONTROL Vérifiez où cette offre est utilisée]** : demandez à [!DNL Coworker] de répertorier les activités et expériences qui utilisent l’offre et de marquer les activités actives qu’une modification de l’offre affecterait.
* **[!UICONTROL Posez une question à votre collègue à propos de cette offre]** : ouvrez [!DNL Coworker] avec l’offre comme contexte, puis posez votre propre question.

Pour plus d’informations sur les compétences disponibles, voir [Compétences de collègues pour Adobe Target](/help/main/c-intro/coworker-skills.md).

## [!UICONTROL Offres d’image] {#image-offers-options}

Sur la page **[!UICONTROL Offres d’image]**, une offre ou un dossier est sélectionné en cliquant sur sa miniature sur le côté gauche de la colonne **[!UICONTROL Titre]**. L’action est alors sélectionnée pour cet élément.

* **Dossiers** : les actions suivantes s&#39;appliquent à un ou plusieurs dossiers sélectionnés :

  * **[!UICONTROL Télécharger]** : télécharge le dossier et son contenu.
  * **[!UICONTROL Copier]** : copie le dossier et son contenu.
  * **[!UICONTROL Déplacer]** : cliquez sur l’icône **[!UICONTROL Déplacer]**, conservez le nom du dossier ou renommez-le, cliquez sur **[!UICONTROL Sélectionner la destination]** pour sélectionner la destination du dossier, puis cliquez sur **[!UICONTROL Déplacer]**.
  * **[!UICONTROL Supprimer]** : supprime le dossier. Voir [Considérations lors de la suppression d&#39;éléments](#delete).

* **Offres** : les actions suivantes s’appliquent à une ou plusieurs offres d’image sélectionnées :

  * **[!UICONTROL Partager]** : partage l&#39;offre d&#39;image avec des personnes ou des groupes de l&#39;organisation.
  * **[!UICONTROL Télécharger]** : télécharge l&#39;offre d&#39;image, ou le dossier et son contenu.
  * **[!UICONTROL Afficher les propriétés]** : affiche les propriétés de l’élément. L&#39;onglet **[!UICONTROL De base]** et l&#39;onglet **[!UICONTROL Avancé]** affichent toutes les informations disponibles. Les propriétés peuvent être modifiées et complétées avec des métadonnées, le statut de publication et les données de licence.
  * **[!UICONTROL Modifier]** : modifie le dossier ou l’offre.
  * **[!UICONTROL Annoter]** : ajoute une note à la ressource. Cliquez sur la ressource, sélectionnez la zone à annoter, puis saisissez la note.
  * **[!UICONTROL Copier]** : copie l’offre. Une copie qui est ensuite modifiée devient une nouvelle offre similaire.
  * **[!UICONTROL Déplacer]** : cliquez sur l’icône **[!UICONTROL Déplacer]**, accédez à la destination de l’offre ou du dossier, puis cliquez sur **[!UICONTROL Déplacer]**. Par exemple, le déplacement d’un ou de plusieurs dossiers dans un autre dossier crée des sous-dossiers.
  * **[!UICONTROL Supprimer]** : supprime l’offre. Voir [Considérations lors de la suppression d&#39;éléments](#delete).

## Remarques concernant la suppression d’éléments {#delete}

Les points suivants s’appliquent lorsque des offres et des dossiers sont supprimés. Pour connaître les étapes, voir [Supprimer des offres ou des dossiers d’images](/help/main/c-experiences/c-manage-content/assets-upload.md#delete-image-offers).

* Un dossier entier peut être supprimé, avec un nombre illimité de ressources et de sous-dossiers à l’intérieur. Cette fonctionnalité est disponible dans l’interface utilisateur [!DNL Target] et dans l’interface utilisateur [!DNL Adobe Experience Cloud Assets].
* Lorsqu’un dossier contenant un grand nombre d’images est supprimé, le processus en arrière-plan peut prendre plusieurs minutes avant que l’interface utilisateur ne s’actualise et n’affiche l’état final. Le temps dépend du nombre d’images et non de leur taille : une bonne estimation est de dix minutes pour 2 000 images. D’autres travaux peuvent se poursuivre en attendant et l’état final peut être vérifié ultérieurement pour vérifier la suppression.
* Les dossiers non vides de la bibliothèque **[!UICONTROL Offres d’image]** peuvent être supprimés. Lorsqu’aucune image du dossier n’est référencée dans une activité, le dossier entier et son contenu sont supprimés. Lorsque certaines images du dossier sont référencées dans une activité, toutes les images non référencées sont supprimées et les images référencées ainsi que les dossiers qui les contiennent sont conservés.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-assets-working.md}}
