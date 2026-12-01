---
keywords: serveur de suivi analytics;A4T;débogueur Adobe Experience Cloud;débogueur Adobe Experience Platform;source de création de rapports;outils de développement
description: Découvrez comment spécifier un serveur de suivi Analytics pour les activités qui utilisent Analytics pour [!DNL Target] (A4T) avec une ancienne version d’at.js.
title: Utilisation d’un serveur de suivi Analytics
feature: Analytics for Target (A4T)
role: User, Developer
level: Intermediate
exl-id: 8066d6a6-661e-428b-9d5c-18537a80fb43
TQID: 'https://experienceleague.adobe.com/mJM5kZPQfnWodzwQ3qDKxu1e1Oq2Y53fA2LpSB4SVSc'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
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
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '550'
ht-degree: 8%
---
# Utiliser un serveur de tracking [!DNL Analytics] {#analytics-tracking-server}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez quand un serveur de suivi [!DNL Analytics] doit être spécifié pour les activités A4T, comment l’identifier et où le saisir.

>[!ENDSHADEBOX]

Les activités qui utilisent [!DNL Adobe Analytics] pour [!DNL Adobe Target] (A4T) avec une ancienne version d’at.js nécessitent un serveur de suivi [!DNL Analytics]. Pour que les données de [!DNL Target] soient envoyées à l’emplacement correct dans [!DNL Analytics], A4T nécessite l’envoi d’un serveur de suivi [!DNL Analytics] dans tous les appels à Modstats à partir de [!DNL Target]. Pour les implémentations qui utilisent plusieurs serveurs de suivi, utilisez [!DNL Adobe Experience Platform Debugger] ou les outils de développement du navigateur pour déterminer le serveur de suivi approprié pour l’activité.

>[!NOTE]
>
>Il n’est pas nécessaire de spécifier de serveur de suivi lors de la création de l’activité avec at.js version 0.9.1 (ou ultérieure). La bibliothèque at.js envoie automatiquement les valeurs du serveur de suivi à [!DNL Target]. Par conséquent, le champ **[!UICONTROL Serveur de suivi]** de la page **[!UICONTROL Objectifs et paramètres]** peut rester vide lors de la création de l’activité.

L’équipe [!DNL Target] prend en charge at.js 1.*x* et at.js 2.*x*. Effectuez la mise à jour la plus récente de l’une des versions majeures d’at.js pour vous assurer qu’une version prise en charge est en cours d’exécution. Pour plus d’informations, voir [Informations détaillées sur les versions du fichier at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=fr){target=_blank}.

## Types de serveurs de tracking {#tracking-server-types}

Le nom d’hôte d’une requête identifie le serveur de suivi. Le tableau suivant décrit les types de serveurs de tracking.

| Type | Comment le reconnaître | Exemple |
|---|---|---|
| Serveur de suivi propriétaire | Le nom d’hôte de la requête correspond au domaine de la page. | Sur `adobe.com`, `adobe.com` est le serveur de suivi propriétaire. |
| Serveur de suivi tiers | Le nom d&#39;hôte est généralement `[company].sc.omtrdc.net`, où company est le nom de l&#39;entreprise, et se termine toujours par `sc.omtrdc.net`. | `[company].sc.omtrdc.net` |
| Implémentation CNAME | Un serveur de suivi propriétaire CNAME. | `sstats.adobe.com` pour une requête https (sécurisée). `stats.adobe.com` pour une page http (non sécurisée). |

## Recherche du serveur de tracking {#find-tracking-server}

Affichez le serveur de suivi sur une page où l’activité est diffusée pour vous assurer que le bon serveur de suivi est sélectionné. Un serveur de suivi par défaut peut également être spécifié pour chaque compte. Contactez l’Assistance clientèle pour spécifier ou modifier le serveur par défaut.

### Utiliser le débogueur {#use-debugger}

1. Ouvrez le [!DNL Adobe Experience Platform Debugger] à partir de la page sur laquelle l’activité est créée.

   Si le débogueur n’est pas installé, consultez [Présentation d’Adobe Experience Platform Debugger](https://experienceleague.adobe.com/docs/platform-learn/data-collection/debugger/overview.html?lang=fr).

1. Cliquez sur **[!UICONTROL Analytics]** dans le menu de navigation de gauche. Le serveur de suivi [!DNL Analytics] se trouve dans la section **[!UICONTROL Nom d&#39;hôte]** du débogueur.

   ![Image Screen_DebuggerTrackServ](assets/Screen_DebuggerTrackServ.png)

### Utiliser les outils de développement du navigateur {#use-developer-tools}

1. À partir de la page sur laquelle l’activité est créée, ouvrez les Outils de développement du navigateur. Dans Google Chrome, cliquez sur les trois points de suspension verticaux dans le coin supérieur droit > **Outils supplémentaires** > **Outils de développement**.

   ![Outils de développement Chrome](/help/main/c-integrating-target-with-mac/a4t/assets/chrome-dev-tools.png)

1. Cliquez sur l&#39;onglet **[!UICONTROL Réseau]**.

1. Filtrez `/ss,` pour afficher les [!DNL Analytics] requêtes. Le serveur de suivi est le nom d’hôte de la requête.

   ![Outils de développement Chrome avec recherche /ss](/help/main/c-integrating-target-with-mac/a4t/assets/chrome-search.png)

## Saisir le serveur de tracking {#enter-tracking-server}

Une fois le serveur de tracking identifié, saisissez-le dans les paramètres de l&#39;activité.

1. Copiez en entier le contenu du champ.

1. Dans la section **[!UICONTROL Paramètres de création de rapports]** de la page **[!UICONTROL Objectifs et paramètres]** de l’activité, collez les informations du serveur de suivi dans le champ **[!UICONTROL Serveur de suivi]**.

   >[!NOTE]
   >
   >Sélectionnez **[!UICONTROL Analytics]** comme **[!UICONTROL Source de création de rapports]** pour l’activité afin que le champ **[!UICONTROL Serveur de suivi]** soit disponible.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-analytics-tracking-server.md}}
