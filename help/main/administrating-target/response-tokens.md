---
keywords: jetons de réponse;jetons;modules externes;plug-ins;at.js;réponse;sdk web platform;google analytics
description: Découvrez comment utiliser les jetons de réponse dans Adobe [!DNL Target] pour générer des informations spécifiques à des fins de débogage et d’intégration à des outils tiers.
title: Jetons de réponse
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: d0c1e914-3172-466d-9721-fe0690abd30b
TQID: https://experienceleague.adobe.com/Fm2VW0HmAPjf0ZCDawI-s1nPl3c-wjU-evhq-tSAKqA
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: c5abb976-5170-45d6-bcac-66d15d10a4d4
    internal-label: Release notes
  - id: faed1c89-faf7-4df1-910d-a88263e03b15
    internal-label: Target UI
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1693'
ht-degree: 9%
---
# Jetons de réponse {#response-tokens}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment les jetons de réponse génèrent [!DNL Target] d’informations sur la page, comment les activer et lire leurs valeurs, comment envoyer les données à Google Analytics et comment déboguer.

>[!ENDSHADEBOX]

Les jetons de réponse génèrent automatiquement des informations spécifiques à [!DNL Adobe Target] dans la page web d’une marque. Ces informations peuvent inclure des détails sur l’activité, l’offre, l’expérience, le profil utilisateur, des informations géographiques, etc. Ces détails fournissent des données de réponse supplémentaires à partager avec des outils internes ou tiers ou à utiliser pour le débogage.

Les jetons de réponse permettent de choisir les variables (dans les paires clé-valeur) à envoyer dans le cadre d’une réponse [!DNL Target]. Une variable est activée avec un commutateur, puis elle est envoyée avec [!DNL Target] réponses, où elle peut être validée dans les appels réseau. Les jetons de réponse fonctionnent également en mode **[!UICONTROL Aperçu]**.

Une différence essentielle entre les plug-ins et les jetons de réponse réside dans le fait que les plug-ins envoient le JavaScript à la page qui s’exécute lors de la diffusion, tandis que les jetons de réponse envoient un objet qui peut ensuite être lu et sur lequel il est possible d’agir avec les écouteurs d’événement. L’approche par jeton de réponse est plus sûre et permet un développement et une maintenance plus faciles des intégrations tierces.

{{permissions-update}}

## Conditions {#requirements}

Les jetons de réponse sont disponibles avec [!DNL Platform Web SDK] version 2.6.0 ou ultérieure et avec at.js version 1.1 ou ultérieure.

