---
keywords: offre json;créer une offre json
description: Découvrez comment créer des offres JSON à utiliser dans le [!UICONTROL compositeur d’expérience d’après les formulaires].
title: Comment créer des offres JSON ?
feature: Experiences and Offers
role: User, Developer
level: Experienced
exl-id: 793665a4-4cd6-458f-8225-ba23e503a115
TQID: 'https://experienceleague.adobe.com/BI7N44iK4Ce2xOiz1vgh4O9efGZFAvK83RsL1368ItU'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 28d8fe7a7465ca7b725f504720045ec4bf0519d9
workflow-type: tm+mt
source-wordcount: '506'
ht-degree: 23%
---
# Création d’offres JSON

Créez des offres JSON dans la [!UICONTROL bibliothèque des offres] dans [!DNL Adobe Target] pour les utiliser dans le [!UICONTROL compositeur d’expérience d’après les formulaires].

Les offres JSON peuvent être utilisées dans les activités basées sur des formulaires afin de permettre les cas d’utilisation où la prise de décision [!DNL Target] est nécessaire pour envoyer une offre au format JSON pour une consommation dans le framework SPA ou les intégrations côté serveur.

## Considérations relatives aux fichiers JSON

Tenez compte des informations suivantes lorsque vous utilisez les offres JSON :

* Actuellement, les offres JSON sont disponibles uniquement pour les activités de [!UICONTROL test A/B], [!UICONTROL Automated Personalization] (AP) et [!UICONTROL ciblage d’expérience] (XT).
* Les offres JSON ne peuvent être utilisées que dans les [activités basées sur des formulaires](/help/main/c-experiences/form-experience-composer.md).
* Les offres JSON peuvent être récupérées directement lorsque vous utilisez les [API côté serveur et les SDK Node.js, Java, .NET et Python mobiles](https://experienceleague.adobe.com/en/docs/target-dev/developer/server-side/server-side-overview){target=_blank}.
* Dans le navigateur, les offres JSON peuvent uniquement être récupérées via at.js 1.2.3 (ou version ultérieure) et à l’aide de [getOffer()](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffer){target=_blank} en filtrant les actions à l’aide de l’action `setJson`.
* Les offres JSON sont diffusées sous forme d’objets JSON natifs plutôt que de chaînes. Les consommateurs de ces objets ne doivent plus traiter ces objets en tant que chaînes et les convertir en objets JSON.
* Contrairement aux autres offres (par exemple, les offres HTML), les offres JSON ne sont pas appliquées automatiquement parce qu’il s’agit d’offres non visuelles. Les développeurs doivent écrire du code pour obtenir explicitement l’offre à l’aide de [getOffer()](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffer){target=_blank}.

## Créer une offre JSON {#section_BB9C72D59DEA4EFB97A906AE7569AD7A}

1. Cliquez Sur **[!UICONTROL Offres]** > **[!UICONTROL Offres De Code]**.
1. Cliquez sur **[!UICONTROL Créer une offre]** > **[!UICONTROL Offre JSON]**.
1. Saisissez le nom de l’offre.
1. (Conditionnel) Si vous disposez d’un compte [[!DNL Target] Premium](/help/main/c-intro/intro.md#premium), choisissez l’[espace de travail](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#workspace) souhaité.
1. (Conditionnel) Sélectionnez les attributs de profil souhaités.
1. Saisissez ou copiez votre code JSON dans la zone **[!UICONTROL Code]**.
1. Cliquez sur **[!UICONTROL Créer]**.

## Exemple JSON {#section_A54F7BB2B55D4B7ABCD5002E0C72D8C9}

Les offres JSON ne sont prises en charge que dans les activités créées à l’aide du [Compositeur d’expérience d’après les formulaires](/help/main/c-experiences/form-experience-composer.md). Actuellement, la seule façon d’utiliser les offres JSON est par le biais d’appels directs API/SDK.

Voici un exemple :

![Boîte de dialogue Créer une offre JSON](/help/main/c-experiences/c-manage-content/assets/json-example.png)

Les actions transmises au rappel de succès constituent un tableau d’objets. En supposant que vous ayez une seule offre JSON, avec le contenu suivant :

```json
{ 
  "demo": {"a": 1, "b": 2} 
}
```

Le tableau d’actions présente la structure suivante :

```json
[ 
 { 
   action: "setJson", 
   content: [{ 
     "demo": {"a": 1, "b": 2} 
   }] 
 }  
]
```

Pour extraire l’offre JSON, vous effectuez une itération sur les actions et recherchez l’action avec l’action `setJson`, puis effectuez une itération sur le tableau de contenu.

## Cas d’utilisation {#section_85B07907B51A43239C8E3498EF58B1E5}

Supposons que l’offre JSON suivante soit diffusée sur votre page web :

```json
{ 
    "_id": "5a65d24d8fafc966921e9169", 
    "index": 0, 
    "guid": "7c006504-c6f7-468d-a46f-f72531ea454c", 
    "isActive": true, 
    "balance": "$2,075.06", 
    "picture": "https://placehold.it/32x32", 
    "tags": [ 
      "esse", 
      "commodo", 
      "excepteur"
    ], 
    "friends": [ 
      { 
        "id": 0, 
        "name": "Carla Lyons" 
      }, 
      { 
        "id": 1, 
        "name": "Ollie Mooney" 
      } 
    ], 
    "greeting": "Hello, Stephenson Fernandez! You have 4 unread messages.", 
    "favoriteFruit": "strawberry" 
} 
  
```

Le code suivant indique comment accéder à l’attribut « greeting » :

```json
adobe.target.getOffer({   
  "mbox": "name_of_mbox", 
  "params": {}, 
  "success": function(offer) {           
        console.log(offer[0].content[0].greeting); 
  },   
  "error": function(status, error) {           
      console.log('Error', status, error); 
  } 
});
```

## Exemple d’offre JSON à l’aide des attributs de profil Real-time CDP

Les attributs de profil Real-time CDP peuvent être partagés avec [!DNL Target] en vue d’être utilisés dans les offres HTML et JSON.

Pour plus d’informations, voir [Partager des attributs de profil Real-time CDP avec [!DNL Target]](/help/main/c-integrating-target-with-mac/integrating-with-rtcdp.md#rtcdp-profile-attributes).

## Filtrer les offres par type d’offre JSON {#section_52533555BCE6420C8A95EB4EB8907BDE}

Vous pouvez filtrer la bibliothèque [!UICONTROL Offres] par type d’offre JSON en cliquant sur l’icône **[!UICONTROL Afficher les filtres]** ( ![Afficher l’icône Filtres](/help/main/assets/icons/Filter.svg) ), puis en cochant la case **[!UICONTROL Offres JSON]**.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-create-json-offer.md}}
