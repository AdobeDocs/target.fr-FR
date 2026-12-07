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
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '927'
ht-degree: 11%
---
# Combinaison de plusieurs audiences {#combine-audiences}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment combiner plusieurs audiences à la volée pour créer une audience ad hoc et où commencer la combinaison dans une activité.

>[!ENDSHADEBOX]

Combinez plusieurs audiences (y compris [!DNL Adobe Experience Cloud], [!DNL Adobe Experience Platform] et [!DNL Target] audiences) à la volée pour créer des audiences ad hoc. Vous pouvez également créer des règles d’exclusion et exclure des audiences d’une règle.

>[!NOTE]
>
>La source [!DNL Adobe Experience Platform] est disponible pour tous les clients [!DNL Target] qui utilisent le [SDK Web Adobe Experience Platform](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=en){target=_blank}. Les audiences disponibles à partir de [!DNL Adobe Experience Platform] peuvent être utilisées telles quelles ou combinées avec des audiences existantes, comme expliqué sur cette page.
>
>Pour plus d&#39;informations, consultez [Utilisation des audiences de Adobe Experience Platform](/help/main/c-target/c-audiences/audiences.md#aep).

Par exemple, une audience « Nouveaux visiteurs » et une audience « Utilisateurs Chrome » peuvent être combinées pour une activité spécifique afin de cibler les nouveaux visiteurs à l’aide des navigateurs Chrome. Au lieu de créer une troisième audience et de la stocker dans la bibliothèque **[!UICONTROL Audiences]**, les deux audiences peuvent être combinées lors de la création de l’activité ou de la modification d’une activité existante.

Autre exemple : tous les clients fidèles peuvent être ciblés en incluant une audience [!DNL Audience Manager] spécifique pour le statut de fidélité et en la combinant avec une audience [!DNL Target] composée de personnes inscrites au programme de fidélité au cours de la session en cours. La combinaison de ces deux audiences est plus facile que la création d’une troisième audience permanente.

Jusqu’à 20 audiences peuvent être combinées à l’aide des opérateurs AND et OR. Les audiences combinées peuvent être créées et utilisées à divers endroits dans l’interface utilisateur de [!DNL Target].

## Combiner les audiences {#combine}

