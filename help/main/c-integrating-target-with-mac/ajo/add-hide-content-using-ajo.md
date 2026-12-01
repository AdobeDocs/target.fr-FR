---
keywords: optimisation;personnalisation;adobe parcours optimizer;ajo;cas d’utilisation;scénarios;ajouter du contenu;masquer du contenu;ajouter des composants;masquer des composants
description: Découvrez comment ajouter ou masquer des composants sur votre page web à l’aide de [!DNL Adobe Journey Optimizer].
title: Ajouter ou masquer des composants à votre page web dans [!DNL Adobe Journey Optimizer]
badgeBeta: label="Beta" type="Informative" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=fr#beta newtab=true?lang=fr" tooltip="Quelles sont les fonctionnalités de Beta dans [!DNL Adobe Target] ?"
feature: Integrations
role: User
level: Intermediate
hide: true
hidefromtoc: true
exl-id: 8c4fba88-908e-4742-ac4b-bdf7f4c882db
TQID: https://experienceleague.adobe.com/sTvR771HCE-lkk9Fg7wXkP2p2ORPYehO23d76hVCOZU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '697'
ht-degree: 2%
---
# Ajouter ou masquer des composants à votre page web

Ce cas d’utilisation vous aide à déverrouiller les secrets des modifications du contenu des tests A/B efficaces dans [!DNL Adobe Journey Optimizer].

Ce cas pratique montre comment effectuer des tâches familières, telles que des tests A/B avec une [activité de test A/B](/help/main/c-activities/t-test-ab/test-ab.md), en utilisant [!DNL Journey Optimizer] au lieu de [!DNL Adobe Target].

Ce cas pratique est conçu pour montrer comment effectuer des tâches familières que vous avez effectuées à l’aide de [!DNL Adobe Target], des tests A/B à l’aide d’une [activité de test A/B](/help/main/c-activities/t-test-ab/test-ab.md), mais en utilisant [!DNL Journey Optimizer].

## Avantages et valeur

* **Améliorez l’interaction client** : captez l’attention des utilisateurs grâce à une conception de page optimisée qui met en évidence les informations pertinentes, telles que les promotions.
* **Améliorez la visibilité** : placez stratégiquement de nouveaux composants ou contenus sur des applications web ou mobiles pour rationaliser les actions et améliorer la navigation.
* **Augmentez les points de contact supplémentaires** : guidez efficacement les utilisateurs vers les événements de conversion et les objectifs afin d’accélérer l’impact commercial.

## Scénarios possibles

* Une société de services financiers prévoit d’ajouter une nouvelle vignette sur sa page d’accueil pour accéder rapidement au calculateur de prêt, ce qui réduira le temps de recherche et stimulera les demandes de prêt.

* Une société de vêtements a augmenté les conversions en ajoutant un nouveau bouton call-to-action sur sa page web.

## Étapes

