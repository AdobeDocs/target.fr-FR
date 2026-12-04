---
keywords: expérience;json;aem;adobe experience manager;exportation vers adobe target;fragments d’expérience;fragments;XF
description: Découvrez comment utiliser [!DNL Adobe Experience Manager] [!UICONTROL fragments d’expérience] dans les activités [!DNL Adobe Target].
title: '[!UICONTROL Fragments D’Expérience] D’AEM'
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 400d0cde-e435-4cac-9bf0-64a6cad98995
TQID: https://experienceleague.adobe.com/-W1ELJx0ajes6BPEVIiS8q6ebmRLTTgIrxvGMUEWEaM
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1188'
ht-degree: 15%
---
# [!UICONTROL Fragments D’Expérience] D’AEM {#aem-experience-fragments}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment configurer [!DNL Adobe Experience Manager] (AEM) **[!UICONTROL fragments d’expérience]** et comment les utiliser dans les activités [!DNL Target].

>[!ENDSHADEBOX]

Les **[!UICONTROL fragments d’expérience]** (XF) créés dans [!DNL Adobe Experience Manager] (AEM) peuvent être utilisés dans les activités [!DNL Target] pour faciliter l’optimisation et la personnalisation.

Pour connaître les types d’activités et les compositeurs qui prennent en charge les **[!UICONTROL fragments d’expérience]** et les **[!UICONTROL fragments de contenu]**, et pour en savoir plus sur les deux types de fragments, consultez la [présentation sur les fragments d’expérience et les fragments de contenu d’AEM](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md#availability).

## Conditions {#requirements}

Cette fonctionnalité nécessite un compte client [!DNL Adobe Experience Manager] (AEM). La fonctionnalité **[!UICONTROL Fragments d’expérience]** doit être configurée dans [!DNL Target] et [!DNL AEM] as a Cloud Service ou [!DNL AEM] 6.5 (ou version ultérieure) doit être utilisé. Le représentant de compte peut vous aider à vous assurer que les conditions suivantes sont remplies pour utiliser cette fonctionnalité :

| Produit | Exigence |
|---|---|
| [!DNL Adobe Experience Manager] | [!DNL Adobe Experience Manager] as a Cloud Service ou [!DNL Adobe Experience Manager] 6.5 |
| [!DNL Adobe Target] | Compte [!DNL Adobe Target Standard] ou [!DNL Adobe Target Premium] |

Contactez l’[Assistance clientèle d’Adobe Target](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) pour activer l’intégration et obtenir les détails d’authentification.

## Configurer [!UICONTROL Fragments d’expérience] dans [!DNL AEM] {#section_745C8EFE29F547A2958FDBF61A5ADF7B}

Pour utiliser [!DNL AEM] **[!UICONTROL Fragments d’expérience]** dans [!DNL Target], les étapes suivantes doivent être effectuées.

### Étape 1 : Intégrer [!DNL AEM] à [!DNL Target]

L’intégration est décrite dans la documentation suivante :

| Version | Documentation |
|---|---|
| [!DNL AEM] as a Cloud Service | [Intégration à Adobe Target](https://experienceleague.adobe.com/fr/docs/experience-manager-cloud-service/content/sites/integrations/integrating-adobe-target){target=_blank} |
| Adobe Developer | [Intégration à Adobe Target à l’aide d’Adobe I/O](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/integration-target-ims-adobe-io.html?lang=fr){target=_blank} |
| [!DNL AEM] 6.5 | [Souscription à Adobe Analytics et Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/opt-in.html?lang=fr){target=_blank} |

### Étape 2 : créer le fragment d’expérience

**[!UICONTROL Les fragments d’expérience]** sont créés dans [!DNL AEM]. Pour plus d’informations, consultez la documentation suivante :

| Version | Documentation |
|---|---|
| [!DNL AEM] as a Cloud Service | [[!UICONTROL Fragments D’Expérience]](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/authoring/fundamentals/experience-fragments.html?lang=fr){target=_blank} |
| [!DNL AEM] 6.5 | [[!UICONTROL Fragments D’Expérience]](https://experienceleague.adobe.com/docs/experience-manager-65/authoring/authoring/experience-fragments.html?lang=fr){target=_blank} |

### Étape 3 : configurer [!DNL AEM] pour partager le [!UICONTROL fragment d’expérience] avec [!DNL Target]

Les étapes suivantes supposent qu&#39;un membre de l&#39;organisation a créé la configuration [!DNL Adobe Target].

1. Dans [!DNL AEM], sélectionnez le **[!UICONTROL fragment d’expérience]** souhaité ou son dossier, puis cliquez sur **[!UICONTROL Propriétés]**.

1. Cliquez sur l’onglet **[!UICONTROL Services cloud]**, puis, dans la liste déroulante **[!UICONTROL Configuration de Cloud Service]**, sélectionnez **[!UICONTROL Adobe Target]**.

1. Cliquez sur **[!UICONTROL Enregistrer et fermer]**.

### Étape 4 : publier le [!UICONTROL fragment d’expérience] et l’exporter dans [!DNL Target]

Les instructions détaillées dépendent de la version [!DNL AEM] :

| Version | Documentation |
|---|---|
| [!DNL AEM] as a Cloud Service | [Exportation de [!UICONTROL fragments d’expérience] vers Adobe Target](https://experienceleague.adobe.com/fr/docs/experience-manager-cloud-service/content/sites/integrations/experience-fragments-target?lang=en){target=_blank} |
| [!DNL AEM] 6.5 | [Exportation d’un fragment d’expérience vers Target](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/experience-fragments-target.html?lang=fr){target=_blank} |

## Utiliser [!UICONTROL Fragments d’expérience] dans les activités [!DNL Target] {#section_17CE4BE6B2B74CCEBAE0C68DEB84ABB9}

Une fois les tâches précédentes effectuées, le **[!UICONTROL fragment d’expérience]** s’affiche sur la page **[!UICONTROL Offres]** de [!DNL Target].

### Comportement d’import {#import-behavior}

Les points suivants décrivent comment les **[!UICONTROL fragments d’expérience]** sont importés dans [!DNL Target] :

* [!DNL Target] recherche actuellement **[!UICONTROL fragments d’expérience]** à importer toutes les dix minutes. Le **[!UICONTROL fragment d’expérience]** importé doit être disponible dans [!DNL Target] dans les dix minutes qui suivent, mais cette période devrait être réduite à l’avenir.
* Le **[!UICONTROL fragment d’expérience]** est importé dans [!DNL Target] en tant qu’offre HTML ou JSON. La version « principale » du **[!UICONTROL fragment d’expérience]** reste dans [!DNL AEM]. Le **[!UICONTROL fragment d’expérience]** ne peut pas être modifié dans [!DNL Target].
* Impossible de créer les **[!UICONTROL fragments d’expérience]** à l’aide de [!DNL Adobe Developer]. Créez **[!UICONTROL des fragments d’expérience]** à l’aide d’AEM, comme expliqué ci-dessus.
* Si le **[!UICONTROL fragment d’expérience]** est mis à jour dans AEM, il doit être publié et exporté vers [!DNL Target] de nouveau afin que [!DNL Target] puisse utiliser les dernières modifications.

### Affichage des fragments d’expérience dans Target {#view-fragments}

La liste des offres peut être filtrée et recherchée par **[!UICONTROL fragments d’expérience HTML]** et **[!UICONTROL fragments d’expérience JSON]** pour faire la distinction entre les **[!UICONTROL types de fragments d’expérience]** exportés vers [!DNL Target].

![Filtrer par types de fragments d’expérience : HTML ou JSON dans l’interface utilisateur de Target](/help/main/c-integrating-target-with-mac/aem/assets/fragment-types.png)

Pour afficher des informations supplémentaires sur un **[!UICONTROL fragment d’expérience]**, pointez dessus dans la liste, puis cliquez sur l’icône **[!UICONTROL Affichage]** ![Icône Infos](/help/main/assets/icons/InfoOutline.svg). Les informations incluent le **[!UICONTROL Nom]**, le **[!UICONTROL Type]**, le **[!UICONTROL Identifiant de l’offre]**, le **[!UICONTROL Chemin de l’offre]** et les dernières modifications. Cliquez sur **[!UICONTROL Afficher tous les détails]** pour afficher les activités qui font référence à cette offre.

![Fenêtre contextuelle d’informations sur le fragment d’expérience](/help/main/c-integrating-target-with-mac/aem/assets/xf-info-popup.png)

### Utiliser des fragments d’expérience dans des activités {#consume-fragments}

Il est possible d’utiliser **[!UICONTROL les fragments d’expérience]** dans les activités [!DNL Target] à l’aide du [compositeur d’expérience visuelle](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC) et du [compositeur d’expérience d’après les formulaires](/help/main/c-experiences/form-experience-composer.md).

>[!TIP]
>
>Utilisez l’intelligence artificielle, le machine learning et les recommandations avec les **[!UICONTROL fragments d’expérience]** :
>
>* Pour utiliser pleinement la fonctionnalité d’IA et de ML de [!DNL Target], sélectionnez [Affectation automatique](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) ou [Ciblage automatique](/help/main/c-activities/auto-target/auto-target-to-optimize.md) lors de la création d’une activité.
>
>* Les **[!UICONTROL fragments d’expérience]** ne sont pas pris en charge dans les activités [!DNL Recommendations]. Toutefois, pour utiliser les **[!UICONTROL fragments d’expérience]** pour les recommandations, créez une activité de **[!UICONTROL test A/B]** (incluant l’**[!UICONTROL affectation automatique]** et le **[!UICONTROL ciblage automatique]**) ou une activité de **[!UICONTROL ciblage d’expérience]** (XT) et [incluez les recommandations en tant qu’offre](/help/main/c-recommendations/recommendations-as-an-offer.md).

#### Utiliser des fragments d’expérience à l’aide du VEC {#consume-vec}

1. Dans [!DNL Target], lors de la création ou de la modification d’une expérience dans le [Compositeur d’expérience visuelle](/help/main/c-experiences/experiences.md#experiences-overview), cliquez sur l’emplacement de la page où le contenu [!DNL AEM] doit être inséré, puis cliquez sur **[!UICONTROL Remplacer le contenu]** > **[!UICONTROL Fragment d’expérience]** pour afficher la boîte de dialogue **[!UICONTROL Fragment d’expérience]**.

   La boîte de dialogue **[!UICONTROL Fragment d’expérience]** affiche le contenu créé dans [!DNL AEM] qui est désormais disponible en mode natif dans [!DNL Target].

   >[!NOTE]
   >
   >L’option **[!UICONTROL Remplacer le contenu]** n’est pas disponible pour les images. Pour utiliser cette option avec une image, cliquez sur l’élément conteneur qui contient l’image souhaitée.

   ![image experience_fragment_list](/help/main/c-integrating-target-with-mac/aem/assets/experience_fragment_list.png)

1. Sélectionnez le **[!UICONTROL fragment d’expérience]** souhaité, puis cliquez sur **[!UICONTROL Ajouter]**.

1. Terminez la configuration de l’activité. La configuration dépend du type d’activité :

   | Type d’activité | Documentation |
   |---|---|
   | **[!UICONTROL Test A/B]** | [Création d’un test A/B](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md) |
   | **[!UICONTROL Affectation automatique]** | [Affectation automatique](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) |
   | **[!UICONTROL ciblage automatique]** | [ciblage automatique](/help/main/c-activities/auto-target/auto-target-to-optimize.md) |
   | **[!UICONTROL Automated Personalization]** (AP) | [Création d’une activité Automated Personalization](/help/main/c-activities/t-automated-personalization/create-ap-activity.md#create-ap-activity) |
   | **[!UICONTROL Ciblage d’expérience]** (XT) | [Création d’une activité de ciblage d’expérience](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md#create-xt-activity) |
   | **Recommandations** dans une activité de **[!UICONTROL test A/B]** ou **[!UICONTROL XT]** | [Recommandations en tant qu’offre](/help/main/c-recommendations/recommendations-as-an-offer.md) |

>[!NOTE]
>
>Les **[!UICONTROL fragments d’expérience]** exportés au format JSON dans [!DNL Target] ne peuvent pas être utilisés dans les activités créées à l’aide du VEC. Seuls les **[!UICONTROL fragments d’expérience]** d’HTML sont pris en charge dans les activités basées sur le VEC. Pour utiliser les **[!UICONTROL fragments d’expérience]** JSON, utilisez-les dans les activités créées à l’aide du [compositeur d’expérience d’après les formulaires](/help/main/c-experiences/form-experience-composer.md).

#### Utiliser des fragments d’expérience avec le compositeur d’expérience d’après les formulaires {#consume-fbec}

1. Dans [!DNL Target], lors de la création ou de la modification d’une expérience dans le [Compositeur d’expérience d’après les formulaires](/help/main/c-experiences/form-experience-composer.md#form-experience-composer), sélectionnez l’emplacement sur la page où le contenu [!DNL AEM] doit être inséré, cliquez sur l’icône **[!UICONTROL Plus de détails]** ( ![Icône Plus de détails](/help/main/assets/icons/MoreSmall.svg) ), puis sélectionnez **[!UICONTROL Modifier le fragment d’expérience]** pour afficher la boîte de dialogue **[!UICONTROL Modifier le fragment d’expérience]**.

   ![image experience_fragment_list](/help/main/c-integrating-target-with-mac/aem/assets/experience_fragment_list.png)

   La boîte de dialogue **[!UICONTROL Fragment d’expérience]** affiche le contenu créé dans [!DNL AEM] qui est désormais disponible en mode natif dans [!DNL Target].

1. Sélectionnez le **[!UICONTROL fragment d’expérience]** souhaité, puis cliquez sur **[!UICONTROL Ajouter]**.

1. Terminez la configuration de l’activité.

## Supprimer les bibliothèques clientes et les HTML superflues des [!UICONTROL fragments d’expérience] exportés vers [!DNL Target] {#remove-clientlibs}

Lorsque des offres de **[!UICONTROL fragment d’expérience]** sont utilisées avec [!DNL Target] sur une page fournie par AEM, la page ciblée contient déjà les bibliothèques clientes nécessaires. Les éléments HTML superflus dans l’offre ne sont pas non plus nécessaires.

Parfois, des pages HTML entières encapsulent le **[!UICONTROL fragment d’expérience]** et entraînent des problèmes. Assurez-vous que le **[!UICONTROL fragment d’expérience]** est une petite partie d’HTML et non une page HTML complète avec HTML, HEAD, BODY, etc.

Pour plus d’informations, voir [AEM 6.5 : suppression des bibliothèques clientes des [!UICONTROL fragments d’expérience] exportés vers Target](https://www.linkedin.com/pulse/aem-65-removing-clientlibs-from-experience-fragments-exported-haser/){target=_blank}.

## Vidéo de formation : utilisation des [!UICONTROL fragments d’expérience] AEM avec [!DNL Adobe Target] {#training-video}

La vidéo suivante montre comment configurer et utiliser **[!UICONTROL les fragments d’expérience]** :

>[!VIDEO](https://video.tv.adobe.com/v/38081?captions=fre_fr)

>[!NOTE]
>
>La fonctionnalité de lien profond [!DNL AEM] évoquée à 4:54 a été supprimée.

Pour plus d’informations, voir [Utilisation de [!UICONTROL fragments d’expérience] avec Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/personalization/experience-fragment-target-offer-feature-video-use.html?lang=fr).

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-experience-fragments-aem.md}}
