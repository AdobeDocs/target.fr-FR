---
keywords: audience;règles d’audience;créer une audience;création d’audience;activité unique;ad hoc
description: Découvrez comment créer, dans Adobe Target, des audiences réservées à une seule activité.
title: Création d’une audience d’activité unique
feature: Audiences
role: User
level: Intermediate
exl-id: 5fe0507a-75d1-47bc-a941-8c8eeeaf3b75
TQID: https://experienceleague.adobe.com/IWQT8Lw7uXxY8znUlzOIB-92M2sdjvMj91Ut-gAvZVU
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
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '499'
ht-degree: 15%
---
# Création d’une audience d’activité unique {#activity-only-audience}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer une audience qui n’est utilisée que dans une seule activité et ce qu’il faut prendre en compte lorsque vous travaillez avec des audiences d’activité unique.

>[!ENDSHADEBOX]

Les audiences d’activité uniquement sont créées dans le workflow guidé en trois étapes [!DNL Adobe Target] lors de la création d’une activité. Ces audiences ad hoc peuvent être réutilisées dans la même activité, mais elles ne sont pas stockées dans la **[!UICONTROL Bibliothèque d’audiences]**. Par conséquent, d’autres activités ne peuvent pas les utiliser.

Les audiences d’activité uniques présentent les avantages suivants :

* Elles sont utiles lorsqu’une audience n’est nécessaire qu’une seule fois. Elles évitent que la **[!UICONTROL bibliothèque d’audiences]** ne soit encombrée d’audiences qui ne seront plus jamais utilisées.
* Ils ne sont pas visibles dans la **[!UICONTROL bibliothèque d’audiences]**, de sorte qu’ils sont protégés contre les modifications indésirables par d’autres membres de l’organisation.

## Création d’une audience d’activité unique {#create}

Créez une audience d’activité unique lorsque l’audience n’est nécessaire que dans une seule activité, afin qu’elle ne soit pas stockée dans la **[!UICONTROL bibliothèque d’audiences]** et ne puisse pas être modifiée par d’autres membres de l’organisation.

1. Lors de la création d’une [activité](/help/main/c-activities/activities.md), sur la page **[!UICONTROL Ciblage]**, sélectionnez votre audience et cliquez sur **[!UICONTROL Remplacer l’audience]** dans le menu du volet de droite.

   ![Option de remplacement d’une audience](assets/edit_audience.png)

1. Cliquez sur **[!UICONTROL Créer une audience]**.

1. Cliquez sur **[!UICONTROL Cette activité uniquement]**.

   ![Option pour cette activité uniquement](assets/activity-only-aud.png)

1. Saisissez un nom d’audience descriptif.

1. Faites glisser et déposez les attributs souhaités dans le créateur d’audiences.

   Les règles permettent de limiter l’audience à un sous-ensemble des visiteurs du site. Chaque type de règle possède ses propres paramètres. Pour plus d&#39;informations, voir [Catégories d&#39;audiences](/help/main/c-target/c-audiences/c-target-rules/target-rules.md#get-started-categories).

1. Cliquez sur **[!UICONTROL Done]** (Terminé).

## Considérations {#considerations}

Gardez les informations suivantes à l’esprit lorsque vous travaillez avec des audiences d’activité uniquement.

### Où les audiences d’activité unique sont créées {#where-created}

* Les audiences d’activité uniquement peuvent être créées dans le **[!UICONTROL compositeur d’expérience visuelle]** (VEC) ou dans le **[!UICONTROL compositeur d’expérience d’après les formulaires]**. Cette fonctionnalité remplace les règles d’affinement dans les versions précédentes de [!DNL Target].
* Les perfectionnements pour les activités existantes sont transférés vers les audiences d’activité uniques.
* Le type d’une audience (de bibliothèque ou d’activité uniquement) ne peut pas être modifié une fois l’audience enregistrée.

### Statut et visibilité {#status}

* Les audiences d’activité uniquement ont un statut de **[!UICONTROL Utilisé]** ou **[!UICONTROL Inutilisé]**. Les audiences d’activité uniques non utilisées s’affichent jusqu’à ce que l’activité soit enregistrée. Si une audience n’est pas utilisée lors de l’enregistrement de l’activité, un message d’avertissement indique que les audiences d’activité uniquement inutilisées seront supprimées.
* Les détails de la définition de l’audience peuvent être affichés sur une carte pop-up accessible à partir du sélecteur d’audience, sans ouvrir l’audience.

### Combinaison d’audiences et exclusion de règles {#combine-exclude}

* Plusieurs audiences peuvent être [combinées](/help/main/c-target/combining-multiple-audiences.md#combine-audiences) pour créer des audiences d’activité uniquement.
* Les audiences d’activité uniquement ne prennent pas en charge les règles d’exclusion. Les alternatives suivantes permettent l’utilisation de règles d’exclusion :

  * [Créez et utilisez une audience de bibliothèque](/help/main/c-target/c-audiences/create-audience.md) au lieu d’une audience d’activité unique.
  * [Combinez plusieurs audiences de bibliothèque](/help/main/c-target/combining-multiple-audiences.md#combine-audiences) (jusqu’à 20) en une audience d’activité unique. Lors de la combinaison d’audiences, les règles d’inclusion et d’exclusion dans les audiences individuelles de la bibliothèque peuvent être utilisées même lorsque l’audience combinée est enregistrée en tant qu’audience d’activité uniquement.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-creating-activity-only-audience.md}}
