---
keywords: prévisualiser une expérience;url d’expérience;générer des url;afficher les url d’expérience
description: Découvrez comment utiliser les URL d’aperçu d’expérience pour les activités Adobe [!DNL Target] Automated Personalization afin d’afficher le contenu d’expérience directement sur votre site avant que l’activité ne soit active.
title: Comment utiliser les URL d’aperçu d’expérience dans les activités Automated Personalization ?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=fr#premium newtab=true" tooltip="Voir ce qui est inclus dans Target Premium."
feature: Automated Personalization
role: User
level: Intermediate
exl-id: 9f329b8a-5f86-4cae-a3be-eed24fa0a9cd
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '774'
ht-degree: 39%
---
# Prévisualisation des activités d’Automated Personalization à l’aide des URL de prévisualisation d’expérience {#experience-preview}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment générer des URL d’aperçu d’expérience pour les **[!UICONTROL activités Automated Personalization]** afin d’afficher les expériences sur votre site avant que l’activité ne soit active.

>[!ENDSHADEBOX]

Des URL d’aperçu d’expérience peuvent être générées pour les [!DNL Target] **[!UICONTROL activités Automated Personalization]** afin d’afficher le contenu d’expérience directement sur votre site avant que l’activité ne soit active à des fins d’aperçu et de QA. Les URL de prévisualisation d’expérience contournent le ciblage pour forcer l’affichage d’une expérience particulière.

>[!NOTE]
>
>Vous pouvez créer des URL d’aperçu d’expérience pour d’autres types d’activités [!DNL Target]. Cependant, le processus est légèrement différent. Pour plus d’informations, voir [AQ d’activité](/help/main/c-activities/c-activity-qa/activity-qa.md#section_1C59BAA247B247BDB125D1BE8EAD4547).

Utilisez les URL d’aperçu d’expérience pour partager des expériences avec les membres de l’équipe et des expériences d’assurance qualité dans les navigateurs et environnements, sans créer d’activité d’assurance qualité distincte. Cette fonctionnalité s’avère particulièrement utile en cas de site complexe ou lorsque les stratégies de sécurité n’autorisent pas l’affichage du site dans un simulateur.

1. Créer une [activité Automated Personalization](/help/main/c-activities/t-automated-personalization/create-ap-activity.md#create-ap-activity) ou cliquez sur l’activité pour l’ouvrir.

   Il n’est pas nécessaire qu’une activité soit active pour prévisualiser une expérience.

1. Sur la page Aperçu de l’activité, cliquez sur les trois points verticaux, puis sur **[!UICONTROL Afficher les URL d’expérience]**.

1. Passez en revue et/ou spécifiez vos adresses URL.

   * Si vous utilisez le **[!UICONTROL compositeur d’expérience visuelle]** (VEC), l’URL par défaut que vous avez spécifiée pour l’activité est saisie automatiquement et un lien est généré pour chaque expérience de votre activité. Vous pouvez modifier cette URL et en ajouter d’autres si vous le souhaitez.
   * Si vous utilisez le **[!UICONTROL compositeur d’expérience d’après les formulaires]**, aucune URL par défaut n’est saisie automatiquement. Si vous n’avez pas encore créé d’URL d’aperçu d’expérience, cliquez sur **Ajouter une nouvelle URL**. Vous devez spécifier toutes les URL que vous souhaitez prévisualiser, ainsi qu’un nom pour chacune d’elles.

   Vous pouvez ajouter plusieurs URL, ce qui s’avère utile lorsque vous effectuez un test multi-page ou de modèle et que vous souhaitez prévisualiser l’activité de plusieurs pages.

   Une fenêtre modale affiche des liens vers vos expériences sur votre site pour obtenir un « véritable aperçu » des expériences en dehors du compositeur d’expérience visuelle [!DNL Target]. Vous devez partager les liens provenant du message pour partager l’aperçu. Le fait de cliquer sur un lien, puis de copier l’URL résultante à partir de la page ne fonctionnera pas, car l’URL contient un paramètre qui affiche correctement la page uniquement lorsque vous accédez à la page à partir du lien dans le message. Copiez plutôt le texte dans la fenêtre modale et envoyez l’ensemble du texte à votre équipe par courrier électronique.

1. Cliquez sur **[!UICONTROL Générer tout]**, puis sur chaque expérience pour la prévisualiser.

   Si vous apportez ensuite des modifications à l’expérience , veillez à générer de nouveaux liens d’aperçu pour votre équipe en revenant à la fenêtre modale et en cliquant sur **Renouveler les liens** pour obtenir de nouveaux liens.

   >[!NOTE]
   >
   >Les liens d’aperçu s’ouvrent dans de nouveaux onglets et nécessitent que le bloqueur de pop-up de votre navigateur soit désactivé.

1. Cliquez sur le nom de chaque expérience pour prévisualiser l’activité.

   La page s’ouvre, affichant l’activité.

1. Cliquez sur **[!UICONTROL Terminé]** pour revenir au résumé de l’activité.

## Considérations {#example_9F2B333BC63143FF99AE331F57E8BA4C}

**Génération des URL d’aperçu d’expérience**

* L’URL d’aperçu d’expérience n’est pas affectée par la division du trafic entre les expériences.
* Le ciblage au niveau des audiences n’affecte pas l’aperçu.
* Vous pouvez générer automatiquement un maximum de 300 URL d’expérience par activité. Au-delà, vous devez générer les URL manuellement.
* Selon le nombre d’expériences, la génération des URL peut prendre jusqu’à cinq minutes. Ne fermez pas la boîte de dialogue, sinon les URL générées seront perdues.
* Les liens d’aperçu générés sont valides pendant deux mois. Au-delà, vous devez les générer à nouveau.
* Vous devez générer à nouveau les liens à chaque modification d’expérience.

**Partage des URL d’aperçu d’expérience**

* Vous pouvez prévisualiser une expérience même si vous n’appartenez pas à l’audience ciblée.
* Vous pouvez partager les URL d&#39;aperçu d&#39;expérience avec des collègues qui n&#39;ont pas accès à [!DNL Adobe Target].

**Affichage d’expériences avec des URL d’aperçu d’expérience**

* L’aperçu fonctionne pour toute activité enregistrée, tant que la page n’a pas été modifiée.
* L’URL de prévisualisation de l’expérience est disponible, que l’activité soit active ou inactive.
* Vous ne pouvez pas prévisualiser une expérience dont le statut est **[!UICONTROL Brouillon]**.
* L’affichage des URL d’aperçu d’expérience n’a aucune incidence sur les rapports.

**Résolution des problèmes liés aux URL d’aperçu d’expérience**

* Si vous ne parvenez pas à accéder à l’aperçu dans le nouvel onglet (en raison du cache du navigateur), essayez d’actualiser la page deux ou trois fois ou copiez le lien et ouvrez-le dans un nouveau navigateur, une nouvelle session ou un mode de navigation privé.

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-automated-personalization-experience-preview.md}}
