---
keywords: données dynamiques ; ressources ; données ; offres ; offres personnalisées ; offres personnelles ; remplacer le jeton
description: Découvrez comment transmettre des données dynamiques dans les offres dans [!DNL Adobe Target].
title: Comment transmettre des données dynamiques aux offres ?
feature: Experiences and Offers
role: User, Developer
level: Intermediate
exl-id: b8f9c6eb-1000-41a2-aa3f-bc42c1ef5669
TQID: 'https://experienceleague.adobe.com/SzzxgYAYlWviRCrG-LhAixFJbgHEN73shrt7jZOmp4Y'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 28d8fe7a7465ca7b725f504720045ec4bf0519d9
workflow-type: tm+mt
source-wordcount: '548'
ht-degree: 55%
---
# Transmission de données dynamiques dans les offres

Vous pouvez afficher de manière dynamique les informations sur les visiteurs stockées dans le profil [!DNL Adobe Target]. De même, les informations sur l’activité (comme le nom de l’activité ou le nom de l’expérience) peuvent également être utilisées pour créer une offre unique qui renvoie dynamiquement un contenu personnalisé en fonction des intérêts du visiteur, du comportement passé et du profil global.

## Business cases

* Promotion d’une offre réduite pour « redéfinir » ou « reconstituer » le dernier produit acheté. Au lieu de créer une offre distincte pour chaque élément de votre catalogue, vous pouvez créer une offre avec du texte dynamique qui lit le « dernier produit acheté » depuis le profil et affiche un lien dans l’offre.
* Un visiteur arrive sur votre page d’entrée avec `keyword=world` `cup`. Vous affichez les termes *coupe du monde* dans l’offre.
* Personnalisez une étiquette de recommandations avec des informations telles que (1) le dernier article ajouté au panier d’un visiteur (Nike Air Max 1000), (2) la préférence de couleur du visiteur (noir) et (3) sa catégorie de chaussures préférée (hoodies). Exemple : « Accessoirisez vos « Nike Air Max 1000 » avec ces « sweat-shirts à capuche » « noirs » ! »

## Avantages techniques

Étant donné que les préférences, comportements et statuts spécifiques au visiteur peuvent être stockés dans son profil, vous pouvez répéter ce message lors de ses prochaines visites. Les offres dynamiques offrent une plus grande échelle en vous permettant de configurer une offre unique dans une activité qui affiche des messages personnalisés pour tous vos visiteurs. Le contenu de votre site web change automatiquement pour refléter les modifications des intentions du visiteur.

## Exemple

* `mboxCreate("landingpage"`, `"profile.keyword=World Cup");`

* Code offre HTML : `Get your ${profile.keyword} information here!`
* Les visiteurs voient : Obtenez vos informations sur la Coupe du Monde ici !

Les valeurs suivantes peuvent être « remplacées par un jeton » :

| Valeur | Exemples |
|--- |--- |
| Paramètres de profil internes à la mbox | `${profile.age}` |
| Paramètres de profil de script | `${user.lifetimeSpend}` |
| Paramètres mbox | `${mbox.favoriteColor}` |
| Informations sur la campagne | `${campaign.name}`, `${campaign.recipe.name}`, `${campaign.id}`, `${campaign.recipe.id}`, et `${campaign.recipe.trafficType}` |
| Identifiant visiteur unique | `${user.pcId}` |
| ID de session unique | `${user.sessionId}` |
| Première session du visiteur (vrai ou faux) | `${user.isFirstSession}` |
| Comportement passé | `${user.endpoint.lastPurchasedEntity}`, `${user.endpoint.lastViewedEntity}`, `${user.endpoint.mostViewedEntity}`, `${user.endpoint.categoryAffinity}` |

Consigner les informations dans la console à des fins de débogage, telles que `${campaign.name}`, `${campaign.id}`, `${campaign.recipe.name}`, `${campaign.recipe.id}`, `${offer.name}`, `${offer.id}`, `${campaign.name}`

Pour [!DNL Recommendations] conceptions, consultez des exemples supplémentaires dans [Présentation de la conception](/help/main/c-recommendations/c-design-overview/design-overview.md).

## Mise en œuvre

Pour les paramètres de profil transmis dans une mbox, utilisez la syntaxe suivante :

`${profile.parameter}`

Pour les paramètres de profil créés dans un script de profil, utilisez la syntaxe suivante :

`${user.parameter}`

Lors de l’utilisation d’attributs dynamiques dans une conception [!DNL Recommendations], vous devez insérer une barre oblique inverse ( \ ) avant le signe dollar ( $ ) pour que la valeur dynamique s’affiche correctement :

`\${user.endpoint.lastViewedEntity}`

Ces variables sont remplacées par la valeur du côté serveur. Aucun guillemet ni autre code JavaScript n’est nécessaire pour l’affichage.

Les valeurs par défaut peuvent également être spécifiées pour les valeurs que vous souhaitez exposer aux offres. La syntaxe se présente comme suit :

`${user.testAttribute default="All Items!"}`

Lorsque `testAttribute` n’existe pas ou est vide, « Tous les éléments ! » est écrit. Si une valeur d’attribut vide est valide et que vous souhaitez l’écrire plutôt que de présenter la valeur par défaut, utilisez :

`${user.testAttribute default="All Items!" show_blank="true"}`

Vous pouvez également inclure les valeurs à afficher dans une séquence d’échappement et d’annulation d’échappement. Si votre valeur comporte une apostrophe, par exemple, vous pouvez lui appliquer une séquence d’échappement afin qu’elle ne rompe pas le JavaScript de la page. (Les offres sont écrites en JavaScript. Une apostrophe peut donc être prise pour un guillemet simple.) Par exemple :

`${user.encodedValue encode="unescape"}`

`${user.unencodedValue encode="escape"}`

Pour les paramètres d’offre (offer.name, offer.id) utilisés dans le contenu d’une offre :

Si cette offre fait partie de plusieurs offres définies sur une expérience, la valeur de la dernière offre ajoutée renseigne la valeur du paramètre . En d’autres termes, ces paramètres sont évalués au niveau de l’expérience.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-passing-profile-attributes-to-the-html-offer.md}}
