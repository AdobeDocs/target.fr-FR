---
keywords: a4t, A4T, Analytics en tant que source de reporting pour Target
description: Découvrez comment configurer une activité dans Adobe [!DNL Target] qui utilise Adobe Analytics comme source de création de rapports (A4T).
title: Comment créer une activité qui utilise A4T ?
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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '666'
ht-degree: 24%
---
# Création d’une activité utilisant Analytics en tant que source de rapports

Vous pouvez configurer une activité dans [!DNL Adobe Target] pour utiliser [!DNL Adobe Analytics] comme source de création de rapports (A4T).

Avant de configurer une activité qui utilise [!DNL Analytics] comme source de création de rapports, définissez l’objectif de l’activité, tel que l’amélioration du chiffre d’affaires par visiteur (RPV) ou l’augmentation du nombre de clics sur votre panier. Sélectionnez une mesure de succès finale de l’activité. Bien que vous puissiez sélectionner d’autres mesures à tout moment dans [!DNL Analytics], vous devez toujours spécifier une mesure spécifique que ce test affectera.

## Création de l’activité

La création d’une activité [!DNL Target] qui utilise [!DNL Analytics] comme source de création de rapports est similaire à la configuration d’une activité [!DNL Target] normale, avec quelques différences importantes. Par exemple, vous ne pouvez pas sélectionner un segment pour le compte rendu des performances lors de la création de l’activité, car tous les segments disponibles dans [!DNL Analytics] peuvent être appliqués lors de l’affichage d’un rapport.

1. Cliquez sur **[!UICONTROL Créer l’activité]**.

   >[!NOTE]
   >
   >Un nom d’activité ne peut pas inclure le caractère « % » si [!DNL Analytics] est utilisé comme source de rapports.
   >
   >N’utilisez pas le même nom d’activité pour deux activités provenant d’[espaces de travail](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) distincts qui utilisent les rapports A4T.

1. Sélectionnez le type d’activité et commencez à configurer l’activité.

   Si vous souhaitez créer une activité d’[!UICONTROL affectation automatique] ou de [!UICONTROL ciblage automatique], consultez Prise en charge de [A4T pour les activités d’affectation automatique et de ciblage automatique](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md) pour plus d’informations.

1. Lorsque vous accédez à la partie **[!UICONTROL Paramètres]** du flux de création d’activité, choisissez **[!UICONTROL Adobe Analytics]** et spécifiez votre société.
1. Sélectionnez une suite de rapports.

   Vous pouvez choisir n’importe quelle suite de rapports disponible dans [!DNL Analytics]. La suite de rapports définit l’emplacement où les données collectées sont disponibles. Les suites de rapports virtuelles ne sont pas incluses dans la liste des suites de rapports.

   Lors de la sélection de la suite de rapports, vous êtes susceptible de rencontrer deux erreurs possibles :

   * Vous obtenez une erreur indiquant qu’aucune suite de rapports n’est disponible mais que votre compte est correctement configuré.

     Vérifiez votre société [!DNL Analytics]. Si votre compte [!DNL Adobe Experience Cloud] est lié à plusieurs sociétés [!DNL Analytics], déconnectez-vous de [!DNL Target] et connectez-vous à [!DNL Analytics] sous la bonne société. Revenez ensuite à [!DNL Target] pour charger les suites de rapports.

   * Vous ne voyez pas la suite de rapports attendue.

     Seules les suites de rapports configurées pour se connecter à [!DNL Target] peuvent être sélectionnées. Si vous ne voyez pas les suites de rapports attendues, essayez d’abord de vous déconnecter puis de vous reconnecter à [!DNL Adobe Experience Cloud] pour réessayer.

   Si une ou plusieurs suites de rapports sont toujours absentes de la liste, [contactez l’assistance clientèle](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

1. Spécifiez votre serveur de suivi.

   Consultez [Utilisation d’un serveur de suivi Analytics](/help/main/c-integrating-target-with-mac/a4t/analytics-tracking-server.md#task_72077BA7E93C4A65A715A18F32228823).

1. Définissez l’expérience.
1. Indiquez l’objectif de l’activité.

   Vous devez sélectionner une mesure de succès à utiliser comme objectif pour chaque activité. L’objectif de l’activité est l’activité de conversion qui signale une activité réussie. La bonne pratique consiste à ne jamais exécuter un test sans avoir un objectif d’amélioration d’une manière spécifique. Vous pouvez choisir n’importe quelle mesure [!DNL Analytics] disponible dans le sélecteur de mesures [!DNL Analytics].

   >[!NOTE]
   >
   >Vous pouvez envoyer une mesure personnalisée basée sur Target à [!DNL Analytics] au lieu de vous fier uniquement aux données [!DNL Analytics]. Par exemple, vous pouvez surveiller les clics sur une page, qui n’est généralement pas suivie par [!DNL Analytics]. Cette mesure personnalisée est envoyée automatiquement à [!DNL Analytics] à partir du serveur [!DNL Target] et apparaît comme la mesure « [!DNL Target] Conversion » dans le sélecteur de mesures dans [!DNL Analytics]. La mesure de conversion [!DNL Target] est vide si vous choisissez d’utiliser les mesures [!DNL Analytics].

   Définir un objectif ne signifie pas que vous ne pouvez pas utiliser une autre mesure lors de l’évaluation des résultats de test. L’objectif est, néanmoins, un rappel de l’une des choses que l’activité permet d’améliorer.

   Le visiteur reste dans l’activité après avoir atteint l’objectif. Le visiteur continue à voir le contenu de l’activité mais n’est pas comptabilisé comme une nouvelle entrée d’activité.

   >[!NOTE]
   >
   >Lors de la configuration d’une activité après avoir configuré [!DNL Analytics] comme source de création de rapports, il n’existe aucune option permettant de configurer des audiences pour la création de rapports. [!DNL Analytics] segments sont disponibles dans le rapport d’activités [!DNL Target].

1. Cliquez sur **[!UICONTROL Enregistrer]**.

## A4T et les activités d’affectation automatique et de ciblage automatique

Pour plus d’informations, consultez Prise en charge de [A4T pour les activités d’affectation automatique et de ciblage automatique](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md).

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-campaign-creation.md}}
