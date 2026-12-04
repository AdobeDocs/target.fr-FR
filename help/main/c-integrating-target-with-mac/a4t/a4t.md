---
keywords: a4t;analytics;analytics for target;source de création analytics;adobe analytics comme source de création des rapports pour target;atjs;at.js;sdk web adobe experience platform;sdk web platform;sdk platform
description: Utilisez [!DNL Analytics] pour [!DNL Target] (A4T) afin de créer des activités basées sur [!DNL Analytics] mesures de conversion et segments d’audience. Utilisez ensuite les rapports [!DNL Analytics] pour examiner les résultats.
title: Prise en main d’A4T
feature: Analytics for Target (A4T)
role: User, Admin
level: Beginner, Intermediate
exl-id: 5bb80b03-8209-4932-a838-0e11c5865133
TQID: 'https://experienceleague.adobe.com/KZaqBS6BDJwdXJ3x1ltBoRS6eeCr4POuSp9Bkhqt1-8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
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
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1113'
ht-degree: 17%
---
# Prise en main d’A4T {#get-started-a4t}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez ce qu’est [!DNL Analytics for Target] (A4T), ce qu’il apporte aux rapports d’activité, quels types d’activités le prennent en charge et comment les rapports A4T s’affichent dans [!DNL Target].

>[!ENDSHADEBOX]

[!DNL Adobe Analytics for Target] (A4T) est une intégration intersolutions qui permet aux activités [!DNL Target] de s’appuyer sur [!DNL Analytics] mesures de conversion et segments d’audience, et d’examiner les résultats dans [!DNL Analytics] rapports. Lorsque [!DNL Analytics] est la source de création de rapports d’une activité, les rapports et la segmentation de cette activité dépendent entièrement de la collecte de données [!DNL Analytics].

## Aperçu {#section_92B66069210C40DBA937790E8CC596CF}

L’intégration de [!DNL Analytics for Target] entre [!DNL Analytics] et [!DNL Target] fournit des outils d’analyse et de gain de temps pour un programme d’optimisation.

L’utilisation des données [!DNL Analytics] dans [!DNL Target] offre trois principaux avantages :

* Les spécialistes marketing peuvent appliquer [!DNL Analytics] mesures de succès ou segments de rapports à [!DNL Target] rapports d’activité à tout moment. Il n’est donc pas nécessaire de tout spécifier avant l’exécution de l’activité.
* Une source unique de données supprime l’écart qui se produit lorsque les données sont collectées dans deux systèmes distincts.
* L’implémentation existante de [!DNL Analytics] collecte toutes les données requises. Il n’est donc pas nécessaire d’implémenter les mbox sur les pages uniquement pour collecter des données pour les rapports.

Toutes les mesures [!DNL Analytics], y compris les mesures personnalisées et calculées, sont disponibles dans [!DNL Target] et dans le rapport **[!UICONTROL Activités Target]** dans [!DNL Analytics]. La seule exception concerne les mesures calculées pour **[!UICONTROL Effet élévateur et degré de confiance]**, qui ne sont pas prises en charge. Tout segment disponible dans [!DNL Analytics] peut également être appliqué dans les deux solutions. Une mesure ou une audience peut être appliquée au rapport dans [!DNL Target] une fois que l’activité a commencé ou même une fois qu’elle est terminée.

Une fois la période de classification écoulée, les données apparaissent dans ces rapports environ une heure après avoir été collectées sur le site web. Toutes les mesures, segments et valeurs des rapports proviennent de la suite de rapports sélectionnée lors de la configuration de l’activité.

L’implémentation d’A4T avec at.js et [!DNL Adobe Experience Platform Web SDK] est décrite dans [Analytics pour l’implémentation [!DNL Target] 3&rbrace;.](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md)

## Considérations {#a4t-considerations}

Examinez les points suivants avant d’utiliser A4T comme source de création de rapports d’une activité :

