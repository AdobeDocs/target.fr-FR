---
keywords: faq;questions fréquentes;analytics pour target;a4T;configuration des activités
description: Trouvez des réponses aux questions sur la configuration des activités lors de l’utilisation d’Analytics for [!DNL Target] (A4T). A4T active la création de rapports Analytics pour les activités [!DNL Target].
title: FAQ sur le paramétrage des activités - A4T
feature: Analytics for Target (A4T)
role: User, Admin
level: Intermediate
exl-id: 8a8cdbb9-89f6-4e4a-a53e-8f33adab4d61
TQID: 'https://experienceleague.adobe.com/y4pSMxqYoXPMyrkG7ZW9XuJP-R2iVaH2OqhcXn02Vs8'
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '641'
ht-degree: 9%
---
# FAQ sur le paramétrage des activités - A4T {#a4t-faq-activity-setup}

>[!BEGINSHADEBOX]

**Sur cette page :** découvrez les réponses aux questions fréquentes sur la configuration des activités, la source de création de rapports et les mesures d’objectif lorsque [!DNL Analytics] est utilisé comme source de création de rapports pour [!DNL Target] (A4T).

>[!ENDSHADEBOX]

Cette page répond aux questions fréquentes sur la configuration des activités et sur l’utilisation de [!DNL Adobe Analytics] comme source de création de rapports pour [!DNL Adobe Target] (A4T).

## Types d’activités, noms et objectifs

+++ Types d’activités qui prennent en charge Analytics comme source de création de rapports (A4T)

Pour obtenir une liste complète, consultez les « Types d’activité pris en charge » dans [Adobe Analytics en tant que source de création de rapports pour Adobe Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md#get-started-a4t).

+++

+++ Même nom d’activité pour deux activités à partir d’espaces de travail distincts

N’utilisez pas le même nom d’activité pour deux activités provenant d’[espaces de travail](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) distincts qui utilisent les rapports A4T.

Bien que cela soit pris en charge lorsque [!DNL Target] est la source de création de rapports, l’utilisation du même nom d’activité pour deux activités n’est pas prise en charge lorsque **[!UICONTROL Analytics for Target]** est la source de création de rapports.

+++

+++ Paramètres avancés non accessibles pour les mesures d’objectif

Pour les activités qui utilisent [!DNL Analytics] comme source de création de rapports (A4T), la mesure d’objectif utilise les paramètres **[!UICONTROL Incrémenter le nombre et conserver l’utilisateur dans l’activité]** et **[!UICONTROL À chaque impression]**. Ces paramètres ne sont *pas* configurables.

Pour plus d’informations, voir « Paramètres avancés non accessibles pour les mesures d’objectif » dans la [FAQ sur les définitions de mesures - A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md).

+++

## Source de création de rapports et données

+++ Analytics ne peut pas être sélectionné comme source de création de rapports lorsqu’une activité est créée

Les options **[!UICONTROL Paramètres de création de rapports]** peuvent être modifiées dans **[!UICONTROL Administration]**.

1. Dans [!DNL Target], cliquez sur **[!UICONTROL Administration]**.

1. Dans la liste déroulante **[!UICONTROL Solution Experience Cloud utilisée pour la création de rapports]**, cliquez sur **[!UICONTROL Sélection par activité]**.

   ![sélectionner une image par activité](assets/select-per-activity.png)

La liste déroulante **[!UICONTROL Reporting Source]** est alors activée dans l’écran **[!UICONTROL Objectif et paramètres]** pour créer et modifier des activités.

Pour toujours utiliser [!DNL Analytics] comme source de création de rapports, sélectionnez **[!UICONTROL Adobe Analytics]** dans la liste déroulante de **[!UICONTROL Administration]**.

+++

+++ Aucune donnée entrant pour une activité qui vient d’être créée

Lorsqu’une activité est créée, [!DNL Target] envoie un fichier de classification à [!DNL Analytics]. Bien que [!DNL Analytics] capture et traite les données, il ne les affiche pas dans les rapports tant que le fichier de classification n’a pas été mis à jour. Ce processus peut prendre entre 24 et 72 heures. Si les données n’apparaissent toujours pas après 72 heures, [contactez l’Assistance clientèle](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

Lorsque la date de lancement d’une activité est connue, l’activité peut être créée quelques jours à l’avance et les classifications sont envoyées lorsque l’activité est enregistrée. De cette manière, les données apparaissent dans les rapports dès le lancement. Notez que le traitement des données dans [!DNL Analytics] prend entre 45 et 90 minutes.

+++

## Ciblage automatique et affectation automatique

+++ Visiteurs et visiteuses basculant entre les expériences ciblées et de contrôle dans une activité de ciblage automatique qui utilise A4T

Ce qui suit est vrai en supposant que l’identifiant visiteur ne change pas pour un visiteur entre les visites.

Si le pourcentage d’affectation du trafic est ajusté en milieu d’activité, il est possible qu’un visiteur passe d’une expérience ciblée à une expérience de contrôle.

Si les pourcentages ne sont pas ajustés en milieu d’activité, un visiteur qui voit initialement le contrôle est toujours envoyé au contrôle. Un visiteur qui est envoyé à des expériences ciblées est toujours envoyé à des expériences ciblées.

* Après s’être trouvé dans le « compartiment » de trafic ciblé, le visiteur peut être envoyé à une expérience différente d’une visite à l’autre si les modèles de machine learning déterminent qu’une expérience différente est pertinente pour la nouvelle visite.
* Après avoir été affectée au « compartiment » de contrôle du trafic, un visiteur voit toujours la même expérience, car l’affectation de l’expérience est basée sur un hachage pseudo-aléatoire déterministe de l’identifiant visiteur du visiteur.

+++

+++ Mesure Analytics binomiale avec un segment comme objectif d’optimisation dans une activité Affectation automatique

Une mesure [!DNL Analytics] avec un segment appliqué ne peut pas être utilisée comme objectif d’optimisation dans une activité **[!UICONTROL Affectation automatique]**. Pour pallier ce problème, définissez un événement personnalisé qui atteint le même objectif et utilisez-le comme mesure d’objectif d’optimisation.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-activity-setup.md}}
