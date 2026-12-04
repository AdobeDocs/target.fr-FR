---
keywords: offre json;créer une offre json
description: Découvrez comment créer des offres JSON dans [!DNL Adobe Target] et comment récupérer leur contenu dans une page ou une application.
title: Création d’offres JSON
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
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '540'
ht-degree: 3%
---
# Création d’offres JSON {#create-json-offers}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer des offres JSON dans [!DNL Adobe Target] et comment récupérer leur contenu dans une page ou une application.

>[!ENDSHADEBOX]

Les offres JSON sont créées dans la **[!UICONTROL bibliothèque des offres]** sur [!DNL Adobe Target] pour être utilisées dans le **[!UICONTROL compositeur d’expérience d’après les formulaires]**. Dans les activités basées sur des formulaires, elles prennent en charge les cas d’utilisation où la prise de décision [!DNL Target] doit envoyer une offre au format JSON, pour une consommation dans un framework SPA ou dans des intégrations côté serveur.

## Considérations relatives aux fichiers JSON

Les informations suivantes s’appliquent aux offres JSON :

* Actuellement, les offres JSON sont disponibles uniquement pour les activités de **[!UICONTROL test A/B]**, **[!UICONTROL Automated Personalization]** (AP) et **[!UICONTROL ciblage d’expérience]** (XT).
* Les offres JSON ne peuvent être utilisées que dans les [activités basées sur des formulaires](/help/main/c-experiences/form-experience-composer.md).
* Les offres JSON peuvent être récupérées directement avec les [API côté serveur et les SDK Mobile Node.js, Java, .NET et Python](https://experienceleague.adobe.com/en/docs/target-dev/developer/server-side/server-side-overview){target=_blank}.
* Dans le navigateur, les offres JSON ne peuvent être récupérées qu’avec at.js 1.2.3 ou une version ultérieure, via [getOffer()](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffer){target=_blank}, en filtrant les actions sur l’action `setJson`.
* Les offres JSON sont diffusées sous forme d’objets JSON natifs plutôt que de chaînes. Les consommateurs de ces objets n’ont plus besoin de les traiter comme des chaînes et de les convertir en objets JSON.
* Contrairement à d’autres offres telles que les offres HTML, les offres JSON ne sont pas appliquées automatiquement, car elles sont non visuelles. Les développeurs doivent écrire du code qui obtient explicitement l’offre avec [getOffer()](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffer){target=_blank}.

## Créer une offre JSON {#section_BB9C72D59DEA4EFB97A906AE7569AD7A}

Une offre JSON contient le contenu JSON que la prise de décision [!DNL Target] envoie à un framework SPA ou à une intégration côté serveur.

1. Cliquez Sur **[!UICONTROL Offres]** > **[!UICONTROL Offres De Code]**.

1. Cliquez sur **[!UICONTROL Créer une offre]** > **[!UICONTROL Offre JSON]**.

   ![Boîte de dialogue Modifier l’offre de redirection avec une offre de redirection sélectionnée et le bouton Ajouter](assets/json_offer.png)

1. Saisissez le nom de l’offre.

1. (Conditionnel) Pour un [[!DNL Target Premium] compte](/help/main/c-intro/intro.md#premium), sélectionnez l’[espace de travail](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms).
1. (Conditionnel) Sélectionnez les attributs de profil.

   Les attributs de profil Real-Time CDP peuvent être partagés avec [!DNL Target] pour être utilisés dans les offres HTML et JSON. Voir [Partager les attributs de profil Real-Time CDP avec [!DNL Target]](/help/main/c-integrating-target-with-mac/integrating-with-rtcdp.md#rtcdp-profile-attributes).

1. Saisissez ou collez le code JSON dans la zone **[!UICONTROL Code]**.

   ![Boîte de dialogue Créer une offre JSON avec les champs Nom et Workspace, la liste Attributs de profil avec les dossiers Adobe Experience Platform et Adobe Target, et la zone Code](/help/main/c-experiences/c-manage-content/assets/json-example.png)

1. Cliquez sur **[!UICONTROL Créer]**.

Pour afficher uniquement les offres JSON dans la bibliothèque **[!UICONTROL Offres]**, cliquez sur l’icône **[!UICONTROL Afficher les filtres]** ( ![Afficher l’icône Filtres](/help/main/assets/icons/Filter.svg) ), puis cochez la case **[!UICONTROL Offres JSON]**.

## Structure du tableau d’actions {#section_A54F7BB2B55D4B7ABCD5002E0C72D8C9}

Les offres JSON ne sont prises en charge que dans les activités créées avec le [Compositeur d’expérience d’après les formulaires](/help/main/c-experiences/form-experience-composer.md). Actuellement, les offres JSON ne peuvent être utilisées que par le biais d’appels directs à l’API ou à SDK.

Les actions transmises au rappel de succès sont un tableau d’objets . Par exemple, une seule offre JSON peut avoir le contenu suivant :

```json
{ 
  "demo": {"a": 1, "b": 2} 
}
```

Le tableau d’actions présente alors la structure suivante :

```javascript
[ 
 { 
   action: "setJson", 
   content: [{ 
     "demo": {"a": 1, "b": 2} 
   }] 
 }  
]
```

Pour extraire l’offre JSON, effectuez une itération au sein des actions, recherchez l’action avec l’action `setJson`, puis effectuez une itération au sein du tableau de contenu.

## Exemple : accéder à un attribut {#section_85B07907B51A43239C8E3498EF58B1E5}

Dans cet exemple, l’offre JSON suivante est diffusée à une page web :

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

Le code suivant accède à l&#39;attribut `greeting` :

```javascript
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

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-create-json-offer.md}}
