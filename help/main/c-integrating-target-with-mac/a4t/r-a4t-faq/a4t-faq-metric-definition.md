---
keywords: faq;questions fréquentes;forum aux questions;analytics pour target;a4T;mesure;définitions de mesures
description: Trouvez des réponses aux questions sur les définitions de mesures et l’utilisation d’Analytics for [!DNL Target] (A4T). A4T active la création de rapports Analytics pour les activités [!DNL Target].
title: FAQ sur les définitions de mesures - A4T
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 97442622-ba6d-46f8-bfac-72638875d889
TQID: 'https://experienceleague.adobe.com/CLUm25T-5PCOzdXVL94kCgvqM-OL3dZzWXkG1qmN8IE'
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
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '361'
ht-degree: 10%
---
# FAQ sur les définitions de mesures - A4T {#a4t-faq-metric-definition}

>[!BEGINSHADEBOX]

**Sur cette page :** découvrez les réponses aux questions fréquentes sur les définitions de mesures lorsque [!DNL Analytics] est utilisé comme source de création de rapports pour [!DNL Target] (A4T).

>[!ENDSHADEBOX]

Cette page répond aux questions fréquentes sur les définitions de mesure lorsque [!DNL Adobe Analytics] est utilisé comme source de création de rapports pour [!DNL Adobe Target] (A4T).

+++ Expiration de l’appartenance à une activité

L’expiration par défaut de l’activité est de 90 jours après la dernière interaction d’un visiteur avec l’activité. Jusqu’alors, les actions d’un visiteur ou d’une visiteuse sont comptabilisées dans l’activité, même si le visiteur ne revoit pas l’activité. Ce paramètre peut être ajusté par l’assistance clientèle si nécessaire. Cependant, ce paramètre est global pour toutes les activités. Il ne doit donc pas être ajusté pour un seul cas.

+++

+++ Paramètres avancés non accessibles pour les mesures d’objectif

Les options **[!UICONTROL Paramètres avancés]** ne sont pas disponibles pour les activités qui utilisent [!DNL Analytics] comme source de rapports (A4T).

Pour les activités qui utilisent A4T, la mesure d’objectif utilise toujours les paramètres **[!UICONTROL Incrémenter le décompte et conserver l’utilisateur dans l’activité]** et **[!UICONTROL À chaque impression]**. Ces paramètres ne sont *pas* configurables.

Pour les activités hors A4T, les [options des paramètres avancés](/help/main/c-activities/r-success-metrics/success-metrics.md#section_7CE95A2FA8F5438E936C365A6D43BC5B) gèrent la manière dont le succès est mesuré. Les options incluent l’ajout de dépendances, le choix de conserver l’utilisateur dans l’activité ou de le supprimer, et le comptage de la mesure une fois par participant ou à chaque impression. Les options **[!UICONTROL Paramètres avancés]** sont accessibles dans une activité hors A4T en cliquant sur les points de suspension verticaux > **[!UICONTROL Paramètres avancés]**, comme illustré ci-dessous :

![Paramètres avancés](/help/main/c-activities/r-success-metrics/assets/advanced-settings.png)

+++

+++ Mesures calculées et mbox SiteCatalyst:Event

Les mesures calculées créent des mesures personnalisées dérivées de segments ou de calculs mathématiques. Dans le passé, la mbox `SiteCatalyst:Event` était utilisée où `evar27=shoes` et l’événement est `purchase`. Désormais, un segment est créé à l’emplacement `evar27=shoes`, puis une mesure calculée est créée à l’emplacement où l’événement est `purchase`, avec le segment appliqué. Ces mesures peuvent être créées à tout moment, même après le début de l’activité. Ils peuvent ensuite être utilisés dans n&#39;importe quel rapport dans [!DNL Analytics].

+++

+++ Attribution de conversions à plusieurs campagnes

Oui, A4T attribue des conversions à plusieurs campagnes lorsque le paramètre « Affectation complète » est utilisé.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-metric-definition.md}}
