---
keywords: a/b;a/a;aa;
description: Découvrez ce qu’est un test A/A, pourquoi vous souhaitez peut-être en effectuer un, combien de temps vous devez l’exécuter et comment interpréter les résultats.
title: Qu’est-ce que le test A/A ?
feature: A/B Tests
role: User
level: Intermediate
exl-id: 7489f4f5-3655-45f9-a743-651ba1c23c53
TQID: 'https://experienceleague.adobe.com/-kLz0mG8LaFqEbB-9M89vJWTFjfypupbcOQ3MjQz-jQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ab2570eb-4844-49aa-8334-e91a345525e5
    internal-label: A/B Tests
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '915'
ht-degree: 1%
---
# Test A/A {#aa-testing}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez ce qu’est un test A/A, pourquoi en exécuter un, pourquoi une augmentation peut s’afficher entre des expériences identiques et les bonnes pratiques pour exécuter un test A/A dans [!DNL Target].

>[!ENDSHADEBOX]

Un test A/A divise le trafic entre deux expériences identiques. Le test est donc un moyen de vérifier que votre activité, votre implémentation et vos rapports fonctionnent comme prévu. Malgré cela, des expériences identiques peuvent parfois montrer une différence d&#39;effet élévateur. Comprendre pourquoi vous permet d’exécuter le test et d’interpréter correctement ses résultats.

## Qu’est-ce que le test A/A ? {#what-is-aa}

Un test A/A diffère d’un test A/B standard par la manière dont le trafic est alloué et par ce que vous souhaitez apprendre :

* **Test A/B :** le trafic est affecté à deux expériences différentes ou plus. Une expérience est généralement le « contrôle » et des variations de l’expérience sont testées par rapport au contrôle afin de déterminer quelle expérience crée le plus d’effet élévateur dans une mesure donnée. En règle générale, vous souhaitez découvrir un effet élévateur lors de la conversion.
* **Test A/A :** le trafic est affecté à deux expériences identiques, normalement avec une répartition d’affectation du trafic 50/50. Votre objectif est généralement de déterminer qu’il n’y a *aucune* différence d’effet élévateur entre les expériences identiques.

## Pourquoi exécuter un test A/A ? {#why-aa}

Certaines organisations effectuent des tests A/A lors de la mise en œuvre d’un nouvel outil de test, tel que [!DNL Target], afin de déterminer si :

* L&#39;activité a été correctement paramétrée
* Le code a été correctement implémenté
* Les rapports sont exacts

Bien que peu d’entreprises exécutent des tests A/A, il est recommandé de les exécuter en tant qu’expériences de contrôle d’intégrité afin d’établir la confiance après la mise en œuvre de l’outil ou avant d’effectuer des tests A/B qui pourraient avoir un impact sur la conversion et le chiffre d’affaires.

## Pourquoi des expériences identiques peuvent-elles avoir un effet élévateur ? {#why-lift}

Il existe deux principales raisons pour lesquelles vous pouvez voir l’effet élévateur dans une expérience par rapport à une autre expérience (identique) :

### Le test A/A était surveillé en permanence {#data-peeking}

Un problème courant lors de l’exécution de tout type de test, y compris un test A/A, est d’examiner les résultats en permanence et d’arrêter prématurément un test lorsque vous constatez une signification statistique et que vous déclarez une expérience gagnante. Les analystes font souvent ce qu&#39;on appelle un « examen des données ». La recherche de données consiste à examiner les données de test de manière précoce et fréquente, tout en essayant de déterminer l’expérience la plus performante. Le risque est d’arrêter le test prématurément, ce qui pourrait invalider les résultats.

Dans un test A/A, la recherche de données peut souvent amener les analystes à voir l’effet élévateur dans une expérience, alors qu’en fait il ne devrait y avoir aucune différence, car les deux expériences sont identiques. En fait, avec un aperçu continu, les tests A/A sont *garantis* pour montrer une « signification statistique » (à savoir, un degré de confiance au-dessus d’un certain seuil, tel que 95 %) à un moment donné pendant le test.

### La signification statistique a un impact sur les résultats de vos tests {#statistical-significance}

Le niveau de pertinence d’un test détermine la probabilité qu’il signale une différence significative dans les taux de conversion entre deux expériences différentes, alors qu’en fait, il n’y a aucune différence réelle. On parle alors d’erreur de type I ou de faux positif. Le niveau de signification est un seuil spécifié par l’utilisateur. Il existe un compromis entre la tolérance pour les faux positifs et le nombre de visiteurs à inclure dans le test pour choisir le niveau de signification approprié.

Un niveau de signification couramment utilisé dans les tests A/A et A/B est de 5 %, ce qui correspond à un niveau de confiance de 95 % (niveau de confiance = 100 % - niveau de signification). Un niveau de confiance de 95 % signifie que chaque fois que vous effectuez un test, il existe une probabilité de 5 % de détecter une augmentation statistiquement significative, même s’il n’existe aucune différence entre les expériences.

Supposons que vous souhaitiez atteindre un niveau de confiance de 95 % avec votre test A/A. Avec un niveau de confiance de 95 %, 1 test A/A sur 20 pourrait montrer une augmentation statistiquement significative des conversions. Avec un niveau de confiance de 90 %, 1 test sur 10 peut afficher une augmentation des conversions lors du test d’expériences identiques.

## Bonne pratique {#best-practice}

Si vous décidez qu’un test A/A est nécessaire dans votre organisation, sachez que des expériences identiques peuvent temporairement montrer une différence par rapport au contrôle. Cela peut être normal, selon la durée d’exécution du test. La différence devrait diminuer avec plus de temps et de visiteurs. Selon le niveau de pertinence de votre test, il est également possible qu’une expérience montre une différence d’effet élévateur et soit même déclarée gagnante.

Utilisez la méthodologie de test A/B régulière :

1. Déterminez à l’avance la taille de l’échantillon à utiliser, en fonction de la taille minimale de l’effet (l’effet élévateur minimal en dessous duquel un effet n’est pas important pour votre entreprise), de la puissance et des niveaux de signification que vous trouvez acceptables. Le **[!UICONTROL Calculateur de taille d’échantillon d’Adobe Target]** est un outil important pour vous aider à déterminer la taille d’échantillon à cibler et la durée d’exécution du test. Consultez le [Calculateur de taille d’échantillon Adobe Target](/help/main/c-activities/t-test-ab/sample-size-determination.md#section_6B8725BD704C4AFE939EF2A6B6E834E6).

1. Prévoyez suffisamment de temps et de visiteurs avant de tirer des conclusions. Dans un test A/A, l’objectif est de *ne pas* afficher un résultat statistiquement significatif une fois que votre test a atteint la taille d’échantillon souhaitée.

Pour plus d’informations sur la durée d’exécution d’une activité et d’autres conseils et astuces utiles, consultez les articles suivants :

* [Quelle doit être la durée d’exécution d’un test A/B ?](/help/main/c-activities/t-test-ab/sample-size-determination.md)
* [Dix pièges courants d’A/B et comment les éviter](/help/main/c-activities/t-test-ab/common-ab-testing-pitfalls.md)

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-test-ab-aa-testing.md}}
