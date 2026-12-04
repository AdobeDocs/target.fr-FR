---
keywords: audience;règles d’audience;combiner des audiences;exclusion;ajouter une exclusion;exclure;combinaison d’audiences;audience adhoc;audience ad hoc
description: Découvrez comment combiner plusieurs audiences (y compris des audiences Adobe Experience Cloud et [!DNL Target] audiences) à la volée pour créer des audiences ad hoc.
title: Puis-je combiner plusieurs audiences pour créer une nouvelle audience ?
feature: Audiences
role: User
level: Intermediate
exl-id: 1d9bff9c-f63b-4e15-9809-71b046158b71
TQID: https://experienceleague.adobe.com/Y46Mlx-YgD1-N5U9tC4stYJeS0SfOpTJ87TAhTrSPQc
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
source-wordcount: '965'
ht-degree: 58%
---
# Combinaison de plusieurs audiences

Combinez plusieurs audiences (y compris [!DNL Adobe Experience Cloud], [!DNL Adobe Experience Platform] et [!DNL Target] audiences) à la volée pour créer des audiences ad hoc. Vous pouvez également créer des règles d’exclusion et exclure des audiences d’une règle.

>[!NOTE]
>
>La source [!DNL Adobe Experience Platform] est disponible pour tous les clients [!DNL Target] qui utilisent le [SDK Web Adobe Experience Platform](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=en){target=_blank}. Les audiences disponibles à partir de [!DNL Adobe Experience Platform] peuvent être utilisées telles quelles ou combinées avec des audiences existantes, comme expliqué dans cette rubrique.
>
>Pour plus d&#39;informations, consultez [Utilisation des audiences de Adobe Experience Platform](/help/main/c-target/c-audiences/audiences.md#aep).

Supposons que vous ayez une audience « Nouveaux visiteurs » et une audience « Utilisateurs Chrome ». Pour une activité spécifique, vous pouvez combiner ces audiences existantes aux nouveaux visiteurs Target utilisant un navigateur Chrome. Au lieu de créer une troisième audience et de la stocker dans la bibliothèque **[!UICONTROL Audiences]**, vous pouvez combiner ces deux audiences lors de la création d’une nouvelle activité ou de la modification d’une activité existante.

Autre exemple : vous pouvez cibler tous les clients fidèles. Par exemple, vous pouvez inclure une audience [!DNL Audience Manager] spécifique pour le statut de fidélité et la combiner avec une audience [!DNL Target] composée de personnes inscrites à votre programme de fidélité au cours de la session en cours. La combinaison de ces deux audiences est plus facile que la création d’une troisième audience permanente.

Vous pouvez combiner jusqu’à 20 audiences à l’aide des opérateurs ET et OU.

Vous pouvez créer et utiliser des audiences combinées à différents endroits dans l’interface utilisateur [!DNL Target].

## Créer une audience combinée lors de la création d’une activité {#section_2F1CE9434CC04174B4BA2BFC89B85D77}

Vous pouvez créer une audience combinée ad hoc sur la page **[!UICONTROL Target]** de l’activité au cours du processus assisté en trois étapes.

1. Lors de la création d’une [activité](/help/main/c-activities/activities.md), sur la page **[!UICONTROL Ciblage]**, cliquez sur les trois points de suspension verticaux, puis sur **[!UICONTROL Remplacer l’audience]**.

   ![Résultat d’étape](assets/edit_audience.png)

1. Dans la page **[!UICONTROL Choisir le public]**, activez les cases à cocher des audiences que vous souhaitez utiliser comme blocs élémentaires pour votre audience combinée.

   Utilisez la zone **[!UICONTROL Rechercher des audiences]** pour affiner votre recherche de l’audience souhaitée.

   ![Résultat d’étape](assets/combine_multiple_audiences1.png)

1. Cliquez sur **[!UICONTROL Combiner plusieurs audiences]** dans le coin supérieur droit.

   ![Résultat d’étape](assets/combine_multiple_audiences2.png)

1. (Facultatif) Modifiez la nouvelle audience combinée à votre gré.

   La boîte de dialogue **[!UICONTROL Changer l’audience]** vous permet de faire glisser des blocs élémentaires d’audience supplémentaires depuis la gauche vers la nouvelle audience combinée. Vous pouvez également ajouter des règles d’exclusion et exclure des audiences.

   1. Utilisez la fonctionnalité de glisser-déposer pour ajouter des audiences dans une section existante en tant que bloc de création de niveau 2.

      Par exemple, supposons que dans l’exemple précédent, vous souhaitiez à présent inclure les utilisateurs Safari à l’audience combinée. Recherchez l’audience « Navigateur Safari » et faites-la glisser dans la zone « Navigateur Firefox » à droite, comme dans l’exemple suivant :

      ![image combine_multiple_audiences3](assets/combine_multiple_audiences3.png)

      Notez que l’opérateur entre les deux audiences de type navigateur est « ET ». Sélectionnez la liste déroulante **[!UICONTROL Et]** et remplacez-la par « OU » pour créer une audience combinée pour les nouveaux visiteurs utilisant Firefox ou Safari. Veillez à ne pas créer de règles qui excluent tous les membres potentiels de l’audience. Par exemple, il n’est pas possible de visiter une page en utilisant simultanément Firefox et Safari.

      >[!NOTE]
      >
      >L’opérateur (ET ou OU) doit rester identique lorsque vous combinez des audiences. Vous ne pouvez pas mélanger les opérateurs.

   1. Pour ajouter une exclusion à une règle, cliquez sur **[!UICONTROL Exclure]**.

      ![image &lbrace;combine_multiple_audiences3a](assets/combine_multiple_audiences3a.png)

      Glissez-déposez une audience.

      Par exemple, pour exclure les visiteurs des États-Unis des nouveaux visiteurs, vous pouvez faire glisser l’audience Marché : États-Unis dans la zone.

      Cette audience combinée comprend tous les nouveaux visiteurs sur votre site (à l’exclusion de ceux de San Francisco) utilisant Safari ou Firefox.

   1. Pour exclure une audience d’une règle, cliquez sur **[!UICONTROL Exclusion]** > **[!UICONTROL Exclure cette audience]**.

      Vous pouvez par exemple créer une audience combinée qui comprend tous les nouveaux visiteurs sur votre site, à l’exclusion de ceux qui utilisent Firefox. Il est plus facile et plus rapide d’exclure les visiteurs utilisant Firefox que de créer une audience combinée qui inclut explicitement plusieurs navigateurs (Safari, Chrome et Internet Explorer), mais pas Firefox.

