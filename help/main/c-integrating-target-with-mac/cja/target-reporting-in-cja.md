---
keywords: customer parcours analytics;customer parcours analytics for target;source de création de rapports customer parcours analytics;customer parcours analytics comme source de création de rapports pour target;création de rapports target dans cja; création de rapports target dans Customer Journey Analytics
description: Utilisez les rapports [!DNL Target] dans [!DNL Adobe Customer Journey Analytics] pour créer des activités basées sur [!DNL Customer Journey Analytics] mesures de conversion et segments d’audience, et utilisez les rapports [!DNL Customer Journey Analytics] pour examiner les résultats.
title: Rapports Target dans Adobe Customer Journey Analytics
feature: Integrations
role: User, Admin
level: Intermediate, Experienced
exl-id: 67b20bf6-ffbe-4220-9455-cb3886bb9227
TQID: https://experienceleague.adobe.com/bEwtqdwOsXyDbBUdxZKMl3I3LLTgxdxURvXjrfco-WI
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 3cce74b6ae449bda324bab63fe06889b44df3417
workflow-type: tm+mt
source-wordcount: '1868'
ht-degree: 11%
---
# Rapports [!DNL Target] dans [!DNL Adobe Customer Journey Analytics] {#target-reporting-in-cja}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment utiliser [!DNL Customer Journey Analytics] en tant que source de création de rapports pour les activités [!DNL Target], y compris les exigences, les types d’activités pris en charge, la configuration de la connexion et des vues de données, ainsi que les rapports d’activité.

>[!ENDSHADEBOX]

