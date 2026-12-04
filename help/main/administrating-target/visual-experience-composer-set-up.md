---
keywords: compositeur d’expérience visuelle;vec;url par défaut;compositeur d’expérience amélioré;eec;contenu mixte;instantanés d’expérience;fenêtre d’affichage mobile;css;sélecteurs css
description: Découvrez comment configurer le compositeur d’expérience visuelle (VEC) d’Adobe [!DNL Target] en spécifiant ses paramètres généraux, la configuration de la fenêtre d’affichage mobile et les sélecteurs CSS.
title: Configuration du compositeur d’expérience visuelle (VEC)
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: cf6c9ece-6745-477e-81ac-a3e9a9fddb09
TQID: https://experienceleague.adobe.com/E1ck4-aG4txqaFLs3t3-8bN-BQIoY8stRASTRJfhZMY
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: b1d5cd6a-4ed3-43f6-9a52-2721acea1129
    internal-label: Troubleshooting
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '751'
ht-degree: 9%
---
# Configuration du compositeur d’expérience visuelle (VEC) {#vec-set-up}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment définir les valeurs par défaut du **[!UICONTROL compositeur d’expérience visuelle]** à l’échelle du compte : les paramètres généraux, les fenêtres d’affichage mobiles et les sélecteurs CSS.

>[!ENDSHADEBOX]

Utilisez l’onglet **[!UICONTROL Compositeur d’expérience visuelle]** sous **[!UICONTROL Administration]** pour définir les valeurs par défaut à l’échelle du compte pour le [!DNL Adobe Target] **[!UICONTROL Compositeur d’expérience visuelle]** (VEC). Ces paramètres s’appliquent chaque fois que les auteurs créent ou prévisualisent des expériences dans le compositeur d’expérience visuelle.

Pour ouvrir la page de configuration, cliquez sur **[!UICONTROL Administration]** > **[!UICONTROL Compositeur d’expérience visuelle]**.

>[!NOTE]
>
>Les paramètres de cette page s&#39;appliquent à l&#39;ensemble du compte [!DNL Target].

## Paramètres généraux {#general-settings}

Dans la section **[!UICONTROL Paramètres généraux]**, configurez les valeurs par défaut utilisées lors de l’ouverture du compositeur d’expérience visuelle.

![Section Paramètres généraux](/help/main/administrating-target/assets/general-settings.png)

Les méthodes suivantes sont disponibles :

* **URL par défaut :** page par défaut, telle que la page d’accueil, que le **[!UICONTROL compositeur d’expérience visuelle]** ouvre chaque fois qu’une expérience est configurée pour une nouvelle activité. Si aucune URL par défaut n’est définie, une URL doit être saisie pour chaque activité lors de sa création.
* **Activer le compositeur d’expérience amélioré :** permet de modifier les sites qui démolissent les iFrames et les sites au contenu mixte. Certains sites peuvent ne pas être compatibles avec la version améliorée. Désélectionnez cette option pour revenir au **[!UICONTROL compositeur d’expérience visuelle]** d’origine. La répartition des activités sur les sites n’est pas affectée par ce choix. Le **[!UICONTROL compositeur d’expérience amélioré]** n’est pas pris en charge dans [!DNL Safari]. Pour plus d’informations, voir [Résolution des problèmes du compositeur d’expérience visuelle](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshoot-composer.md). Le **[!UICONTROL compositeur d’expérience amélioré]** peut également être activé au niveau de l’activité. Voir [Découvrez comment activer le compositeur d’expérience avancé au niveau de l’activité](/help/main/c-experiences/c-visual-experience-composer/experience-composer-best-practices.md).
* **Charger le contenu mixte :** active le contenu mixte lors de l’ouverture d’un site web avec le **[!UICONTROL compositeur d’expérience amélioré]** (EEC). L&#39;activation de cette option évite la surcharge supplémentaire liée au chargement de ressources statiques via [!DNL Target] serveurs proxy. Cette option s’avère utile, par exemple, dans les cas suivants :
  * Les en-têtes de politique de sécurité du contenu (CSP) du site permettent de charger du contenu mixte sans serveurs proxy lorsque le compositeur d’expérience visuelle est activé.
  * Un site web HTTP est confronté à un temps de chargement accru dans l’EEC, car le chargement de JavaScript, d’images, etc. prend plus de temps via le proxy.