1. Attribuez un nom explicite à l’audience combinée, puis cliquez sur **[!UICONTROL Terminé]**.

## Créer une audience combinée à utiliser dans le ciblage des mesures {#section_A42E795AFCBD4575809C5942039910F0}

Vous pouvez créer une audience combinée ad hoc dans la page **[!UICONTROL Objectifs et paramètres]** de l’activité à utiliser dans le ciblage des mesures. Par exemple pour créer un ciblage basé sur la conversion avec une audience combinée :

1. Lors de la modification ou de la création d’une [activité](/help/main/c-activities/activities.md), sur la page **[!UICONTROL Objectifs et paramètres]**, sélectionnez **[!UICONTROL Conversion]** pour la mesure de succès, puis **[!UICONTROL A affiché une mbox]** comme action.
1. Sélectionnez la mbox souhaitée dans le champ **[!UICONTROL Rechercher une mbox]**.

   ![image combine_multiple_audiences4](assets/combine_multiple_audiences4.png)

1. Cliquez sur l’engrenage, puis sur **[!UICONTROL Ajouter le ciblage d’audience]**.
1. Cliquez sur le lien **[!UICONTROL Ajouter la condition de ciblage/audience]** pour afficher la boîte de dialogue **[!UICONTROL Choisir l’audience]**.

   image ![combine_multiple_audiences5](assets/combine_multiple_audiences5.png)

1. Passez à l’[étape 2](/help/main/c-target/combining-multiple-audiences.md#section_2F1CE9434CC04174B4BA2BFC89B85D77) de la section Créer une audience combinée lors de la création d’une activité afin de créer l’audience combinée.

## Créer une audience combinée à utiliser dans le compte rendu des performances {#section_4682D342EFBB43C38E54B99B3A1E14CD}

Vous pouvez créer une audience combinée ad hoc dans la page **[!UICONTROL Objectifs et paramètres]** de l’activité à utiliser dans les rapports.

1. Lors de la modification ou de la création d’une [activité](/help/main/c-activities/activities.md), sur la page **[!UICONTROL Objectifs et paramètres]**, cliquez sur l’icône **[!UICONTROL Ajouter une audience]** sous **[!UICONTROL Audiences pour le compte rendu des performances]** pour afficher la page **[!UICONTROL Choisir une audience]**.

   image ![combine_multiple_audiences6](assets/combine_multiple_audiences6.png)

1. Passez à l’[étape 2](/help/main/c-target/combining-multiple-audiences.md#section_2F1CE9434CC04174B4BA2BFC89B85D77) de la section Créer une audience combinée lors de la création d’une activité afin de créer l’audience combinée.

## Création d’une audience combinée lors de la modification d’une activité {#section_364A12CE96E04B61B7C18113AA586C2C}

Vous pouvez créer une audience combinée ad hoc lors de la modification d’une activité existante.

1. Dans la page **[!UICONTROL Activités]**, passez la souris sur l’activité souhaitée, puis cliquez sur l’icône **[!UICONTROL Modifier.]**

   Ou

   Cliquez sur l’activité souhaitée pour l’ouvrir, puis cliquez sur **[!UICONTROL Modifier l’activité]**.

1. Cliquez sur **[!UICONTROL Configurer]** > **[!UICONTROL Audiences]** > **[!UICONTROL Audiences multiples]**.

   ![Configurer > Audiences > Audiences multiples](assets/combine_multiple_audiences7.png)

1. Cliquez sur l’icône d’options supplémentaires (trois points alignés verticalement) en regard de l’audience actuelle de l’activité, puis cliquez sur **[!UICONTROL Changer d’audience]**.

   ![Changer l’audience](assets/combine_multiple_audiences8.png)

1. Passez à l’[étape 2](/help/main/c-target/combining-multiple-audiences.md#section_2F1CE9434CC04174B4BA2BFC89B85D77) de la section Créer une audience combinée lors de la création d’une activité afin de créer l’audience combinée.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-combining-multiple-audiences.md}}
