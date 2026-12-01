---
keywords: Recommandations
description: Découvrez les exigences d’implémentation pour Analytics pour [!DNL Target] (A4T) et ce qu’il faut prendre en compte avant d’implémenter cette intégration.
title: Avant d’implémenter A4T avec at.js
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: 1c98b20b-4dd1-4011-b0cd-5096471af095
TQID: 'https://experienceleague.adobe.com/KtHxPpwI1XiyK-Wz8BegBgsBfdPpcW8f9v08jCgVv0k'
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
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '929'
ht-degree: 8%
---
# Avant d’implémenter Analytics for Target (A4T) avec at.js {#before-implement-a4t}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez les versions de bibliothèque, l’étape d’approvisionnement et les modifications de la collecte de données à vérifier avant l’implémentation de [!DNL Analytics for Target] (A4T) avec at.js.

>[!ENDSHADEBOX]

L’activation de [!DNL Adobe Analytics] en tant que source de création de rapports pour [!DNL Adobe Target] (A4T) modifie plusieurs aspects du processus de collecte de données. La révision des sections suivantes permet de décider d’utiliser l’intégration et d’évaluer son impact sur les processus de création de rapports.

>[!NOTE]
>
>Cette page s’applique uniquement aux implémentations d’at.js. Pour plus d’informations sur l’implémentation de [!UICONTROL Analytics for Target] (A4T) avec [!DNL Adobe Experience Platform Web SDK], consultez la section [Connexion à Adobe Analytics for Target (A4T) dans la SDK Web Experience Platform](https://experienceleague.adobe.com/docs/target-dev/developer/a4t/overview-a4t.html?lang=fr){target=_blank}.

## Exigences d’implémentation {#section_A0D2EF18033D4C3997B08A6EBB34C17A}

L’intégration A4T nécessite les versions de bibliothèque suivantes, ou des versions plus récentes. Les versions requises dépendent de l’utilisation ou non des offres de redirection avec A4T, et les lignes suivent l’ordre des opérations.

| Bibliothèque | Sans offres de redirection | Avec des offres de redirection |
|---|---|---|
| [!DNL Experience Cloud Visitor ID Service] (visitorAPI.js) | 1.8.0 | 2.3.0 |
| [!DNL Adobe Target] (at.js) | 0.9.1 | 1.6.2 |
| Adobe Analytics (appMeasurement.js) | 1.7.0 | 2.1 |

at.js 1.8.0+ et at.js 2.x+ ne fonctionnent plus avec les versions d’API visiteur antérieures à la version 2.5.0 pour la transmission de paramètres Adobe Audience Manager (AAM).

>[!NOTE]
>
>Les versions répertoriées sont les versions at.js **minimum** nécessaires à l’implémentation d’A4T. L&#39;équipe [!DNL Target] ne conserve que deux versions de [!DNL at.js] : la version actuelle et la deuxième version la plus récente. Mettez à niveau [!DNL at.js] si nécessaire pour exécuter une version prise en charge. Pour plus d’informations sur chaque version, voir [Informations détaillées sur les versions du fichier at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=fr){target=_blank}.

Les instructions de téléchargement et de déploiement des bibliothèques sont disponibles dans [Implémentation d’Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md). Pour plus d’informations sur l’implémentation d’A4T avec [!DNL Platform Web SDK], consultez [Adobe Experience Platform Web SDK](https://experienceleague.corp.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=fr){target=_blank}.

## Attribution des privilèges d’accès {#provisioning}

L’intégration est activée sur les nouvelles activités lorsque [!DNL Analytics] est sélectionné comme source de création de rapports. Les activités existantes ne sont pas affectées une fois les modifications d’implémentation décrites sur cette page effectuées.

La configuration de [!DNL Analytics] en tant que source de création de rapports pour [!DNL Target] comprend plusieurs étapes d’implémentation, suivies d’une étape d’approvisionnement. Il est conseillé de lire l’ensemble du processus avant la mise en œuvre. Une fois les étapes terminées, [!DNL Analytics] peut être utilisé comme source de création de rapports une fois l’intégration activée pour le compte.

>[!IMPORTANT]
>
>Le compte doit être configuré pour l’intégration avant que A4T puisse être utilisé. Pour demander la mise en service, utilisez le [Formulaire de mise en service des intégrations Marketing Cloud](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}. Le processus d’attribution des privilèges d’accès peut prendre jusqu’à cinq jours ouvrables.

### Audiences partagées {#shared-audiences}

Le formulaire d’attribution de privilèges d’accès inclut l’option **[!UICONTROL Audiences partagées]** sous « [!UICONTROL Pour quelles fonctionnalités demandez-vous une attribution de privilèges d’accès] ? ». Notez les informations suivantes avant de remplir le formulaire.

![Formulaire de demande](/help/main/c-integrating-target-with-mac/a4t/assets/request-form.png)

La demande de **[!UICONTROL audiences partagées]** permet à [!UICONTROL Target] et [!UICONTROL Adobe Audience Manager] (AAM) de partager des informations, dans ce cas des audiences.

>[!IMPORTANT]
>
>Cette intégration entre [!UICONTROL Target] et AAM s&#39;accompagne de coûts supplémentaires. Chaque appel [!UICONTROL Target] dans AAM est facturé.

## Modifications de la collecte de données {#data-collection-changes}

Les sections suivantes décrivent l’impact de l’intégration sur l’identification des visiteurs, la latence des données [!DNL Analytics] et l’ID supplémentaire sur lequel repose A4T.

### Service d’identification des visiteurs {#visitor-id-service}

Le [!DNL Visitor ID service] crée un [!DNL Visitor ID] partagé dans le [!DNL Adobe Experience Cloud]. Il ne remplace pas l’identifiant mboxPC [!DNL Target] ni l’UUID [!DNL Audience Manager], mais il remplace la manière dont [!DNL Analytics] identifie les nouveaux visiteurs. Lorsque le service est correctement configuré, les visiteurs qui reviennent [!DNL Analytics] sont également identifiés par leur ancien identifiant [!DNL Analytics]. En outre, le mboxPCid [!DNL Target] reste intact, de sorte qu’aucune donnée de profil du visiteur [!DNL Target] n’est perdue lors de la mise à niveau vers le [!DNL Visitor ID service].

Le [!DNL Visitor ID service] doit s’exécuter avant le code de page [!DNL Analytics] et [!DNL Target]. Assurez-vous que `VisitorAPI.js` apparaît au-dessus des balises pour toutes les autres solutions [!DNL Experience Cloud].

### Latence {#section_9489BE6FD21641A4844E591711E3F813}

Une fois l’intégration activée, la latence de [!DNL Analytics] augmente de 5 à 10 minutes supplémentaires. L’augmentation permet de stocker les données de [!DNL Analytics] et [!DNL Target] sur le même accès, ce qui permet de ventiler les activités par section de page et de site.

Cette augmentation se reflète dans tous les services et outils [!DNL Analytics], y compris les rapports en direct et en temps réel, et s’applique dans les scénarios suivants :

* Pour la diffusion en direct, les rapports en temps réel et les requêtes d’API, ainsi que les données actives pour les variables de trafic, seuls les accès avec un ID de données supplémentaire sont retardés.
* Pour les données actuelles sur les mesures de conversion, les données finalisées et les flux de données, tous les accès sont retardés de 5 à 7 minutes supplémentaires.

L’augmentation de la latence commence après la mise en œuvre du service d’identification des visiteurs [!DNL Experience Cloud], même si l’intégration n’est pas entièrement mise en œuvre.

### ID supplémentaire {#section_2C1F745A2B7D41FE9E30915539226E3A}

Pour que A4T fonctionne correctement, chaque appel [!DNL Target] qu’une activité A4T utilise pour diffuser du contenu ou enregistrer la mesure d’objectif doit avoir un accès [!DNL Analytics] correspondant qui partage l’ID supplémentaire.

Les accès contenant des données de [!DNL Analytics] et [!DNL Target] sont accompagnés d’un ID de données supplémentaire. Cet identifiant est visible dans [Adobe Experience Cloud Debugger](https://experienceleague.adobe.com/docs/debugger/using/experience-cloud-debugger.html?lang=fr) comme paramètre `sdid`, par exemple `sdid=2F3C18E511F618CC-45F83E994AEE93A0`. L’identifiant est généré lorsque les critères suivants sont remplis :

* Le service d’identification des visiteurs est implémenté.

Lors de la [résolution des problèmes](/help/main/c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md), vérifiez que l’ID supplémentaire est présent sur [!DNL Analytics] accès.

## Journalisation d’Analytics côté client {#client-side}

Lorsqu’at.js, [!DNL Experience Cloud Visitor ID Service] et appMeasurement.js sont sur la page, [!DNL Analytics] et [!DNL Target] assemblent correctement les événements sur le serveur principal à des fins de création de rapports et d’analyse, à condition que l’ID supplémentaire correct soit inclus à partir de la page. Aucune opération supplémentaire n’est nécessaire pour que A4T fonctionne correctement.

Dans certains cas, il peut être utile de mieux contrôler quand et comment les données d’analyse liées à [!DNL Target] sont envoyées à [!DNL Analytics]. Par exemple, un outil d’analyse interne peut être utilisé à des fins internes, tandis que les données doivent également être envoyées à [!DNL Analytics] par l’intermédiaire de cet outil afin que d’autres membres de l’organisation puissent continuer à utiliser [!DNL Analytics] comme source de création de rapports visuelle. Pour plus d’informations, reportez-vous à l’étape qui fait référence à at.js sur toutes les pages du site dans [Étapes d’implémentation pour at.js](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md#section_73961BAD5BB4430A95E073DE5C026277) dans *Implémentation d’Analytics for Target*.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-before-implement.md}}
