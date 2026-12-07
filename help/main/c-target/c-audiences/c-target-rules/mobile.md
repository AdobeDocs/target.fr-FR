---
keywords: ciblage;mobile;mobile target;deviceatlas;iphone;modèles d’iphone;device atlas;largeur d’affichage;largeur d’affichage;hauteur d’affichage;type d’appareil;hauteur d’affichage;téléphone;tablette;modèle d’appareil
description: Découvrez comment créer des audiences dans [!DNL Adobe Target] pour cibler les appareils mobiles.
title: Puis-je cibler les visiteurs en fonction des options mobiles ?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 73d5c80c-bfa2-4806-8c04-652781b70bf2
TQID: https://experienceleague.adobe.com/oCyCtd21XayR3G4ClrQwyqcrgyxS4nmUONE-iIwavOY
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
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '873'
ht-degree: 23%
---
# Mobile {#mobile}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment cibler des appareils mobiles dans une audience, comment fonctionne le ciblage mobile et ce qu’il faut prendre en compte lors du ciblage d’appareils spécifiques.

>[!ENDSHADEBOX]

La catégorie [!UICONTROL Mobile] du créateur d’audiences cible les appareils mobiles en fonction de paramètres tels que l’appareil mobile, le type d’appareil, le fournisseur d’appareil, les dimensions d’écran, etc.

Par exemple, pour afficher un contenu différent pour les utilisateurs qui consultent une page à l’aide d’un téléphone et pour les utilisateurs qui consultent à l’aide d’un ordinateur, sélectionnez l’audience **[!UICONTROL Mobile]**, puis sélectionnez l’option **[!UICONTROL Est un téléphone mobile]**. Vous pouvez ensuite ajouter des détails spécifiques importants pour l’activité, tels que le type de téléphone et la taille de l’écran (en pixels).

## Créer une audience qui cible les appareils mobiles {#create}

Créez l’audience afin d’afficher un contenu différent aux visiteurs selon l’appareil qu’ils utilisent.

1. Dans l’interface [!DNL Target], cliquez sur **[!UICONTROL Audiences]** > **[!UICONTROL Créer une audience]**.

1. Nommez l’audience et ajoutez une description facultative.

1. Glissez-déposez **[!UICONTROL Mobile]** dans le volet du créateur d’audiences.