>[!NOTE]
>
>Les instructions de cette section mettent en évidence les étapes nécessaires pour modifier une image et utiliser les attributs de profil pour personnaliser les messages texte. Pour plus d’informations sur les options disponibles dans le concepteur web [!DNL Journey Optimizer], consultez [Utilisation du concepteur web](https://experienceleague.adobe.com/fr/docs/journey-optimizer/using/channels/web/author-web-pages/web-visual-editor){target=_blank} dans la *documentation de Journey Optimizer*.
>
>La vidéo au bas de la page est particulièrement utile.

Pour ajouter des composants ou masquer des composants sur votre page web, procédez comme suit :

1. Dans [!DNL Adobe Journey Optimizer], cliquez sur **Campagnes** dans le rail de gauche pour afficher la page [!UICONTROL Campagnes].

   ![Page de destination Adobe Journey Optimizer avec l’onglet Campagnes en surbrillance.](/help/main/c-integrating-target-with-mac/ajo/assets/ajo-landing-page.png)

1. Cliquez sur **[!UICONTROL Créer une campagne]** dans le coin supérieur droit de la page [!UICONTROL Campagnes].

1. Sélectionnez **[!UICONTROL Planifié - Marketing]** (valeur par défaut), puis cliquez sur **Créer** pour afficher la page de détails de la [!UICONTROL campagne].

   ![Page de détails de la campagne dans Adobe Journey Optimizer](/help/main/c-integrating-target-with-mac/ajo/assets/campaign-details.png)

1. Dans la section **[!UICONTROL Propriétés]**, fournissez un nom explicite et une description facultative pour la campagne.

1. (Conditionnel) Dans la section **[!UICONTROL Audience]**, cliquez sur **[!UICONTROL Sélectionner l’audience]** et choisissez l’audience souhaitée.

   Pour ce cas d’utilisation, vous pouvez activer la campagne pour [!UICONTROL Tous les visiteurs] (valeur par défaut).

1. Dans la section **[!UICONTROL Action]**, choisissez **[!UICONTROL Web]** dans la liste déroulante **[!UICONTROL Action]**, puis sélectionnez ou créez une configuration web.

   Une configuration web, ou surface de canal, est une configuration définie par un administrateur système. La configuration web contient tous les paramètres techniques pour l’envoi du message, tels que le paramètre d’en-tête, le sous-domaine, les applications mobiles, etc.

   Pour plus d’informations, voir [Configuration des surfaces de canal](https://experienceleague.adobe.com/fr/docs/journey-optimizer/using/configuration/channel-surfaces#set-up-channel-surfaces){target=_blank} dans la *documentation de Journey Optimizer*.

1. Dans la section **[!UICONTROL Action]**, cliquez sur **[!UICONTROL Modifier le contenu]** pour ouvrir votre site web dans le concepteur web [!DNL Journey Optimizer].

   ![Page de destination du yoga sur le site web de LUMA](/help/main/c-integrating-target-with-mac/ajo/assets/luma-yoga-landing.png)

1. Pour ajouter un élément masqué, cliquez sur **[!UICONTROL Modifier la page web]** dans le rail de droite.

1. Cliquez sur l’élément à masquer, puis sur le bouton [!UICONTROL Masquer] dans le rail de droite.

   Le rail de droite affiche l’option que vous pouvez exécuter sur l’élément sélectionné. Ces options varient en fonction de l’élément sélectionné.

   ![Masquer le bouton d&#39;élément](/help/main/c-integrating-target-with-mac/ajo/assets/hide-element.png)

1. Cliquez sur la flèche vers l’arrière dans le coin supérieur gauche pour revenir au concepteur web.

   ![Flèche vers l&#39;arrière](/help/main/c-integrating-target-with-mac/ajo/assets/back-arrow.png)

1. Cliquez sur **[!UICONTROL Vérifier pour activer]**, vérifiez que tout se présente comme prévu, puis cliquez sur **Activer**.

## Afficher les rapports

Cliquez sur le bouton [!UICONTROL Rapports], puis sur la période de création de rapports souhaitée :

* [!UICONTROL Afficher le rapport à toute heure]
* [!UICONTROL Afficher le rapport des dernières 24 heures]

Pour plus d’informations, consultez la section [Prise en main de la nouvelle interface de création de rapports](https://experienceleague.adobe.com/fr/docs/journey-optimizer/using/channel-report/report-gs-cja){target=_blank} dans la *documentation de Journey Optimizer*.

>[!MORELIKETHIS]
>
>[Utiliser le concepteur web](https://experienceleague.adobe.com/fr/docs/journey-optimizer/using/channels/web/author-web-pages/web-visual-editor){target=_blank} dans la documentation de *Journey Optimizer*
>[Créer une campagne](https://experienceleague.adobe.com/fr/docs/journey-optimizer-learn/tutorials/create-campaigns/create-a-campaign){target=_blank} dans les *tutoriels Journey Optimizer*

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-ajo-add-hide-content-using-ajo.md}}
