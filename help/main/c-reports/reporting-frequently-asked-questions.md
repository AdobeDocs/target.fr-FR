---
keywords: résolution de problèmes;incohérences entre les mesures;FAQ;rapports;nouveau visiteur;nouveaux visiteurs;visiteur récurrent;visiteurs récurrents;visite récurrente;nouvelle visite
description: Explorez une liste de questions fréquentes sur les rapports Adobe [!DNL Target].
title: Où puis-je trouver des réponses aux questions sur le reporting [!DNL Target] ?
feature: Reports
role: User
level: Intermediate
exl-id: 1a345a67-5050-4bd3-858d-99731d2c1dd3
TQID: 'https://experienceleague.adobe.com/Gy7-jh5QTTwq8xAkwkQKSkZ0rCnEef92NfnjeAQxnDM'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1382'
ht-degree: 9%
---
# FAQ sur la création de rapports {#reporting-faq}

>[!BEGINSHADEBOX]

**Sur cette page :** Trouvez des réponses aux questions fréquentes sur la façon dont [!DNL Adobe Target] compte les visiteurs et les visites, et sur les données affichées dans les rapports.

>[!ENDSHADEBOX]

Cette page répond aux questions fréquentes sur les rapports dans [!DNL Adobe Target]. La première section explique comment les mesures Nouveaux visiteurs et Visiteurs récurrents sont comptabilisées. Les questions qui suivent portent sur les données de rapport manquantes, inférieures ou inégales.

## Comment sont comptabilisés les nouveaux visiteurs et les visiteurs récurrents {#methodology}

La première visite d’un nouveau visiteur dure aussi longtemps que celui-ci est actif sur le site. Si le visiteur est inactif pendant 30 minutes ou plus, la session est réinitialisée. Après la réinitialisation, le visiteur devient un visiteur récurrent lors de la visite suivante ou lorsqu’il redevient actif après 30 minutes d’inactivité.

Si un visiteur se déplace sur le site toutes les 29 minutes pendant une journée entière, il est comptabilisé comme un nouveau visiteur pendant toute la journée. La session n’est jamais réinitialisée, car le visiteur ne dépasse jamais le seuil des 30 minutes.

Les sections suivantes expliquent plus en détail comment les nouveaux visiteurs et les visiteurs récurrents sont comptabilisés, avec des exemples qui expliquent pourquoi la somme de ces deux segments ne s’additionne pas toujours au nombre total de visiteurs.

### Nouveaux visiteurs

Le segment des nouveaux visiteurs comprend un visiteur si l’une des conditions suivantes est remplie :

* C’est la première fois que le visiteur visite le site.
* C’est la première fois que le visiteur visite le site depuis l’effacement des cookies.
* C’est la première fois que le visiteur visite le site depuis l’expiration de la [durée de vie du profil du visiteur](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md).

### Visiteurs récurrents

Un visiteur est inclus dans le segment Visiteurs récurrents si le visiteur a déjà consulté le site, l’a quitté pendant au moins 30 minutes et y est revenu avec les mêmes cookies. Tant que le visiteur revient pendant la durée de vie du profil, il est considéré comme un visiteur récurrent.

Supposons, par exemple, que la durée de vie de votre profil soit définie sur 14 jours (valeur par défaut). Un visiteur est inclus dans le segment Visiteurs récurrents si les conditions suivantes sont remplies :

* Le visiteur visite le site pour la première fois et est enregistré en tant que Nouveau visiteur.
* Le visiteur quitte le site, mais y revient six jours plus tard.

La durée de vie du profil est définie sur 14 jours. Ce visiteur est donc inclus dans le segment Visiteurs récurrents. Si le visiteur a supprimé des cookies au cours de cette période de six jours, il est inclus dans le segment Nouveaux visiteurs .

### Exemples d’écarts entre les nombres de mesures

