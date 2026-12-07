---
keywords: audience;propension;attribut de profil;comparer;comparaison;créer une audience;création d’audience
description: Découvrez comment définir une audience pour comparer deux attributs de profil.
title: Puis-je comparer deux attributs de profil à utiliser dans les audiences ?
feature: Audiences
role: User
level: Intermediate
exl-id: 033e90f1-5a05-4fce-a520-68826860a908
TQID: https://experienceleague.adobe.com/ri17ME4xHa-HoBjcwOg4fnG7QwIoy2r9Pa3-tB-ECJ8
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '447'
ht-degree: 25%
---
# Création d’une audience de comparaison d’attributs de profil {#profile-attribute-comparison-audience}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment définir une audience qui compare dynamiquement les valeurs de deux attributs de profil.

>[!ENDSHADEBOX]

Définissez une audience dans [!DNL Adobe Target] pour comparer deux attributs de profil, soit pour la [bibliothèque d’audiences](/help/main/c-target/c-audiences/audiences.md), soit comme une [audience d’activité seule](/help/main/c-target/creating-activity-only-audience.md). Les opérateurs tels que supérieur, inférieur ou égal à comparent dynamiquement les valeurs de deux attributs de profil différents.

>[!NOTE]
>
>Cette fonctionnalité est disponible uniquement pour la catégorie [**[!UICONTROL Profil du visiteur]**](/help/main/c-target/c-audiences/c-target-rules/visitor-profile.md#visitor-profile).

## Quand utiliser une comparaison d’attributs de profil {#when-to-use}

Si l’une des règles d’une audience utilise la catégorie **[!UICONTROL Profil du visiteur]**, la règle peut être basée sur une valeur spécifique d’un attribut de profil du visiteur ou elle peut comparer la valeur de cet attribut à un autre attribut de profil du visiteur.

Par exemple, une société de meubles a chargé deux scores de propension des clients dans [!DNL Target] :

* Probabilité d’acheter du mobilier de salle à manger dans les 90 prochains jours
* Probabilité d’acheter du mobilier de salon dans les 90 prochains jours

Une audience peut être définie comme la propension à acheter des meubles de salle à manger étant supérieure à la propension à acheter des meubles de salon. [!DNL Target] compare ensuite de manière dynamique les scores de propension de la salle à manger et du salon d’un visiteur spécifique afin de déterminer s’il est admissible pour cette audience.

Pour plus d&#39;informations, voir [Méthodes de transfert de données dans Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=fr){target=_blank}.

## Création d’une audience de comparaison d’attributs de profil {#create}

Créez l’audience pour comparer dynamiquement deux attributs du profil du visiteur, de sorte que les visiteurs soient qualifiés en fonction de la relation entre leurs propres valeurs.

1. Cliquez Sur **[!UICONTROL Audiences]** > **[!UICONTROL Créer Une Audience]**.
1. Nommez l’audience et ajoutez une description facultative.
1. Faites glisser **[!UICONTROL Profil du visiteur]** dans le volet du créateur d’audiences.
1. Dans la liste déroulante **[!UICONTROL Profil du visiteur]**, choisissez un attribut.

   ![Score de propension 1](assets/propensity_score_1.png)

1. Choisissez l’évaluateur.

   ![Score de propension 2](assets/propensity_score_2.png)

1. Dans la liste déroulante **[!UICONTROL Choisir un type de comparaison]**, choisissez **[!UICONTROL Attribut]**.

   Le type de comparaison « valeur statique » compare l’attribut de profil du visiteur à des valeurs spécifiques.

   ![Score de propension 3](assets/propensity_score_3.png)

   >[!NOTE]
   >
   >Les catégories de profil du visiteur par défaut, par exemple Nouveau visiteur ou Visiteur récurrent, prennent uniquement en charge l’option de valeur statique. Les options de comparaison dynamique ne sont pas disponibles pour les catégories par défaut. Les autres exemples où les options de comparaison dynamique ne sont pas disponibles incluent « Première page de la session », « Pas dans d’autres tests », « Pas la première page de la session » et « Affinité catégorielle ».

1. Sélectionnez l’attribut supplémentaire à comparer à l’attribut initial.

   ![image propension_score_4](assets/propensity_score_4.png)

1. Cliquez sur **[!UICONTROL Done]** (Terminé).

## Vidéo de formation {#training-video}

+++ Comparaison des attributs de profil

Regardez la vidéo suivante pour plus d’informations et un scénario dans lequel cette fonctionnalité peut être utilisée :

>[!VIDEO](https://video.tv.adobe.com/v/328089?captions=fre_fr)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-creating-a-profile-attribute-comparison-audience.md}}
