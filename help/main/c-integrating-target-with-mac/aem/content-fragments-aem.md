---
keywords: experience;json;aem;adobe experience manager;exporter vers adobe target;fragments de contenu;fragments;CF;cf,découplé;personnalisation;expérimentation
description: Découvrez comment utiliser [!DNL Adobe Experience Manager] [!UICONTROL fragments de contenu] dans les activités [!DNL Adobe Target].
title: '[!UICONTROL Fragments De Contenu] D’AEM'
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 2057d9fe-c0f9-41d5-82e1-529db9ef7ca5
TQID: https://experienceleague.adobe.com/tb500kFSZoR3czs10Gs3EIOWEX2ybnd7tSWwDmWSMWQ
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '661'
ht-degree: 13%
---
# [!UICONTROL Fragments De Contenu] D’AEM {#aem-content-fragments}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment configurer [!DNL Adobe Experience Manager] (AEM) **[!UICONTROL fragments de contenu]** et comment les utiliser dans les activités [!DNL Target].

>[!ENDSHADEBOX]

Les **[!UICONTROL fragments de contenu]** (CF) créés dans [!DNL Adobe Experience Manager] (AEM) peuvent être utilisés dans les activités [!DNL Target] pour faciliter la personnalisation et l’expérimentation découplées.

