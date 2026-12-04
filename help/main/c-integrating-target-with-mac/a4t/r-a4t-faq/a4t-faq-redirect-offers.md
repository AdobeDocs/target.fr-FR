---
keywords: faq;questions fréquentes;analytics for target;a4T;redirection;offres de redirection;adobe-mc-sdid;adobe_mc_ref
description: Trouvez des réponses aux questions sur l’utilisation des offres de redirection lors de l’utilisation d’Analytics for [!DNL Target] (A4T). A4T active la création de rapports Analytics pour les activités [!DNL Target].
title: FAQ sur les offres de redirection - A4T
feature: Analytics for Target (A4T)
role: Developer, User
level: Intermediate, Experienced
exl-id: 4706057f-bd8b-4562-94e0-be22b2e19297
TQID: 'https://experienceleague.adobe.com/hB-Umhf7zuD0T13ArxfxId2JA1SAi7siLBdPQklWLmA'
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1316'
ht-degree: 14%
---
# FAQ sur les offres de redirection - A4T {#a4t-faq-redirect-offers}

>[!BEGINSHADEBOX]

**Sur cette page :** découvrez les réponses aux questions fréquentes sur l’utilisation des offres de redirection dans les activités qui utilisent [!DNL Analytics] comme source de création de rapports (A4T), y compris les exigences, les paramètres de l’URL de redirection et les incohérences de données.

>[!ENDSHADEBOX]

Cette page répond aux questions fréquentes sur l’utilisation des offres de redirection lorsque [!DNL Adobe Analytics] est utilisé comme source de création de rapports pour [!DNL Adobe Target] (A4T).

## Assistance et exigences

+++ Prise en charge des offres de redirection dans A4T

