---
keywords: Real-time Customer Data Platform;rtcdp;personnalisation;audiences aep;audiences adobe experience platform;attributs de profil
description: Découvrez comment utiliser l’intégration [!DNL Target]/[!DNL Real-Time Customer Data Platform] (RTCDP) pour fournir des données client plus riches et une personnalisation avec plus d’impact.
title: Intégration à Real-Time Customer Data Platform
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
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1141'
ht-degree: 40%
---
# Intégrer à [!DNL Real-Time Customer Data Platform] {#rtcdp-integration}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment l’intégration [!DNL Target]/[!DNL Real-Time Customer Data Platform] (RTCDP) fournit des données client plus riches et une personnalisation avec plus d’impact, y compris les scénarios d’implémentation, le temps d’évaluation des segments, les attributs de profil et les vidéos.

>[!ENDSHADEBOX]

## Aperçu {#overview}

[!DNL Real-Time Customer Data Platform] (RTCDP), qui repose sur [!DNL Adobe Experience Platform], aide les entreprises à rassembler des données connues et anonymes provenant de plusieurs sources d’entreprise. RTCDP permet de créer des profils client qui peuvent être utilisés pour offrir des expériences client personnalisées sur tous les canaux et appareils en temps réel.

Pour plus d’informations sur RTCDP, consultez [Présentation de Real-Time Customer Data Platform](https://experienceleague.adobe.com/docs/experience-platform/rtcdp/overview.html?lang=fr){target=_blank}.

>[!NOTE]
>
>Cette page porte sur l’intégration [!DNL Target]/RTCDP. Depuis août 2026, la destination **[!UICONTROL Adobe Target]** sous-jacente dans le catalogue des destinations Experience Platform est également disponible pour les organisations qui disposent de [!DNL Adobe Journey Optimizer] sans Real-Time CDP. Pour plus d’informations sur les fonctionnalités disponibles pour chaque type de droit, consultez [Droit](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/personalization/adobe-target-connection.html?lang=fr#entitlement){target=_blank}.

Les principales fonctionnalités sont les suivantes :

* Intégration directe de [!DNL Target] à Real-Time CDP/[!DNL Adobe Experience Platform] sur Edge (suppression de la dépendance aux [!DNL Audience Core services] - AAM)
* **[!UICONTROL Carte des destinations Edge Target]** avec gouvernance et application des politiques
* Segments Real-time CDP et attributs de profil partagés

## Scénarios d’implémentation {#implementation-scenarios}

Le tableau suivant indique le type de cas d’utilisation de la personnalisation (session suivante ou même page) disponible pour chaque combinaison de solutions et de méthodes d’implémentation.

| Mise en œuvre | Solutions | Cas d’utilisation activé |
| --- | --- | --- |
| **[!UICONTROL at.js]** | [!DNL Adobe Audience Manager] (AAM) et [!DNL Target] | Personnalisation de la prochaine session |
| **[!UICONTROL at.js]** | [!DNL RTCDP] (Premium ou Ultimate) et [!DNL Target] | Personnalisation de la prochaine session |
| **[!UICONTROL at.js]** | [!DNL RTCDP] (tout SKU), [!DNL AAM] et [!DNL Target] | Personnalisation de la prochaine session |
| [!DNL Adobe Experience Platform Web SDK] ou [!DNL Experience Platform Server-Side API] | [!DNL RTCDP] (tout SKU) et [!DNL Target] | <ul><li>Personnalisation de la prochaine session</li><li>Personnalisation de la même page via Edge</li><li>Application de la gouvernance lors du partage de segments</li></ul> |
| [!DNL Adobe Experience Platform Web SDK] ou [!DNL Experience Platform Server-Side API] | [!DNL RTCDP] (tout SKU), [!DNL AAM] et [!DNL Target] | <ul><li>Personnalisation de la prochaine session<ul><li>Segments [!DNL AAM]</li><li>Segments tiers via [!DNL AAM]</li></ul></li><li>Personnalisation de la même page via Edge<ul><li>Segments [!DNL RTCDP]</li><li>Application de la gouvernance lors du partage de segments</li></ul></li></ul> |
| Combinaison de **[!UICONTROL at.js]** et [!DNL Platform Web SDK] | [!DNL RTCDP] (tout SKU) et [!DNL Target] | <ul><li>Personnalisation de la prochaine session<ul><li>Pour toutes les pages avec **[!UICONTROL at.js]**</li></ul></li><li>Personnalisation de la même page<ul><li>Pour toutes les pages avec [!DNL Platform Web SDK]</li></ul></li></ul> |
| Combinaison de **[!UICONTROL at.js]** et [!DNL Platform Web SDK] | [!DNL RTCDP] (tout SKU), [!DNL AAM] et [!DNL Target] | <ul><li>Personnalisation de la prochaine session<ul><li>Pour toutes les pages avec **[!UICONTROL at.js]**</li><li>Segments [!DNL AAM]</li><li>Segments tiers via [!DNL AAM]</li></ul></li></ul> |

## Temps d’évaluation des segments {#segment-evaluation-time}

Le tableau suivant indique le temps d’évaluation des segments pour les événements provenant de différents scénarios d’implémentation :

| Scénario | Segment Edge (évaluation en millisecondes) | Segment de streaming (évaluation en minutes) | Évaluation de segments par lots |
| --- | --- | --- | --- |
| Événements/données des SDK [!DNL Adobe Experience Platform] | Oui | Oui | S.O. |
| Événements de **[!UICONTROL at.js]** | Non | Oui | S.O. |
| Événements des SDK [!DNL Target Mobile] | Non | Oui | S.O. |
| Événements des téléchargements par lots | Non | Non | Oui |
| Événements des données hors ligne (flux) | Non | Oui | Oui |

## Utiliser des audiences d’[!DNL Adobe Experience Platform] {#aep}

L’utilisation des [audiences](/help/main/c-target/c-audiences/audiences.md) créées dans [!DNL Adobe Experience Platform] fournit des données client plus riches et permet d’offrir une personnalisation plus poussée.

En associant [!DNL Target] à [!DNL Real-Time Customer Data Platform], nos clientes et clients peuvent offrir une personnalisation web plus poussée. Cette intégration déverrouille de nouveaux segments, inaccessibles autrefois pour [!DNL Target], afin d’activer la personnalisation en temps réel en millisecondes sur la première page de la visite d’un client ou d’une cliente sur le web. L’utilisation des audiences et des attributs de profil créés dans [!DNL Adobe Experience Platform] étend les points de données disponibles pour une personnalisation plus riche.

L’intégration permet de déverrouiller les cas d’utilisation clés suivants avec Real-Time CDP :

* Personnalisation de la même page / du hit suivant
* Personnalisation des nouveaux utilisateurs et utilisatrices / utilisateurs et utilisatrices inconnus

## Partager des attributs de profil Real-Time CDP avec [!DNL Target] {#rtcdp-profile-attributes}

Les attributs de profil Real-Time CDP peuvent être transmis à [!DNL Target] pour être utilisés dans les offres HTML et les [Offres JSON](/help/main/c-experiences/c-manage-content/create-json-offer.md).

### Restrictions et considérations relatives aux fonctionnalités {#limitations}

Tenez compte des points suivants :

* Les attributs d’une offre donnée doivent provenir du même sandbox **[!UICONTROL Experience Platform]**. En d’autres termes, une offre ne peut pas contenir d’attributs provenant de différents sandbox **[!UICONTROL Experience Platform]**.
* Les attributs d’une offre donnée peuvent provenir de différentes sources, à savoir du profil [!DNL Target] et du profil **[!UICONTROL Experience Platform]**. En d’autres termes, les attributs peuvent être combinés, qu’ils proviennent de [!DNL Target] ou du profil **[!UICONTROL Experience Platform]**.
* Lorsqu&#39;une offre est définie, des valeurs par défaut peuvent être attribuées pour **[!UICONTROL Attributs de profil Real-Time CDP]**, au cas où l&#39;attribut n&#39;a pas de valeur explicite. Par exemple, si une politique de consentement ou de gouvernance bloque l’utilisation de l’attribut dans le service de personnalisation, la valeur par défaut peut être utilisée à la place.
* [!DNL Target] prend uniquement en charge le type de données « string » pour les attributs de profil [!DNL Adobe Experience Platform] à utiliser dans les offres. Les attributs de type « Map » et « Array » ne sont pas encore pris en charge.

### Exemple de cas d’utilisation JSON {#json-sample}

Un marketeur en ligne souhaite que le profil AEP/unifié transmette les valeurs d’attribut à [!DNL Target] pour fournir une personnalisation en temps réel. En utilisant les **[!UICONTROL attributs de profil Real-Time CDP]**, la valeur de l’attribut **[!UICONTROL Experience Platform]** peut être affichée dans une offre [!DNL Target] à l’aide du remplacement de jeton. Par exemple, la personnalisation en fonction de la couleur préférée d’un client utilise `${aep.profile.favoriteColor}`, et la valeur du niveau de fidélité et du point de fidélité utilise les jetons `${aep.loyalty.tier}` et `${aep.loyalty.points}`.

Une offre JSON qui partage des attributs de profil AEP/unifié avec [!DNL Target] est créée comme suit :

1. Lors de la [création d’une offre JSON](/help/main/c-experiences/c-manage-content/create-json-offer.md), dans la liste **[!UICONTROL Sélectionner un nom de sandbox de profil]**, sélectionnez la sandbox de votre choix.

1. Dans la liste **[!UICONTROL Sélectionner un attribut de profil]**, sélectionnez les attributs souhaités.

1. (Facultatif) Dans la liste **[!UICONTROL Insérer une valeur par défaut]**, sélectionnez les valeurs souhaitées.

1. Cliquez sur **[!UICONTROL Ajouter]**.

## Plus d’informations {#more-information}

Pour plus d’informations, voir les rubriques suivantes :

* [Notes de mise à jour des destinations](https://experienceleague.adobe.com/docs/experience-platform/release-notes/latest.html?lang=fr#destinations){target=_blank}
* [Configurer des destinations de personnalisation pour la personnalisation de la même page et de la page suivante](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/configure-personalization-destinations.html?lang=fr){target=_blank}
* [Connexion Adobe Target](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/personalization/adobe-target-connection.html?lang=fr){target=_blank}
* [Attributs de mappage](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/activate-profile-request-destinations.html?lang=fr#map-attributes){target=_blank}
* [Activer les audiences vers des destinations de personnalisation Edge](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/activate-edge-personalization-destinations.html?lang=fr){target=_blank}
* [Personnalisation de la même page et de la page suivante via les destinations  [!DNL Adobe Target]  et Custom Personalization](https://experienceleague.adobe.com/docs/experience-platform/destinations/destinations-faq.html?lang=fr#same-next-page-personalization){target=_blank}

## Vidéos et articles de blog {#videos-blogs}

Les vidéos et articles de blog suivants apportent des informations supplémentaires sur la personnalisation améliorée avec [!DNL Target] et RTCDP.

+++ Vidéo : personnalisation du hit suivant avec Real-Time CDP et [!DNL Adobe Target]

Cette vidéo montre comment personnaliser l’accès suivant avec [!DNL Real-Time Customer Data Platform] et [!DNL Adobe Target]. La destination [!DNL Adobe Target] dans [!DNL Real-Time CDP] permet d’utiliser [!DNL Experience Platform] segments dans [!DNL Adobe Target] pour la personnalisation de la même page et de la page suivante avec prise en charge de la gouvernance et de la confidentialité.

Pour plus d’informations, voir [Personnalisation de l’accès suivant avec Real-Time CDP et Adobe Target](https://experienceleague.adobe.com/docs/platform-learn/tutorials/experience-cloud/next-hit-personalization.html?lang=fr){target=_blank}.

>[!VIDEO](https://video.tv.adobe.com/v/342977?captions=fre_fr&quality=12&learn=on)

+++

+++ Vidéo : configurer la destination [!DNL Adobe Target] dans [!DNL Real-Time Customer Data Platform]

Cette vidéo montre comment configurer la destination [!DNL Adobe Target] dans [!DNL Real-Time Customer Data Platform] pour commencer à envoyer des segments et des attributs de profil de [!DNL Real-Time CDP] à [!DNL Target].

>[!VIDEO](https://video.tv.adobe.com/v/3449795/?captions=fre_fr&learn=on)

+++

+++ Vidéo : activer les segments et les attributs de profil

Cette vidéo montre comment activer les segments et les attributs de profil de [!DNL Adobe Real-Time Customer Data Platform] à [!DNL Adobe Target] pour afficher du contenu personnalisé en temps réel sur des sites web, des applications mobiles et d’autres propriétés numériques.

>[!VIDEO](https://video.tv.adobe.com/v/3447357/?captions=fre_fr&learn=on)

+++

+++ Vidéo : utiliser les segments [!DNL Real-Time CDP] dans [!DNL Target]

Cette vidéo montre comment utiliser [!DNL Real-Time Customer Data Platform] segments dans [!DNL Adobe Target] pour offrir des expériences personnalisées sur des sites web et des applications mobiles.

>[!VIDEO](https://video.tv.adobe.com/v/3446829/?captions=fre_fr&learn=on)

+++

+++ Vidéo : utiliser les attributs de profil [!DNL Real-Time CDP] dans [!DNL Adobe Target]

Cette vidéo montre comment utiliser les attributs de profil [!DNL Adobe Real-Time Customer Data Platform] dans [!DNL Adobe Target] pour offrir des expériences personnalisées sur des sites web et des applications mobiles.

>[!VIDEO](https://video.tv.adobe.com/v/3451895/?captions=fre_fr&learn=on)

+++

+++ Blog et vidéo [!DNL Adobe Target] : personnalisation améliorée de la même page

[[!DNL Adobe] annonce le Personalization amélioré de la même page avec [!DNL Adobe Target] et [!DNL Real-time Customer Data Platform]](https://blog.adobe.com/en/publish/2021/10/05/adobe-announces-same-page-enhanced-personalization-with-adobe-target-real-time-customer-data-platform){target=_blank}

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-integrating-with-rtcdp.md}}
