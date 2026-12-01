---
keywords: Aperçu et référence
description: Découvrez comment utiliser Adobe [!DNL Target] avec Adobe Campaign pour optimiser le contenu des e-mails.
title: Intégration de Target à Adobe Campaign
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 605b8fe4-e32f-43bc-9131-245008b655e1
TQID: https://experienceleague.adobe.com/RMW9ijj8UqzrDr1-PKwwfw5aWfH4YmtSi1HR7rLDSZ4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '422'
ht-degree: 29%
---
# Intégrer [!DNL Target] à Adobe Campaign {#campaign-target-integration}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment [!DNL Target] et [!DNL Adobe Campaign] travaillent ensemble pour optimiser le contenu des e-mails, y compris les limitations et les étapes pour inclure une offre [!DNL Target] dans un e-mail.

>[!ENDSHADEBOX]

[!DNL Target] avec [!DNL Adobe Campaign] optimise le contenu des e-mails. Une offre de redirection est créée dans [!DNL Target] et [!DNL Adobe Campaign] gère les offres par e-mail. Par exemple, différentes offres peuvent être affichées pour les destinataires masculins et féminins.

## Fonctionnement de l’intégration {#how-it-works}

L’intégration se produit à l’ouverture du courrier électronique. Lorsque le client ouvre l&#39;e-mail, un appel est effectué à [!DNL Target] et une version dynamique du contenu s&#39;affiche. Le contenu est une image statique compatible avec tous les navigateurs. [!DNL Target] suit la réaction à l’offre au niveau de l’audience ou de la session. Ces données sont disponibles dans les rapports [!DNL Target].

[!DNL Target] peut effectuer le suivi des données suivantes :

* Agent utilisateur
* Adresse IP
* Emplacement géographique
* Segment associé à l’ID du visiteur dans [!DNL Target] (soumis à approbation juridique)
* Données du Datamart [!DNL Campaign]

Les deux solutions sont utilisées pour configurer différentes parties de l’intégration :

| Solution | Partie de l’intégration |
|---|---|
| [!DNL Target] | La boîte brute et l’expérience |
| [!DNL Campaign] | La diffusion |

>[!NOTE]
>
>Lors de l’utilisation d’une rawbox et de [!DNL Target], consultez l’avis de sécurité important sous [Création de listes autorisées qui spécifient les hôtes autorisés à envoyer des appels de mbox à Target](/help/main/administrating-target/hosts.md#allowlist).

## Limites {#limitations}

L’intégration présente les limites suivantes :

* Le contenu ne peut pas être personnalisé, car seule une image peut être utilisée.
* Le tracking n&#39;est pas consolidé dans [!DNL Adobe Campaign].
* Il n’existe pas d’expérience utilisateur unifiée.

## Avant de commencer {#section_FF19BF1BCA064260930BF6C141313B0E}

Avant que [!DNL Adobe Campaign] ne soit utilisé pour configurer les offres par e-mail ciblées, configurez les éléments suivants dans [!DNL Target] :

* Deux ou plusieurs [!DNL Target] offres de redirection

  Voir [Créer une offre de redirection](/help/main/c-experiences/c-manage-content/offer-redirect.md).

* Une activité [!DNL Target] avec une expérience pour chaque offre et la [mesure de succès](/help/main/c-activities/r-success-metrics/success-metrics.md) souhaitée.

  Voir [Redirection vers une URL](/help/main/c-experiences/c-visual-experience-composer/redirect-offer.md).

Démarrez l’activité dans [!DNL Target] avant de configurer la partie [!DNL Campaign] de l’intégration.

## Inclure une offre [!DNL Target] dans un e-mail [!DNL Adobe Campaign] {#section_B201BBE27A704E18AF0D553F35695837}

Une offre [!DNL Target] est incluse dans un e-mail dans [!DNL Adobe Campaign] en tant qu’image dynamique diffusée par [!DNL Adobe Target].

1. Créez un e-mail dans [!DNL Adobe Campaign].

1. Dans les propriétés du courrier électronique, cliquez sur **[!UICONTROL Inclure]** > **[!UICONTROL Image dynamique provenant d’Adobe Target]**.

1. Sélectionnez l’image par défaut dans les ressources partagées.

1. Spécifiez l’emplacement (rawbox).

1. Ajoutez tout autre paramètre de décision, comme le sexe du destinataire.

1. Prévisualisez le courrier électronique en sélectionnant au moins un destinataire pour chaque offre (dans ce cas, un homme et une femme).

1. Dans [!DNL Campaign], définissez le serveur Edge [!DNL Target] utilisé pour contrôler l’activité et le nom du tenant.

1. Spécifiez le compte externe utilisé pour [!DNL Adobe Experience Cloud] afin d’accéder aux ressources dans [!DNL Experience Cloud].

Pour plus d&#39;informations, consultez la documentation [!DNL Adobe Campaign].

## Vidéo : intégrer [!DNL Target] à [!DNL Campaign] {#video}

>[!VIDEO](https://video.tv.adobe.com/v/3508008?captions=fre_fr)

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-campaign-and-target.md}}