| SDK Target | Actions suggérées |
|---|---|
| [SDK web Adobe Experience Platform](https://experienceleague.corp.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=fr){target=_blank} | Utilisez [!DNL Platform Web SDK] version 2.6.0 ou ultérieure. Pour plus d’informations sur le téléchargement de la dernière version, voir [Installation du SDK](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/installing-the-sdk.html?lang=fr){target=_blank}. Pour plus d&#39;informations sur les nouvelles fonctionnalités de chaque version, consultez les [notes de mise à jour](https://experienceleague.adobe.com/docs/experience-platform/edge/release-notes.html?lang=fr). |
| [at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/at-js/how-atjs-works.html?lang=fr){target=_blank} | Utilisez at.js version 1.1 ou ultérieure. Pour plus d’informations sur le téléchargement de la dernière version, voir [Télécharger at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/implement-target-without-a-tag-manager.html?lang=en){target=_blank}. Pour plus d’informations sur les nouvelles fonctionnalités de chaque version, voir [Détails sur la version at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=fr){target=_blank}.<br>Les clients qui utilisent at.js sont invités à utiliser des jetons de réponse et à quitter les modules externes. Certains plug-ins qui reposent sur des méthodes internes qui existaient dans mbox.js (désormais obsolète), mais pas dans at.js, sont diffusés, mais échouent. |

## Utilisation de jetons de réponse {#using-response-tokens}

Un jeton de réponse est envoyé avec les réponses [!DNL Target] uniquement après son activation, de sorte que sa valeur puisse être validée dans les appels réseau et utilisée par les outils internes ou tiers.

1. Assurez-vous que les conditions requises sont remplies : [!DNL Platform Web SDK] version 2.6.0 (ou ultérieure) ou at.js version 1.1 (ou ultérieure).

1. Dans [!DNL Target], cliquez sur **[!UICONTROL Administration]** > **[!UICONTROL Jetons de réponse]**.

   s![Section Paramètres généraux](assets/response_token_create.png)

1. Activez les jetons de réponse souhaités, tels que `activity.id` et `offer.id`.

   Les paramètres suivants sont disponibles par défaut :

   <table>
   <thead><tr><th>Type</th><th>Paramètre</th><th>Remarques</th></tr></thead>
   <tbody>
   <tr><td rowspan="9">Profils intégrés</td><td><code>profile.activeActivities</code></td><td>Renvoie un tableau de <code>activityIds</code> pour lequel le visiteur est qualifié. Elle s’incrémente lorsque les utilisateurs sont qualifiés. Par exemple, sur une page comportant deux requêtes [!DNL Target] fournissant deux activités différentes, la seconde requête inclut les deux activités.</td></tr>
   <tr><td><code>profile.isFirstSession</code></td><td>Renvoie « true » ou « false ».</td></tr>
   <tr><td><code>profile.isNewSession</code></td><td>Renvoie « true » ou « false ».</td></tr>
   <tr><td><code>profile.daysSinceLastVisit</code></td><td>Renvoie le nombre de jours depuis la dernière visite du visiteur.</td></tr>
   <tr><td><code>profile.tntId</code></td><td>Retourne l’identifiant du visiteur.</td></tr>
   <tr><td><code>profile.marketingCloudVisitorId</code></td><td>Renvoie l’identifiant visiteur Experience Cloud du visiteur.</td></tr>
   <tr><td><code>profile.thirdPartyId</code></td><td>Renvoie l’identifiant tiers du visiteur.</td></tr>
   <tr><td><code>profile.categoryAffinity</code></td><td>Renvoie la catégorie préférée du visiteur.</td></tr>
   <tr><td><code>profile.categoryAffinities</code></td><td>Renvoie un tableau des 5 principales catégories du visiteur sous forme de chaînes.</td></tr>
   <tr><td>Activité</td><td><code>activity.name</code><br><code>activity.id</code><br><code>experience.name</code><br><code>experience.id</code><br><code>offer.name</code><br><code>offer.id</code></td><td>Détails de l’activité en cours.<br>Notez que les valeurs des paramètres d'offre sont évaluées au niveau de l'expérience.</td></tr>
   <tr><td>Géo</td><td><code>geo.country</code><br><code>geo.countryCode</code><br><code>geo.state</code><br><code>geo.city</code><br><code>geo.zip</code><br><code>geo.dma</code><br><code>geo.domainName</code><br><code>geo.ispName</code><br><code>geo.connectionSpeed</code><br><code>geo.mobileCarrier</code></td><td>Pour plus d’informations sur l’utilisation du géociblage dans les activités, voir <a href="/help/main/c-target/c-audiences/c-target-rules/geo.md">Géociblage</a>.</td></tr>
   <tr><td rowspan="2">Méthode d’affectation du trafic <br>(s’applique uniquement aux activités <b>[!UICONTROL Auto-Target]</b> et <b>[!UICONTROL Automated Personalization]</b>.)</td><td><code>experience.trafficAllocationId</code></td><td>Renvoie 0 si un visiteur a bénéficié d’une expérience en se trouvant dans le trafic « de contrôle » et 1 si un visiteur a bénéficié d’une expérience dans la distribution du trafic « ciblé ».</td></tr>
   <tr><td><code>experience.trafficAllocationType</code></td><td>Renvoie « contrôle » ou « ciblé ».</td></tr>
   </tbody>
   </table>

   Les attributs de profil utilisateur et les attributs du client s’affichent également dans la liste.

   >[!NOTE]
   >
   >Les paramètres dotés de caractères spéciaux ne s’affichent pas dans la liste. Seuls les caractères alphanumériques et les traits de soulignement sont pris en charge.

1. Si nécessaire, ajoutez un paramètre de profil qui n’a pas été transmis par le biais d’une requête [!DNL Target] et qui n’a donc pas été chargé dans l’interface utilisateur [!DNL Target], pour l’utiliser comme jeton de réponse. Cliquez sur **[!UICONTROL Ajouter un jeton de réponse]**, indiquez le nom du jeton, puis cliquez sur **[!UICONTROL Activer]**.
1. Créez une activité.

## Écoute des réponses et lecture des jetons de réponse {#listen}

Le processus d’écoute des réponses [!DNL Target] et de lecture des jetons de réponse diffère selon que l’implémentation utilise [!DNL Platform Web SDK] ou at.js.

### ![Badge Adobe Experience Platform Web SDK](/help/main/assets/platform.png) [!DNL Platform Web SDK] à l’aide de la classe d’objet Handle {#platform-web-sdk}

Utilisez la classe d’objet Handle , qui comporte un objet de métadonnées et un objet de données, pour écouter [!DNL Target] réponses et lire les jetons de réponse.

L&#39;exemple de réponse suivant ajoute un gestionnaire d&#39;événements personnalisé [!DNL Platform Web SDK] directement à la page HTML. Le tableau décrit les objets utilisés dans le code.

| Objet | Informations |
|---|---|
| Type - Personalization.decision | Indique si la décision a été prise par le fournisseur [!DNL Target] ou Offer Decisioning. |
| DecisionProvider - TGT | TGT-[!DNL Target]. [!DNL Target] fournit les métadonnées et les valeurs du jeton de réponse à la page. |
| Meta | Métadonnées transmises à la page. |
| Données | Valeurs des métadonnées transmises à la page. |

```html
<html>

<head>
 ...
 <script src="alloy.js"></script>
 <script>
  {
   "requestId": "4d0a7cfd-952c-408c-b3b8-438edc38250a",
   "handle": [{
    "type": "personalization:decisions",
    "payload": [{
     "id": "....",
     "scope": "__view__",
     "scopeDetails": {
      "decisionProvider": "TGT",
      "activity": {
       "id": "..."
      },
      "experience": {
       "id": "...."
      }
     },
     "items": [{
      "id": "123",
      "schema": "https://ns.adobe.com/personalization/dom-action",
      "meta": {
       "activity.id": "...",
       "activity.name": "...",
       "profile.foo": "...",
       "profile.bar": "..."
      },
      "data": {
       "id": "123",
       "type": "setHtml",
       "selector": "#foo",
       "prehidingSelector": "#foo",
       "content": "<div>Hello world</div>"
      }
     }]
    }]
   }]
  }
  });
 </script>
</head>

<body>
 ...
</body>

</html>
```

### ![badge at.js](/help/main/assets/atjs.png) at.js à l’aide d’événements personnalisés {#atjs-custom-events}

Utilisez [des événements personnalisés at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/atjs-custom-events.html?lang=en){target=_blank} pour écouter la réponse [!DNL Target] et lire les jetons de réponse.

L’échantillon de code suivant ajoute un gestionnaire d’événements personnalisés [!DNL at.js] directement dans la page HTML :

```html
<html> 
  <head> 
    .... 
    <script src="at.js"></script> 
    <script> 
      document.addEventListener(adobe.target.event.REQUEST_SUCCEEDED, function(e) { 
        console.log("Request succeeded", e.detail); 
      }); 
    </script> 
  <head> 
  <body> 
  ... 
  </body> 
</html>
```

## Questions fréquentes sur les jetons de réponse {#response-token-faqs}

+++ Quel rôle est requis pour activer ou désactiver les jetons de réponse ?

Les jetons de réponse ne peuvent être activés ou désactivés que par les utilisateurs dotés du rôle [!DNL Target] **[!UICONTROL Administrateur]**.

+++

+++ Que se passe-t-il si j’exécute [!DNL Platform Web SDK] 2.6.0 (ou version antérieure) ?

Aucun accès aux jetons de réponse.

+++

+++ Que se passe-t-il si j’exécute at.js 1.0 (ou version antérieure) ?

Les jetons de réponse sont visibles, mais at.js ne peut pas les utiliser.

+++

+++ Puis-je avoir les deux plug-ins [!DNL Target Classic] et jetons de réponse actifs en même temps ?

Les plug-ins et les jetons de réponse sont disponibles en parallèle. Cependant, les plug-ins seront abandonnés à l’avenir.

+++

+++ Les jetons de réponse sont-ils délivrés par l’intermédiaire de toutes les réponses [!DNL Target] ou uniquement de réponses [!DNL Target] délivrant une activité ?

Les jetons de réponse sont diffusés uniquement par le biais de [!DNL Target] réponses qui diffusent une activité.

+++

+++ Mon plug-in [!DNL Target Classic] incluait JavaScript. Comment répliquer sa fonctionnalité à l’aide de jetons de réponse ?

Lors de la migration vers des jetons de réponse, ce type de JavaScript doit être conservé dans la solution de base de code ou de gestion des balises. Le code peut être déclenché avec [!DNL Platform Web SDK] ou [!DNL at.js] événements personnalisés, en transmettant les valeurs du jeton de réponse aux fonctions JavaScript.

+++

+++ Pourquoi mon paramètre de profil ou d’attributs du client ne s’affiche-t-il pas dans la liste des jetons de réponse ?

[!DNL Target] actualise normalement les paramètres toutes les 15 minutes. L’actualisation dépend de l’action de l’utilisateur, et les données sont actualisées uniquement lorsque la page des jetons de réponse est consultée. Lorsque les paramètres ne s&#39;affichent pas dans la liste des jetons de réponse, [!DNL Target] n&#39;a pas encore actualisé les données.

Un paramètre n’apparaît pas non plus dans la liste s’il contient des caractères autres que des caractères alphanumériques et des traits de soulignement. Actuellement, seuls les caractères alphanumériques et les traits de soulignement sont pris en charge.

+++

+++ Le jeton de réponse diffuse-t-il toujours du contenu s’il utilise un script de profil supprimé ou un paramètre de profil ?

Les jetons de réponse extraient des informations des profils utilisateur, puis diffusent ces informations. La suppression d’un script ou d’un paramètre de profil ne supprime pas les informations des profils utilisateur, qui contiennent toujours les données correspondant au script de profil. Le jeton de réponse continue à diffuser le contenu. Pour les utilisateurs et utilisatrices qui n’ont pas ces informations enregistrées dans leurs profils, ou pour les nouveaux visiteurs et visiteuses, le jeton n’est pas diffusé, car les données ne sont pas présentes dans leurs profils.

[!DNL Target] ne désactive pas automatiquement le jeton. Lorsqu’un script de profil est supprimé et que le jeton ne doit plus être diffusé, désactivez le jeton.

+++

+++ J’ai renommé mon script de profil. Pourquoi le jeton utilisant ce script est-il toujours actif avec l’ancien nom ?

Comme expliqué dans la réponse précédente, les jetons de réponse fonctionnent sur les informations de profil enregistrées pour les utilisateurs. Même lorsqu’un script de profil est renommé, la valeur de l’ancien script de profil est enregistrée dans les profils des utilisateurs qui ont visité le site Web et le jeton continue de récupérer cette ancienne valeur. Pour diffuser du contenu avec le nouveau nom, désactivez le jeton précédent et activez le nouveau jeton.

+++

+++ À quel moment les attributs qui ont été modifiés sont-ils supprimés de la liste ?

[!DNL Target] actualise les attributs à intervalles réguliers et tout attribut qui n’est pas activé/désactivé est supprimé lors de la prochaine actualisation. Cependant, un attribut qui a été activé et qui a été supprimé depuis reste dans la liste des attributs jusqu’à ce qu’il soit désactivé. Par exemple, un script de profil utilisé comme jeton, puis supprimé, reste dans la liste jusqu’à ce que le jeton soit désactivé. [!DNL Target] supprime uniquement les attributs activés de la liste lorsqu’ils sont supprimés ou renommés.

+++

## Envoi de données à Google Analytics {#google-analytics}

Les sections suivantes décrivent comment envoyer des données [!DNL Target] à Google Analytics 4. Les données envoyées par les jetons de réponse peuvent également être envoyées à d’autres intégrations tierces.

### ![Badge AEP](/help/main/assets/platform.png) Envoi de données à Google Analytics via Platform Web SDK {#ga-platform-web-sdk}

Les données peuvent être envoyées à Google Analytics via [!DNL Platform Web SDK] version 2.6.0 (ou ultérieure) en ajoutant le code suivant à la page HTML.

>[!NOTE]
>
>Vérifiez que la paire clé-valeur du jeton de réponse se trouve sous l’objet `alloy("sendEvent"`.

```javascript
<script async src="https://www.googletagmanager.com/gtag/js?id=TAG_ID"></script>
<script type="text/javascript">
    alloy("sendEvent", {
 
 
    })
    .then(({ renderedPropositions, nonRenderedPropositions }) => {
        // concatenate all the propositions
        const propositions = [...renderedPropositions, ...nonRenderedPropositions];
        // extractResponseTokens() extract the meta from item -> meta
        const tokens = extractResponseTokens(propositions);
        const activityNames = [];
        const experienceNames = [];
        const uniqueTokens = distinct(tokens);
    
    
        uniqueTokens.forEach(token => {
            activityNames.push(token["activity.name"]);
            experienceNames.push(token["experience.name"]);
        });
 
        gtag('config', 'TAG_ID');
        gtag('event', 'action_name', {'eventCategory': 'target',
            'eventAction': experienceNames, 'eventLabel': activityNames
        });
    });
</script>
```

### ![badge at.js](/help/main/assets/atjs.png) Envoi de données à Google Analytics via at.js {#ga-atjs}

Les données peuvent être envoyées à Google Analytics via at.js en ajoutant le code suivant à la page HTML :

```javascript
<script async src="https://www.googletagmanager.com/gtag/js?id=TAG_ID"></script>

<script type="text/javascript">
    document.addEventListener(adobe.target.event.REQUEST_SUCCEEDED, function(e) {
        var tokens = e.detail.responseTokens;

        if (isEmpty(tokens)) {
            return;
        }

        var activityNames = [];
        var experienceNames = [];
        var uniqueTokens = distinct(tokens);

        uniqueTokens.forEach(function(token) {
            activityNames.push(token["activity.name"]);
            experienceNames.push(token["experience.name"]);
        });

        gtag('config', 'TAG_ID');
        gtag('event', 'action_name', {'eventCategory': 'target',
            'eventAction': experienceNames, 'eventLabel': activityNames
        });
    });

    function isEmpty(val) {
        return (val === undefined || val == null || val.length <= 0) ? true : false;
    }

    function key(obj) {
        return Object.keys(obj)
        .map(function(k) { return k + "" + obj[k]; })
        .join("");
    }

    function distinct(arr) {
        var result = arr.reduce(function(acc, e) {
            acc[key(e)] = e;
            return acc;
        }, {});

        return Object.keys(result)
        .map(function(k) { return result[k]; });
    }
</script>
```

## Débogage {#debugging}

Les jetons de réponse peuvent être débogués avec Google Analytics à l’aide du code dans [Envoi de données à Google Analytics via at.js](#ga-atjs).

L’équivalent du plug-in ttMeta à des fins de débogage peut être créé en ajoutant le code suivant à la page HTML :

```javascript
<script type="text/javascript" > 
  document.addEventListener(adobe.target.event.REQUEST_SUCCEEDED, function (e) { 
    window.ttMETA= typeof(window.ttMETA)!="undefined" ? window.ttMETA : []; 
 
    var tokens=e.detail.responseTokens; 
 
    if (isEmpty(tokens)) { 
      return; 
    } 
     
    var uniqueTokens = distinct(tokens); 
 
    uniqueTokens.forEach(function(token) { 
      window.ttMETA.push({ 
        'CampaignName': token["activity.name"], 
        'CampaignId' : token["activity.id"], 
        'RecipeName': token["experience.name"], 
        'RecipeId': token["experience.id"], 
        'OfferId': token["offer.id"], 
        'OfferName': token["offer.name"], 
        'MboxName': e.detail.mbox}); 
      console.log(ttMETA); 
    }); 
  }); 
 
  function isEmpty(val){ 
    return (val === undefined || val == null || val.length <= 0) ? true : false; 
  } 
 
  function key(obj) { 
     return Object.keys(obj) 
    .map(function(k) { return k + "" + obj[k]; }) 
    .join(""); 
  } 
 
  function distinct(arr) { 
    var result = arr.reduce(function(acc, e) { 
      acc[key(e)] = e; 
      return acc; 
    }, {}); 
   
    return Object.keys(result) 
    .map(function(k) { return result[k]; }); 
  } 
</script>
```

## Vidéo de formation {#training-video}

+++ Jetons de réponse et événements personnalisés at.js

La vidéo suivante explique comment utiliser les jetons de réponse et les événements personnalisés at.js pour partager des informations de profil de [!DNL Target] vers des systèmes tiers.

L’interface utilisateur du menu [!DNL Target] **[!UICONTROL Administration]** (anciennement **[!UICONTROL Configuration]**) a été repensée afin d’améliorer les performances, de réduire le temps de maintenance requis lors de la publication de nouvelles fonctionnalités et d’améliorer l’expérience utilisateur sur l’ensemble du produit. Les informations contenues dans la vidéo sont correctes, mais les options se trouvent à des emplacements légèrement différents. La vidéo mentionne `option.name` et `option.id`, qui ont été remplacées par `offer.name` et `offer.id`, respectivement.

>[!VIDEO](https://video.tv.adobe.com/v/33875?captions=fre_fr)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-response-tokens.md}}
