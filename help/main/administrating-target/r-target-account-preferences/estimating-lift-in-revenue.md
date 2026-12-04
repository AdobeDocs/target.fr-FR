---
keywords: effet élévateur dans les recettes;recettes;estimation de l’effet élévateur dans les recettes;calculer l’effet élévateur;valeur estimée
description: Estimez l’effet élévateur qui pourrait être obtenu si chaque visiteur voit l’expérience gagnante, si les tendances se poursuivent comme elles l’ont été pendant le test.
title: Estimation de l’effet élévateur dans les recettes
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: a3c5e20e-f5d5-4b6f-b169-59d5916584ab
TQID: 'https://experienceleague.adobe.com/eWWLgz5vRvlFKz5k52nASWHGRx4uzbxbPqcWD8sSzBE'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '510'
ht-degree: 11%
---
# Estimation de l’effet élévateur dans les recettes {#estimating-lift}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment [!DNL Target] estime l’effet élévateur sur les recettes si tous les visiteurs voient l’expérience gagnante et lorsque l’estimation n’est pas affichée.

>[!ENDSHADEBOX]

>[!NOTE]
>
>L’effet élévateur estimé n’est pas disponible pour les activités de **[!UICONTROL Ciblage d’expérience]** (XT) pour le moment.

[!DNL Adobe Target] peut estimer l’effet élévateur sur les recettes qui serait obtenu si tous les visiteurs voyaient l’expérience gagnante et si les tendances se maintenaient comme ils l’ont fait pendant le test. L’estimation est basée sur l’effet élévateur obtenu par l’expérience gagnante et sur le nombre total de visiteurs sur la durée de vie de l’activité.

>[!IMPORTANT]
>
>La croissance estimée n’est qu’une estimation. Son exactitude dépend de plusieurs facteurs, notamment des projections de chiffres si la tendance actuelle se poursuit. Les valeurs sont basées sur les performances passées et ne doivent pas être utilisées à des fins d’orientation financière. Les résultats à venir peuvent varier.

La fonctionnalité d’effet élévateur estimé est désactivée par défaut. Seuls [!DNL Experience Cloud] utilisateurs administrateurs peuvent l’activer ou le désactiver dans les préférences du compte. Pour plus d&#39;informations, voir [Configurer les rapports](/help/main/administrating-target/reporting.md). Lorsque la fonction est désactivée, les champs correspondants n’apparaissent pas dans l’interface. La désactivation de cette option n’entraîne pas de perte de données, y compris les données utilisées pour les estimations, car ces données sont collectées, que la fonctionnalité soit activée ou non.

## Méthode de calcul de l’estimation

L’effet élévateur estimé du chiffre d’affaires est basé sur le chiffre d’affaires par visite (RPV) de la mesure **[!UICONTROL Objectif de Principal]**, à l’aide de la formule suivante :

`(<winning experience RPV> - <control experience RPV>) * <total number of visitors in the activity>`

Le résultat est condensé et arrondi à une décimale au maximum lorsque la forme condensée ne comporte qu’un chiffre avant la décimale. Par exemple : 1,6 million de dollars, 60 000 $, 900 $, 8,5 000 $, 205 000 $.

Prenons les exemples suivants :

* L’expérience gagnante affiche une augmentation de 0,59 $ et l’expérience de contrôle affiche une augmentation de 0,15 $, soit une différence de 0,44 $ par visiteur. Avec 75 000 visiteurs, l’augmentation des recettes est de 33 000 $ si tous les visiteurs voient l’expérience gagnante et les tendances actuelles se poursuivent.
* L’expérience gagnante affiche une augmentation de 0,17 $ par rapport à l’expérience de contrôle, et le test a attiré 192 000 visiteurs. L&#39;augmentation prévue des revenus est de 32 640 $ si les tendances actuelles se maintiennent.

Le chiffre d’affaires estimé si 100 % des visiteurs consultent l’expérience gagnante s’affiche en haut des rapports [!DNL Target].

## Valeur estimée d’un objectif

Lors de la configuration des objectifs d’une activité, le champ **[!UICONTROL Valeur estimée]** fournit une valeur monétaire pour l’objectif. Cette valeur permet à [!DNL Target] de calculer l’effet élévateur estimé dans le chiffre d’affaires. Le champ est facultatif, mais le chiffre d’affaires incrémentiel d’une mesure sans chiffre d’affaires ne peut pas être calculé sans celui-ci. Le type de données est devise et le champ s’affiche progressivement une fois que l’utilisateur ou l’utilisatrice a indiqué l’action entreprise pour atteindre l’objectif.

L’effet élévateur estimé dans le champ de revenus indique « — » dans les circonstances suivantes :

* Il n&#39;y a pas eu assez de visiteurs pour calculer une estimation raisonnable.
* Aucune valeur estimée n’a été fournie pour la mesure sur la page de configuration des mesures.
* L’expérience la plus performante est le contrôle.

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-r-target-account-preferences-estimating-lift-in-revenue.md}}