1. Cliquez sur **[!UICONTROL Select]**, puis sélectionnez l&#39;une des options suivantes. Plusieurs propriétés d’appareil mobile peuvent être sélectionnées, et plusieurs sélections sont reliées par un opérateur OR.

   * Nom marketing du périphérique
   * Modèle de périphérique
   * Fournisseur de périphérique
   * Appareil mobile
   * Téléphone mobile
   * Tablette
   * Système d’exploitation
   * Hauteur de l’écran (px)
   * Largeur de l’écran (px)

   >[!NOTE]
   >
   >Le ciblage par opérateur d’appareil mobile est disponible dans les [Paramètres géographiques](/help/main/c-target/c-audiences/c-target-rules/geo.md#geo).

1. (Facultatif) Configurez des règles supplémentaires pour l’audience.

1. Cliquez sur **[!UICONTROL Done]** (Terminé).

L’illustration suivante présente une audience ciblant des visiteurs utilisant des appareils fabriqués par Google qui sont des appareils mobiles.

![Ciblage d’appareils mobiles](assets/target_mobile.png)

## Fonctionnement du ciblage mobile {#how-it-works}

Le ciblage mobile est fourni par [DeviceAtlas](https://deviceatlas.com/device-data/user-agent-tester), un service de DotMobi. DeviceAtlas est une base de données complète de périphériques mobiles créée à partir des données compilées provenant de nombreuses sources, dont les fabricants et les opérateurs réseau. Ces données sont ensuite vérifiées, référencées de manière croisée et validées afin de créer une base de données d’appareils mobiles vaste et précise.

Les périphériques sont détectés en analysant les chaînes d’agent-utilisateur. Certains fabricants de périphériques, notamment Apple, inhibent cette fonctionnalité en ne fournissant pas suffisamment d’informations dans l’agent-utilisateur. Par exemple, les appareils Apple ne partagent pas de jetons spécifiques au modèle d’appareil dans l’interface utilisateur. Par conséquent, il n’est pas possible de détecter les modèles iPhone (tels qu’iPhone 12 Pro, iPhone 12 et iPhone 11 Pro Max) à l’aide d’une méthode simple basée sur des mots-clés.

### Paramètres collectés pour les appareils Apple {#apple-parameters}

Pour détecter les iPhone et les autres appareils Apple avec précision, [!DNL Target] collecte des données supplémentaires à l’aide des paramètres suivants :

| Paramètre | Type | Description |
|--- |--- |--- |
| devicePixelRatio | Chaîne | Rapport entre les pixels physiques et les pixels indépendants de l’appareil (dips) sur le navigateur. Par exemple, « 1,5 » ou « 2 » |
| screenOrientation | Chaîne | L’appareil et le moteur JavaScript du navigateur prennent en charge l’orientation d’appareil. Peut être Paysage ou Portrait. |
| webGLRenderer | Chaîne | Rendu de navigateur du pilote graphique. |

>[!NOTE]
>
>Les clients qui utilisent Mobile SDK n’ont rien à faire pour appliquer cette fonctionnalité. Les clients utilisant at.js doivent [procéder à une mise à niveau vers at.js version 1.5.0](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=fr){target=_blank} (ou version ultérieure).

Les clients qui utilisent une intégration personnalisée (n’utilisant pas at.js ou le SDK mobile) peuvent collecter ces paramètres eux-mêmes et les transmettre en tant que paramètres mbox.

## Considérations {#considerations}

Tenez compte des informations suivantes lors du ciblage des appareils mobiles.

### Ciblage des appareils exécutant iOS 12.2 ou une version ultérieure

En raison des nouvelles modifications introduites dans iOS 12.2, la création d’une audience avec des règles définies par **[!UICONTROL Nom marketing de l’appareil]** et **[!UICONTROL Modèle de l’appareil]** qui spécifient les modèles iPhone est affectée. [!DNL Target] ne peut plus cibler les utilisateurs et utilisatrices disposant d’iPhones sur lesquels iOS 12.2 (ou version ultérieure) est installé. Cependant, si ces utilisateurs ne disposent pas d’iOS 12.2 (ou version ultérieure), le ciblage du modèle iPhone continue de fonctionner correctement.

La mise à jour d’iOS 12.2 (ou version ultérieure) n’affecte pas l’identification des modèles suivants, car ces modèles ne prennent pas en charge la mise à niveau vers iOS 12.2 : iPhone, iPhone 3G, iPhone 3GS, iPhone 4, iPhone 4s, iPhone 5, iPhone 5c, iPad, iPad 2, iPad/Retina display, iPad Retina (4e génération), iPod Touch 4 et iPod Touch 5.

### Ciblage des appareils exécutant Safari 14.0.2 (ou version ultérieure)

Lors de l’utilisation de règles mobiles pour cibler des appareils exécutant Safari version 14.0.2 (ou ultérieure) sur macOS, en raison d’un problème connu impliquant les user agents d’Apple et DeviceAtlas, [!DNL Target] identifie incorrectement Safari sur les appareils Mac et iPad. Cette question sera abordée à l&#39;avenir.

### Scripts personnalisés qui remplacent l’agent utilisateur {#custom-scripts-overwrite-user-agent}

Le ciblage des appareils mobiles repose sur la chaîne Agent-utilisateur. De ce fait, tout script personnalisé sur la page qui modifie `navigator.userAgent` avant que [!DNL Target] ne le lise peut entraîner l’échec du ciblage des appareils.

Si un site web possède un script personnalisé qui écoute tous les événements au lieu de l’événement spécifique dont il a besoin, le script peut involontairement intercepter un événement [!DNL Web SDK] et remplacer `navigator.userAgent`. Par conséquent, [!DNL Target] reçoit des informations incorrectes sur l’appareil au lieu de l’appareil réel du visiteur, et l’expérience attendue n’est pas diffusée.

Si le ciblage des appareils mobiles ne se comporte pas comme prévu, vérifiez si des scripts personnalisés ou des écouteurs d&#39;événement sur la page modifient `navigator.userAgent` et définissez ces écouteurs de manière aussi étroite que possible afin qu&#39;ils n&#39;interceptent pas involontairement [!DNL Target] ou les événements Web SDK.

## Vidéo de formation {#training-video}

+++ Création d’audiences

Cette vidéo contient des informations sur l’utilisation des catégories d’audience :

* Créer des audiences
* Définir des catégories d’audiences

>[!VIDEO](https://video.tv.adobe.com/v/3507772?captions=fre_fr)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-mobile.md}}
