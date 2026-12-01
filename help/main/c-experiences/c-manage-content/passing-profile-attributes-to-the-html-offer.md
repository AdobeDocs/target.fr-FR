---
keywords: données dynamiques ; ressources ; données ; offres ; offres personnalisées ; offres personnelles ; remplacer le jeton
description: Découvrez comment afficher les informations sur les visiteurs et les activités dans les offres avec des valeurs dynamiques que [!DNL Adobe Target] remplace côté serveur.
title: Transmission de données dynamiques dans les offres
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
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '587'
ht-degree: 12%
---
# Transmission de données dynamiques dans les offres {#pass-dynamic-data}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment afficher les informations sur les visiteurs et les activités dans les offres avec des valeurs dynamiques que [!DNL Adobe Target] remplace côté serveur.

>[!ENDSHADEBOX]

Les offres peuvent afficher les informations sur les visiteurs stockées dans le profil [!DNL Adobe Target]. Les informations sur l’activité, telles que le nom de l’activité ou de l’expérience, peuvent être utilisées de la même manière. Une seule offre renvoie ensuite un contenu personnalisé en fonction des intérêts, du comportement passé et du profil global de chaque visiteur.

Les préférences, les comportements et le statut d’un visiteur ou d’une visiteuse peuvent être stockés dans le profil, de sorte que le message puisse être répété lors des visites suivantes. Les offres dynamiques se mettent également à l’échelle : une seule offre au sein d’une activité affiche des messages personnalisés pour tous les visiteurs. À mesure que l’intention d’un visiteur ou d’une visiteuse change, le contenu du site web reflète automatiquement ces modifications.

## Business cases

* Promotion d’une offre réduite pour « redéfinir » ou « reconstituer » le dernier produit acheté. Au lieu d’une offre distincte pour chaque article du catalogue, une offre avec du texte dynamique lit le « dernier produit acheté » du profil et affiche un lien dans l’offre.
* Un visiteur arrive sur la page de destination avec `keyword=world cup`. L&#39;offre affiche le terme *Coupe du monde*.
* Personnalisez une étiquette de recommandations avec des informations telles que (1) le dernier article ajouté au panier du visiteur (Nike Air Max 1000), (2) la préférence de couleur du visiteur (noir) et (3) la catégorie de non-chaussure préférée du visiteur (hoodies). Exemple : « Accessoirisez vos « Nike Air Max 1000 » avec ces « sweat-shirts à capuche » « noirs » ! »

## Exemple

Avec at.js 2.x, le paramètre de profil est transmis dans la requête de chargement de page avec [targetPageParams()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/targetpageparams.html) :

```javascript
targetPageParams = function() {
  return {
    "profile.keyword": "World Cup"
  };
};
```

L’offre utilise ensuite le paramètre :

* Code d&#39;offre HTML : `Get your ${profile.keyword} information here!`
* Texte affiché au visiteur : Obtenez vos informations sur la Coupe du Monde ici !

## Valeurs disponibles pour le remplacement du jeton {#token-values}

Les valeurs suivantes peuvent être remplacées par leur contenu dans une offre :

| Valeur | Exemples |
|--- |--- |
| Paramètres de profil internes à la mbox | `${profile.age}` |
| Paramètres de profil de script | `${user.lifetimeSpend}` |
| Paramètres mbox | `${mbox.favoriteColor}` |
| Informations sur la campagne | `${campaign.name}`, `${campaign.recipe.name}`, `${campaign.id}`, `${campaign.recipe.id}`, et `${campaign.recipe.trafficType}` |
| ID de visiteur unique | `${user.pcId}` |
| ID de session unique | `${user.sessionId}` |
| Première session du visiteur (true ou false) | `${user.isFirstSession}` |
| Comportement passé | `${user.endpoint.lastPurchasedEntity}`, `${user.endpoint.lastViewedEntity}`, `${user.endpoint.mostViewedEntity}`, `${user.endpoint.categoryAffinity}` |

À des fins de débogage, des informations telles que `${campaign.name}`, `${campaign.id}`, `${campaign.recipe.name}`, `${campaign.recipe.id}`, `${offer.name}` et `${offer.id}` peuvent être consignées dans la console.

Pour [!DNL Recommendations] conceptions, consultez les exemples supplémentaires dans [Présentation de la conception](/help/main/c-recommendations/c-design-overview/design-overview.md).

## Mise en œuvre

Les paramètres de profil transmis dans une mbox utilisent la syntaxe suivante :

```text
${profile.parameter}
```

Les paramètres de profil créés dans un script de profil utilisent la syntaxe suivante :

```text
${user.parameter}
```

Dans une conception [!DNL Recommendations], un attribut dynamique s’affiche correctement uniquement avec une barre oblique inverse ( \ ) avant le signe dollar ( $ ) :

```text
\${user.endpoint.lastViewedEntity}
```

Ces variables sont remplacées par leur valeur côté serveur. Par conséquent, l’affichage ne nécessite pas de guillemets ni d’autres JavaScript.

Les valeurs exposées aux offres peuvent également avoir une valeur par défaut, avec la syntaxe suivante :

```text
${user.testAttribute default="All Items!"}
```

Lorsque `testAttribute` n’existe pas ou est vide, « Tous les éléments ! » est écrit. Lorsqu’une valeur d’attribut vide est valide et doit être écrite à la place de la valeur par défaut, utilisez :

```text
${user.testAttribute default="All Items!" show_blank="true"}
```

Les valeurs affichées peuvent également être placées dans une séquence d’échappement ou non. Par exemple, une valeur avec une apostrophe peut être placée dans une séquence d’échappement afin de ne pas interrompre le JavaScript sur la page : les offres sont écrites en JavaScript, de sorte qu’une apostrophe unique peut être confondue avec un guillemet. Par exemple :

```text
${user.encodedValue encode="unescape"}
```

```text
${user.unencodedValue encode="escape"}
```

Les paramètres d’offre (`offer.name`, `offer.id`) utilisés dans le contenu d’une offre sont évalués au niveau de l’expérience. Lorsque l’offre fait partie de plusieurs offres définies sur une expérience, le paramètre prend la valeur de la dernière offre ajoutée.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-passing-profile-attributes-to-the-html-offer.md}}
