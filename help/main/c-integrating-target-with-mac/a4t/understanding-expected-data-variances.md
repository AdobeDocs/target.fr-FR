---
keywords: écarts de données;analytics;différences;écart;a4t;analytics pour target;analytics en tant que source de reporting;incohérences;incohérence
description: Découvrez les écarts de données attendus entre Adobe [!DNL Target] et Analytics lorsque vous n’utilisez pas Analytics pour [!DNL Target] (A4T), ce qui élimine complètement les écarts de données.
title: Écarts de données attendus entre Target et Analytics
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 9e63f309-8ec1-4ed5-a1f9-6c3098a7b8f6
TQID: 'https://experienceleague.adobe.com/ElzOVANCbFvKaQX5D9-gyhWTjAA1rRU1BZZj-tkpdQg'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '722'
ht-degree: 15%
---
# Variations de données attendues entre [!DNL Target] et [!DNL Analytics] {#expected-data-variances}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez les variations de données attendues entre [!DNL Adobe Target] et [!DNL Adobe Analytics] lorsque [!DNL Analytics] est utilisé et n’est pas utilisé comme source de création de rapports (A4T).

>[!ENDSHADEBOX]

Des variations de données entre [!DNL Target] et [!DNL Analytics] sont attendues lorsqu’Analytics *n’est pas* utilisé comme source de création de rapports. A4T réduit considérablement les écarts de données.

## Variance de données attendue lors de l’utilisation d’A4T {#expected-using-a4t}

Avec A4T, les rapports d’activités [!DNL Analytics] et [!DNL Target] utilisent exclusivement les données [!DNL Analytics]. Il y a donc peu de variance entre les solutions dans les rapports d’activité [!DNL Target]. Cependant, dans certains cas, les clients comparent les données [!DNL Target] aux données [!DNL Analytics] en dehors de la portée de l’intégration A4T et rencontrent donc les problèmes de variance décrits dans cette section.

A4T tient compte de la possibilité qu’un accès [!DNL Target] (haut de la page) se produise, mais qu’aucun accès [!DNL Analytics] (bas de la page) ne se produise. Par exemple, un visiteur charge la page, mais ferme le navigateur avant le déclenchement de l’appel [!DNL Analytics]. Dans ces cas, A4T exclut l’accès [!DNL Target] des données. Autoriser [!DNL Target] accès (toujours en haut de la page) à compter comme [!DNL Analytics] accès en l’absence d’un appel [!DNL Analytics] réel crée des incohérences avec les données définies dans [!DNL Analytics] (inflation des visiteurs, etc.).

Si un test de redirection est configuré dans [!DNL Target] pour partager le trafic 50/50 (ou 25/25/25/25, etc.), le comportement de l’utilisateur peut ne pas être divisé de manière égale. Une répartition inégale signifie qu’un groupe d’utilisateurs n’a pas réussi à exécuter un appel [!DNL Analytics] sur la page de destination plus souvent que les autres groupes. Cette incapacité à exécuter l’appel [!DNL Analytics] pour un groupe a entraîné l’exclusion de l’accès [!DNL Target] pour cet utilisateur, ce qui a créé l’inégalité.

Adobe espère résoudre ce problème à l’avenir, car les équipes d’Adobe travaillent sur A4T sur Adobe Experience Platform. Les équipes d’Adobe déterminent comment gérer ces différents événements se produisant à différents moments sur la page.

## Variance de données attendue en l’absence d’utilisation d’A4T {#expected-not-using-a4t}

Lorsque [!DNL Analytics] n&#39;est pas utilisé comme source de création de rapports, l&#39;écart attendu dépend du comptage des deux systèmes.

| Variance | Signification |
|---|---|
| 15-20% | Normale, même avec des jeux de données similaires. |
| 35-50% | Possible avec des systèmes qui comptent différemment. |
| Supérieur | Parfois, les écarts peuvent être encore plus élevés. |

Bien que les données réelles puissent considérablement varier, les tendances sont généralement cohérentes. Ainsi, les données demeurent valides et utiles tant que les différences et les tendances restent cohérentes. En cas d’incohérence des différences et des tendances, toutefois, il est possible que la configuration soit incorrecte. Dans ce cas, contactez le représentant du compte pour obtenir de l’aide.

[!DNL Analytics] applique un système reposant sur les visites et les transactions, tandis que utilise des mesures basées sur les visiteurs. [!DNL Target] Chaque fois qu’un visiteur ouvre une page, celle-ci est comptabilisée comme une visite dans [!DNL Analytics], mais [!DNL Target] ne comptabilise pas la visite tant que les conditions définies dans l’activité ne sont pas remplies.

Les rapports dans [!DNL Target] affichent les performances en fonction de la mbox de conversion sélectionnée lorsque l’activité est définie. Toutefois, ces données de mbox de conversion ne sont pas envoyées à [!DNL Analytics], qui possède ses propres variables de conversion, telles que définies par l’implémentation de balisage [!DNL Analytics]. Lorsque des données identiques sont attendues (par exemple, si la page de confirmation de commande d’un retailer contient à la fois une mbox de conversion et un événement d’achat [!DNL Analytics]), les données peuvent différer en raison de l’emplacement de ces balises. En général, les tendances des rapports des deux produits sont similaires.

Les écarts de données attendus peuvent résulter de variations techniques et commerciales.

### Exemples de variations techniques {#section_C3B50ED2E2F9416FAC91437CF1A87369}

Les situations suivantes peuvent provoquer des écarts de données en fonction de différences techniques :

* [!DNL Target] visiteurs doivent autoriser les cookies et JavaScript.
* Les cookies propriétaires et tiers sont traités différemment. Par conséquent, les données de ces types de cookies ne correspondent pas.
* Emplacement relatif des balises sur les pages et « fuite » causée par les visiteurs qui quittent la page avant son chargement complet.
* Considérations relatives au fuseau horaire.
* Différences dans le décompte des appareils.

### Exemples de variations d&#39;activité {#section_2E1EB5E15BB64A1A80E4CDB1A5062AEE}

Les situations suivantes peuvent provoquer des écarts de données en fonction de différences commerciales :

* Différences entre les mesures de visiteur et de visite.
* Le ciblage sur les activités exclut certains visiteurs.
* Une mbox unique sur plusieurs pages, en comptant les visiteurs sur chacune de ces pages.
* Les priorités des activités peuvent inclure certains visiteurs et en exclure d’autres sur une page.
* Les visiteurs qui ont effectué une conversion peuvent être comptabilisés à nouveau lorsqu’ils rejoignent l’activité.
* [!DNL Analytics] compte toutes les conversions pour toutes les visites et tous les visiteurs, mais [!DNL Target] compte uniquement les conversions pour les visites et les visiteurs inclus dans l’activité.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-understanding-expected-data-variances.md}}