**Exemple 1** : si ces deux segments sont appliqués à une activité, le segment Nouveaux visiteurs et le segment Visiteurs récurrents ne s’additionnent pas toujours au nombre total de visiteurs. Prenons l’exemple suivant, en fonction des conditions décrites ci-dessus pour les nouveaux visiteurs et les visiteurs récurrents :

* Un visiteur visite le site pour la première fois et est comptabilisé comme un nouveau visiteur.
* Le visiteur revient sur le site une fois que les conditions sont remplies pour les visiteurs récurrents et est comptabilisé comme un visiteur récurrent.

Ce visiteur est comptabilisé comme un seul visiteur dans le nombre total de visiteurs de l’activité, même si le visiteur est comptabilisé à la fois dans les segments Nouveaux visiteurs et Visiteurs récurrents .

**Exemple 2** : les écarts entre le nombre de nouveaux visiteurs et de visiteurs récurrents dépendent également de la manière dont vous configurez les [mesures de succès](/help/main/c-activities/r-success-metrics/success-metrics.md) de l’activité. Par exemple :

Plusieurs nouveaux visiteurs visitent votre site et se qualifient pour une activité. Ces nouveaux visiteurs sont comptabilisés dans le segment Nouveaux visiteurs et tous enregistrent également une visite dans cette activité.

Certains visiteurs atteignent la mesure de conversion, qui a été configurée comme **[!UICONTROL Incrémenter le décompte et maintenir l’utilisateur dans l’activité]**. Si certains de ces visiteurs atteignent plusieurs fois la mesure de conversion, celle-ci n’augmente pas. Avec cette configuration, cependant, certains visiteurs peuvent atteindre la mesure de conversion, puis revenir à la page d’accueil, qui les qualifie à nouveau pour l’activité et enregistre une nouvelle visite.

## Plus de questions

+++ Les rapports de ciblage d’expérience (XT) contiennent des mesures pour les expériences de contrôle

Les activités de ciblage d’expérience doivent toujours comporter une expérience de contrôle. Si vous utilisez une activité XT de manière similaire à une activité de **[!UICONTROL Test A/B]**, ce qui correspond à un scénario assez courant, les données d’expérience de contrôle sont utiles. Vous pouvez ignorer les données d’expérience de contrôle si elles ne sont pas utiles dans vos rapports.

+++

+++ Le nombre de visites est inférieur dans Target par rapport aux autres solutions Adobe Experience Cloud

Les nombres de mesures signalés par [!DNL Target], par exemple les visites, sont toujours inférieurs aux nombres signalés dans d’autres solutions [!DNL Experience Cloud], pour les raisons suivantes :

* [!DNL Target] comptabilise uniquement les visites des visiteurs qui remplissent les critères de l’activité. Les autres solutions comptabilisent les visites des visiteurs qui affichent la page, indépendamment de l’activité qui les a amenés à la page.
* Différentes activités peuvent être en concurrence pour le même emplacement (s’excluant mutuellement). Les visiteurs voient donc des contenus différents sur une même page web, ce qui affecte les chiffres de mesure signalés par [!DNL Target].

+++

+++ Aucune donnée n’est disponible pour le rapport d’une activité

Si le contenu d’une activité a été correctement diffusé aux visiteurs mais que son rapport ne contient aucune donnée, le message d’erreur suivant risque de s’afficher : « Aucune donnée n’est disponible pour les paramètres de rapport sélectionnés ».

Les données peuvent être absentes du rapport d&#39;une activité pour les raisons suivantes :

