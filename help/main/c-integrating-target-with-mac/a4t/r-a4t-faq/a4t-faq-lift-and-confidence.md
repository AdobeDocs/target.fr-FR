---
keywords: faq;questions fréquentes;analytics pour target;a4T;effet élévateur;ad hoc;créateur de rapport;degré de confiance
description: Trouvez des réponses aux questions sur l’effet élévateur et le degré de confiance lors de l’utilisation d’Analytics for [!DNL Target] (A4T). A4T active la création de rapports Analytics pour les activités [!DNL Target].
title: FAQ sur l’effet élévateur et le degré de confiance - A4T
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 42fd179b-944a-4a0a-b299-85ea4a7ea244
TQID: 'https://experienceleague.adobe.com/QirHdzsM8SfNeGdQPEPM51KUqD5TDFUQmaB4th4-htY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '537'
ht-degree: 4%
---
# FAQ sur l’effet élévateur et le degré de confiance - A4T {#a4t-faq-lift-and-confidence}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez les réponses aux questions fréquentes sur l’effet élévateur et le degré de confiance lorsque [!DNL Analytics] est utilisé comme source de création de rapports pour [!DNL Target] (A4T).

>[!ENDSHADEBOX]

Cette page répond aux questions fréquentes sur l’effet élévateur et le degré de confiance lorsque [!DNL Adobe Analytics] est utilisé comme source de création de rapports pour [!DNL Adobe Target] (A4T).

+++ Calculs hors ligne pour A4T

Des calculs hors ligne peuvent être effectués pour A4T, mais ils nécessitent une étape avec des exportations de données dans [!DNL Analytics]. Pour plus d&#39;informations, voir [Calculs statistiques dans les tests A/B](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

+++

+++ Comment l’effet élévateur et le degré de confiance sont calculés

**L’effet élévateur** est la différence de pourcentage entre les résultats de la page de contrôle et une variante de test réussie.

**Confiance** est une probabilité, exprimée en pourcentage, qui est égale à `1 - p-value`, où `p-value` est calculé à partir d’un test t. Pour plus d&#39;informations, voir [Calculs statistiques dans les tests A/B](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

+++

+++ Effet élévateur et degré de confiance non disponibles sur les mesures calculées

Les mesures calculées ne sont actuellement pas prises en charge dans les fonctions d’effet élévateur et de confiance. [!DNL Analytics] calcule les mesures à un niveau agrégé, plutôt qu’au niveau du visiteur. Le degré de confiance, en particulier, est un calcul au niveau du visiteur.

Les événements non calculés (standard) sont pris en charge dans l’effet élévateur et le degré de confiance. Ils deviennent le numérateur dans la fonction d’élévation. Le numérateur ne peut pas être un calcul lui-même. Le dénominateur est la mesure de normalisation (impressions, visites ou visiteurs). Parmi les exemples d’événements standard, citons les commandes, le chiffre d’affaires, les conversions d’activité, les événements personnalisés 1 à 1 000, etc. Les mesures d’optimisation courantes, telles que le taux de conversion (Commandes/Visiteur) et la VAR (Recettes/Visiteur), sont prises en charge dans l’effet élévateur et le degré de confiance.

Voici quelques exemples de mesures ou de cas d’utilisation non pris en charge :

* Valeur de commande moyenne (chiffre d’affaires/commande, par visiteur). AOV n’est pas pris en charge, car le numérateur est une mesure calculée. Il est plutôt recommandé de prendre en compte les deux mesures qui influencent AOV : le chiffre d’affaires par visiteur et le taux de conversion.
* Mesures calculées qui sont la somme des événements standard. Par exemple, il est possible de suivre dix formulaires de prospect différents dans dix événements distincts, puis de les additionner pour obtenir le nombre total d’envois de prospects. Une méthode recommandée pour suivre ces événements consiste à implémenter un événement d’envoi de prospect unique dans [!DNL Analytics], puis à utiliser une eVar pour collecter le type de formulaire de prospect. Cette méthode nécessite moins de variables et garantit que la mesure d’envoi de prospect unique peut être utilisée dans les fonctions d’effet élévateur et de confiance.

+++

+++ Calculs de confiance dans A4T

[!DNL Adobe Analytics] traite toutes les mesures comme non binaires et calcule donc la confiance et les p-valeurs différemment de l’utilisation de mesures binaires dans un test t standard. Plus précisément, les calculs utilisés par A4T permettent à chaque utilisateur d’avoir un résultat de mesure continu (pas seulement 1 ou 0 pour chaque utilisateur), de sorte que la variance (ou, de manière connexe, l’écart type) pour chaque expérience doit être calculée correctement. Les ordres extrêmes ne sont pas pris en compte. En outre, le calcul de confiance n’applique pas de correction Bonferroni pour les offres multiples.

+++

+++ Effet élévateur et degré de confiance dans Ad Hoc Analysis et Report Builder

L’effet élévateur et le degré de confiance ne fonctionnent pas dans Ad Hoc Analysis ou Report Builder et ils ne peuvent pas être calculés manuellement pour les variables continues. Il est possible de les calculer manuellement pour les mesures binaires.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-lift-and-confidence.md}}
