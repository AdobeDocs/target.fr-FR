---
keywords: faq;questions fréquentes;analytics pour target;a4T;configuration des activités
description: Trouvez des réponses aux questions sur la configuration des activités lors de l’utilisation d’Analytics for [!DNL Target] (A4T). A4T vous permet d’utiliser les rapports Analytics pour les activités [!DNL Target].
title: Où puis-je trouver des questions fréquentes sur les paramètres d’activité avec A4T ?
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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '646'
ht-degree: 13%
---
# FAQ sur le paramétrage des activités - A4T

Cette rubrique contient les réponses aux questions fréquentes sur la configuration des activités et l’utilisation de [!DNL Analytics] comme source de création de rapports pour [!DNL Target] (A4T).

## Quels types d’activités sont pris en charge [!DNL Analytics] comme source de création de rapports (A4T) ? {#section_5E4F58CD25A5424E869E6FE0803968EF}

+++Réponse
Pour obtenir une liste complète, consultez les « Types d’activité pris en charge » dans [Adobe Analytics en tant que source de création de rapports pour Adobe Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md#concept_7540C8C04259434AB6EE33B09F47A1DE).

+++

## Puis-je utiliser le même nom d’activité pour deux activités à partir d’espaces de travail distincts lors de l’utilisation des rapports A4T ?

+++Réponse

N’utilisez pas le même nom d’activité pour deux activités provenant d’[espaces de travail](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) distincts qui utilisent les rapports A4T.

Bien que cela soit pris en charge lorsque vous utilisez [!DNL Target] comme source de création de rapports, l’utilisation du même nom d’activité pour deux activités n’est pas prise en charge lorsque vous utilisez [!UICONTROL Analytics for Target] comme source de création de rapports.

+++

## Lors de la configuration de mes mesures d’objectif, pourquoi ne puis-je pas accéder aux paramètres avancés ?

+++Réponse
Pour les activités utilisant [!DNL Analytics] comme source de création de rapports (A4T), la mesure d’objectif utilise les paramètres « [!UICONTROL Incrémenter le décompte et conserver l’utilisateur dans l’activité] » et « [!UICONTROL À chaque impression] ». Ces paramètres ne sont *pas* configurables.

Pour plus d’informations, voir « Lors de la configuration de mes mesures d’objectif, pourquoi ne puis-je pas accéder aux options des Paramètres avancés ? » dans la FAQ sur les [définitions de mesures - A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md).

+++

## Je viens de créer une activité. Pourquoi est-ce que je ne vois aucune donnée qui entre ? {#section_9F8092BE4225442896F926540292F221}


+++Réponse
Lorsqu’une activité est créée, [!DNL Target] envoie un fichier de classification à [!DNL Analytics]. Bien que [!DNL Analytics] capture et traite les données, il ne les affiche pas dans les rapports tant que le fichier de classification n’a pas été mis à jour. Ce processus peut prendre entre 24 et 72 heures. Si, au bout de 72 heures, vous ne voyez pas vos données, [contactez le service clientèle](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C). Si vous savez que vous lancez une activité, vous pouvez également créer l’activité quelques jours à l’avance et envoyer les classifications lorsque l’activité est enregistrée. De cette manière, les données apparaissent dans les rapports dès le lancement. Veuillez noter que le traitement des données dans [!DNL Analytics] prend entre 45 et 90 minutes.

+++

## Pourquoi ne puis-je pas sélectionner Analytics comme source de création de rapports lorsque je crée une activité ? {#section_9F4F69C3085F4C2480AF439127EB27CD}

+++Réponse
Vous pouvez modifier vos [!UICONTROL paramètres de création de rapports] dans [!UICONTROL Administration].

1. Dans [!DNL Target], cliquez sur **[!UICONTROL Administration]**.
1. Dans la liste déroulante **[!UICONTROL Solution Experience Cloud utilisée pour la création de rapports]**, cliquez sur **[!UICONTROL Sélection par activité]**.

![sélectionner une image par activité](assets/select-per-activity.png)

La liste déroulante **[!UICONTROL Source des rapports]** est activée dans l’écran **[!UICONTROL Objectif et paramètres]** afin de créer et modifier des activités.

Pour toujours utiliser [!DNL Analytics] comme source de création de rapports, sélectionnez **[!UICONTROL Adobe Analytics]** dans la liste déroulante de [!UICONTROL Administration].

+++

## Un visiteur peut-il basculer entre les expériences ciblées et contrôlées au cours de différentes visites dans une activité de ciblage automatique qui utilise A4T ?

+++Réponse
Ce qui suit est vrai en supposant que l’identifiant visiteur ne change pas pour un visiteur entre les visites.

Si le pourcentage d’affectation du trafic est ajusté en milieu d’activité, il est possible qu’un visiteur puisse passer d’une expérience ciblée à une expérience de contrôle.

Si les pourcentages ne sont pas ajustés en milieu d’activité, un visiteur qui voit initialement le contrôle est toujours envoyé au contrôle. Un visiteur qui est envoyé à des expériences ciblées est toujours envoyé à des expériences ciblées.

* Après s’être trouvé dans le « compartiment » de trafic ciblé, le visiteur peut être envoyé à une expérience différente d’une visite à l’autre si les modèles de machine learning déterminent qu’une expérience différente est pertinente pour la nouvelle visite.
* Après avoir été affecté au « compartiment » de contrôle du trafic, un visiteur verra toujours la même expérience, car l’affectation de l’expérience est basée sur un hachage pseudo-aléatoire déterministe de l’identifiant visiteur du visiteur.

+++

## Puis-je utiliser une mesure [!DNL Analytics] binomiale avec un segment appliqué comme objectif d’optimisation dans une activité [!UICONTROL Affectation automatique] ? {#binomial}

+++Réponse
Vous ne pouvez pas utiliser une mesure [!DNL Analytics] avec un segment appliqué comme objectif d’optimisation dans une activité [!UICONTROL Affectation automatique]. Pour pallier ce problème, vous pouvez définir un événement personnalisé qui atteint le même objectif et l’utiliser comme mesure d’objectif d’optimisation.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-activity-setup.md}}
