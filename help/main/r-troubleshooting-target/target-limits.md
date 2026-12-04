---
keywords: limite de caractères;paramètres mbox;api de diffusion par lots;paramètres de profil;limites;profils intégrés;maximum;limite;contrainte;caractère;bonne pratique;orderid;orderTotal;mbox3rdPartyID;catégorie;categoryID;dépannage
description: Affichez une liste des limites de caractères et autres limites qui affectent les activités et autres éléments dans [!DNL Adobe Target].
title: Quelles sont les différentes limites de caractère, de taille et autres dans [!DNL Adobe Target] ?
feature: Troubleshooting
role: Admin, Developer
level: Intermediate
mini-toc-levels: 3
exl-id: b318ab16-1382-4f3a-8764-064adf384d6b
TQID: 'https://experienceleague.adobe.com/C9NXf7sgqNPwX-vH5VmU-GhJApj-tHzQcf7t7w-P8i4'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: b1d5cd6a-4ed3-43f6-9a52-2721acea1129
    internal-label: Troubleshooting
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: d0d868ba40d84043a1ca27146e363cc9c2675baf
workflow-type: tm+mt
source-wordcount: '1814'
ht-degree: 28%
---

# Limites {#target-limits}

>[!BEGINSHADEBOX]

**Sur cette page :** recherchez les limites de caractères et d&#39;autres limites (taille de l&#39;offre, audiences, profils, valeurs, paramètres, etc.) qui affectent les activités et autres éléments dans [!DNL Adobe Target], regroupés par zone.

>[!ENDSHADEBOX]

Connaître les limites de [!DNL Adobe Target] vous aide à concevoir des activités, des audiences et des implémentations qui fonctionnent comme prévu. Dans les tableaux, la colonne **Type** indique si une limite est difficile ou recommandée.

>[!NOTE]
>
>Les limites répertoriées sur cette page sont des limites strictes, sauf si elles sont spécifiées comme recommandé.
>
>Lorsqu’une limite recommandée est approchée ou dépassée, les performances peuvent ralentir. La lenteur du chargement de l’interface peut également être due à une activité très complexe (une activité comprenant de nombreuses audiences, cibles et expériences, par exemple).
>
>Examinez les activités très complexes avec [!DNL Adobe] Consulting et testez-les dans un environnement limité avant de les publier en production.

## Activités et expériences

| Élément | Limite | Type | Détails |
|---|---|---|---|
| Noms d’activité | 250 caractères | Hard | |
| Activités actives en cours par compte | 10,000 | Recommandée | |
| Activités actives enregistrées (et non terminées) par compte | 10,000 | Recommandée | |
| Noms d’expériences | 50 caractères | Hard | |
| Expériences par **[!UICONTROL activité de ciblage d’expérience]** (XT), **[!UICONTROL test A/B]**, **[!UICONTROL test multivarié]** (MVT) et **[!UICONTROL ciblage automatique]** | 2,000 | Hard | |
| Activités Expériences par Automated Personalization (AP) | 30,000 | Hard | |
| Modifications par expérience | 50 | Hard | S’applique à n’importe quelle activité. |
| Mesures de succès par activité | 200 | Hard | |

## Audiences, ciblage et création de rapports

| Élément | Limite | Type | Détails |
|---|---|---|---|
| Noms d’audience | 255 caractères | Hard | |
| Audiences réutilisables par compte | 20,000 | Recommandée | |
| Audiences par mbox, mesure ou expérience | 50 | Hard | |
| Audiences/segments avec création de rapports par activité | 50 | Hard | |
| Valeurs de condition cible | 1,000 | Recommandée | Nombre de valeurs séparées par des lignes dans la zone de texte de ciblage ; par exemple, la saisie de 1 000 codes postaux dans une cible de code postal. |

### Règles de ciblage {#targeting-rules}

| Élément | Limite | Type |
|---|---|---|
| Caractères par valeur de règle de ciblage | 2,500 | Recommandée |
| Valeurs uniques par audience dans les règles de ciblage | 50,000 | Recommandée |
| Valeurs de règle de ciblage uniques par activité | 100,000 | Recommandée |

## Mbox et paramètres

| Élément | Limite | Type |
|---|---|---|
| Noms des profils internes à mbox | 128 caractères | Hard |
| URL de requête mbox | 2 083 caractères | Hard |
| Paramètre mbox3rdPartyId | 256 caractères | Hard |

