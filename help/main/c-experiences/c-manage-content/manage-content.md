---
keywords: contenu;ressources;gestion du contenu;offres;gérer les ressources;accès au mode de sélection;mode de sélection
description: Découvrez comment gérer les offres de code et d’image dans la bibliothèque [!UICONTROL Offres] de [!DNL Adobe Target].
title: Prise en main des offres
feature: Experiences and Offers
role: User
level: Beginner
exl-id: d8c24656-64d6-4a4b-a5f2-bcde57180007
TQID: 'https://experienceleague.adobe.com/A8ZLHW-FrWHGPJR7P-mhl2pO6SPoDc--LWpFEjtQzBY'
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
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '813'
ht-degree: 5%
---
# Prise en main des offres {#manage-offers}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment gérer les offres de code et d’images dans la bibliothèque **[!UICONTROL Offres]** de [!DNL Adobe Target] : parcourez, filtrez et recherchez des offres, et effectuez des actions rapides sur celles-ci.

>[!ENDSHADEBOX]

Pour afficher la bibliothèque **[!UICONTROL Offres]**, cliquez sur l’onglet **[!UICONTROL Offres]** en haut de l’interface utilisateur [!DNL Target].

![Page Offres](assets/offers-page-new.png)

La bibliothèque **[!UICONTROL Offres]** contient les offres configurées via les API [!DNL Target Standard/Premium], [!DNL Target Classic], [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] (AMS) et . Les offres créées dans [!DNL Target Standard/Premium] ou d’autres solutions sont modifiables dans [!DNL Target Classic]. Les offres créées via l’API [!DNL Adobe Target] ou le serveur MCP [!DNL Adobe Target] peuvent également être modifiées dans l’interface utilisateur [!DNL Target].

La bibliothèque donne un aperçu de toutes les offres de code et d’image, avec les éléments suivants, numérotés dans la capture d’écran :

