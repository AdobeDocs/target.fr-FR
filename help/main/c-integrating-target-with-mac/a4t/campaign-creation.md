---
keywords: a4t, A4T, Analytics en tant que source de reporting pour Target
description: Découvrez comment configurer une activité dans Adobe [!DNL Target] qui utilise Adobe Analytics comme source de création de rapports (A4T).
title: Création d’une activité utilisant Analytics en tant que source de rapports
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 6a09764a-8bf1-4f69-b871-fb23136f933e
TQID: 'https://experienceleague.adobe.com/7fdf22c0HzpPYQbKgGjHEy23oJQsjQTJpfqy93mG1kI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '663'
ht-degree: 9%
---
# Création d’une activité utilisant Analytics en tant que source de rapports {#create-a4t-activity}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer une activité dans [!DNL Adobe Target] qui utilise [!DNL Adobe Analytics] comme source de création de rapports (A4T).

>[!ENDSHADEBOX]

Une activité dans [!DNL Adobe Target] peut utiliser [!DNL Adobe Analytics] comme source des rapports (A4T). La création d’une telle activité est similaire à la configuration d’une activité [!DNL Target] normale, avec quelques différences importantes. Par exemple, un segment pour les rapports ne peut pas être sélectionné lorsque l’activité est créée, car tous les segments disponibles dans [!DNL Analytics] peuvent être appliqués lorsqu’un rapport est affiché.

## Avant de commencer {#before-you-begin}

Avant de configurer une activité qui utilise [!DNL Analytics] comme source de création de rapports, définissez l’objectif de l’activité, tel que l’amélioration du chiffre d’affaires par visiteur (RPV) ou l’augmentation du nombre de clics sur le panier. Sélectionnez une mesure de succès finale de l’activité. D’autres mesures peuvent être sélectionnées à tout moment dans [!DNL Analytics], mais une mesure spécifique que le test est censé affecter doit toujours être spécifiée.

## Considérations {#a4t-activity-considerations}

Les points suivants décrivent les différences entre une activité A4T et une activité normale.

### Noms d’activité

* Un nom d’activité ne peut pas inclure le caractère « % » si [!DNL Analytics] est utilisé comme source de rapports.
* Le même nom d’activité ne doit pas être utilisé pour deux activités provenant d’[espaces de travail](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) distincts qui utilisent les rapports A4T.

### Objectif de l’activité {#activity-goal}

Chaque activité nécessite une mesure de succès comme objectif. L’objectif est l’activité de conversion qui signale une activité réussie. Il est recommandé de ne jamais exécuter un test sans objectif d’amélioration spécifique. La définition d’un objectif n’empêche pas l’utilisation d’une autre mesure lors de l’évaluation des résultats du test. L&#39;objectif est cependant de rappeler une chose à améliorer avec l&#39;activité.

Une mesure personnalisée basée sur [!DNL Target] peut être envoyée à [!DNL Analytics] au lieu de dépendre uniquement des données [!DNL Analytics]. Par exemple, il est possible de surveiller les clics sur une page dont le suivi n&#39;est généralement pas assuré par [!DNL Analytics]. Cette mesure personnalisée est envoyée automatiquement à [!DNL Analytics] à partir du serveur [!DNL Target] et apparaît comme la mesure « [!DNL Target] Conversion » dans le sélecteur de mesures dans [!DNL Analytics]. La mesure de conversion [!DNL Target] est vide lorsque [!DNL Analytics] mesures sont utilisées.

### Visiteurs après l’objectif

Le visiteur reste dans l’activité une fois l’objectif atteint. Le visiteur continue à voir le contenu de l’activité, mais il n’est pas comptabilisé comme une nouvelle entrée d’activité.

### Audiences pour la création de rapports

Lorsqu’une activité est configurée après que [!DNL Analytics] a été défini comme source de création de rapports, il n’existe aucune option permettant de configurer des audiences pour la création de rapports. [!DNL Analytics] segments sont disponibles dans le rapport d’activités [!DNL Target].

## Création de l’activité {#create-activity}

Les étapes suivantes créent une activité dont le compte rendu des performances est basé sur les données [!DNL Analytics]. Pour les règles de nommage A4T, consultez les [Considérations](#a4t-activity-considerations).

1. Cliquez sur **[!UICONTROL Créer l’activité]**.

1. Sélectionnez le type d’activité et commencez à configurer l’activité.

   Pour créer une activité **[!UICONTROL Affectation automatique]** ou **[!UICONTROL Ciblage automatique]**, consultez Prise en charge de [A4T pour les activités d’affectation automatique et de ciblage automatique](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md).

1. À l’étape **[!UICONTROL Paramètres]** du flux de création d’activité, choisissez **[!UICONTROL Adobe Analytics]** et spécifiez la société.
   ![](assets/campaign_creation_1.png)

1. Sélectionnez une suite de rapports.

   Toute suite de rapports disponible dans [!DNL Analytics] peut être choisie. La suite de rapports définit l’emplacement où les données collectées sont disponibles. Les suites de rapports virtuelles ne sont pas incluses dans la liste des suites de rapports.

   +++ Résolution des problèmes de sélection de suites de rapports

   **Aucune suite de rapports n&#39;est disponible, bien que le compte soit correctement configuré.** Vérifiez la société [!DNL Analytics]. Si le compte [!DNL Adobe Experience Cloud] est lié à plusieurs sociétés [!DNL Analytics], déconnectez-vous de [!DNL Target] et connectez-vous à [!DNL Analytics] sous la bonne société. Revenez ensuite à [!DNL Target] pour charger les suites de rapports.

   **La suite de rapports attendue n&#39;est pas répertoriée.** Seules les suites de rapports configurées pour se connecter à [!DNL Target] peuvent être sélectionnées. Déconnectez-vous d’abord, reconnectez-vous à [!DNL Adobe Experience Cloud], puis réessayez. Si une ou plusieurs suites de rapports sont toujours absentes de la liste, [contactez l’assistance clientèle](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

   +++

1. Spécifiez le serveur de tracking. Voir [Utiliser un serveur de suivi Analytics](/help/main/c-integrating-target-with-mac/a4t/analytics-tracking-server.md#analytics-tracking-server).

1. Définissez l’expérience.

1. Indiquez l’objectif de l’activité. Il est possible de choisir n’importe quelle mesure [!DNL Analytics] disponible dans le sélecteur de mesures [!DNL Analytics]. Pour plus d’informations, voir [Objectif de l’activité](#activity-goal).

1. Cliquez sur **[!UICONTROL Enregistrer]**.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-campaign-creation.md}}
