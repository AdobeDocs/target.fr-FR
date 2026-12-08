---
keywords: variables;profils;paramètres;profils intégrés;méthodes;variables d’url;profils géographiques;profils tiers;variables de mbox;variables de campagne;attributs du client
description: Affichez une liste de différents profils, variables et paramètres utiles dans les scripts de profil d’Adobe Target.
title: Quels profils, variables et paramètres sont utilisés dans [!DNL Target] ?
feature: Audiences
role: User, Developer
level: Experienced
exl-id: 96ef9a56-fe76-428e-a164-c01829fdf45d
TQID: https://experienceleague.adobe.com/YMF4eXnu758kloK--c2mBzP-rwLBNRO2jLoV6s-P5JM
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '743'
ht-degree: 42%
---
# Glossaire des profils et variables {#profile-variable-glossary}

>[!BEGINSHADEBOX]

**Sur cette page :** recherchez les profils, variables et paramètres intégrés qui sont utiles dans les scripts de profil dans [!DNL Adobe Target].

>[!ENDSHADEBOX]

Cette page répertorie les profils, les variables et les paramètres utiles dans les scripts de profil.

## Profils intégrés {#built-in-profiles}

### Profils utilisateur {#user-profiles}

| Profil | Remarques |
|--- |--- |
| user.activeActivities<br>user.activeCampaigns | Renvoyer l’identifiant de campagne pour toutes les campagnes/activités dans lesquelles se trouve l’utilisateur, même s’il n’a pas interagi avec la campagne/activité dans la session en cours. |
| user.pcId |  |
| user.sessionId |  |
| user.categoryAffinity |  |
| user.categoryAffinities | Renvoi d’un tableau des affinités renseignées par un visiteur. |
| user.isFirstSession |  |
| user.isNewSession |  |
| user.daysSinceLastVisit |  |
| user.browser | L’agent-utilisateur |
| user.browserType | Renvoie le type de navigateur, par exemple, Safari, Chrome, etc. |
| user.parameter | Attributs de profil persistants créés par le biais des scripts de profil. Fait également référence à des profils « système » tels que la géolocalisation, le nombre de visites, etc. |

### Profils d’en-tête de requête {#header-profiles}

