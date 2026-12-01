---
keywords: A4T;Adobe Analytics;activité basée sur Analytics;suite de rapports Analytics;suite de rapports;intégration d’Analytics Target;configurer la suite de rapports;at.js;atjs;sdk web adobe experience platform;sdk web aep;sdk web platform
description: Découvrez les étapes requises pour implémenter Analytics pour [!DNL Target] (A4T) dans Adobe [!DNL Target] et Adobe Analytics.
title: Implémentation d’Analytics for [!DNL Target]
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: b5269b9e-01ef-449a-bb03-3dcc2cd68af7
TQID: 'https://experienceleague.adobe.com/1e51ngQ1R8qogTPpEQ-mNo601s7zq2DGgKi62VhnfYA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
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
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '1048'
ht-degree: 4%
---
# Implémentation d’Analytics for [!DNL Target] {#a4t-implementation}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez les étapes d’implémentation de [!DNL Analytics for Target] (A4T) avec [!DNL Adobe Experience Platform Web SDK] ou avec at.js.

>[!ENDSHADEBOX]

L’implémentation de [!DNL Adobe Analytics] en tant que source de création de rapports pour [!DNL Adobe Target] (A4T) nécessite plusieurs étapes. Les étapes dépendent de l’implémentation d’A4T avec [[!DNL Adobe Experience Platform Web SDK]](https://experienceleague.adobe.com/docs/experience-platform/edge/home.html?lang=fr) ou avec at.js.

## ![Badge Adobe Experience Platform Web SDK](/help/main/assets/platform.png) Étapes d’implémentation de Adobe Experience Platform Web SDK {#platform}

Les étapes suivantes déploient l’intégration sur un site qui utilise Platform Web SDK.

1. Demande d’approvisionnement pour [!DNL Analytics] et [!DNL Target]. Le compte doit être configuré avant l’implémentation d’A4T. [Utilisez ce formulaire pour demander l&#39;approvisionnement](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}.

1. Configurez les autorisations utilisateur. Les exigences du compte utilisateur doivent être remplies avant qu’une activité basée sur [!DNL Analytics] puisse être créée dans [!DNL Target]. Consultez [Exigences d’autorisation des utilisateurs](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md).

1. Créez une configuration Edge dans [!DNL Adobe Experience Platform] à l’aide de l’outil de configuration Edge. Pour la configuration, voir [Créer et configurer des flux de données](https://experienceleague.adobe.com/docs/experience-platform/datastreams/configure.html?lang=fr).

1. [Installez](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/installing-the-sdk.html?lang=fr) et [configurez](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/configuring-the-sdk.html?lang=fr) Platform Web SDK sur les pages du site. Le SDK fournit [!DNL Target] expériences et applique [!DNL Analytics] à des fins de suivi et d’analyse.

1. Activez les options de création de rapports. Dans l’interface utilisateur de [!DNL Target], cliquez sur **[!UICONTROL Administration]** > **[!UICONTROL Rapports]**, puis choisissez **[!UICONTROL Sélectionner par activité]** ou **[!UICONTROL Adobe Analytics]**.

   * **[!UICONTROL Sélectionner par activité]** permet de choisir entre [!DNL Target] et [!DNL Analytics] lors de la création de chaque activité.
   * **[!UICONTROL Adobe Analytics]** définit [!DNL Analytics] comme source de création de rapports pour toutes les activités créées.

## ![badge at.js](/help/main/assets/atjs.png) Étapes d’implémentation pour at.js {#section_73961BAD5BB4430A95E073DE5C026277}

Les étapes suivantes déploient l’intégration sur un site qui utilise at.js. Les versions de bibliothèque requises sont répertoriées dans la section [Exigences d’implémentation](/help/main/c-integrating-target-with-mac/a4t/before-implement.md#section_A0D2EF18033D4C3997B08A6EBB34C17A).

1. Demande d’approvisionnement pour [!DNL Analytics] et [!DNL Target]. Une fois que [!DNL Analytics] a été implémenté en tant que source de création de rapports pour [!DNL Target], le compte doit être configuré. [Utilisez ce formulaire pour demander l&#39;approvisionnement](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}.

1. Configurez les autorisations utilisateur. Les exigences du compte d&#39;utilisateur doivent être remplies avant qu&#39;une activité basée sur [!DNL Analytics] puisse être créée dans [!DNL Target]. Consultez [Exigences d’autorisation des utilisateurs](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md).

1. Mettre en œuvre le service d&#39;identifiant visiteur Experience Cloud, qui identifie les utilisateurs dans les solutions [!DNL Adobe Experience Cloud]. Implémentez ou migrez vers la version requise de l’identifiant visiteur Experience Cloud.

   Pour obtenir des instructions de configuration, consultez [Implémentation du service Experience Cloud ID pour Target](https://experienceleague.adobe.com/docs/id-service/using/implementation/setup-target.html?lang=fr) dans la documentation du *Service d’identification des visiteurs Experience Cloud*.

1. Mettre à jour AppMeasurement pour JavaScript ou s_code. Implémentez ou migrez vers la version requise d’appMeasurement.js.

   Pour une nouvelle implémentation, consultez la [présentation de l’implémentation de JavaScript](https://experienceleague.adobe.com/docs/analytics/implementation/js/overview.html?lang=fr) dans le *Guide d’implémentation d’Analytics*. Pour une migration, voir [Migration vers AppMeasurement pour JavaScript](https://experienceleague.adobe.com/docs/analytics/implementation/js/migrate-from-hcode.html?lang=fr) dans le même guide.

1. Téléchargez et mettez à jour at.js. Implémentez ou migrez vers la version requise d’at.js à l’aide du compte de production . Aucune modification n’est requise dans le code.

1. Hôte d’at.js. Si at.js a été précédemment déployé, remplacez le fichier existant par la version mise à jour. Sinon, hébergez le fichier avec le service d’identification des visiteurs et les fichiers AppMeasurement for JavaScript. Ces fichiers doivent être hébergés sur un serveur web accessible à toutes les pages du site. Le chemin d’accès à ces fichiers est nécessaire à l’étape suivante.

1. Référencez at.js sur toutes les pages du site. Incluez at.js sous VisitorAPI.js en ajoutant la ligne de code suivante dans la balise de chaque page :

   ```javascript
   <script language="JavaScript" type="text/javascript"
   src="http://INSERT-DOMAIN-AND-PATH-TO-CODE-HERE/at.js"></script>
   ```

   VisitorAPI.js doit être chargé avant at.js. Lorsqu’un fichier at.js existant est mis à jour, vérifiez l’ordre de chargement.

   Par défaut, le SDID transmis à partir de la page regroupe automatiquement les requêtes [!DNL Target] et [!DNL Analytics] dans le serveur principal. Il est également possible de contrôler comment et quand les données d’analyse liées à [!DNL Target] sont envoyées à [!DNL Analytics] pour la création de rapports. Pour vous exclure du groupement par défaut, utilisez l’une des approches suivantes. Les versions d’at.js inférieures à la version 2.1 ne les prennent pas en charge.

   +++ Envoi de la payload pour chaque requête (paramètre global)

   Définissez **analyticsLogging = côté client** via **window.targetGlobalSettings**.

   Par exemple :

   ```javascript
   window.targetGlobalSettings = {
     analyticsLogging: "client_side"
   };
   ```

   Cette configuration a un effet global : chaque appel effectué par at.js envoie **analyticsLogging: « client_side »** dans les [!DNL Target] requêtes, et un payload d’analyse est renvoyé pour chaque requête. Le format de la payload renvoyée est le suivant :

   ```javascript
   "analytics": {
     "payload": {
         "pe": "tnt",
         "tnta": "167169:0:0|0|100,167169:0:0|2|100,167169:0:0|1|100"
     }
   }
   ```

   La payload peut ensuite être transmise à [!DNL Analytics] via l’[API Data Insertion](https://helpx.adobe.com/fr/analytics/kb/data-insertion-api-post-method-adobe-analytics.html). Pour les activités d’affectation automatique et de ciblage automatique , l’ID de session doit également être transféré. Pour plus d’informations, consultez [Rapports Analytics for Target (A4T)](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/integration/a4t-reporting.html?lang=fr){target=_blank} dans le guide *SDK Adobe Target*.

   +++

   +++ Envoi de la payload pour un seul appel (à la demande)

   Si aucun paramètre global n’est souhaité et qu’une approche plus à la demande est préférable, utilisez la fonction at.js [getOffers()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffers-atjs-2.html){target=_blank} et transmettez **analyticsLogging: « client_side »**. La payload d’analyse est renvoyée pour cet appel uniquement et le serveur principal [!DNL Target] ne transfère pas la payload vers [!DNL Analytics]. Avec cette approche, la payload est renvoyée uniquement lorsqu’elle est spécifiée, au lieu de par défaut pour chaque requête at.js [!DNL Target].

   Par exemple :

   ```javascript
   adobe.target.getOffers({
     request: {
       experienceCloud: {
         analytics: {
           logging: "client_side"
         }
       },
       prefetch: {
         mboxes: [{
           index: 0,
           name: "a1-serverside-xt"
         }]
       }
     }
   })
   .then(console.log)
   ```

   Cet appel appelle une réponse à partir de laquelle la payload d’analyse peut être extraite. La réponse ressemble à ce qui suit :

   ```javascript
   {
     "prefetch": {
       "mboxes": [{
         "index": 0,
         "name": "a1-serverside-xt",
         "options": [{
           "content": "<img src=\"http://s7d2.scene7.com/is/image/TargetAdobeTargetMobile/L4242-xt-usa?tm=1490025518668&fit=constrain&hei=491&wid=980&fmt=png-alpha\"/>",
           "type": "html",
           "eventToken": "n/K05qdH0MxsiyH4gX05/2qipfsIHvVzTQxHolz2IpSCnQ9Y9OaLL2gsdrWQTvE54PwSz67rmXWmSnkXpSSS2Q==",
           "responseTokens": {
             "profile.memberlevel": "0",
             "geo.city": "bucharest",
             "activity.id": "167169",
             "experience.name": "USA Experience",
             "geo.country": "romania"
           }
         }],
         "analytics": {
           "payload": {
             "pe": "tnt",
             "tnta": "167169:0:0|0|100,167169:0:0|2|100,167169:0:0|1|100"
           }
         }
       }]
     }
   }
   ```

   La payload peut ensuite être transmise à [!DNL Analytics] via l’[API Data Insertion](https://helpx.adobe.com/fr/analytics/kb/data-insertion-api-post-method-adobe-analytics.html).

   +++

1. Validez la mise en œuvre. Une fois les bibliothèques JavaScript mises à jour, chargez les pages pour confirmer que les valeurs de paramètre `mboxMCSDID` dans les appels [!DNL Target] correspondent à la valeur de paramètre `sdid` dans l’appel de page vue [!DNL Analytics]. La confirmation de la correspondance est particulièrement importante dans les applications monopages (SPA), où l’ordre des appels n’est pas toujours prévisible.

   >[!NOTE]
   >
   >La correspondance de ces valeurs est nécessaire au bon fonctionnement d’A4T.

1. (Facultatif) Supprimez le code d’intégration précédent. Adobe recommande de supprimer l’intégration précédente pour simplifier la mise en œuvre et éliminer la nécessité de résoudre les incohérences entre les systèmes. Tout code déployé pour une intégration précédente de SC à T&amp;T peut être supprimé, y compris `mboxLoadSCPlugin`.

1. Activez les options de création de rapports. Dans l’interface utilisateur de [!DNL Target], cliquez sur **[!UICONTROL Administration]** > **[!UICONTROL Rapports]**, puis choisissez **[!UICONTROL Sélectionner par activité]** ou **[!UICONTROL Adobe Analytics]**.

   * **[!UICONTROL Sélectionner par activité]** permet de choisir entre [!DNL Target] et [!DNL Analytics] lors de la création de chaque activité.
   * **[!UICONTROL Adobe Analytics]** définit [!DNL Analytics] comme source de création de rapports pour toutes les activités créées.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4timplementation.md}}
