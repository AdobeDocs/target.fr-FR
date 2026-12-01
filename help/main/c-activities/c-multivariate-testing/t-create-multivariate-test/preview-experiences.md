---
keywords: multivarié;mvt;prévisualisation;expériences
description: Découvrez comment prévisualiser chaque expérience dans une activité de [!UICONTROL test multivarié] (MVT) dans [!DNL Adobe Target] à l’aide du [!UICONTROL compositeur d’expérience visuelle] (VEC).
title: Comment prévisualiser des expériences pour un [!UICONTROL test multivarié] (MVT) ?
feature: Multivariate Tests
role: User
level: Intermediate
exl-id: 33c3ef24-eb58-437b-bae5-fdca25317c25
TQID: 'https://experienceleague.adobe.com/IswPThtgoGod4lcCbHWbsSp6-cTzhI6hi0CvTZ1al9A'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: b934e7cf-c07f-5a64-924b-3c9da8413e3d
    internal-label: Multivariate Tests
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '280'
ht-degree: 6%
---
# Aperçu d’expériences pour un [!UICONTROL test multivarié] {#preview-mvt-experiences}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment prévisualiser chaque expérience d’un **[!UICONTROL test multivarié]** dans le **[!UICONTROL compositeur d’expérience visuelle]** et comment exclure ou inclure des expériences.

>[!ENDSHADEBOX]

Un **[!UICONTROL test multivarié]** (MVT) dans [!DNL Adobe Target] compare plusieurs expériences sur une page. Il est donc utile de prévisualiser la page avec chaque expérience. La prévisualisation montre comment les offres se combinent dans chaque expérience, de sorte que vous puissiez décider d’exclure une expérience avant que le test ne soit activé.

1. Dans le **[!UICONTROL compositeur d’expérience visuelle]** (VEC), cliquez sur **[!UICONTROL Aperçu]**, puis cliquez sur l’icône **[!UICONTROL Afficher les expériences]** ( ![Icône Afficher les expériences](/help/main/assets/icons/WebPages.svg) ) pour afficher la liste de toutes les expériences dans le cadre de gauche.

   ![Menu Modifier l’offre d’image](../assets/multivariate-5.png)

1. Cliquez sur une expérience spécifique dans la liste pour l’afficher.

1. (Facultatif) Pour exclure ou inclure des expériences, cliquez sur l’icône **[!UICONTROL Gérer le contenu]** ( ![Icône Gérer le contenu](/help/main/assets/icons/Experience.svg) ) pour afficher la boîte de dialogue **[!UICONTROL Gérer le contenu]**.

1. Vous pouvez choisir d’exclure une expérience qui affiche des variations en conflit ou une expérience qui n’est pas équilibrée esthétiquement. Effectuez ensuite l’une des opérations suivantes :

   * Pour exclure une expérience, cliquez sur l’icône **[!UICONTROL Autres actions]** ( ![Icône Autres actions](/help/main/assets/icons/MoreSmallList.svg) ) en regard de l’expérience, puis cliquez sur **[!UICONTROL Exclure]**.
   * Pour exclure plusieurs expériences, cochez les cases correspondantes, puis cliquez sur **[!UICONTROL Exclure]**.
   * Pour inclure plusieurs expériences qui ont été exclues, cochez les cases correspondant aux expériences, puis cliquez sur **[!UICONTROL Inclure]**.

>[!NOTE]
>
>Lors de la création de tests multivariés, vous pouvez exclure plus de 10 % des expériences du test, à condition que vous reconnaissiez l’avertissement selon lequel vous devez utiliser les rapports hors ligne pour l’analyse.

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-c-multivariate-testing-t-create-multivariate-test-preview-experiences.md}}