1. **Rail de navigation de gauche** : bascule entre l’affichage de **[!UICONTROL Offres de code]** et **[!UICONTROL Offres d’image]**.
1. **[!UICONTROL Afficher les dossiers] / [!UICONTROL Masquer l’icône des dossiers]** ( ![Afficher les filtres/Masquer l’icône des filtres](/help/main/assets/icons/RailLeft.svg) ) : permet d’activer/désactiver l’affichage de la structure des dossiers d’offres. Pour plus d’informations, voir [Créer des dossiers d’offres](/help/main/c-experiences/c-manage-content/create-content-folder.md).
1. **[!UICONTROL Icône Afficher les filtres]** ( ![Icône Afficher les filtres](/help/main/assets/icons/Filter.svg) ) : filtre les offres par **[!UICONTROL type]**, **[!UICONTROL Source]** et **[!UICONTROL type AEM]**. Pour plus d’informations, voir [Filtrer la bibliothèque des offres](#filters).
1. **Champs de recherche** : les **[!UICONTROL champs de recherche dans]** trouvent une offre rapidement ou réduisent le nombre d’offres affichées dans la bibliothèque. La recherche couvre **[!UICONTROL Nom de l’offre]**, **[!UICONTROL Chemins AEM]** et **[!UICONTROL Balises AEM]**. Les options de recherche sont persistantes au niveau de la session.
1. **[!UICONTROL Créer un dossier]** : crée des dossiers pour contenir les offres de code, les offres d’images et d’autres dossiers, ce qui crée une structure de sous-dossiers. Pour plus d’informations, voir [Créer des dossiers d’offres](/help/main/c-experiences/c-manage-content/create-content-folder.md).
1. **[!UICONTROL Créer une offre]** : crée une offre. Pour plus d’informations sur chaque type d’offre, voir :

   * Offre HTML
   * [Offre JSON](/help/main/c-experiences/c-manage-content/create-json-offer.md)
   * [Offre de redirection](/help/main/c-experiences/c-manage-content/offer-redirect.md)
   * [Offre distante](/help/main/c-experiences/c-manage-content/about-remote-offers.md)

1. **Cases à cocher des opérations en bloc** ( ![Icône des opérations en bloc](/help/main/assets/icons/Rectangle.svg) ) : Select de toutes les offres ou d’offres spécifiques pour y effectuer des opérations en bloc. Les actions disponibles dépendent des autorisations et du statut de l’offre. Pour plus d&#39;informations, voir [Exécuter des actions rapides](#quick-actions).
1. **[!UICONTROL Nom]** : nom de chaque offre. Cliquez sur l’en-tête du tableau pour trier la liste par ordre alphabétique croissant ou décroissant par nom. Deux icônes se trouvent à côté de chaque nom :

   * L’icône **[!UICONTROL Informations rapides]** (![icône Informations rapides](/help/main/assets/icons/InfoOutline.svg) ) affiche plus d’informations sur l’offre dans une carte pop-up.
   * L&#39;icône **[!UICONTROL Autres actions]** (![Icône Autres actions](/help/main/assets/icons/MoreSmallList.svg) ) ouvre un menu d&#39;actions rapides : **[!UICONTROL Modifier]**, **[!UICONTROL Copier]**, **[!UICONTROL Supprimer]** et **[!UICONTROL Déplacer]**, en fonction des autorisations et du statut de l&#39;offre.

   Pour plus d&#39;informations, voir [Exécuter des actions rapides](#quick-actions).

1. **[!UICONTROL Type]** : le type d’offre : **[!UICONTROL Offres HTML]**, [[!UICONTROL Offres de redirection]](/help/main/c-experiences/c-manage-content/offer-redirect.md), [[!UICONTROL Offres distantes]](/help/main/c-experiences/c-manage-content/about-remote-offers.md) et [[!UICONTROL Offres JSON]](/help/main/c-experiences/c-manage-content/create-json-offer.md).
1. **[!UICONTROL Source]** : lieu de création de l&#39;offre : [!DNL Adobe Target], [!DNL Adobe Target Classic] ou [!DNL Adobe Experience Manager].
1. **[!UICONTROL Dernière mise à jour]** : la date et l&#39;heure de la dernière modification de l&#39;offre, ainsi que la personne qui l&#39;a effectuée. Cliquez sur l’en-tête du tableau pour trier la liste par ordre croissant ou décroissant de date.

## Filtrer la bibliothèque des offres {#filters}

L’icône **[!UICONTROL Afficher les filtres]** (![Afficher l’icône Filtres sur la page Offres](/help/main/assets/icons/Filter.svg) ) filtre les offres selon les catégories suivantes :

* **[!UICONTROL Type]** : **[!UICONTROL Offre HTML]**, [[!UICONTROL Offre de redirection]](/help/main/c-experiences/c-manage-content/offer-redirect.md), [[!UICONTROL Offre distante]](/help/main/c-experiences/c-manage-content/about-remote-offers.md) et [[!UICONTROL Offre JSON]](/help/main/c-experiences/c-manage-content/create-json-offer.md).
* **[!UICONTROL Source]** : [!DNL Adobe Target], [!DNL Adobe Target Classic] et [!DNL Adobe Experience Manager].
* **Type AEM** : [Fragments de contenu](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md) et [Fragments d’expérience](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md). Pour plus d’informations sur les types de fragments, consultez la [Présentation des fragments d’expérience et des fragments de contenu AEM](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md).

Les filtres sont persistants au niveau de la session.

## Exécution d’actions rapides {#quick-actions}

Les actions rapides sont disponibles à l’aide des icônes en regard de chaque offre.

### Infos rapides {#section_6B059DD121434E6292CAB393507D010E}

L’icône **[!UICONTROL Infos rapides]** ( ![Icône Infos rapides](/help/main/assets/icons/InfoOutline.svg) ) en regard d’un nom d’offre affiche la définition de l’offre dans une carte pop-up, sans ouvrir l’offre. La carte affiche les informations suivantes et les options disponibles dépendent du type d’offre (**[!UICONTROL Offre HTML]**, [[!UICONTROL Offre JSON]](/help/main/c-experiences/c-manage-content/create-json-offer.md), [[!UICONTROL Offre de redirection]](/help/main/c-experiences/c-manage-content/offer-redirect.md) ou [[!UICONTROL Offre à distance]](/help/main/c-experiences/c-manage-content/about-remote-offers.md)) :

* **[!UICONTROL Nom]**
* **[!UICONTROL Identifiant de l’offre]**
* **[!UICONTROL Type]**
* **[!UICONTROL Dernière Modification]**

Le lien **[!UICONTROL Afficher tous les détails]** de la carte affiche les attributs d’une offre de code et les activités qui y font référence, y compris les **[!UICONTROL Activités en direct]** et **[!UICONTROL Activités inactives]**. Ces informations permettent d’éviter tout impact sur les autres activités lorsqu’une offre est modifiée. Elle ne s’applique pas aux offres d’image.

### Autres actions

Les actions disponibles pour **[!UICONTROL Offres de code]** et pour **[!UICONTROL Offres d’image]** diffèrent légèrement.

#### [!UICONTROL Offre de code]

L’icône **[!UICONTROL Plus d’actions]** (![Icône Plus d’actions](/help/main/assets/icons/MoreSmallList.svg) ) en regard d’un nom d’offre ouvre un menu d’actions rapides. Les actions suivantes sont disponibles, selon les autorisations et le statut de l&#39;offre :

* **[!UICONTROL Modifier]**
* **[!UICONTROL Copier]**
* **[!UICONTROL Supprimer]**
* **[!UICONTROL Déplacer]** : pour déplacer un ou plusieurs éléments dans un dossier, cliquez sur **[!UICONTROL Déplacer]** en regard de l&#39;élément, cliquez sur le dossier, puis cliquez sur **[!UICONTROL Déplacer]**.

Les autorisations déterminent les options qui s’affichent. Par exemple, un utilisateur disposant des autorisations **[!UICONTROL Observateur]** ne dispose pas des droits d’utilisation de l’option **[!UICONTROL Copier]**.

Pour plus d&#39;informations sur les tâches disponibles pour les offres et les dossiers, consultez [Utilisation du contenu de la bibliothèque](/help/main/c-experiences/c-manage-content/assets-working.md).

#### [!UICONTROL Offre Image]

Dans l’onglet **[!UICONTROL Offres d’image]**, passez la souris sur l’offre ou le dossier d’images, puis cliquez sur l’icône de la tâche. Les options disponibles sont les suivantes :

* **[!UICONTROL Select]**
* **[!UICONTROL Téléchargement]**
* **[!UICONTROL Afficher les propriétés]**
* **[!UICONTROL Autres Actions]**
* **[!UICONTROL Modifier]**
* **[!UICONTROL Annoter]**
* **[!UICONTROL Copier]**

Pour plus d&#39;informations sur les tâches disponibles pour les offres et les dossiers, consultez [Utilisation du contenu de la bibliothèque](/help/main/c-experiences/c-manage-content/assets-working.md).

>[!NOTE]
>
>Les offres d’image ne font pas partie du modèle [Autorisations des utilisateurs d’entreprise](/help/main/administrating-target/c-user-management/property-channel/property-channel.md).

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-manage-content.md}}