Combinez les audiences de la page **[!UICONTROL Ajouter une audience]** pour créer une audience ad hoc qui n’est pas stockée dans la bibliothèque **[!UICONTROL Audiences]**. Pour connaître les emplacements d’où s’ouvre cette page, voir [Ouvrir la page Ajouter une audience](#open-add-audience).

1. Sur la page **[!UICONTROL Ajouter une audience]**, cliquez sur **[!UICONTROL Combiner plusieurs audiences]** dans le coin supérieur droit.

   ![Résultat d’étape](assets/combine_multiple_audiences2.png)

1. Faites glisser et déposez les **[!UICONTROL audiences]** que vous souhaitez combiner.

   ![Résultat d’étape](assets/combine_multiple_audiences1.png)

1. Attribuez un nom explicite à l’audience combinée, puis cliquez sur **[!UICONTROL Terminé]**.

### Ajouter une audience à une section {#add-to-section}

Utilisez la fonctionnalité de glisser-déposer pour ajouter des audiences dans une section existante en tant que bloc de création de niveau 2.

Par exemple, pour inclure des utilisateurs Safari dans l’audience combinée de l’exemple précédent, recherchez et faites glisser l’audience « Safari Browser » dans la zone « Firefox Browser » sur le côté droit, comme dans l’exemple suivant :

![image combine_multiple_audiences3](assets/combine_multiple_audiences3.png)

L’opérateur entre les deux audiences de type navigateur est « AND ». Sélectionnez la liste déroulante **[!UICONTROL Et]** et remplacez-la par « OU » pour créer une audience combinée pour les nouveaux visiteurs utilisant Firefox ou Safari. Veillez à ne pas créer de règles qui excluent tous les membres potentiels de l’audience. Par exemple, il n’est pas possible de visiter une page en utilisant simultanément Firefox et Safari.

>[!NOTE]
>
>L’opérateur (AND ou OR) doit rester identique à la combinaison des audiences. Les opérateurs ne peuvent pas être mélangés.

### Ajouter une exclusion à une règle {#add-exclusion}

Pour ajouter une exclusion à une règle, cliquez sur **[!UICONTROL Exclure]**.

![image &lbrace;combine_multiple_audiences3a](assets/combine_multiple_audiences3a.png)

Glissez-déposez une audience. Par exemple, pour exclure les visiteurs des États-Unis des nouveaux visiteurs, faites glisser l’audience Marché : États-Unis dans la zone.

Cette audience combinée inclut tous les nouveaux visiteurs du site (à l’exclusion de ceux de San Francisco) utilisant Safari ou Firefox.

### Exclure une audience d’une règle {#exclude-audience}

Pour exclure une audience d’une règle, cliquez sur **[!UICONTROL Exclusion]** > **[!UICONTROL Exclure cette audience]**.

Par exemple, une audience combinée peut inclure tous les nouveaux visiteurs du site, à l’exclusion de ceux qui utilisent Firefox. L’exclusion de visiteurs à l’aide de Firefox est plus facile et plus rapide que la création d’une audience combinée incluant explicitement plusieurs navigateurs (Safari, Chrome et Internet Explorer), mais n’incluant pas Firefox.

## Ouvrez la page [!UICONTROL Ajouter une audience] {#open-add-audience}

La page **[!UICONTROL Ajouter une audience]** s’ouvre à partir de plusieurs emplacements dans une activité. Après son ouverture, continuez avec [Combinaison d’audiences](#combine).

### Lors de la création d’une activité {#open-creating}

Une audience combinée ad hoc peut être créée sur la page **[!UICONTROL Ciblage]** de l’activité au cours du workflow guidé en trois étapes.

1. Lors de la création d’une [activité](/help/main/c-activities/activities.md), sur la page **[!UICONTROL Ciblage]**, cliquez sur les trois points de suspension verticaux, puis sur **[!UICONTROL Remplacer l’audience]**.

   ![Résultat d’étape](assets/edit_audience.png)

### À utiliser dans le ciblage des mesures {#open-metric}

Une audience combinée ad hoc peut être créée sur la page **[!UICONTROL Objectifs et paramètres]** de l’activité à utiliser dans le ciblage des mesures. Les étapes suivantes créent un ciblage basé sur la conversion à l’aide d’une audience combinée.

1. Lors de la modification ou de la création d’une [activité](/help/main/c-activities/activities.md), sur la page **[!UICONTROL Objectifs et paramètres]**, sélectionnez **[!UICONTROL Conversion]** pour la mesure de succès, puis **[!UICONTROL A affiché une mbox]** comme action.

1. Sélectionnez la mbox souhaitée dans le champ **[!UICONTROL Rechercher une mbox]**.

   ![image combine_multiple_audiences4](assets/combine_multiple_audiences4.png)

1. Cliquez sur l’engrenage, puis sur **[!UICONTROL Ajouter le ciblage d’audience]**.

1. Cliquez sur le lien **[!UICONTROL Ajouter une audience/condition de ciblage]** pour afficher la boîte de dialogue **[!UICONTROL Ajouter une audience]**.

   image ![combine_multiple_audiences5](assets/combine_multiple_audiences5.png)

### À utiliser dans les rapports {#open-reporting}

Une audience combinée ad hoc peut être créée sur la page **[!UICONTROL Objectifs et paramètres]** de l’activité à utiliser dans les rapports.

1. Lors de la modification ou de la création d’une [activité](/help/main/c-activities/activities.md), sur la page **[!UICONTROL Objectifs et paramètres]**, cliquez sur l’icône **[!UICONTROL Ajouter une audience]** pour afficher la page **[!UICONTROL Ajouter une audience]**.

   image ![combine_multiple_audiences6](assets/combine_multiple_audiences6.png)

### Lors de la modification d’une activité {#open-editing}

Il est possible de créer une audience combinée ad hoc lors de la modification d’une activité existante.

1. Ouvrez l’activité pour la modifier de l’une des manières suivantes :

   * Dans la page **[!UICONTROL Activités]**, passez la souris sur l’activité souhaitée, puis cliquez sur l’icône **[!UICONTROL Modifier.]**
   * Cliquez sur l’activité souhaitée pour l’ouvrir, puis cliquez sur **[!UICONTROL Modifier l’activité]**.

1. Cliquez Sur **[!UICONTROL Configurer]** > **[!UICONTROL Audiences]** > **[!UICONTROL Audiences Multiples]**.

   ![Configurer > Audiences > Audiences multiples](assets/combine_multiple_audiences7.png)

1. Cliquez sur l’icône Plus d’options (trois points de suspension verticaux) à côté de l’audience actuelle de l’activité, puis cliquez sur **[!UICONTROL Modifier l’audience]**.

   ![Changer l’audience](assets/combine_multiple_audiences8.png)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-combining-multiple-audiences.md}}