* L&#39;utilisation de [!DNL Analytics] comme source de création de rapports pour [!DNL Target] nécessite que l&#39;utilisateur et la société aient accès à [!DNL Analytics] et à [!DNL Target]. Pour obtenir l&#39;une ou l&#39;autre des solutions, [contactez le représentant du compte](/help/main/cmp-resources-and-contact-information.md#concept_34A1CA16F2244D42930BB77846A5ABBB).
* La source de création de rapports est définie pour chaque activité. [!DNL Target] continue à collecter des données pour la création de rapports. Par conséquent, [!DNL Target] données restent disponibles lorsqu’une activité est basée sur les données collectées par [!DNL Target].
* Chaque activité utilise une seule source de création de rapports. Impossible de collecter des données des deux sources pour une même activité.
* Avec A4T, toutes les mesures de succès disponibles pour une activité sont [!DNL Analytics] mesures. Toutefois, avec at.js, la mesure d’objectif peut être basée sur un appel de mbox. Par exemple, les fonctionnalités de suivi des clics prêtes à l’emploi de [!DNL Target] peuvent être utilisées avec A4T. Par conséquent, aucun code de suivi des clics de [!DNL Analytics] ne doit être implémenté.
* Dans l’interface utilisateur [!DNL Target], la création de rapports d’une activité A4T affiche les données [!DNL Analytics]. Par exemple, la mesure **[!UICONTROL Visiteur]** est la mesure [!DNL Analytics] **[!UICONTROL Visiteur]**, et non la mesure [!DNL Target] **[!UICONTROL Visiteurs]**, qui est désormais appelée **[!UICONTROL Participants]**. Cette différence est particulièrement significative pour les mesures de trafic de base (**[!UICONTROL Visiteurs]**, **[!UICONTROL Visites]**, **[!UICONTROL Pages vues]**) et pour les mesures de conversion.
* Les activités [!DNL Target] existantes continuent à utiliser la collecte de données [!DNL Target] et l’activation d’A4T ne les affecte pas.
* Une activité ne peut utiliser qu’une seule mesure basée sur mbox avec A4T.
* Un appel serveur à serveur de [!DNL Target] à [!DNL Analytics] envoie les informations d’activité et d’expérience à [!DNL Analytics]. L&#39;intégration n&#39;ajoute pas d&#39;appels au serveur pour [!DNL Target] ou [!DNL Analytics].

  Dans certains cas, la classification de [!DNL Target] à [!DNL Analytics] échoue, les activités n’affichent donc pas de données dans [!DNL Analytics]. Pour la résolution des problèmes, voir [Résolution des problèmes d’intégration d’Analytics et de Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md). Pour obtenir de l&#39;aide, [contactez l&#39;Assistance clientèle](/help/main/cmp-resources-and-contact-information.md#concept_34A1CA16F2244D42930BB77846A5ABBB).

## Types d’activité pris en charge {#section_F487896214BF4803AF78C552EF1669AA}

Le tableau suivant répertorie les types d’activités qui prennent en charge A4T avec [!DNL Adobe Experience Platform Web SDK] ou at.js :

