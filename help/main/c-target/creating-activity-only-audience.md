---
keywords: audience;règles d’audience;créer une audience;création d’audience;activité unique;ad hoc
description: Découvrez comment créer des audiences d'activité unique dans Adobe [!DNL Target], destinées à une utilisation unique.
title: Puis-je créer une audience à utiliser une seule fois ?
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
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '479'
ht-degree: 30%
---
# Création d’une audience d’activité unique

Créez des audiences d&#39;activité uniquement à partir du workflow guidé en trois étapes [!DNL Adobe Target] lors de la création d&#39;une activité. Ces audiences ad hoc peuvent être utilisées à d’autres endroits au sein de la même activité, mais ne sont pas stockées dans la **[!UICONTROL Bibliothèque d’audiences]** pour une utilisation dans d’autres activités.

Les audiences d’activité uniques présentent les avantages suivants :

* Vous pouvez utiliser des audiences d’activité uniquement pour créer une audience que vous souhaitez utiliser une seule fois et que vous ne souhaitez pas stocker dans la **[!UICONTROL Bibliothèque d’audiences]**. Les audiences d’activité uniquement permettent d’éviter que la **[!UICONTROL bibliothèque d’audiences]** ne soit encombrée d’audiences que vous ne souhaitez plus jamais utiliser.
* Les audiences d’activité uniquement ne sont pas visibles dans la **[!UICONTROL bibliothèque d’audiences]**. Comme ces audiences ne sont pas visibles dans la bibliothèque , elles sont protégées des modifications indésirables par d’autres membres de votre organisation.

1. Lors de la création d’une [activité](/help/main/c-activities/activities.md), sur la page **[!UICONTROL Ciblage]**, cliquez sur les trois points de suspension verticaux, puis sur **[!UICONTROL Remplacer l’audience]**.

   ![Résultat d’étape](assets/edit_audience.png)

1. Cliquez sur **[!UICONTROL Créer une audience]**.

1. Cliquez sur **[!UICONTROL Cette activité uniquement]**.

   ![image aud d’activité seule](assets/activity-only-aud.png)

1. Saisissez un nom d’audience descriptif.
1. Faites glisser et déposez les attributs souhaités dans le créateur d’audiences.

   Les règles permettent de limiter votre audience à un sous-ensemble de visiteurs de votre site. Chaque type de règle possède ses propres paramètres. Voir [Catégories d’audiences](/help/main/c-target/c-audiences/c-target-rules/target-rules.md#concept_E3A77E42F1644503A829B5107B20880D) pour plus d’informations sur la configuration de chaque type de règle d’audience.

1. Cliquez sur **[!UICONTROL Done]** (Terminé).

## Considérations

Gardez les informations suivantes à l’esprit lorsque vous travaillez avec des audiences d’activité uniques :

* Vous pouvez créer des audiences d’activité uniquement dans le **[!UICONTROL compositeur d’expérience visuelle]** (VEC) ou dans le **[!UICONTROL compositeur d’expérience d’après les formulaires]**. Cette fonctionnalité remplace les règles d’affinement dans les versions précédentes de [!DNL Target].
* Vous pouvez créer une activité à stocker dans la **[!UICONTROL bibliothèque d’audiences]** pour la réutiliser dans d’autres activités ou créer une audience d’activité unique. Une fois l’audience enregistrée, vous ne pouvez plus modifier le type d’audience.
* Les perfectionnements pour les activités existantes sont transférés vers les audiences d’activité uniques.
* Les audiences d’activité uniquement ont un statut de **[!UICONTROL Utilisé]** ou **[!UICONTROL Inutilisé]**. Les audiences d’activité uniques non utilisées s’affichent jusqu’à ce que l’activité soit enregistrée. Si elles sont toujours non utilisées lorsque vous enregistrez l’activité, un message d’avertissement vous informe que les audiences d’activité non utilisées seront supprimées.
* Vous pouvez afficher les détails de la définition de l’audience sur une carte contextuelle accessible depuis le sélecteur d’audiences, sans ouvrir l’audience.
* Vous pouvez [combiner plusieurs audiences](/help/main/c-target/combining-multiple-audiences.md#concept_A7386F1EA4394BD2AB72399C225981E5) pour créer des audiences d’activité uniquement.
* Les audiences d’activité uniquement ne prennent pas en charge les règles d’exclusion.

  Vous pouvez utiliser les alternatives suivantes pour utiliser les règles d’exclusion :

  * [Créez et utilisez une audience de bibliothèque](/help/main/c-target/c-audiences/create-audience.md) au lieu d’une audience d’activité unique.
  * [Combinez plusieurs audiences de bibliothèque](/help/main/c-target/combining-multiple-audiences.md#concept_A7386F1EA4394BD2AB72399C225981E5) (jusqu’à 20) en une audience d’activité unique. Lors de la combinaison d’audiences, les règles d’inclusion et d’exclusion dans les audiences individuelles de la bibliothèque peuvent être utilisées même lorsque l’audience combinée est enregistrée en tant qu’audience d’activité uniquement.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-creating-activity-only-audience.md}}
