---
keywords: Real-time Customer Data Platform;rtcdp;personnalisation;audiences aep;audiences adobe experience platform;attributs de profil
description: Découvrez comment utiliser l’intégration [!DNL Target]/[!DNL Real-Time Customer Data Platform] (RTCDP) pour fournir des données client plus riches et une personnalisation avec plus d’impact.
title: Comment intégrer [!DNL Target] à [!DNL Real-Time Customer Data Platform] ?
feature: Integrations
role: User, Admin, Developer
level: Intermediate
exl-id: 1c066b62-91a2-4b8c-807a-3cc56fca7778
TQID: https://experienceleague.adobe.com/0Zw98ulFxHFH-PdV8tmocpOXYCKR2ciKtqFKwD44iiM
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
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '1240'
ht-degree: 65%
---
# Intégrer à [!DNL Real-Time Customer Data Platform]

[!DNL Real-Time Customer Data Platform] (RTCDP), qui repose sur [!DNL Adobe Experience Platform], aide les entreprises à rassembler des données connues et anonymes provenant de plusieurs sources d’entreprise. RTCDP vous permet de créer des profils clients afin d’offrir des expériences personnalisées à votre clientèle sur l’ensemble des canaux et appareils en temps réel.

Pour plus d’informations sur RTCDP, consultez [Présentation de Real-Time Customer Data Platform](https://experienceleague.adobe.com/docs/experience-platform/rtcdp/overview.html?lang=fr){target=_blank}.

>[!NOTE]
>
>Cet article se concentre sur l’intégration [!DNL Target]/RTCDP. Depuis août 2026, la destination **[!UICONTROL Adobe Target]** sous-jacente dans le catalogue des destinations Experience Platform est également disponible pour les organisations qui disposent de [!DNL Adobe Journey Optimizer] sans Real-Time CDP. Consultez [Droit](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/personalization/adobe-target-connection.html?lang=fr#entitlement){target=_blank} dans le guide *Connexion Adobe Target* pour plus d’informations sur les fonctionnalités disponibles pour chaque type de droit.

## Fonctionnalités principales

Les principales fonctionnalités sont les suivantes :

* Intégration directe de [!DNL Target] à Real-Time CDP/[!DNL Adobe Experience Platform] sur Edge (suppression de la dépendance aux [!DNL Audience Core services] - AAM)
* [!UICONTROL Carte des destinations Edge Target] avec gouvernance et application des politiques
* Segments Real-time CDP et attributs de profil partagés

## Scénarios d’implémentation

Les sections suivantes indiquent le type de cas d’utilisation de la personnalisation (session suivante ou même page) disponible lors de l’utilisation de différentes méthodes d’implémentation :

### Implémentation d’at.js

| Solutions | Cas d’utilisation activé |
| --- | --- |
| <ul><li>[!DNL Adobe Audience Manager] (AAM) et [!DNL Target]</li><li>[!DNL RTCDP] (Premium ou Ultimate) et [!DNL Target]</li><li>[!DNL RTCDP] (tout SKU), [!DNL AAM] et [!DNL Target]</li></ul> | Personnalisation de la prochaine session |

### Implémentation du [!DNL Adobe Experience Platform Web SDK] ou de l’[!DNL Experience Platform Server-Side API]

| Solutions | Cas d’utilisation activé |
| --- | --- |
| <ul><li>[!DNL RTCDP] (tout SKU) et [!DNL Target]</li></ul> | <ul><li>Personnalisation de la prochaine session</li><li>Personnalisation de la même page via Edge</li><li>Application de la gouvernance lors du partage de segments</li></ul> |
| <ul><li>[!DNL RTCDP] (tout SKU), [!DNL AAM] et [!DNL Target]</li></ul> | <ul><li>Personnalisation de la prochaine session</li><ul><li>Segments [!DNL AAM]</li><li>Segments tiers via [!DNL AAM]</li></ul><li>Personnalisation de la même page via Edge</li><ul><li>Segments [!DNL RTCDP]</li><li>Application de la gouvernance lors du partage de segments</li></ul> |

### Combinaison de l’implémentation de [!UICONTROL at.js] et [!DNL Platform Web SDK]

| Solutions | Cas d’utilisation activé |
| --- | --- |
| <ul><li>[!DNL RTCDP] (tout SKU) et [!DNL Target]</li></ul> | <ul><li>Personnalisation de la prochaine session<ul><li>Pour toutes les pages avec [!UICONTROL at.js]</li></ul></li><li>Personnalisation de la même page<ul><li>Pour toutes les pages avec [!DNL Platform Web SDK]</li></ul></li></ul> |
| <ul><li>[!DNL RTCDP] (tout SKU), [!DNL AAM] et [!DNL Target]</li></ul> | <ul><li>Personnalisation de la prochaine session</li><ul><li>Pour toutes les pages avec [!UICONTROL at.js]</li><li>Segments [!DNL AAM]</li><li>Segments tiers via [!DNL AAM]</li></ul> |

## Temps d’évaluation des segments

Le tableau suivant indique le temps d’évaluation des segments pour les événements provenant de différents scénarios d’implémentation :

| Scénario | Segment Edge (évaluation en millisecondes) | Segment de streaming (évaluation en minutes) | Évaluation de segments par lots |
| --- | --- | --- | --- |
| Événements/données des SDK [!DNL Adobe Experience Platform] | Oui | Oui | S.O. |
| Événements de [!UICONTROL at.js] | Non | Oui | S.O. |
| Événements des SDK [!DNL Target Mobile] | Non | Oui | S.O. |
| Événements des téléchargements par lots | Non | Non | Oui |
| Événements des données hors ligne (flux) | Non | Oui | Oui |

## Utiliser des audiences d’[!DNL Adobe Experience Platform] {#aep}

Les [audiences](/help/main/c-target/c-audiences/audiences.md) créées dans [!DNL Adobe Experience Platform] fournissent des données clientes plus riches et permettent d’offrir une personnalisation plus poussée. Le [Real-Time Customer Data Platform](https://experienceleague.adobe.com/docs/experience-platform/rtcdp/overview.html?lang=fr){target=_blank} (RTCDP), basé sur [!DNL Adobe Experience Platform], aide les entreprises à rassembler des données connues et anonymes provenant de plusieurs sources d’entreprise. Ce processus vous permet de créer des profils clients afin d’offrir des expériences personnalisées à votre clientèle sur l’ensemble des canaux et appareils en temps réel.

En associant [!DNL Target] à [!DNL Real-Time Customer Data Platform], nos clientes et clients peuvent offrir une personnalisation web plus poussée. Cette intégration vous permet de déverrouiller de nouveaux segments, inaccessibles autrefois pour [!DNL Target], afin d’activer la personnalisation en temps réel en millisecondes sur la première page de la visite d’un client ou d’une cliente sur le web. Utilisez les audiences et les attributs de profil créés dans [!DNL Adobe Experience Platform] pour étendre les points de données disponibles pour une personnalisation plus riche.

L’intégration permet de déverrouiller les cas d’utilisation clés suivants avec Real-Time CDP :

* Personnalisation de la même page / du hit suivant
* Personnalisation des nouveaux utilisateurs et utilisatrices / utilisateurs et utilisatrices inconnus

## Partager des attributs de profil Real-Time CDP avec [!DNL Target] {#rtcdp-profile-attributes}

Les attributs de profil Real-Time CDP peuvent être transmis à [!DNL Target] pour être utilisés dans les offres HTML et les [Offres JSON](/help/main/c-experiences/c-manage-content/create-json-offer.md).

### Limites et considérations de la fonctionnalité Attributs de profil Real-Time CDP {#limitations}

Tenez compte des points suivants :

* Les attributs d’une offre donnée doivent provenir du même sandbox [!UICONTROL Experience Platform]. (En d’autres termes, une offre ne peut pas contenir d’attributs provenant de différents sandbox [!UICONTROL Experience Platform].)
* Les attributs d’une offre donnée peuvent provenir de différentes sources, à savoir du profil [!DNL Target] et du profil [!UICONTROL Experience Platform]. (En d’autres termes, vous pouvez combiner des attributs provenant soit de [!DNL Target], soit du profil [!UICONTROL Experience Platform].)
* Lors de la définition d’une offre, vous pouvez attribuer des valeurs par défaut pour les [!UICONTROL attributs de profil Real-Time CDP], au cas où l’attribut n’a pas de valeur explicite. Par exemple, si une politique de consentement ou de gouvernance bloque l’utilisation de l’attribut dans le service de personnalisation, la valeur par défaut peut être utilisée à la place.
* [!DNL Target] prend uniquement en charge le type de données « string » pour les attributs de profil [!DNL Adobe Experience Platform] à utiliser dans les offres. Les attributs de type « Map » et « Array » ne sont pas encore pris en charge.

### Exemple de cas d’utilisation JSON

En tant que personne travaillant dans le marketing en ligne, vous souhaitez que le profil AEP/unifié transmette les valeurs d’attribut à [!DNL Target] pour fournir une personnalisation en temps réel. En utilisant les [!UICONTROL attributs de profil Real-Time CDP], vous pouvez afficher la valeur de l’attribut [!UICONTROL Experience Platform] dans une offre [!DNL Target] à l’aide du remplacement de jeton. Vous pouvez, par exemple, personnaliser votre offre en fonction de la couleur préférée d’un client ou d’une cliente à l’aide de `${aep.profile.favoriteColor}`, ou de son niveau de fidélité et de la valeur de ses points de fidélité à l’aide des jetons `${aep.loyalty.tier}` et `${aep.loyalty.points}`.

Pour créer une offre JSON afin de partager des attributs de profil AEP/unifié avec [!DNL Target], procédez comme suit :

1. Lors de la [création d’une offre JSON](/help/main/c-experiences/c-manage-content/create-json-offer.md), dans la liste **[!UICONTROL Sélectionner une source]**, sélectionnez **[!UICONTROL Adobe Experience Platform]**.
1. Dans la liste **[!UICONTROL Sélectionner un nom de sandbox de profil]**, sélectionnez la sandbox de votre choix.
1. Dans la liste **[!UICONTROL Sélectionner un attribut de profil]**, sélectionnez les attributs souhaités.
1. (Facultatif) Dans la liste **[!UICONTROL Insérer une valeur par défaut]**, sélectionnez les valeurs souhaitées.
1. Cliquez sur **[!UICONTROL Ajouter]**.

L’illustration suivante montre l’ajout des deux attributs de profil `loyalty.tier` et `loyalty.points` à l’offre JSON.

![Image d’attribut partagé d’offre json d’AEP](/help/main/c-experiences/c-manage-content/assets/offer-json-aep-shared-attribute.png)

## Liens vers plus d’informations

Pour plus d’informations, voir les rubriques suivantes :

* [Notes de mise à jour des destinations](https://experienceleague.adobe.com/docs/experience-platform/release-notes/latest.html?lang=fr#destinations){target=_blank} dans les *Notes de mise à jour de Adobe Experience Platform*
* [Configurez des destinations de personnalisation pour la personnalisation de la même page et de la page suivante](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/configure-personalization-destinations.html?lang=fr){target=_blank} dans le guide *Présentation des destinations*.
* [Connexion Adobe Target](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/personalization/adobe-target-connection.html?lang=fr){target=_blank} dans le guide *Vue d’ensemble des destinations*
* [Attributs de mappage](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/activate-profile-request-destinations.html?lang=fr#map-attributes){target=_blank} dans le guide *Présentation des destinations*.
* [Activer les audiences vers des destinations de personnalisation Edge](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/activate-edge-personalization-destinations.html?lang=fr){target=_blank} dans le guide *Présentation des destinations*.
* [Personnalisation de la même page et de la page suivante via les  [!DNL Adobe Target]  destinations Personalization personnalisées](https://experienceleague.adobe.com/docs/experience-platform/destinations/destinations-faq.html?lang=fr#same-next-page-personalization){target=_blank} sous « Questions fréquentes » dans le guide *Vue d’ensemble des destinations*.

## Vidéos et articles de blog {#videos-blogs}

Consultez les vidéos et articles de blog suivants pour en savoir plus sur la personnalisation améliorée à l’aide de Target et de la plateforme RTCDP :

### Vidéo : personnalisation du hit suivant avec Real-Time CDP et [!DNL Adobe Target]{#RTCDP}

Découvrez comment personnaliser le hit suivant avec [!DNL Real-Time Customer Data Platform] et [!DNL Adobe Target]. La destination [!DNL Adobe Target] dans [!DNL Real-Time CDP] permet d’utiliser des segments [!DNL Experience Platform] dans [!DNL Adobe Target] afin d’offrir une personnalisation de la même page et de la page suivante, avec prise en charge de la gouvernance et de la confidentialité.

Pour plus d’informations, consultez [Personnalisation de l’accès suivant avec Real-Time CDP et Adobe Target](https://experienceleague.adobe.com/docs/platform-learn/tutorials/experience-cloud/next-hit-personalization.html?lang=fr){target=_blank} dans le guide *Tutoriels sur Platform*.

>[!VIDEO](https://video.tv.adobe.com/v/342977?captions=fre_fr&quality=12&learn=on)

### Vidéo : configurer la destination [!DNL Adobe Target] dans [!DNL Real-Time Customer Data Platform]

Découvrez comment configurer la destination [!DNL Adobe Target] dans [!DNL Real-Time Customer Data Platform] pour commencer à envoyer des segments et des attributs de profil à partir de [!DNL Real-Time CDP] vers [!DNL Target].

>[!VIDEO](https://video.tv.adobe.com/v/3449795/?captions=fre_fr&learn=on)

### Vidéo : activer les segments et les attributs de profil

Découvrez comment activer les segments et les attributs de profil à partir de [!DNL Adobe Real-Time Customer Data Platform] vers [!DNL Adobe Target] pour afficher du contenu personnalisé en temps réel sur vos sites web, applications mobiles et autres propriétés numériques.

>[!VIDEO](https://video.tv.adobe.com/v/3447357/?captions=fre_fr&learn=on)

### Vidéo : utiliser les segments [!DNL Real-Time CDP] dans [!DNL Target]

Découvrez comment utiliser les segments [!DNL Real-Time Customer Data Platform] dans [!DNL Adobe Target] pour offrir des expériences personnalisées sur votre site web et vos applications mobiles.

>[!VIDEO](https://video.tv.adobe.com/v/3446829/?captions=fre_fr&learn=on)

### Vidéo : utiliser les attributs de profil [!DNL Real-Time CDP] dans [!DNL Adobe Target]

Découvrez comment utiliser les attributs de profil [!DNL Adobe Real-Time Customer Data Platform] dans [!DNL Adobe Target] pour offrir des expériences personnalisées sur votre site web et vos applications mobiles.

>[!VIDEO](https://video.tv.adobe.com/v/3451895/?captions=fre_fr&learn=on)

### Blog et vidéo [!DNL Adobe Target] : personnalisation améliorée de la même page

[[!DNL Adobe] annonce le Personalization amélioré de la même page avec [!DNL Adobe Target] et [!DNL Real-time Customer Data Platform]](https://blog.adobe.com/en/publish/2021/10/05/adobe-announces-same-page-enhanced-personalization-with-adobe-target-real-time-customer-data-platform){target=_blank}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-integrating-with-rtcdp.md}}
