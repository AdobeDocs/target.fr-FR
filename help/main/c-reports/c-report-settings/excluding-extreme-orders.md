---
keywords: Target;rapports;paramètres de rapport;commandes extrêmes;valeurs extrêmes
description: Découvrez comment exclure des valeurs extrêmes de l’impact sur les rapports dans Adobe [!DNL Target] afin que quelques commandes inhabituelles n’affectent pas les résultats de votre activité.
title: Comment exclure des valeurs extrêmes dans les rapports ?
feature: Reports
role: User
level: Intermediate
exl-id: fd2d0c18-62c0-41e0-800c-b2ae123f0e74
TQID: 'https://experienceleague.adobe.com/yQtG4u-sLVJ66PezWW9ZgmY8ZuK177m-hLdQq-zlmfI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '376'
ht-degree: 3%
---
# Exclusion des valeurs extrêmes {#exclude-extreme-values}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment les valeurs d&#39;ordre extrêmes sont marquées dans [!DNL Adobe Target] rapports et comment les exclure de vos données de rapport.

>[!ENDSHADEBOX]

L&#39;exclusion des valeurs extrêmes empêche quelques commandes inhabituelles d&#39;affecter les résultats d&#39;une activité dans les rapports [!DNL Adobe Target]. Un exemple de commande inhabituelle est un entraîneur qui achète des uniformes pour toute une équipe, par opposition aux acheteurs individuels qui achètent des uniformes individuels.

>[!NOTE]
>
>L’indicateur **[!UICONTROL Exclure les valeurs extrêmes]** est disponible uniquement pour les activités avec les types de mesures **[!UICONTROL Chiffre d’affaires]** et **[!UICONTROL Engagement]**.

## Marquage des valeurs extrêmes

[!DNL Target] marque automatiquement les valeurs extrêmes, selon les règles suivantes. Vous pouvez basculer entre l’affichage et l’exclusion des valeurs marquées dans vos rapports.

* Les valeurs extrêmes d’une activité sont exclues une fois que l’activité a été exécutée pendant une heure ou qu’elle a reçu 15 commandes, selon la première échéance.
* Une valeur est extrême lorsqu’elle est supérieure ou inférieure de plus de 3 écarts types à la valeur d’ordre moyenne. Le calcul utilise le dernier mois de données, jusqu’à l’heure à laquelle il est effectué.
* La valeur de commande d’une commande avec indicateur est remplacée par la valeur de commande moyenne de l’expérience du dernier mois, à l’exclusion des extrêmes. La commande est également marquée comme extrême dans le rapport **[!UICONTROL Détails de la commande]** et dans le téléchargement CSV pour les résultats quotidiens.

## Quand utiliser le filtre

Le filtre est particulièrement utile avec RPV. Le RPV combine le taux de conversion et la valeur moyenne de l’ordre, ce qui expose souvent la volatilité des deux mesures. Si vous utilisez RPV et que les ordres ne semblent pas être distribués normalement, l&#39;application du filtre d&#39;ordre extrême peut produire des résultats plus normaux.

## Exclure les valeurs extrêmes de vos rapports

Activez le bouton (bascule) **[!UICONTROL Exclure les valeurs extrêmes]** dans les paramètres de rapport de l’activité.

1. Ouvrez une activité avec le type de mesure **[!UICONTROL Chiffre d’affaires]** ou **[!UICONTROL Engagement]** et cliquez sur l’onglet **[!UICONTROL Rapports]**.
1. Cliquez sur l’icône **[!UICONTROL Paramètres des rapports]** ( ![Icône Paramètres des rapports](/help/main/assets/icons/Setting.svg) ) pour ouvrir la boîte de dialogue **[!UICONTROL Paramètres]**.

   Boîte de dialogue des paramètres ![avec le bouton (bascule) Exclure les valeurs extrêmes](/help/main/c-reports/c-report-settings/assets/exclude_extreme_values.png)

1. Définissez le bouton (bascule) **[!UICONTROL Exclure les valeurs extrêmes]** sur Activé ou Désactivé, selon vos besoins.
1. Cliquez sur **[!UICONTROL Enregistrer]**.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-excluding-extreme-orders.md}}