| Type d’activité | Compatible avec A4T | Remarques |
|--- |--- |--- |
| [Activité A/B avec fractionnement manuel du trafic](/help/main/c-activities/t-test-ab/test-ab.md) | Oui |  |
| [Activité A/B avec affectation automatique](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Oui | Consultez la page [Prise en charge d’A4T pour les activités d’affectation automatique et de ciblage automatique](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md). |
| [Activité A/B avec ciblage automatique](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | Oui | La prise en charge d’A4T pour les activités de ciblage automatique est disponible pour [!DNL Platform Web SDK] et at.js. |
| [Ciblage d’expérience (XT)](/help/main/c-activities/t-experience-target/experience-target.md) | Oui |  |
| [Test multivarié (MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Oui | Le rapport **[!UICONTROL Contribution des éléments]** nécessite une mesure d’objectif basée sur mbox. Le rapport **[!UICONTROL Contribution des éléments]** ne prend actuellement pas en charge les mesures [!DNL Analytics]. |
| [Activité d’Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | Non |  |
| [Activité Recommandations](/help/main/c-recommendations/recommendations.md) | Oui |  |
| [Activité utilisant une offre de redirection](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md) | Oui |  |

Tous les types d’activité ne prennent pas encore en charge A4T. Conservez ou implémentez donc les mbox de conversion importantes, telles que la mbox `orderConfirmPage`.

## Exemples de rapports A4T {#section_F0A43A1CB2F04E8282B909E4D7034361}

Les rapports A4T sont disponibles dans [!DNL Target] et peuvent également être ouverts dans [!DNL Analytics].

Pour afficher des rapports A4T dans [!DNL Target], cliquez sur **[!UICONTROL Activités]**, cliquez sur une activité qui utilise [!DNL Analytics] comme source de rapports, puis cliquez sur l’onglet **[!UICONTROL Rapports]**.

>[!NOTE]
>
>La liste déroulante **[!UICONTROL Reporting Source]** en haut de la page **[!UICONTROL Activités]** affiche uniquement les activités qui utilisent A4T.

Pour basculer entre la **[!UICONTROL Vue Tableau]** et la **[!UICONTROL Vue Graphique]** du rapport, cliquez sur l’icône correspondante en haut à droite du rapport.

L’illustration suivante présente la **[!UICONTROL vue Graphique]** d’un rapport A4T, avec la liste déroulante **[!UICONTROL Mesure du rapport]** affichant les [!DNL Analytics] mesures d’objectif disponibles :

![Vue Graphique d’un rapport A4T avec la liste déroulante Mesure du rapport ouverte sur la liste des mesures d’objectifs d’Analytics](assets/a4t_report_graph2.png)

L’illustration suivante présente la **[!UICONTROL vue Tableau]** d’un rapport A4T :

![Vue Tableau d’un rapport A4T avec les colonnes Visiteurs uniques, Taux de conversion, Effet élévateur et Degré de confiance pour chaque expérience](assets/a4t_report_graph1.png)

Pour afficher le rapport dans [!DNL Analytics] au lieu de [!DNL Target], cliquez sur **[!UICONTROL Afficher dans Analytics]** en haut du rapport.

## Tutoriel sur les bonnes pratiques pour l’analyse {#section_3438E6E77A464424B717A4FD333B84B2}

Le tutoriel [Analytics et Target : bonnes pratiques relatives à l’analyse](https://express.adobe.com/page/Lo3Spm4oBOvwF/), fourni par [!DNL Adobe Experience League], couvre l’analyse des données A4T.

## Vidéos de formation

Les vidéos suivantes contiennent plus d’informations sur les concepts présentés sur cette page.

### Analytics for Adobe Target (A4T) (4:32) ![Badge d’aperçu](/help/main/assets/overview.png)

Cette vidéo explique comment utiliser [!DNL Analytics] comme source de création de rapports dans [!DNL Target] pour effectuer l’analyse du programme d’optimisation. Il couvre :

* Qu’est-ce qu’A4T et pourquoi l’utiliser ?
* Comment fonctionne A4T
* Conditions préalables d’A4T

>[!VIDEO](https://video.tv.adobe.com/v/3421725?captions=fre_fr)

### Intégration d’Analytics/d’Adobe Target (A4T) (40:33) ![Badge du tutoriel](/help/main/assets/tutorial.png)

Cette vidéo est un enregistrement de « [Office Hours](/help/main/cmp-resources-and-contact-information.md#concept_58EA30379D3B48C4848BA2A8C464A5B7) », une initiative menée par l’équipe de l’assistance clientèle d’Adobe. Il couvre :

* Comment configurer l’intégration et vérifier qu’elle fonctionne
* Fonctionnement de l’intégration
* Les rapports idéaux à utiliser dans Analytics
* Réponses aux questions courantes sur A4T

[Heures d’ouverture de l’intégration d’Analytics/de Target (A4T)](https://helpx.adobe.com/fr/customer-care-office-hours/target/analytics-target-A4T-integration.html)

>[!MORELIKETHIS]
>
>* Implémentation d’[Analytics for  [!DNL Target] &#x200B;](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md) : contient des informations d’implémentation pour at.js et le SDK Web Platform.
>* [FAQ sur les offres de redirection - A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)
>* [Qu’est-ce que SDK Web Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform/edge/home.html?lang=fr) : contient des informations générales sur le SDK Web Platform.
>* [Présentation de Target](https://experienceleague.adobe.com/docs/experience-platform/edge/personalization/adobe-target/target-overview.html?lang=fr) : contient des informations spécifiques à [!DNL Target] et au [!DNL Platform Web SDK].

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4t.md}}