| Cause | Éléments à vérifier |
|--- |--- |
| L’environnement correct n’est pas sélectionné dans les paramètres du rapport | Assurez-vous que l’environnement correct ([groupe d’hôtes](/help/main/administrating-target/hosts.md)) est sélectionné dans les paramètres du rapport. Les données des rapports peuvent ne pas être disponibles si un environnement de développement est sélectionné. Pour plus d’informations sur les environnements, voir [Hôtes](/help/main/administrating-target/hosts.md#hosts). |
| Aucun trafic n’est alloué à l’expérience de contrôle | Veillez à utiliser une expérience avec le trafic comme expérience de contrôle. Pour plus d’informations sur la mise à jour d’une activité **[!UICONTROL Automated Personalization]** (AP) et la modification de l’expérience de contrôle en une expérience qui reçoit du trafic, voir [Sélectionner l’expérience de contrôle](/help/main/c-activities/t-automated-personalization/experience-as-control.md). |

Pour corriger l’une des causes dans les paramètres du rapport :

1. Cliquez sur **[!UICONTROL Activités]**, sélectionnez l’activité souhaitée dans la liste, puis cliquez sur l’onglet **[!UICONTROL Rapports]**.
1. Cliquez sur l’icône d’engrenage pour configurer les paramètres du rapport.

   ![Boîte de dialogue Paramètres A/B](/help/main/c-reports/c-report-settings/assets/ab_settings_dialog.png)

1. Mettez à jour le paramètre qui s’applique :

   * Dans la liste déroulante **[!UICONTROL Contrôle]**, sélectionnez une expérience qui reçoit du trafic.
   * Dans la liste déroulante **[!UICONTROL Environnement]**, sélectionnez **[!UICONTROL Production]**.

1. Cliquez sur **[!UICONTROL Enregistrer]**.

+++

+++ La répartition du trafic entre les expériences est inégale dans une activité A/B ou MVT

Par exemple, la répartition du trafic est définie sur 50/50 ou 25/25/25/25, mais la répartition entre les expériences dans les rapports est très différente. Il existe plusieurs raisons explicables aux nombres inégaux de visiteurs dans les rapports [!DNL Target] :

* Lorsqu’une activité [!DNL Target] est lancée pour la première fois, la distribution du trafic peut être inégale en raison de l’architecture de nœud Edge que [!DNL Target] utilise pour optimiser la diffusion de l’expérience. La bonne pratique consiste à laisser à l’activité le temps de collecter davantage de données, ce qui permet de normaliser la distribution. Pour plus d’informations sur l’architecture [!DNL Adobe Target] et les nœuds Edge, consultez [Fonctionnement d’Adobe Target](/help/main/c-intro/how-target-works.md).
* [!DNL Target] est un système basé sur les visiteurs et la distribution du trafic pour un test A/B ou MVT est attribuée au niveau des visiteurs. Si vous êtes dans [!DNL Target] ou [!DNL Analytics] et que vous utilisez la mesure **[!UICONTROL Visites]**, la répartition du trafic peut donc sembler inégale, car certains visiteurs peuvent avoir plusieurs visites. La mesure Visiteurs est la mesure de normalisation standard lorsque vous évaluez les performances d’une activité.
* La bonne pratique pour les tests A/B et MVT consiste à uniformiser les divisions de trafic. La modification de la répartition du trafic entre les expériences au cours d’un test (par exemple, de 90/10 à 50/50) peut entraîner des inégalités entre les expériences. L’expérience avec un trafic plus faible pourrait ne jamais « rattraper » le retard.

Si vous suivez ces bonnes pratiques et que la répartition du trafic ne se normalise pas au fil du temps, vérifiez les points suivants :

* Utilisez-vous la dernière bibliothèque at.js ? Pour plus d’informations sur la version actuelle et les notes de mise à jour associées, voir [Détails sur la version at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=fr){target=_blank}.
* S’agit-il d’un test de redirection ? Une synchronisation incorrecte des balises qui se déclenchent sur la page peut entraîner des divisions de trafic inégales, en particulier lorsque [!DNL Analytics] est la source de données d’une activité [!DNL Target]. Pour plus d’informations afin de corriger la répartition inégale du trafic sur une activité de redirection avec Analytics for Target (A4T), consultez la [FAQ sur les offres de redirection - A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md).

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-reporting-frequently-asked-questions.md}}