### mbox names {#mbox-names}

La limite pour les noms de mbox est de 250 caractères (limite stricte).

Pour les intégrations [!DNL Delivery API] (at.js 2.*x*), de la mbox par lot V2 et [!DNL Adobe Experience Platform Web SDK] (alloy.js), les noms de mbox *peuvent* contenir des caractères alphanumériques (A-Z, a-z, 0-9) et l’un des caractères suivants :

```
- , . _ / = ` : ; & ! @ # $ % ^ & * ( ) _ + | ? ~ [ ] { }
```

Pour les intégrations at.js 1.*x*, les noms de mbox *ne peuvent pas* contenir les caractères suivants :

```
' " %22 %27 < > %3C %3E 
```

### Valeur d’attribut de profil interne à mbox {#in-mbox}

La limite pour les valeurs d’attribut de profil dans la mbox est de 256 caractères (limite stricte).

Les valeurs de plus de 256 caractères sont tronquées lors de l’utilisation d’at.js 1.*x*. Lors de l’utilisation d’at.js 2.*x* ou de [!DNL Adobe Experience Platform Web SDK], l’envoi de valeurs comportant plus de 256 caractères renvoie un message d’erreur. Les valeurs ne sont pas automatiquement tronquées.

### Paramètres mbox {#mbox-parameters}

Les limites suivantes s’appliquent aux paramètres de mbox (limites strictes).

+++ Pour les appels de mbox standard

| Type du paramètre | Limite |
|---|---|
| Paramètres mbox | 500 par mbox |
| Paramètres de profil | 500 par mbox |
| Autres paramètres (URL, URL de référence, etc.) | 50 par mbox pour chaque autre type de paramètre |

Ces limites sont appliquées à moins que la requête ne soit abrégée en raison des restrictions du navigateur web.

+++

+++ Pour l’API de diffusion par lots

Pour l’API de diffusion par lots, les limites suivantes s’appliquent :

| Demande | Limite |
|---|---|
| API de diffusion par lots | 50 mbox par requête de lot |
| API de diffusion par lots dans le SDK Mobile Services | 50 paramètres de mbox, 50 paramètres de profil et 50 pour chaque autre type de paramètre |

Les limites du SDK Mobile Services sont celles de l’API elle-même. Il n’est donc pas possible d’envoyer une requête contenant plus de ces nombres. Si une requête dépasse ces limites, l’API renvoie le message d’erreur suivant :

« Le nombre de mboxParameters ne peut pas dépasser 50. »
+++

+++ Pour les points d’entrée **mbox par lot v2** et **API de diffusion**

Les limites suivantes sont définies pour les points d’entrée **mbox par lots v2** et **de l’API de diffusion** (les limites sont identiques pour les deux) :

| Paramètre | Limite |
|---|---|
| Paramètres mbox | 100 |
| Nom du paramètre mbox | Longueur maximale de 128 |
| Valeur du paramètre mbox | Ne peut pas être nul. Limite de 5000. |
| Paramètres de profil | 50 |
| Nom du paramètre de profil | Longueur maximale de 128 |
| Valeur du paramètre de profil | Ne peut pas être nul. Longueur maximale de 256. |

+++

### sessionID

L’ID de session peut être n’importe quelle chaîne imprimable, à l’exception d’un espace ou d’un point d’interrogation ( ? ), des accolades ( { } ) ou une barre oblique ( / ). La longueur doit être comprise entre 1 et 128 caractères.

## Diffusion de contenu et appels API

### Appels d’API Target

La limite est de 50 appels par minute pour les API Admin, Reporting et de mise à jour de profil en masse (limite stricte). Cette limite ne s’applique pas aux API Delivery et de mise à jour de profil unique.

Si vous effectuez plus de 50 appels d’API par minute, [!DNL Target] renvoie un message d’erreur indiquant « état HTTP 503 ».

### Diffusion de contenu {#content-delivery}

| Élément | Limite | Type |
|---|---|---|
| [!DNL Target] requêtes de diffusion de contenu simultanées par session utilisateur | 100 | Hard |
| mbox par requête de mbox de diffusion de contenu [!DNL Target] | 50 | Hard |
| Taille de corps HTTP POST pour [!DNL Target] requêtes de diffusion de contenu | 60 MO | Hard |
| Notifications par demande de lot de diffusion [!DNL Target] | 50 | Recommandée |

#### Requêtes simultanées

Si plus de 100 requêtes de diffusion de contenu [!DNL Target] simultanées sont envoyées pour une session utilisateur donnée, toutes les requêtes suivantes pour cette session utilisateur sont bloquées. Deux requêtes ou plus sont considérées comme simultanées si elles sont toutes envoyées au serveur [!DNL Target] avant que la réponse ne soit reçue pour l’une d’elles. [!DNL Target] traite les requêtes simultanées d’une même session de manière séquentielle.

Le comportement de l’erreur dépend de l’intégration :

| Intégration | Comportement d’erreur |
|---|---|
| API de diffusion et mbox par lots v2 | Code d’erreur : HTTP 420 Too Many Requests<br>Message d’erreur : « Trop de requêtes avec le même ID de session » |
| API mbox héritée | Contenu par défaut avec le commentaire « Trop de requêtes avec le même ID de session » |
| at.js | Contenu par défaut affiché |

#### Requêtes de mbox par lot

Si la requête de mbox par lot de diffusion de contenu [!DNL Target] dépasse 50 mbox, un code d’erreur de réponse `HTTP 400` apparaît avec le message d’erreur `size must be between 0 and 50`.

Les requêtes de mbox par lots sont traitées de manière séquentielle, ce qui augmente le temps de réponse global à chaque itération. Plus il y a de mbox sur la requête par lots, plus la latence de réponse attendue est importante, et donc plus le potentiel de temporisations est élevé. Si le rendu de l’expérience est bloqué sur ces requêtes par lots à latence élevée, la latence peut entraîner une dégradation de l’expérience utilisateur, car les utilisateurs et utilisatrices attendent que les expériences s’affichent.

#### Taille du corps de la requête

Si la taille du corps HTTP POST d&#39;une requête de diffusion de contenu [!DNL Target] dépasse 60 Mo, un code d&#39;erreur de réponse `HTTP 413 Request Entity Too Large` est généré.

#### Notifications par lots

Dépasser 50 notifications par demande de lot de diffusion [!DNL Target] entraîne probablement une latence de réponse et des délais accrus.

Les demandes de notification par lots sont traitées de manière séquentielle, ce qui augmente le temps de réponse global à chaque itération. Plus il y a de notifications sur la requête par lots, plus la latence de réponse attendue est élevée, et donc plus le potentiel de dépassements de délai est élevé. Une latence supplémentaire sur les requêtes de notification par lots peut être acceptable pour certains clients. Toutefois, gardez à l’esprit que les dépassements de délai et toute reprise ultérieure peuvent entraîner une latence encore plus importante.

## Offres

| Élément | Limite | Type | Détails |
|---|---|---|---|
| Noms d’offre | 250 caractères | Hard | |
| Nombre d’offres | 150 000 offres au total | Hard | Les erreurs de synchronisation des activités se produisent si la limite de 150 000 offres est dépassée. |

### Taille de l’offre {#offer-size}

Les limites de taille suivantes s’appliquent aux offres (limites strictes) :

* 1 024 Ko pour les offres HTML.
* 1 024 Ko (pour chaque expérience) pour les offres visuelles provenant de l’interface utilisateur.
* 1 024 Ko à partir de l’API.

Si vous utilisez une mbox globale, la limite se rapporte à l’ensemble du contenu renvoyé pour la page. Le fait de limiter la taille de l’offre optimise les temps de chargement des pages. Si la limite est dépassée, le message suivant s’affiche :

« Contenu pour l’expérience trop volumineux pour être diffusé. Modifiez l’expérience afin d’affecter moins de code de page. »

## Profils et scripts

| Élément | Limite | Type | Détails |
|---|---|---|---|
| Scripts de profil actifs (ceux qui sont activés) | 300 | Recommandée | |
| Nombre total de scripts de profil par compte | 2,000 | Recommandée | |
| Zone d’entrée Profil de script dans l’interface utilisateur de [!DNL Target] | 2 000 caractères | Recommandée | La limite dépend de la taille de la chaîne codée, qui peut être beaucoup plus longue que la chaîne brute. Si la chaîne est trop grande, elle échoue avant d&#39;atteindre [!DNL Adobe Target]. |
| Noms des profils de script | 50 caractères | Hard | |
| Valeurs de profil de script | 2 048 caractères | Hard | Voir la section suivante. |

Les scripts de profil peuvent exécuter un nombre limité d’instructions. Pour plus d’informations sur la limitation de la complexité des scripts de profil, consultez [Bonnes pratiques](/help/main/c-target/c-visitor-profile/profile-parameters.md#best).

### Valeurs de profil de script

Pour des raisons de performances, il est recommandé de renvoyer une valeur ne dépassant pas 256 caractères.

* Pour une valeur de retour de chaîne, si la taille de la valeur de retour dépasse 2 048 caractères, le script est désactivé par le système.
* Pour une valeur renvoyée par un tableau, si la taille des valeurs concaténées du tableau dépasse 2 048 caractères, le script est désactivé par le système.

## Recommandations

| Élément | Limite | Type | Détails |
|---|---|---|---|
| Paramètre categoryId | 256 caractères | Hard | |
| Paramètre orderId | 120 caractères | Recommandée | |
| Paramètre orderTotal | 120 caractères | Recommandée | |
| Paramètre productPurchasedId | 50 caractères par valeur séparée par des virgules et 250 caractères au total | Hard | Les valeurs individuelles de plus de 50 caractères sont tronquées par le système. Les longueurs totales supérieures à 250 caractères génèrent une erreur 400. |

### Nombre d’entités

| Élément | Limite | Type | Détails |
|---|---|---|---|
| Entités référencées dans une conception, codées en dur ou par des boucles | 99 | Maximum | |
| Taille du catalogue pour de meilleures performances | Moins d’un million d’éléments par environnement et moins de dix millions d’éléments dans tous les environnements | Recommandée | |
| Taille du catalogue | Dix millions d’articles par environnement et 100 millions d’articles dans tous les environnements | Maximum | Si vous avez entre un et dix millions d’articles par environnement, cela aura une incidence sur les performances de l’interface utilisateur de la **[!UICONTROL recherche catalogue]**. Toutefois, [!DNL Target Recommendations] continue de générer et de fournir des recommandations. |

### Attributs d’entité personnalisés

Le nombre maximal d’attributs d’entité personnalisés est de 100. La longueur maximale dépend du type d’attribut et de la langue.

| Type d’attribut | Limite |
|---|---|
| Valeur unique | 15 000 caractères pour les langues codées au format UTF-8 à un octet et à deux octets, telles que l’anglais et d’autres alphabets latins<br>10 000 caractères pour les langues codées au format UTF-8 à trois octets, telles que le chinois, le japonais et le coréen |
| À plusieurs valeurs | 500 valeurs, avec 100 caractères par valeur |

Le nombre total de caractères sur toutes les valeurs d’un attribut à plusieurs valeurs doit être conforme aux limites de la longueur maximale des attributs personnalisés d’entité à une seule valeur.

### entity.id

| Mise en œuvre | Limite |
|---|---|
| Implémentations nécessitant la capture d’informations d’achat | 50 caractères |
| Implémentations qui nécessitent uniquement des algorithmes basés sur les vues | 1 000 caractères |

La limite de 50 caractères est appliquée, car le paramètre mbox `productPurchasedId` capture le paramètre entity.ids, ce qui limite le nombre de caractères à 50.

Les algorithmes basés sur les vues incluent les vues/vues, les plus consultés, récemment consultés, etc.

### excludedIds {#excludedid}

La limite est de 5 Ko pour les requêtes POST et de 2 083 caractères moins la longueur de l’URL pour les requêtes GET.

Pour les requêtes GET, bien que la limite sur le serveur principal soit de 5 Ko, Microsoft Internet Explorer limite l’URL à 2 083 caractères. La limite réaliste est donc de 2 083 caractères moins la longueur actuelle de l’URL.

## Attributs et propriétés du client

| Élément | Limite | Type | Détails |
|---|---|---|---|
| Noms d’attributs du client | 250 caractères | Hard | Via un flux ou une API. |
| ID d’alias d’attribut du client | 50 caractères | Hard | |
| Taille de fichier maximale pour chaque chargement d’attributs du client à l’aide de la méthode HTTP | 100 MO | Hard | |
| Taille maximale du fichier pour chaque chargement d’attributs du client à l’aide de la méthode FTP | 4 Go | Hard | |
| Attributs du client autorisés à s’abonner | 5 pour [!DNL Target Standard] et 200 pour [!DNL Target Premium] | Hard | |
| Propriétés | 5,000 | Recommandé | |

{{$include /help/_includes/do-not-localize/r-troubleshooting-target/ai-augmented-target-limits.md}}
