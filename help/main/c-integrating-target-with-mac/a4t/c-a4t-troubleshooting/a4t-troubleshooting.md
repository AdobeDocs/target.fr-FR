---
keywords: serveur de suivi analytics;A4T;segments analytics;suites de rapports;données incorrectes;orphelin;sdid;VisitorAPI.js;mboxMCSDID;fantôme;non spécifié
description: Explorez les problèmes courants rencontrés par les clients lors de l’utilisation d’Analytics for [!DNL Target] (A4T).
title: Résolution des problèmes d’intégration d’Analytics et de [!DNL Target] (A4T)
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: 7d155cbe-e799-43b5-afc2-1aea43f432ba
TQID: 'https://experienceleague.adobe.com/R-gDENE45OcDN1OmptsqpH3iMF9f2pllHJbJl2Vmk2o'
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
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '1016'
ht-degree: 24%
---
# Résolution des problèmes d’intégration d’Analytics et de [!DNL Target] (A4T) {#troubleshoot-a4t}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment résoudre les problèmes courants qui se produisent lorsque [!DNL Adobe Analytics] est utilisé comme source de création de rapports pour [!DNL Adobe Target] (A4T).

>[!ENDSHADEBOX]

Cette page décrit les problèmes courants rencontrés avec A4T, ainsi que la cause ou les vérifications à effectuer pour chacun d’eux. Chaque problème ci-dessous commence par une réponse brève. Développez un événement pour plus de détails.


+++ Les activités sont répertoriées comme « non spécifiées » dans Analytics

**La classification n&#39;est pas terminée, la suite de rapports n&#39;a pas encore d&#39;accès ou l&#39;appel de classification a échoué.**

Plusieurs raisons peuvent entraîner l’affichage des données comme « non spécifiées » :

* La classification dans [!DNL Target] n&#39;a pas été entièrement traitée. La classification prend généralement entre 24 et 72 heures après le premier enregistrement.
* La suite de rapports ne contient aucune donnée, mais [!DNL Target] a tenté de classer les accès. [!DNL Target] ne peut pas classer les données tant que le premier hit n’a pas eu lieu. Assurez-vous que la suite de rapports compte au moins un hit.
* L’appel à la classification de [!DNL Target] à [!DNL Analytics] a échoué. [Contactez l’Assistance clientèle](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) pour obtenir de l’aide.

Si la ligne « non spécifié » est divisée par la dimension **[!UICONTROL Analytics for Target]** et qu’elle ne répertorie aucun ID d’activité, tout est classé correctement. Si les ID d’activité sont répertoriés, un problème de classification est indiqué.

>[!NOTE]
>
>Les données s’affichent parfois correctement dans les rapports, mais redeviennent « non spécifiées » car une nouvelle activité a été ajoutée sans que la classification soit terminée. La classification prend généralement entre 24 et 72 heures après le premier enregistrement.
>
>Aucune donnée n’est perdue lorsqu’elle est répertoriée comme « non spécifiée ». Les données sont correctement affectées à l’activité ou à l’expérience appropriée une fois la classification exécutée.

+++

+++ Une ligne « Non spécifié » avec de nombreux événements dans les rapports d’activité A4T

**Cela est attendu avec des mesures qui ne sont pas spécifiques à [!DNL Target].**

Une ligne d’événements « [!UICONTROL Non spécifiés] » peut être affichée dans un rapport, selon la mesure utilisée pour afficher les données.

En règle générale, cette ligne s’affiche lorsqu’une mesure commune qui n’est pas spécifique à [!DNL Target] est choisie dans le rapport (par exemple, **[!UICONTROL Pages vues]**, **[!UICONTROL Visites]** ou **[!UICONTROL Visiteurs uniques]**). Dans ce cas, la ligne « [!UICONTROL Non spécifié] » comprend toutes les pages vues, visites et visiteurs uniques qui ne sont pas associés aux activités [!DNL Target].

