---
keywords: aem;experience manager;adobe experience manager;intégrer;intégration;fragments d’expérience;fragments de contenu
description: Découvrez comment utiliser les fragments d’expérience et de contenu [!DNL Adobe Experience Manager] dans les activités [!DNL Adobe Target].
title: Prise en main des [!UICONTROL fragments d’expérience] et [!UICONTROL fragments de contenu] d’AEM
feature: Integrations
role: User
level: Beginner, Intermediate
exl-id: 6f1a02da-8f59-4a8b-8e97-c20444ef53c8
TQID: https://experienceleague.adobe.com/OlgveSjoE0rh1orFsbEZVCSbjd3TKEk8fdBbbXtLxhA
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e6ff21d3-dec6-4298-8590-7c749fffaf78
    internal-label: Content and assets
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '390'
ht-degree: 12%
---
# Prise en main des [!UICONTROL fragments d’expérience] et [!UICONTROL fragments de contenu] d’AEM {#aem-fragments}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment [!DNL Adobe Experience Manager] (AEM) **[!UICONTROL les fragments d’expérience]** et **[!UICONTROL les fragments de contenu]** sont utilisés dans les activités [!DNL Target] et où chaque type de fragment est disponible.

>[!ENDSHADEBOX]

Les **[!UICONTROL fragments d’expérience]** (XF) et les **[!UICONTROL fragments de contenu]** (CF) créés dans [!DNL Adobe Experience Manager] (AEM) peuvent être utilisés dans les activités [!DNL Target] pour faciliter l’optimisation et la personnalisation.

## Aperçu {#overview}

L’utilisation des **[!UICONTROL fragments d’expérience]** et des **[!UICONTROL fragments de contenu]** créés dans [!DNL AEM] dans les activités [!DNL Target] combine la facilité d’utilisation et la puissance de [!DNL AEM] avec les fonctionnalités d’intelligence artificielle (AI) et de machine learning (ML) de [!DNL Target], afin de tester et de personnaliser des expériences à grande échelle.

[!DNL AEM] rassemble tous les contenus et ressources dans un emplacement central, ce qui alimente la stratégie de personnalisation. [!DNL AEM] permet de créer du contenu pour les ordinateurs de bureau, les tablettes et les appareils mobiles dans un emplacement sans avoir à écrire de code. Il n’est pas nécessaire de créer des pages pour chaque appareil, car [!DNL AEM] ajuste automatiquement chaque expérience pour chaque appareil à l’aide du contenu.

[!DNL Target] offre des expériences personnalisées à grande échelle en combinant des approches de machine learning basées sur des règles et sur l’intelligence artificielle qui intègrent des variables comportementales, contextuelles et hors ligne.

Les **[!UICONTROL fragments d’expérience]** et les **[!UICONTROL fragments de contenu]** lient les créateurs et les gestionnaires de contenu et d’expérience aux professionnels de l’optimisation et de la personnalisation qui génèrent les résultats commerciaux en utilisant [!DNL Target].

## Disponibilité et configuration requise {#availability}

Ces fonctionnalités nécessitent un compte client [!DNL Adobe Experience Manager] (AEM). Les exigences et les compositeurs diffèrent pour chaque type de fragment.

| Type de fragment | Conditions | Compositeurs pouvant utiliser le fragment |
|---|---|---|
| **[!UICONTROL Fragments D’Expérience]** | [Exigences relatives aux fragments d’expérience](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md#requirements) | Le [compositeur d’expérience visuelle](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC) et le [compositeur d’expérience d’après les formulaires](/help/main/c-experiences/form-experience-composer.md) |
| **[!UICONTROL Fragments De Contenu]** | [Exigences relatives aux fragments de contenu](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md#requirements) | Le [Compositeur d’expérience d’après les formulaires](/help/main/c-experiences/form-experience-composer.md) uniquement |

La disponibilité de **[!UICONTROL Fragments d’expérience]** et **[!UICONTROL Fragments de contenu]** dépend du type d’activité.

| Type d’activité | Disponible |
|---|---|
| [**[!UICONTROL Test A/B]**](/help/main/c-activities/t-test-ab/test-ab.md) | Oui |
| [**[!UICONTROL affectation automatique]**](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Oui |
| [**[!UICONTROL ciblage automatique]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | Oui |
| [**[!UICONTROL Automated Personalization &#x200B;]**(AP)](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | Oui |
| [**[!UICONTROL Ciblage d’expérience &#x200B;]**(XT)](/help/main/c-activities/t-experience-target/experience-target.md) | Oui |
| [**[!UICONTROL Test multivarié&#x200B;]**(MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Non |
| [**[!UICONTROL Recommandations]**](/help/main/c-recommendations/recommendations.md) | Non |

## Différence entre fragments d’expérience et fragments de contenu {#difference}

[!DNL Adobe Experience Manager] **[!UICONTROL Fragments d’expérience]** et **[!UICONTROL Fragments de contenu]** peuvent sembler similaires à première vue, mais chaque type joue des rôles clés dans différents cas d’utilisation.

Pour plus d’informations sur les similitudes et les différences des **[!UICONTROL fragments d’expérience]** et **[!UICONTROL fragments de contenu]**, et pour savoir quand et comment utiliser chacun d’eux, voir [Comprendre les [!UICONTROL fragments de contenu] et les [!UICONTROL fragments d’expérience]](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/content-fragments/understand-content-fragments-and-experience-fragments.html?lang=fr){target=_blank}.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-aem-experience-and-content-fragments.md}}
