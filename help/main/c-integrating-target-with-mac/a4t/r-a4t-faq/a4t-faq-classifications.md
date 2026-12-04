---
keywords: questions fréquentes;analytics for target;a4T;classifications;classification;importateur de classifications;post-tnt-action;codes d’événement
description: Trouvez des réponses aux questions sur les classifications et l’utilisation d’[!UICONTROL Analytics for Target] (A4T).
title: FAQ sur les classifications – A4T
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 875f6c1c-1bda-40a9-96f2-d58c00d91d20
TQID: 'https://experienceleague.adobe.com/-BIklVbPaO9QGmnjN0eQdbLFXGA7c2sR-3s6OUli8BM'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '343'
ht-degree: 7%
---
# FAQ sur les classifications – A4T {#a4t-faq-classifications}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment faire correspondre la valeur `post_tnt_action` à un nom d’activité en utilisant les classifications de [!DNL Analytics] pour [!DNL Target] (A4T).

>[!ENDSHADEBOX]

Une fois que l’**[!UICONTROL importateur de classifications]** a été utilisé pour télécharger des classifications, la valeur `post_tnt_action` peut être mise en correspondance avec un nom d’activité. Cette page explique comment et décrit le format de la chaîne TNT.

## Télécharger les classifications

Les classifications pour la chaîne A4T/TNT peuvent être téléchargées à partir des outils d’administration [Importateur de classifications](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/c-working-with-saint.html?lang=fr). La variable est appelée « TNT » dans la liste d’exportation. Les données téléchargées incluent les noms conviviaux des activités, des expériences, etc.

Ce fichier de recherche est utile pour les clients qui reçoivent le flux de données de parcours de navigation de [!DNL Adobe]. Le fichier fournit des noms conviviaux pour les colonnes `post_tnt` et `post_tnt_action`.

## Format de chaîne TNT {#tnt-string-format}

Le format de la chaîne TNT dépend du type d&#39;activité.

| Type d’activité | Format |
|---|---|
| **[!UICONTROL Test A/B standard]** et **[!UICONTROL Ciblage d’expérience]** (XT) | `activityID:experienceID:targettype\|event` |
| **[!UICONTROL Affectation automatique]** et **[!UICONTROL Ciblage automatique]** | `activityId:experienceId:targettype:algorithmId\|event` |

Les valeurs `targettype` et `algorithmId` sont des identifiants internes utilisés par les activités **[!UICONTROL Affectation automatique]** et **[!UICONTROL Ciblage automatique]**.

La valeur `event` est l&#39;une des suivantes :

| Evénement | Signification |
|---|---|
| 0 | Une entrée expérience. |
| 1 | Une visite d’expérience. |
| 2 | Une impression d’activité. |
| 3-32766 | Un identifiant de mesure de succès [!DNL Analytics]. |
| 32767 | Une conversion d’activité. |
| -1 ou 65535 | L’utilisateur est supprimé de l’activité ou de l’expérience. Cette situation se produit souvent lorsque le visiteur effectue une conversion. Le visiteur est libéré de l’expérience et peut désormais se qualifier pour toute autre expérience. |

## Importer le fichier de classification

Le fichier de classification peut être importé fréquemment à partir de l’interface utilisateur à l’aide d’une [importation de navigateur](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/browser-import.html?lang=fr) ou d’une [importation FTP](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/import-file.html?lang=fr). Il est également possible de faire appel aux services d’ingénierie pour obtenir le fichier sous forme de table de recherche avec un flux de données de parcours de navigation.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-classifications.md}}