L’intégration entre [Adobe Customer Journey Analytics](https://experienceleague.adobe.com/fr/docs/customer-journey-analytics){target=_blank} et [!DNL Target] fournit de puissants outils d’analyse et de gain de temps pour un programme d’optimisation.

Les principaux avantages de l’utilisation de [!DNL Customer Journey Analytics] comme source de création de rapports pour [!DNL Target] sont les suivants :

* Les personnes spécialisées dans le marketing peuvent appliquer dynamiquement les mesures de succès de [!DNL Customer Journey Analytics] aux rapports d’activités de [!DNL Target], à tout moment. Il n’est pas nécessaire de spécifier tous les éléments avant d’exécuter l’activité.
* Les marketeurs peuvent tirer parti des fonctionnalités de [!DNL Customer Journey Analytics], telles que le [Panneau d’expérimentation](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-workspace/panels/experimentation){target=_blank}, pour analyser plus en détail la personnalisation de leur site web.
* Les marketeurs peuvent avoir une seule source de création de rapports pour [!DNL Adobe Journey Optimizer] et [!DNL Target]. Les deux produits de personnalisation peuvent être connectés à [!DNL Customer Journey Analytics] pour une vue plus holistique de la personnalisation web.

>[!IMPORTANT]
>
>Cette intégration n’est pas identique à [[!UICONTROL Adobe Analytics for Target]](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T). L’implémentation et les types d’activité pris en charge sont différents et l’intégration n’inclut pas de rapport prédéfini tel qu’A4T. Les rapports d&#39;activité doivent être créés dans [!DNL Customer Journey Analytics]. Lisez attentivement cette page avant d&#39;utiliser cette intégration pour les activités [!DNL Target].

## Avant de commencer {#before-you-begin}

Les exigences suivantes doivent être remplies avant que [!DNL Customer Journey Analytics] ne soit utilisé comme source de création de rapports pour les activités [!DNL Target].

| Exigence | Détails |
|---|---|
| Accès | L&#39;utilisateur et la société doivent avoir accès à [!DNL Customer Journey Analytics] et à [!DNL Target]. Pour accéder à l’une ou l’autre des solutions, contactez l’administrateur de l’organisation ou le représentant de compte. |
| Rôle [!DNL Target] | Le rôle **[!UICONTROL Approbateur]** ou **[!UICONTROL Éditeur]** dans [!DNL Target] est requis pour créer des activités [!DNL Target] avec des rapports [!DNL Customer Journey Analytics]. Pour un compte [Target Standard](/help/main/c-intro/intro.md#section_ACD5EFF17AAB4E979CBEFA0145CCD905), voir [Spécifier les rôles et autorisations](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#roles-permissions). Pour un compte [Target Premium](/help/main/c-intro/intro.md#premium), voir [Rôles et autorisations](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#roles-permissions). |
| Rôle [!DNL Adobe Experience Platform] | L’utilisateur doit faire partie d’un rôle dans [!DNL Adobe Experience Platform] pour configurer une activité [!DNL Target] avec [!DNL Customer Journey Analytics] comme source de création de rapports. Pour plus d’informations, voir [Ajouter un rôle dans [!DNL Adobe Experience Platform]](https://experienceleague.adobe.com/fr/docs/platform-learn/getting-started-for-data-architects-and-data-engineers/configure-permissions#add-a-role-in-adobe-experience-platform-requires-a-system-administrator-or-product-admin){target=_blank} |
| Mise en œuvre | La méthode d’implémentation préférée consiste à implémenter [[!DNL Adobe Experience Platform]](https://experienceleague.adobe.com/fr/docs/experience-platform){target=_blank} et [!DNL Target] par le biais de [[!DNL Adobe Experience Platform Web SDK]](https://experienceleague.adobe.com/fr/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank}. |

Si [!DNL Adobe Experience Platform Web SDK] n’est pas actuellement implémenté, une [[!DNL Adobe Analytics] connexion source](https://experienceleague.adobe.com/fr/docs/experience-platform/sources/ui-tutorials/create/adobe-applications/analytics) peut être créée pour importer les données dans [!DNL Adobe Experience Platform]. Avec cette méthode, une suite de rapports [!DNL Analytics] doit être sélectionnée avec le sandbox [!DNL Adobe Experience Platform] utilisé avec [!DNL Customer Journey Analytics].

Option ![Sandbox dans la boîte de dialogue Paramètres des rapports](/help/main/c-integrating-target-with-mac/cja/assets/aep-sandbox.png)

>[!NOTE]
>
>Lorsqu&#39;une connexion source [!DNL Adobe Analytics] est utilisée, les rapports sont disponibles dans [!DNL Adobe Analytics] et [!DNL Customer Journey Analytics]. Cependant, comme les algorithmes diffèrent entre les deux solutions, les résultats ne sont pas susceptibles de correspondre.

## Types d’activité pris en charge {#supported-activities}

Les types d’activité suivants sont pris en charge lorsque la bibliothèque JavaScript [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/fr/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank} ou [at.js](https://experienceleague.adobe.com/fr/docs/target-dev/developer/client-side/at-js-implementation/overview){target=_blank} est utilisée :

| Types d’activités | Pris en charge ? | Vue de données prise en charge ? |
|--- |--- |--- |
| [Activité A/B avec fractionnement manuel du trafic](/help/main/c-activities/t-test-ab/test-ab.md) | Oui | Oui |
| [Activité A/B avec affectation automatique](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Oui | Oui |
| [Activité A/B avec ciblage automatique](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | Non | Non |
| [Ciblage d’expérience (XT)](/help/main/c-activities/t-experience-target/experience-target.md) | Oui | Non |
| [Test multivarié (MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Oui | Non |
| [Activité d’Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | Non | Non |
| [Activité Recommandations](/help/main/c-recommendations/recommendations.md) | Oui | Non |

Les activités de **[!UICONTROL ciblage automatique]** et **[!UICONTROL Automated Personalization]** ne prennent pas encore en charge [!DNL Customer Journey Analytics] en tant que source de création de rapports.

## Considérations {#considerations}

Tenez compte des informations suivantes avant d’utiliser l’intégration [!DNL Customer Journey Analytics] et [!DNL Target] :

* Selon les paramètres, les rapports peuvent être modifiés par activité ou au niveau de l’organisation. Voir [Solution Reporting Cloud](/help/main/administrating-target/reporting.md#solution).
* Utilisez une source de création de rapports ou l’autre. Les données d’une seule activité ne peuvent pas être collectées auprès de plusieurs sources de rapports.
* Lorsque [!DNL Customer Journey Analytics] est défini comme source de création de rapports, une invite demande le sandbox pour la création de rapports. Pour les activités A/B avec fractionnement manuel du trafic ou **[!UICONTROL Affectation automatique]**, une vue de données et une mesure [!DNL Customer Journey Analytics] peuvent également être sélectionnées dans [!DNL Target]. Ces options de sélection ne sont pas disponibles pour les activités **[!UICONTROL Ciblage d’expérience]**, **[!UICONTROL Test multivarié]** ou **[!UICONTROL Recommandations]**. Lors de la configuration, seuls les sandbox et les vues de données auxquels l’utilisateur a accès s’affichent.
* Les activités [!DNL Target] existantes continuent à utiliser la collecte de données [!DNL Target] et ne sont pas affectées par l’activation de cette intégration.
* Pour toute question sur le minutage, consultez [Considérations relatives à la latence](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-overview/cja-faq#latency){target=_blank}.

## Créer une activité utilisant [!DNL Customer Journey Analytics] en tant que source de création de rapports {#create-an-activity-that-uses-customer-journey-analytics-as-the-reporting-source}

La création d’une activité [!DNL Target] qui utilise [!DNL Customer Journey Analytics] en tant que source de création de rapports est similaire à la configuration d’une activité [!DNL Target] standard. Ce workflow s’applique à tous les types d’activité pris en charge dans le tableau précédent, y compris les tests A/B d’**[!UICONTROL affectation automatique]**.

[!DNL Target] peut également être défini pour utiliser les rapports dans [!DNL Customer Journey Analytics] pour toutes les activités créées dans le compte (**[!UICONTROL Administration]** > **[!UICONTROL Rapports]** > **[!UICONTROL Solution Experience Cloud de création de rapports]**). Pour plus d&#39;informations, voir [Configurer les rapports dans [!DNL Target]](/help/main/administrating-target/reporting.md#solution).

1. Dans la liste **[!UICONTROL Activités]**, cliquez sur **[!UICONTROL Créer une activité]**, puis sélectionnez le type d’activité (en fonction des [types d’activité pris en charge](#supported-activities)) et commencez à configurer l’activité.

1. Sur la page **[!UICONTROL Objectifs et paramètres]** du workflow de création d’activité en trois parties, sélectionnez **[!DNL Customer Journey Analytics]** comme source de création de rapports.

   ![Customer Journey Analytics comme option de source de création de rapports](/help/main/c-integrating-target-with-mac/cja/assets/cja-as-reporting-source.png)

   >[!NOTE]
   >
   >La source de création de rapports ne peut pas être modifiée après l’activation d’une activité [!DNL Target].

1. Sélectionnez le sandbox [!DNL Adobe Experience Platform] qui correspond aux données utilisées pour les rapports [!DNL Customer Journey Analytics]. La liste déroulante affiche uniquement les sandbox auxquels l’utilisateur a accès. Si un ou plusieurs sandbox accessibles sont absents de la liste, vérifiez l’accès au sandbox. Contactez l’[Assistance clientèle](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) si le problème persiste.

   ![Option Sélectionner un sandbox](/help/main/c-integrating-target-with-mac/cja/assets/sandbox.png)

1. Pour les activités A/B avec fractionnement manuel du trafic ou **[!UICONTROL Affectation automatique]**, sélectionnez une **[!UICONTROL vue de données]**. Une vue de données fonctionne comme une suite de rapports [!DNL Analytics] pour les rapports [!DNL Customer Journey Analytics]. Seules les vues de données du sandbox sélectionné auxquelles l’utilisateur a accès s’affichent.

   La vue de données est requise pour les activités d’**[!UICONTROL affectation automatique]**. Elle est facultative pour les activités A/B avec fractionnement manuel du trafic.

   Pour plus d&#39;informations, voir [Vues de données](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-dataviews/data-views).

1. Spécifiez la mesure d’objectif. Choisissez l’une des options suivantes :

   * **[!UICONTROL Conversion]** : sélectionnez l’action que l’audience doit effectuer pour indiquer que l’objectif a été atteint. [En savoir plus sur les mesures de succès](/help/main/c-activities/r-success-metrics/success-metrics.md).

   * **[!UICONTROL Utiliser une mesure Customer Journey Analytics]** : disponible uniquement pour les activités A/B avec fractionnement manuel du trafic ou **[!UICONTROL Affectation automatique]**. Choisissez une mesure [!DNL Customer Journey Analytics] ou une mesure calculée dans la vue de données sélectionnée. Cette mesure sert de critère d’optimisation. Le modèle s’exécute sur les données [!DNL Customer Journey Analytics] et actualise les données de performances à la même cadence que celle utilisée pour les rapports [!DNL Customer Journey Analytics].

     La mesure est requise pour les activités **[!UICONTROL Affectation automatique]**. Elle est facultative pour les activités A/B avec fractionnement manuel du trafic. Lorsqu’une mesure est sélectionnée, une vue de données doit également être sélectionnée.

     ![Utilisation d’une option de mesure de Customer Journey Analytics sous Mesure d’objectif](/help/main/c-integrating-target-with-mac/cja/assets/goal-metric.png)

1. Cliquez sur **[!UICONTROL Enregistrer et fermer]**.

## Configurer une connexion [!DNL Customer Journey Analytics] {#set-up-connection}

Une fois l’activité [!DNL Target] créée, [!DNL Customer Journey Analytics] doit être configuré pour extraire les données à des fins de création de rapports. La configuration suit le workflow de connexion [!DNL Customer Journey Analytics] standard. Une connexion existante peut être utilisée, auquel cas passez à [Configurer des vues de données](#set-up-data-views).

1. Dans [!DNL Customer Journey Analytics], accédez à **[!UICONTROL Gestion des données]** > **[!UICONTROL Connexions]**, puis cliquez sur **[!UICONTROL Créer une connexion]**.

   ![Créer un lien de connexion dans [!DNL Customer Journey Analytics]](/help/main/c-integrating-target-with-mac/cja/assets/create-connection.png)

1. Configurez les [paramètres de connexion et de données](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-connections/overview){target=_blank} avec les informations correctes, y compris le même sandbox [!DNL Adobe Experience Platform] que celui sélectionné pour l’activité.

1. Ajoutez le jeu de données d’événement utilisé lors de la configuration du flux de données.

1. Ajoutez le jeu de données de recherche **[!UICONTROL Événements de classification Adobe Target]**, puis cliquez sur **[!UICONTROL Suivant]**.

   ![Boîte de dialogue Ajouter des jeux de données dans Customer Journey Analytics](/help/main/c-integrating-target-with-mac/cja/assets/add-datasets.png)

1. Configurez le jeu de données d’événement.

   Pour plus d’informations, voir [Ajouter et configurer des jeux de données](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-connections/create-connection#add-dataset){target=_blank}.

1. Configurez le jeu de données de recherche avec le champ **[!UICONTROL Clé]** comme « clé » et le champ **[!UICONTROL Clé correspondante]** avec le chemin d’accès suivant :

   ```
   _experience.decisioning.propositions.scopeDetails.correlationID
   ```

   ![Boîte de dialogue d’événement Classifications d’Adobe Target dans Customer Journey Analytics](/help/main/c-integrating-target-with-mac/cja/assets/classifications-events.png)

1. Cliquez sur **[!UICONTROL Ajouter des jeux de données]**, puis sur **[!UICONTROL Enregistrer]** dans l’écran suivant pour terminer la connexion.

## Configurer des vues de données {#set-up-data-views}

Une vue de données dans [!DNL Customer Journey Analytics] qui pointe vers la connexion garantit que les données de la connexion peuvent être utilisées correctement pour l’analyse et pour le panneau **[!UICONTROL Expérimentation]**.

1. Configurez la vue de données et assurez-vous qu’elle pointe vers la connexion qui a été créée.

   Pour plus d&#39;informations, voir [Créer ou modifier une vue de données](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-dataviews/create-dataview){target=_blank}.

1. Pour afficher correctement les données [!DNL Target] dans [!DNL Customer Journey Analytics], ajoutez les champs suivants du jeu de données de recherche en tant que dimensions (y compris **[!UICONTROL Experience ID]** et **[!UICONTROL Activity ID]**) :

   * **[!UICONTROL Nom De L’Expérience]**
   * **[!UICONTROL Experience ID]**
   * **[!UICONTROL Nom De L’Activité]**
   * **[!UICONTROL ID de l’activité]**

     ![Options Noms et ID dans Customer Journey Analytics](/help/main/c-integrating-target-with-mac/cja/assets/names-and-ids.png){width="600" zoomable="yes"}

1. Pour vous assurer que [!DNL Customer Journey Analytics] attribue des mesures à l’expérience [!DNL Target] correcte sur le parcours des visiteurs, configurez la persistance pour les dimensions **[!UICONTROL Nom de l’activité]** et **[!UICONTROL ID de l’activité]**.

   Sans persistance configurée, [!DNL Customer Journey Analytics] lie uniquement les mesures qui se produisent sur le même événement que l’expérience [!DNL Target]. Par exemple, si un visiteur voit une expérience [!DNL Target] sur la page d’accueil, la mesure des recettes de ce visiteur provenant d’un achat effectué sur une page ultérieure n’est pas attribuée à l’activité [!DNL Target].

   Pour plus d’informations sur la persistance, voir [Persistance](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-dataviews/component-settings/persistence){target=_blank}.

1. Pour utiliser les dimensions [!DNL Target] dans le panneau **[!UICONTROL Expérimentation]**, configurez les libellés de contexte suivants :

   * Pour **[!UICONTROL Nom de l’activité]**, utilisez « Expérience d’expérimentation ».
   * Pour **[!UICONTROL Experience Name]**, utilisez « Variante d’expérimentation ».

     ![Libellés de contexte dans le panneau Expérimentation](/help/main/c-integrating-target-with-mac/cja/assets/context-labels.png){width="600" zoomable="yes"}

1. Terminez de configurer d&#39;autres champs, puis cliquez sur **[!UICONTROL Enregistrer et continuer]**.

## Créer et afficher des rapports d’activité dans [!DNL Customer Journey Analytics] {#view-reports}

Une fois l’activité activée et la configuration de la connexion et de la vue de données terminée, les données de rapport sont disponibles dans [!DNL Customer Journey Analytics]. Dans l’onglet **[!UICONTROL Rapports]** de l’activité dans [!DNL Target], utilisez **[!UICONTROL Afficher dans Customer Journey Analytics]** pour ouvrir [!DNL Customer Journey Analytics] à des fins d’analyse. Actuellement, ce lien redirige vers la page de destination [!DNL Customer Journey Analytics].

![Lien vers les rapports CJA](/help/main/c-integrating-target-with-mac/cja/assets/report-link.png)

Lorsque **[!UICONTROL Utiliser une mesure Customer Journey Analytics]** est sélectionné comme mesure d’objectif de l’activité, les mesures de succès n’ont pas besoin d’être définies à l’avance. La mesure de succès est sélectionnée lorsque le panneau **[!UICONTROL Expérimentation]** est configuré et l’effet élévateur et le degré de confiance sont calculés à partir de la mesure [!DNL Customer Journey Analytics] sélectionnée.

1. Dans [!DNL Customer Journey Analytics], créez un panneau Expérimentation, puis sélectionnez l’activité dans le menu déroulant **[!UICONTROL Expérience]**.

   Pour plus d’informations, voir [Panneau d’expérimentation](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-workspace/panels/experimentation?lang=en#use){target=_blank}.

   ![Panneau d’expérimentation dans Customer Journey Analytics](/help/main/c-integrating-target-with-mac/cja/assets/experimentation-panel.png)

   >[!IMPORTANT]
   >
   >Si l’activité n’apparaît pas dans la liste déroulante **[!UICONTROL Expérience]**, vérifiez que la vue de données appropriée est sélectionnée et que les dimensions [!DNL Target] incluent les libellés de contexte requis (voir l’étape 4 dans [Configurer des vues de données](#set-up-data-views)).

1. Cliquez sur **[!UICONTROL Créer]**.

   Le panneau **[!UICONTROL Expérimentation]** renvoie un jeu riche de données et de visualisations pour aider à comprendre les performances des expériences. Pour plus d’informations, voir [[!UICONTROL Sortie de panneau]](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-workspace/panels/experimentation#panel-output){target=_blank}.

   ![Expérimentation](/help/main/c-integrating-target-with-mac/cja/assets/experimentation.png)

Si le panneau **[!UICONTROL Expérimentation]** affiche 0 pour les colonnes **[!UICONTROL Conversion]**, **[!UICONTROL Effet élévateur]** et **[!UICONTROL Confiance]**, la mesure de succès peut ne pas se produire dans le même événement que l’activité [!DNL Target]. Vérifiez si la [persistance](#set-up-data-views) est activée pour les dimensions [!DNL Target] et si elle est appropriée pour le cas d’utilisation. Pour plus d&#39;informations, voir [Persistance](https://experienceleague.adobe.com/fr/docs/analytics-platform/using/cja-dataviews/component-settings/persistence){target=_blank}.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-cja-target-reporting-in-cja.md}}