[!DNL Analytics for Adobe Target] (A4T) prend en charge [les offres de redirection](/help/main/c-experiences/c-manage-content/offer-redirect.md#task_33C80CD722564303B687948261484F94) avec les implémentations suivantes.

| Mise en œuvre | Support technique |
|---|---|
| [!DNL at.js] | Oui. La mise en œuvre doit respecter les exigences minimales répertoriées dans « Exigences minimales pour les offres de redirection avec A4T » pour utiliser les offres de redirection dans les activités qui utilisent [!DNL Analytics] comme source de création de rapports. |
| [!DNL Adobe Experience Platform Web SDK] | Oui. A4T via [!DNL Platform Web SDK] prend en charge les offres de redirection. |

+++

+++ Conditions minimales requises pour les offres de redirection avec A4T

La mise en œuvre doit répondre aux exigences minimales suivantes :

* [!DNL Experience Cloud Visitor ID Service] : [!DNL visitorAPI.js] version 2.3.0 ou ultérieure.
* [!DNL Adobe Analytics] : [!DNL appMeasurement.js] version 2.1.
* [!DNL Adobe Target] : [!DNL at.js] version 1.6.2 ou ultérieure.

Les trois bibliothèques doivent être incluses sur la page comportant l’offre de redirection et sur la page vers laquelle est redirigé le visiteur.

+++

+++ Prise en charge du compositeur d’expérience visuelle et du compositeur d’expérience d’après les formulaires

Oui, le [[!UICONTROL compositeur d’expérience visuelle]](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC) et le [[!UICONTROL compositeur d’expérience d’après les formulaires]](/help/main/c-experiences/form-experience-composer.md) sont pris en charge avec [!DNL at.js] et avec [!DNL Platform Web SDK], à condition que les offres de redirection intégrées soient utilisées.

Lorsque du code personnalisé est utilisé pour la redirection, les deux nouveaux paramètres associés aux URL de redirection (`adobe_mc_sdid` et `adobe_mc_ref`, expliqués dans [Paramètres d’URL de redirection](#redirect-url-parameters)) doivent être renseignés.

+++

+++ Offres de redirection personnalisées ou HTML

Non, une offre de redirection intégrée doit être utilisée pour les activités qui utilisent [!DNL Analytics] comme source de rapports (A4T). Cela s’applique à [!DNL at.js] et à [!DNL Platform Web SDK]. Du point de vue de [!DNL Target], les offres d’HTML sont opaques : [!DNL Target] ne peut pas savoir qu’un élément particulier d’HTML contient du JavaScript qui instancie une redirection.

+++

## Paramètres de l’URL de redirection {#redirect-url-parameters}

+++ Nouveaux paramètres de chaîne de requête ajoutés aux URL de redirection

Les paramètres de chaîne de requête suivants sont associés aux offres de redirection :

| Paramètre | Description |
|--- |--- |
| `adobe_mc_sdid` | Le paramètre `adobe_mc_sdid` transmet le SDID (Supplemental Data Id) et l’ID d’organisation Experience Cloud de la page par défaut à la nouvelle page. Ces identifiants permettent à A4T de « grouper » la requête [!DNL Target] sur la page par défaut avec la requête [!DNL Analytics] sur la nouvelle page.<br>Le format attendu pour transmettre le sdid dans l&#39;URL (pour les applications hybrides ou d&#39;une application au site web ou d&#39;un site web à un autre) est `ex. adobe_mc_sdid=SDID=123\|MCORGID=123456789@AdobeOrg\|TS=1498569322` |
| `adobe_mc_ref` | Le paramètre `adobe_mc_ref` transfère l’URL de référence de la page par défaut vers la nouvelle page. Utilisé avec AppMeasurement.js version 2.1 (ou ultérieure), [!DNL Analytics] utilise cette valeur de paramètre comme URL de référence sur la nouvelle page. |

Ces paramètres sont automatiquement ajoutés aux URL de redirection lorsque les offres de redirection intégrées dans le VEC et le compositeur d’expérience d’après les formulaires sont utilisées et que le service d’identification des visiteurs est implémenté sur la page. Lorsque du code de redirection personnalisé est utilisé dans le VEC ou le compositeur basé sur les formulaires, ces paramètres doivent être transmis avec le code personnalisé.

+++

+++ Pourquoi l’URL de référence doit-elle être transmise à la nouvelle page ?

Supposons qu’un visiteur clique sur un lien situé sur [!DNL `www.google.com`] vers la page d’accueil d’un site (`www.mysite.com/index.html`) sur lequel une activité de redirection est active, puis qu’il soit redirigé vers une nouvelle page (`www.mysite.com/index2.html`).

Auparavant, la requête [!DNL Analytics] sur la nouvelle page signalait une URL de référence de [!DNL `www.mysite.com/index.html`] au lieu de [!DNL `www.google.com`]. Dans [!DNL Analytics], cela générait des rapports inexacts concernant les URL de référence (dans les rapports sur les canaux marketing, par exemple). Les rapports avaient perdu le fait que la visite provenait de [!DNL `www.google.com`].

Avec [!DNL at.js] version 0.9.6 (ou ultérieure) et [!DNL AppMeasurement.js] 2.1 (ou ultérieure), la requête [!DNL Analytics] sur la nouvelle page signale une URL de référence de [!DNL `www.google.com`].

+++

+++ Serveurs Web supprimant les paramètres des URL

Collaborez avec l’équipe informatique pour que les paramètres `adobe_mc_sdid` et `adobe_mc_ref` soient placés sur la liste autorisée.

+++

+++ Activité de redirection sans A4T et sans les paramètres supplémentaires

Utilisez une redirection codée sur mesure si toutes les conditions suivantes s’appliquent :

* A4T n’est pas utilisé avec l’activité de redirection.
* Le service d’identification des visiteurs est implémenté.
* Les paramètres ne doivent pas être ajoutés automatiquement aux URL.

Toutefois, il est recommandé de conserver le paramètre `adobe_mc_ref` dans l’URL pour signaler correctement les informations du référent à [!DNL Analytics].

+++

+++ Double encodage des URL pour les paramètres adobe_mc_ref et adobe_mc_sdid

Lorsque des offres A4T et de redirection sont utilisées, [!DNL Target] ajoute les paramètres `adobe_mc_ref` et `adobe_mc_sdid` à l’URL. Ces valeurs sont déjà en codage URL. La plupart du temps, tout fonctionne comme prévu. Cependant, certains clients peuvent avoir des répartiteurs de charge ou des serveurs web qui tentent de coder les paramètres de chaîne de requête une fois de plus.

Avec ce double codage, l’API visiteur ne peut pas extraire la valeur du SDID lorsqu’elle tente de décoder la valeur `adobe_mc_sdid` et elle génère un nouveau SDID. Ce processus entraîne l’envoi de valeurs SDID incorrectes à [!DNL Target] et [!DNL Analytics], ainsi qu’une répartition inégale des redirections dans les rapports [!DNL Analytics].

[!DNL Adobe] recommande de parler à l’équipe informatique pour s’assurer que `adobe_mc_ref` et `adobe_mc_sdid` sont traités afin que ces valeurs ne soient transformées en aucune manière.

+++

## Incohérences et nombres de données

+++ Incohérences des données entre A4T et Analytics

Certaines incohérences de données sont attendues. Pour plus d’informations, voir [Écarts de données attendus entre Target et Analytics lors de l’utilisation ou de la non-utilisation de A4T](/help/main/c-integrating-target-with-mac/a4t/understanding-expected-data-variances.md).

+++

+++ Réduire les incohérences dans la distribution du trafic avec les offres de redirection dans les activités A4T

Un nombre limité de clients ont signalé des degrés de variance plus élevés dans la distribution du trafic lors de l’utilisation d’offres de redirection dans les activités configurées avec **[!UICONTROL Analytics for Target]** (A4T).

Tenez compte des points suivants :

* Un ordre incorrect de [!DNL Target] et [!DNL Analytics] appels peut être responsable de degrés de variance plus élevés.

  L’appel [!DNL Target] doit précéder l’appel [!DNL Analytics] sur la page source (où la redirection se produit) et sur la page de destination (où la redirection se termine).

* Assurez-vous que les offres de redirection sont utilisées dans les activités de redirection A4T.
* S’il existe plusieurs [!DNL Target] demandes d’emplacement sur la page source (où la redirection se produit), [!DNL Adobe] recommande d’exécuter l’activité de redirection sur la première [!DNL Target] demande d’emplacement.

  L’exécution de l’activité de redirection sur la première [!DNL Target] demande d’emplacement réduit les chances qu’une qualification d’activité se produise sur d’autres [!DNL Target] demandes d’emplacement et soit comptabilisée dans le rapport. Les visiteurs redirigés ne doivent pas être comptabilisés dans les rapports d’autres activités, car ils ne voient pas les expériences.

+++

+++ Pages vues comptabilisées sur la page originale et sur la page de redirection

Lorsque la version 1.6.3 ou ultérieure d’at.js est utilisée, le comptage des pages vues sur les deux pages n’est pas un problème. Cette condition de concurrence affecte uniquement les clients qui utilisent des versions antérieures. L’équipe [!DNL Target] conserve deux versions d’at.js : la version actuelle et la deuxième version la plus récente. Mettez à niveau at.js si nécessaire pour vous assurer qu’une [version prise en charge](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=fr){target=_blank} est en cours d’exécution.

Avec une version antérieure non prise en charge d’at.js, une condition de concurrence peut se produire et déclencher l’appel [!DNL Analytics] avant que la redirection ne s’exécute sur la première page. Cette situation peut entraîner le comptage de toutes les pages vues sur la page d’origine et sur la page de redirection. Cela entraîne une page supplémentaire vue sur la première page, lorsque le visiteur n’a jamais vraiment « vu » cette première page.

Les pratiques recommandées sont les suivantes :

* Utilisez le compositeur d’expérience d’après les formulaires pour créer une activité de redirection, afin d’augmenter la vitesse de la redirection de la page en raison de l’endroit où le code est exécuté sur la page.
* Créez une offre de redirection pour chaque expérience, même l’expérience par défaut, où la redirection renvoie la page d’origine. La création d’une offre de redirection pour chaque expérience garantit que si un comptage erroné se produit, il se produit pour toutes les expériences. Les rapports et analyses sont toujours valides pour le test.

L’une des raisons d’utiliser les offres de redirection pour toutes les expériences de l’activité, y compris l’expérience par défaut (de contrôle), est de placer les mêmes conditions pour toutes les expériences. Par exemple, si l’expérience par défaut ne comporte pas d’offre de redirection alors que les autres en ont, la vitesse de l’expérience sans offre de redirection présente un avantage inhérent.

Les offres de redirection sont recommandées pour des scénarios temporaires uniquement, comme les tests. Les offres de redirection ne sont pas recommandées pour les scénarios permanents tels que la personnalisation. Une fois le « gagnant » déterminé, supprimez la redirection pour améliorer les performances de chargement de la page.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-redirect-offers.md}}