| Profil | Remarques |
|--- |--- |
| user.header | Tous les profils `user.header` sont intégrés à partir des données de l’en-tête de la requête de mbox. |
| user.header(&#39;x-forwarded-for&#39;) | Adresse IP publique de la connexion réseau qu’utilise le visiteur.<br>Cette adresse peut être obtenue de plusieurs manières, par exemple [whatismyip.com](https://www.whatismyip.com/). L’adresse IP n’est pas l’adresse NAT (adresse interne), commençant par 10., 192.168. ou 172.<br>Remarque : user.header(&#39;x-cluster-client-ip&#39;) a été abandonné. |
| user.header(&#39;host&#39;) | Nom d’hôte du site web |
| user.header(&#39;cookie&#39;) | Données de cookie du visiteur |
| user.header(&#39;user-agent&#39;) | Agent-utilisateur du navigateur des visiteurs |
| user.header(&#39;accept-language&#39;) | Langue du visiteur |
| user.header(&#39;accept-encoding&#39;) | Codage des caractères du visiteur |
| user.header(&#39;accept&#39;) | Codage de la langue et des caractères du visiteur |
| user.header(&#39;connection&#39;) | Connexion au serveur. Par exemple : keep-live |
| user.header(&#39;referrer&#39;) | URL du site web de la page active du visiteur. Ne fonctionne pas pour Internet Explorer. |

### Méthodes {#methods}

| Méthode | Remarques |
|--- |--- |
| user.getLocal(&#39;param_name&#39;); | Récupérez la valeur définie à l’aide de `user.setLocal`. |
| user.setLocal(&#39;param_name&#39;,&#39;value&#39;) | Créez des valeurs de profil persistantes dans un script de profil. Ces valeurs persistent comme un script de profil, mais elles ne sont accessibles que dans le script dans lequel elles ont été définies. |
| user.get(&#39;param_name&#39;) |  |
| profile.get(&#39;param_name&#39;) | La méthode profile.get(&#39;param_name&#39;) est le moyen correct d&#39;obtenir un paramètre de profil à utiliser dans un script de profil. |
| profile.param(&#39;param_name&#39;); |  |
| profile.parameter(&#39;parameter_name&#39;); | Paramètres mbox devenus persistants en raison de leur préfixe profile.   |

### Autres profils {#other-profiles}

| Profil | Remarques |
|--- |--- |
| profile.browserTime | L’heure du navigateur local du visiteur. Pour l’heure du système, créez un nouvel objet de date dans le script du profil. |
| profile.averageDaysBetweenVisits |  |
| profile.sessionCount |  |
| profile.mobile.isTablet | L’appareil visiteur est une tablette.<P>**REMARQUE** : ce profil remplace l’ancien navigateur obsolète de la catégorie d’audience iPad. Voir [Navigateur](/help/main/c-target/c-audiences/c-target-rules/browser.md#profile-scripts) pour plus d&#39;informations. |
| profile.mobile.isMobilePhone | L’appareil visiteur est un téléphone mobile.<P>**REMARQUE** : ce profil remplace l’ancien navigateur obsolète de la catégorie d’audience iPhone. Voir [Navigateur](/help/main/c-target/c-audiences/c-target-rules/browser.md#profile-scripts) pour plus d&#39;informations. |
| parameter= | Terme générique pour les valeurs additionnelles transmises par une mbox, généralement des paires nom/valeur. Non persistantes sauf si elles y sont forcées avec `profile.parameter` ou `user.parameter`. |

## Variables de l’URL {#url-variables}

| `landing` | `referrer` | `page` |
|---|---|---|
| `landing.url` | `referrer.url` | `page.url` |
| `landing.domain` | `referrer.domain` | `page.domain` |
| `landing.protocol` | `referrer.protocol` | `page.protocol` |
| `landing.param` | `referrer.param` | `page.param` |
| `landing.query` | `referrer.query` | `page.query` |

## Profils d’opérateur géographique et mobile {#geo-profiles}

Les profils suivants sont disponibles. Pour plus d’informations, voir [Géo](/help/main/c-target/c-audiences/c-target-rules/geo.md#profile-scripts-tokens).

* `profile.geolocation.country`
* `profile.geolocation.state`
* `profile.geolocation.city`
* `profile.geolocation.zip`
* `profile.geolocation.dma`
* `profile.geolocation.domainName`
* `profile.geolocation.ispName`
* `profile.geolocation.connectionSpeed`
* `profile.geolocation.mobileCarrier`
* `profile.geolocation.latitude`
* `profile.geolocation.longitude`

## Variables de mbox {#mbox-variables}

| Variable | Remarques |
|--- |--- |
| `mbox.name` |  |
| mbox.param(&#39;param_name&#39;) |  |
| Paramètres automatiquement transmis avec chaque requête :<ul><li>mbox.param(&#39;browserHeight&#39;)</li><li>mbox.param(&#39;browserTimeOffset&#39;)</li><li>mbox.param(&#39;browserWidth&#39;)</li><li>mbox.param(&#39;colorDepth&#39;)</li><li>mbox.param(&#39;mboxXDomain&#39;)</li><li>mbox.param(&#39;mboxTime&#39;)</li><li>mbox.param(&#39;screenHeight&#39;)</li><li>mbox.param(&#39;screenWidth&#39;)</li></ul> |  |
| Paramètres transmis avec les mbox de commande :<ul><li>mbox.param(&#39;orderId’)</li><li>mbox.param(&#39;orderTotal’)</li><li>mbox.param(&#39;productPurchasedId’)</li></ul> |  |
| mbox3rdPartyId | Un paramètre mbox pour synchroniser un identifiant client au mboxPCID de la Target. Un ID de client est un identifiant utilisé par une entreprise pour effectuer le suivi des visiteurs, tel qu’un ID de gestion de la relation client, un ID d’abonnement ou autre élément similaire. Cet identifiant peut ensuite être utilisé pour ajouter des informations via les API Profile et les [attributs du client](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/customer-attributes.html?lang=fr){target=_blank}. |
| mboxPageValue | Dans chaque appel de mbox, une valeur est attribuée à la page. |
| mboxDebug | Utilisée uniquement pour les informations de débogage. Ajout à l’URL de la page où at.js le recherche. |
| mboxOverride.browserIp | Définit une zone géographique différente de l’emplacement réel pour tester l’apparence d’un élément dans un autre emplacement. Voir la note ci-dessous. |

>[!NOTE]
>
>L&#39;utilisation des paramètres `mboxOverride` ne doit être effectuée que lors du test de l&#39;activité et non en production. L’utilisation de l’un des paramètres `mboxOverride` peut entraîner des incohérences dans les rapports lors de l’utilisation de [Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T). Utilisez le [mode AQ d’activité](/help/main/c-activities/c-activity-qa/activity-qa.md) lors du test pour vous assurer que l’activité fonctionne comme prévu avant de pousser l’activité dans l’environnement actif.

## Attributs du client {#customer-attributes}

Les attributs du client peuvent être référencés dans les scripts de profil, au format `crs.get('<Datasource Name>.<Attribute name>')`.

Ces attributs sont aussi disponibles sous forme de jetons dans les scripts de profil et directement dans les offres sans demander au préalable un script de profil. Le jeton doit être au format : `${crs.datasourceName.attributeName}`. Notez que les espaces dans `datasourceName` doivent être supprimés de tout appel API.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-variables-profiles-parameters-methods.md}}