* **Générer des instantanés d’expérience dans le diagramme de flux d’activités :** Génère des miniatures des expériences dans le diagramme de workflow d’activités. Pour certains utilisateurs, la désactivation des instantanés peut permettre d’obtenir des performances plus rapides.

## Configuration des fenêtres d’affichage mobiles {#mobile-viewport-configuration}

>[!NOTE]
>
>Les paramètres **[!UICONTROL Configuration de la fenêtre d’affichage mobile]** sont une fonctionnalité [Target Premium](/help/main/c-intro/intro.md#premium).

Ajoutez des appareils à utiliser lors de la prévisualisation d’expériences. Chaque périphérique est associé à une audience.

![Section Configuration de la fenêtre d’affichage mobile](/help/main/administrating-target/assets/mobile-viewport-configuration.png)

Procédez comme suit pour ajouter une fenêtre d’affichage mobile :

1. Cliquez sur **[!UICONTROL Ajouter]**.
1. Indiquez un nom explicite pour la fenêtre d’affichage mobile, spécifiez la largeur et la hauteur, puis sélectionnez le système d’exploitation souhaité.
1. Cliquez sur **[!UICONTROL Enregistrer]**.

Pour obtenir un aperçu et connaître les détails de l’audience, consultez [Découvrez comment utiliser les fenêtres d’affichage mobiles pour les expériences réactives](/help/main/c-experiences/c-visual-experience-composer/mobile-viewports.md).

## Sélecteurs CSS {#css}

Spécifiez comment [!DNL Target] génère des sélecteurs CSS.

![Section Sélecteurs CSS](/help/main/administrating-target/assets/css-selectors.png)

Ces options aident [!DNL Target] à comprendre la structure du site afin de générer de meilleurs sélecteurs CSS pour la diffusion de contenu. Par défaut, [!DNL Target] génère les sélecteurs selon les identifiants d’élément de la page. Si le site utilise peu d’identifiants ou duplique des identifiants sur la même page, l’utilisation de classes peut être une meilleure option.

Vous pouvez choisir l’une des options suivantes, ou les deux :

* **Utiliser les ID d’élément :** Désélectionnez cette option si le même ID est utilisé pour plusieurs éléments ou si l’ID d’élément peut changer au chargement de la page.
* **Utiliser des classes d&#39;éléments :** Par défaut, [!DNL Target] utilise uniquement des identifiants d&#39;élément. Cependant, si la page est conçue pour utiliser des classes pour identifier des éléments, comme une page créée avec [!DNL Adobe Experience Manager], sélectionnez également **[!UICONTROL Utiliser des classes d’éléments]**. La précision du sélecteur est généralement plus élevée lors de l’utilisation d’identifiants, plus faible lors de l’utilisation de classes et plus faible lorsqu’aucune option n’est sélectionnée. Testez la page dans le VEC pour vérifier que les sélecteurs sont corrects.

  Le paramètre peut être remplacé par activité en cliquant sur l’icône d’engrenage **[!UICONTROL Paramètres]** et en sélectionnant **[!UICONTROL Sélecteurs CSS]**, ce qui s’avère utile lorsque les sites d’un même compte sont configurés différemment. Les remplacements par activité ne sont pas disponibles dans les activités **[!UICONTROL Automated Personalization]** ou **[!UICONTROL Multivariate Testing]**. Pour le comportement du sélecteur et la résolution des problèmes, voir [Sélecteurs d’éléments utilisés dans le compositeur d’expérience visuelle](/help/main/c-experiences/c-visual-experience-composer/vec-selectors.md).

## Vidéo de formation {#training-video}

+++ Préférences du compte (7:33)

L’interface utilisateur du menu [!DNL Target] **[!UICONTROL Administration]** (anciennement **[!UICONTROL Configuration]**) a été repensée afin d’améliorer les performances, de réduire le temps de maintenance requis lors de la publication de nouvelles fonctionnalités et d’améliorer l’expérience utilisateur sur l’ensemble du produit. Les informations de la vidéo suivante sont généralement correctes, mais les options peuvent se trouver à des emplacements légèrement différents. Des vidéos mises à jour seront bientôt publiées.

Cette vidéo décrit les paramètres du compte disponibles dans [!DNL Target Standard].

>[!VIDEO](https://video.tv.adobe.com/v/3507627?captions=fre_fr)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-visual-experience-composer-set-up.md}}