Cette ligne ne contient aucune information associée à [!DNL Target] (par exemple, aucun visiteur, aucune visite ou impression). Pour plus d’informations, consultez la section [« Non spécifié », « Aucun », « Autre » et « Inconnu » dans les rapports](https://experienceleague.adobe.com/docs/analytics/technotes/unspecified.html?lang=fr) dans les *notes techniques d’Analytics*.

Lorsqu’une mesure spécifique à [!DNL Target] est choisie dans le rapport, la ligne « [!UICONTROL Non spécifié] » ne s’affiche pas. La seule façon d&#39;éviter la ligne dans le rapport consiste à définir un appel [!DNL Target] à chaque requête envoyée à partir de cette page, ce qui n&#39;est ni courant ni nécessaire.

+++

+++ L’effet élévateur estimé dans la mesure des recettes n’affiche pas les données correctes

**L’effet élévateur et le degré de confiance sont disponibles uniquement dans [!DNL Target] rapports.**

Les détails d’effet élévateur et de confiance ne sont pas disponibles dans [!DNL Analytics]. Ils sont toutefois disponibles dans les rapports [!DNL Target].

+++

+++ Les activités n’apparaissent pas dans les rapports Analytics

**Un serveur de suivi [!DNL Analytics] doit être spécifié.**

Les activités A4T nécessitent qu’un serveur de suivi [!DNL Analytics] soit spécifié. Voir [Utiliser un serveur de suivi Analytics](/help/main/c-integrating-target-with-mac/a4t/analytics-tracking-server.md#analytics-tracking-server) pour vérifier que le serveur de suivi est correctement configuré.

>[!NOTE]
>
>Il n’est pas nécessaire de spécifier de serveur de suivi lors de la création de l’activité avec at.js version 0.9.1 (ou ultérieure). La bibliothèque at.js envoie automatiquement les valeurs du serveur de suivi à [!DNL Target]. Par conséquent, le champ **[!UICONTROL Serveur de suivi]** de la page **[!UICONTROL Objectifs et paramètres]** peut rester vide lors de la création de l’activité.

+++

+++ Les segments Analytics n’apparaissent pas dans Target

**Vérifiez les autorisations et l&#39;accès à [!DNL Analytics] et [!DNL Target].**

Assurez-vous que les autorisations suivantes sont en place avant la création des activités A4T :

* Appartenance au groupe Accès aux services web dans [!DNL Adobe Analytics], pour pouvoir utiliser [!DNL Analytics] comme source de création de rapports pour [!DNL Target].
* Appartenance à un ou plusieurs groupes [!DNL Experience Cloud] ayant accès à [!DNL Analytics] et [!DNL Target].
* [!DNL Analytics] et [!DNL Target] apparaissent dans la section Applications marketing du volet de navigation de gauche.

Pour plus d&#39;informations, voir [Autorisations pour A4T](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md).

+++

+++ Les mesures Taux de rebond, Rebonds et Sorties apparaissent comme positives dans les rapports

**Il s&#39;agit d&#39;un problème connu. L’effet élévateur s’affiche comme si les mesures étaient positives.**

Ces mesures qui apparaissent comme positives dans les rapports sont un problème connu.

Bien que ces mesures soient négatives, l’effet élévateur s’affiche comme s’elles étaient positives dans les rapports [!DNL Target]. Par exemple, même si l’objectif est un taux de rebond inférieur, un taux de rebond supérieur est indiqué comme gagnant avec l’effet élévateur le plus élevé. Tenez compte de ces mesures et d’autres mesures similaires, et déterminez si une augmentation ou une diminution est préférable, lors de la prise de décisions basées sur les rapports.

+++

+++ La suite de rapports requise ne s’affiche pas

**Seules les suites de rapports configurées pour A4T sont répertoriées.**

La liste des suites de rapports qui apparaît dans [!DNL Target Standard/Premium] est la liste des suites de rapports qui ont été configurées pour [!DNL Analytics] en tant que source des rapports pour [!DNL Target] (A4T). Toutes les suites de rapports disponibles ne sont pas nécessairement répertoriées.

Lorsque plusieurs sources de rapports sont utilisées, les suites de rapports doivent également être présentes dans la source de rapports par défaut définie dans [!DNL Target]. Si les suites de rapports ne figurent pas dans la source de rapports par défaut, elles ne s’affichent pas.

Si la suite de rapports n’est toujours pas répertoriée, contactez l’[Assistance clientèle](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) pour l’activer.

+++

+++ Moins de données dans les rapports que prévu

**Les ID de données supplémentaires doivent correspondre dans les appels [!DNL Target] et [!DNL Analytics].**

Passez en revue la mise en œuvre, en particulier sur les pages où les visiteurs remplissent les critères pour les expériences , et assurez-vous que les ID de données supplémentaires correspondent dans les appels [!DNL Target] et [!DNL Analytics].

* **at.js 1.x** : dans l’appel à [!DNL Target], l’ID supplémentaire est contenu dans le paramètre `mboxMCSDID`. Dans l’appel à [!DNL Analytics], l’ID supplémentaire est contenu dans le paramètre `sdid`.
* **at.js 2.x** : dans l’appel à [!DNL Target], l’ID supplémentaire est renvoyé dans l’en-tête HTTP comme valeur pour `experienceCloud.analytics.supplementalDataId`. Dans l’appel à [!DNL Analytics], l’ID supplémentaire est contenu dans le paramètre `sdid`.

L’ID supplémentaire est examiné plus facilement avec [!DNL Adobe Experience Platform Debugger]. Si le débogueur n’est pas installé, consultez [Présentation d’Adobe Experience Platform Debugger](https://experienceleague.adobe.com/docs/platform-learn/tutorials/data-ingestion/web-sdk/introduction-to-the-experience-platform-debugger.html?lang=fr).

![Débogueur](/help/main/c-integrating-target-with-mac/a4t/assets/debugger.png)

Si aucun ID de données supplémentaire n’est présent dans l’appel à [!DNL Target], vérifiez que le fichier [!DNL VisitorAPI.js] est chargé avant [!DNL at.js]. S’il aucun ID de données supplémentaire n’est présent dans l’appel à [!DNL Analytics], vérifiez que l’appel à [!DNL Target] se déclenche avant l’appel à [!DNL Analytics].

Pour plus d’informations, voir [Analytics pour implémentation de Target](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md#a4t-implementation) ou contactez le [Service d’assistance clientèle](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-c-a4t-troubleshooting-a4t-troubleshooting.md}}