Pour connaître les types d’activités et les compositeurs qui prennent en charge les **[!UICONTROL fragments d’expérience]** et les **[!UICONTROL fragments de contenu]**, et pour en savoir plus sur les deux types de fragments, consultez la [présentation sur les fragments d’expérience et les fragments de contenu d’AEM](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md#availability).

## Conditions {#requirements}

Cette fonctionnalité nécessite un compte client [!DNL Adobe Experience Manager as a Cloud Service]. Par conséquent, [[!DNL AEM] as a Cloud Service](https://experienceleague.adobe.com/docs/experience-manager-cloud-service.html?lang=fr){target=_blank} doit être utilisé. Le représentant de compte peut vous aider à vous assurer que les conditions requises pour utiliser cette fonctionnalité sont remplies.

Contactez l’[Assistance clientèle d’Adobe Target](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) pour activer l’intégration et obtenir les détails d’authentification.

## Configurer [!UICONTROL fragments de contenu] dans [!DNL AEM] {#section_745C8EFE29F547A2958FDBF61A5ADF7B}

Pour exporter les **[!UICONTROL fragments de contenu]** et les utiliser dans les activités [!DNL Target], certaines étapes préliminaires doivent être effectuées dans [!DNL AEM]. La documentation suivante les décrit :

| Tâche | Documentation |
|---|---|
| Exportation de **[!UICONTROL fragments de contenu]** vers [!DNL Target] | [Exportation de fragments de contenu vers Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/integrations/content-fragments-target.html?lang=fr){target=_blank} |
| Conception, création, organisation et publication de **[!UICONTROL fragments de contenu]** | [[!UICONTROL Fragments de contenu]](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/authoring/fundamentals/content-fragments.html?lang=fr){target=_blank} et [Utilisation de fragments de contenu](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/administering/content-fragments/content-fragments.html?lang=fr){target=_blank} |

## Utiliser [!UICONTROL fragments de contenu] dans les activités [!DNL Target] {#section_17CE4BE6B2B74CCEBAE0C68DEB84ABB9}

Une fois les tâches précédentes effectuées, le **[!UICONTROL fragment de contenu]** s’affiche sur la page **[!UICONTROL Offres]** de [!DNL Target].

### Comportement d’import {#import-behavior}

Les points suivants décrivent comment les **[!UICONTROL fragments de contenu]** sont importés dans [!DNL Target] :

* [!DNL Target] recherche actuellement **[!UICONTROL fragments de contenu]** à importer toutes les dix minutes. Le **[!UICONTROL fragment de contenu]** importé doit être disponible dans [!DNL Target] dans les dix minutes qui suivent, mais cette période devrait être réduite à l’avenir.
* Le **[!UICONTROL fragment de contenu]** est importé dans [!DNL Target] en tant qu’offre JSON. La version « principale » du **[!UICONTROL fragment de contenu]** reste dans [!DNL AEM]. Impossible de modifier le fragment de contenu **[!UICONTROL 1&rbrace; dans [!DNL Target].]**
* Impossible de créer **[!UICONTROL les fragments de contenu]** à l’aide de [!DNL Adobe I/O]. Créez **[!UICONTROL des fragments de contenu]** à l’aide d’AEM, comme expliqué ci-dessus.
* Si le **[!UICONTROL fragment de contenu]** est mis à jour dans AEM, il doit être publié et exporté vers [!DNL Target] de nouveau afin que [!DNL Target] puisse utiliser les dernières modifications.

### Affichage des fragments de contenu dans Target {#view-fragments}

La liste des offres peut être filtrée et recherchée par **[!UICONTROL fragments de contenu HTML]**, **[!UICONTROL fragments de contenu JSON]** et **[!UICONTROL fragments de contenu]** afin de distinguer les différents types d’offres exportés vers [!DNL Target].

![Filtrer par types de fragments de contenu : HTML ou JSON dans l’interface utilisateur de Target](/help/main/c-integrating-target-with-mac/aem/assets/fragment-types.png)

Pour afficher des informations supplémentaires sur un **[!UICONTROL fragment de contenu]**, pointez dessus dans la liste, puis cliquez sur l’icône **[!UICONTROL Afficher]** ![Icône Infos](/help/main/assets/icons/InfoOutline.svg). Les informations incluent le **[!UICONTROL Nom]**, le **[!UICONTROL Type]**, le **[!UICONTROL Identifiant de l’offre]**, le **[!UICONTROL Chemin de l’offre]** et les dernières modifications. Cliquez sur **[!UICONTROL Afficher tous les détails]** pour afficher les activités qui font référence à cette offre.

### Utiliser des fragments de contenu dans les activités {#consume-fragments}

Il est possible d’utiliser **[!UICONTROL les fragments de contenu]** dans les activités [!DNL Target] à l’aide du [compositeur d’expérience d’après les formulaires](/help/main/c-experiences/form-experience-composer.md) uniquement. Ils *ne peuvent pas* être consommés dans les activités [!DNL Target] utilisant le **[!UICONTROL compositeur d’expérience visuelle]** (VEC), car **[!UICONTROL les fragments de contenu]** sont exportés au format JSON dans [!DNL Target] et ne peuvent pas être utilisés dans les activités créées à l’aide du [VEC](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md).

>[!TIP]
>
>Utilisez l’intelligence artificielle, le machine learning et les recommandations avec les **[!UICONTROL fragments de contenu]** :
>
>* Pour utiliser pleinement la fonctionnalité d’IA et de ML de [!DNL Target], sélectionnez [Affectation automatique](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) ou [Ciblage automatique](/help/main/c-activities/auto-target/auto-target-to-optimize.md) lors de la création d’une activité **[!UICONTROL Test A/B]**.
>
>* **[!UICONTROL Les fragments de contenu]** ne sont pas pris en charge dans les activités [!DNL Recommendations]. Toutefois, pour utiliser les **[!UICONTROL fragments de contenu]** pour les recommandations, créez une activité de **[!UICONTROL test A/B]** (incluant l’**[!UICONTROL affectation automatique]** et le **[!UICONTROL ciblage automatique]**) ou une activité de **[!UICONTROL ciblage d’expérience]** (XT) et [incluez les recommandations en tant qu’offre](/help/main/c-recommendations/recommendations-as-an-offer.md).

Les étapes suivantes insèrent un **[!UICONTROL fragment de contenu]** dans une expérience dans le **[!UICONTROL compositeur d’expérience d’après les formulaires]**.

1. Dans [!DNL Target], lors de la création ou de la modification d’une expérience dans le [compositeur d’expérience d’après les formulaires](/help/main/c-experiences/form-experience-composer.md#form-experience-composer), sélectionnez l’emplacement sur la page où le contenu [!DNL AEM] doit être inséré, puis sélectionnez **[!UICONTROL Modifier le fragment de contenu]** pour afficher la liste **[!UICONTROL Modifier un fragment de contenu]**.

   La liste **[!UICONTROL Fragment de contenu]** affiche le contenu créé dans [!DNL AEM] qui est désormais disponible en mode natif dans [!DNL Target].

1. Sélectionnez le **[!UICONTROL fragment de contenu]** souhaité, puis cliquez sur **[!UICONTROL Enregistrer]**.

1. Terminez la configuration de l’activité.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-content-fragments-aem.md}}
