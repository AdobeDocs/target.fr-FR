---
keywords: Ciblage;audience;rapports;mesure de succès
description: Découvrez comment choisir une mesure de succès dans [!DNL Adobe Target] qui qualifie l’utilisateur pour l’audience de rapport.
title: Puis-Je Appliquer Une Audience De Rapport À Une Mesure De Succès ?
feature: Success Metrics
role: User
level: Intermediate
exl-id: 6b2f6669-6178-4da4-850d-8b1ce796a50d
TQID: 'https://experienceleague.adobe.com/n3iyCzlY5oDOrCEqvo6nO51PvknlySPCMasQZ0JfIEM'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: eb2bfbe8-b0f3-4cc3-ae8d-af79179585eb
    internal-label: Success metrics
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '415'
ht-degree: 6%
---
# Application d’une audience de rapport à une mesure de succès {#apply-reporting-audience}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment appliquer une audience de rapport à une mesure de succès, de sorte que les rapports affichent les données de cette audience à partir du point choisi de l’activité.

>[!ENDSHADEBOX]

Pour toutes les activités, la liste déroulante **[!UICONTROL Appliqué à]** applique une audience à une mesure de succès, de sorte que les numéros de rapport puissent être affichés une fois la mesure atteinte et pour les actions suivantes. Par exemple, une activité cible tous les visiteurs et visiteuses qui accèdent à la page d’accueil et à la page de conversion. Pour analyser en profondeur les visiteurs qui ont ajouté plus de 50 $ au panier avant la conversion, appliquez l’audience à la mesure de succès atteinte à ce stade.

![image success_metric](assets/success_metric.png)

## Choisir l’endroit où l’audience s’applique {#applied-at}

La liste déroulante **[!UICONTROL Appliqué à]** fournit potentiellement trois catégories. Chaque catégorie correspond à une mbox que le visiteur doit avoir atteinte.

| Catégorie | Le visiteur doit avoir atteint . |
| --- | --- |
| Tout visiteur ou visiteuse de l’activité | mbox sur la page d’entrée de l’activité |
| Seuls les visiteurs qui atteignent une certaine étape de l’activité | Une mbox qui définit un point au milieu de l’activité |
| Uniquement les visiteurs qui atteignent la conversion | La mbox de conversion à la fin de l’activité |

>[!NOTE]
>
>[Les mesures de succès](/help/main/c-activities/r-success-metrics/success-metrics.md#overview) ne sont disponibles que si elles sont configurées pour l’activité. Si aucune mesure de succès n’est définie, la liste déroulante affiche uniquement deux options : **[!UICONTROL Entrée de campagne]** et **[!UICONTROL Conversion]**.

## Filtrage des données par l’audience {#how-it-filters}

Les mesures sont prises en compte dans leur ordre dans la définition d’activité, l’**[!UICONTROL Objectif de Principal]** étant le dernier. Seules les mesures de succès commençant par celle à laquelle l’audience est appliquée affichent les données de rapports segmentées par l’audience. Les mesures de succès qui le précèdent ne sont pas segmentées par l’audience et affichent toutes les données du visiteur.

Prenons l’exemple d’une activité qui a la mesure de succès 1, la mesure de succès 2, la mesure de succès 3 et l’objectif du Principal. L’Audience1 de création de rapports est définie sur « Entrée » et l’Audience2 de création de rapports est définie sur la Mesure de succès 2. Les audiences filtrent les données de rapport comme suit :

|  | Visiteurs | Mesure De Succès 1 | Mesure de succès 2 | Mesure De Succès 3 | Objectif du Principal |
|---|---|---|---|---|---|
| Audience1 | Appliqué | Appliqué | Appliqué | Appliqué | Appliqué |
| Audience2 | Non appliqué | Non appliqué | Appliqué | Appliqué | Appliqué |

## Afficher la segmentation dans les rapports {#view-segmentation}

Pour afficher la segmentation dans les rapports, sélectionnez l’audience souhaitée dans la liste déroulante **[!UICONTROL Audience]** du rapport de l’activité.

![image reporting_audience_dropdown](assets/reporting_audience_dropdown.png)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-apply-reporting-audience-success-metric.md}}
