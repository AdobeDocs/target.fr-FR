---
keywords: expérience;json;aem;adobe experience manager;exportation vers adobe target;fragments d’expérience;fragments;XF
description: Découvrez comment utiliser [!DNL Adobe Experience Manager] [!UICONTROL fragments d’expérience] dans les activités [!DNL Adobe Target].
title: Comment Utiliser [!DNL Adobe Experience Manager] (AEM) [!UICONTROL Fragments D’Expérience] ?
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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '1449'
ht-degree: 32%
---
# [!UICONTROL Fragments D’Expérience] D’AEM

Utilisez les [!UICONTROL fragments d’expérience] (XF) créés dans [!DNL Adobe Experience Manager] (AEM) dans les activités [!DNL Target] pour faciliter l’optimisation et la personnalisation.

## Considérations

Tenez compte des points suivants lorsque vous utilisez les [!UICONTROL fragments d’expérience] d’AEM dans [!DNL Target] :

* Cette fonctionnalité nécessite que vous soyez client ou cliente [!DNL Adobe Experience Manager] (AEM). Pour plus d’informations, voir [Conditions préalables](#requirements) ci-dessous.
* [!UICONTROL Les fragments d’expérience] et [!UICONTROL les fragments de contenu] sont disponibles pour les types d’activité suivants :

  * [[!UICONTROL Test A/B]](/help/main/c-activities/t-test-ab/test-ab.md)
  * [[!UICONTROL Affectation automatique]](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
  * [[!UICONTROL ciblage automatique]](/help/main/c-activities/auto-target/auto-target-to-optimize.md)
  * [[!UICONTROL Automated Personalization] (AP)](/help/main/c-activities/t-automated-personalization/automated-personalization.md)
  * [[!UICONTROL Ciblage d’expérience] (XT)](/help/main/c-activities/t-experience-target/experience-target.md)

* Les [!UICONTROL fragments d’expérience] et les [!UICONTROL fragments de contenu] ne sont pas disponibles pour les types d’activité suivants :

  * [[!UICONTROL Test multivarié] (MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md)
  * [[!UICONTROL Recommandations]](/help/main/c-recommendations/recommendations.md)

* Vous pouvez utiliser [!UICONTROL les fragments d’expérience] dans les activités [!DNL Target] à l’aide du [compositeur d’expérience visuelle](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC) et du [compositeur d’expérience d’après les formulaires](/help/main/c-experiences/form-experience-composer.md).

Pour en savoir plus sur les [!UICONTROL fragments d’expérience] et les [!UICONTROL fragments de contenu] d’AEM, voir la [présentation sur les [!UICONTROL fragments d’expérience] et les fragments de contenu](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md) d’AEM.

## Conditions {#requirements}

Les privilèges d’accès doivent vous avoir été attribués pour la fonctionnalité [!UICONTROL Fragments d’expérience] dans [!DNL Target]. En outre, vous devez utiliser [!DNL AEM] as a Cloud Service ou [!DNL AEM] 6.4 (ou version ultérieure). Votre gestionnaire de compte peut vous aider à vous assurer que vous répondez aux exigences requises pour utiliser cette fonction :

* [!DNL Adobe Experience Manager] as a Cloud Service
* [!DNL Adobe Experience Manager] 6.5
* [!DNL Adobe Experience Manager] 6.4
* Compte [!DNL Adobe Target Standard] ou [!DNL Adobe Target Premium]

[!DNL Adobe Experience Manager] versions 6.3 et 6.4 ont atteint leur fin de vie et ne sont plus prises en charge (sauf pour les clients et clientes qui ont acheté une assistance étendue).

Contactez l’[Assistance clientèle d’Adobe Target](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) pour qu’elle autorise l’intégration et vous fournisse les détails d’authentification.

## Création et configuration de [!UICONTROL fragments d’expérience] dans [!DNL AEM] {#section_745C8EFE29F547A2958FDBF61A5ADF7B}

Pour utiliser [!DNL AEM] [!UICONTROL Fragments d’expérience] dans [!DNL Target], vous devez effectuer les étapes suivantes :

### Étape 1 : Intégrer [!DNL AEM] à [!DNL Target]

Pour obtenir plus d’informations, voir :

* **AEM as a Cloud Service** : [Intégration à Adobe Target](https://experienceleague.adobe.com/fr/docs/experience-manager-cloud-service/content/sites/integrations/integrating-adobe-target){target=_blank} dans le guide *Experience Manager as a Cloud Service*.
* **Adobe Developer** : [Intégration à Adobe Target à l’aide d’Adobe I/0](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/integration-target-ims-adobe-io.html?lang=fr){target=_blank} dans la documentation du *Guide de l’utilisateur d’administration*.
* **[!DNL AEM] 6.5** : [Sélection d’Adobe Analytics et Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/opt-in.html?lang=fr){target=_blank} dans la documentation d’*Adobe Experience Manager 6.5*.
* **[!DNL AEM] 6.4** : [Sélection d’Adobe Analytics et Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-release-information/aem-release-updates/previous-updates/aem-previous-versions.html?lang=fr){target=_blank} dans la documentation d’*Adobe Experience Manager 6.4*.

### Étape 2 : créer le fragment d’expérience

[!UICONTROL Les fragments d’expérience] sont créés dans [!DNL AEM]. Pour obtenir plus d’informations, voir :

* **AEM as a Cloud Service** : [[!UICONTROL fragments d’expérience]](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/authoring/fundamentals/experience-fragments.html?lang=fr){target=_blank} dans le guide *Experience Manager as a Cloud Service*.
* **[!DNL AEM]6.5** : [[!UICONTROL fragments d’expérience]](https://experienceleague.adobe.com/docs/experience-manager-65/authoring/authoring/experience-fragments.html?lang=fr){target=_blank} dans la documentation de *Adobe Experience Manager 6.5*.
* **[!DNL AEM]6.4** : [[!UICONTROL fragments d’expérience]](https://experienceleague.adobe.com/docs/experience-manager-64/authoring/authoring/experience-fragments.html?lang=fr){target=_blank} dans la documentation de *Adobe Experience Manager 6.4*.

### Étape 3 : configurer [!DNL AEM] pour partager le [!UICONTROL fragment d’expérience] avec [!DNL Target]

1. Dans [!DNL AEM], sélectionnez le [!UICONTROL fragment d’expérience] souhaité ou son dossier, puis cliquez sur **[!UICONTROL Propriétés]**.
2. Cliquez sur l’onglet **[!UICONTROL Services cloud]**, puis, dans la liste déroulante **[!UICONTROL Configuration de Cloud Service]**, sélectionnez **[!UICONTROL Adobe Target]**.

   L’étape précédente suppose que quelqu’un dans votre organisation a créé la configuration [!DNL Adobe Target].

3. Cliquez sur **[!UICONTROL Enregistrer et fermer]**.

### Étape 4 : publier le [!UICONTROL fragment d’expérience] et l’exporter dans [!DNL Target]

Selon votre version d’[!DNL AEM], consultez les liens suivants pour obtenir des instructions détaillées :

* **AEM as a Cloud Service** : [Exportation de [!UICONTROL fragments d’expérience] vers Adobe Target](https://experienceleague.adobe.com/fr/docs/experience-manager-cloud-service/content/sites/integrations/experience-fragments-target?lang=en){target=_blank} dans le guide *Experience Manager as a Cloud Service*.
* **[!DNL AEM] 6.5** : [Exportation d’un fragment d’expérience vers Target](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/experience-fragments-target.html?lang=fr){target=_blank} dans la documentation d’*Adobe Experience Manager 6.5*.
* **[!DNL AEM] 6.4** : [Exportation d’un fragment d’expérience vers Target](https://experienceleague.adobe.com/docs/experience-manager-64/administering/integration/experience-fragments-target.html?lang=fr){target=_blank} dans la documentation d’*Adobe Experience Manager 6.4*.

## Utilisation de [!UICONTROL fragments d’expérience] dans les activités [!DNL Target] {#section_17CE4BE6B2B74CCEBAE0C68DEB84ABB9}

Après avoir effectué les tâches précédentes, le [!UICONTROL fragment d’expérience] s’affiche sur la page [!UICONTROL Offres] de [!DNL Target].

[!DNL Target] recherche actuellement [!UICONTROL fragments d’expérience] à importer toutes les dix minutes. Le [!UICONTROL fragment d’expérience] importé doit être disponible dans [!DNL Target] dans les dix minutes qui suivent, mais cette période devrait être réduite à l’avenir.

Le [!UICONTROL fragment d’expérience] est importé dans [!DNL Target] en tant qu’offre HTML ou JSON. La version « principale » du [!UICONTROL fragment d’expérience] reste dans [!DNL AEM]. Vous ne pouvez pas modifier le [!UICONTROL fragment d’expérience] dans [!DNL Target].

Vous pouvez filtrer et rechercher par [!UICONTROL fragments d’expérience HTML] et [!UICONTROL fragments d’expérience JSON] pour vous aider à distinguer les [!UICONTROL types de fragments d’expérience] exportés vers [!DNL Target].

![Filtrer par types de fragments d’expérience : HTML ou JSON dans l’interface utilisateur de Target](/help/main/c-integrating-target-with-mac/aem/assets/fragment-types.png)

Vous pouvez pointer sur un [!UICONTROL fragment d’expérience] dans la liste, puis cliquer sur l’icône [!UICONTROL Afficher] ![Icône Infos](/help/main/assets/icons/InfoOutline.svg) pour afficher des informations supplémentaires sur le [!UICONTROL fragment d’expérience], y compris son [!UICONTROL Nom], son [!UICONTROL Type], son [!UICONTROL Identifiant de l’offre], son [!UICONTROL Chemin de l’offre] et des informations sur les dernières modifications. Cliquez sur [!UICONTROL [!UICONTROL Afficher tous les détails]] pour afficher les activités qui font référence à cette offre.

![Fenêtre contextuelle d’informations sur le fragment d’expérience](/help/main/c-integrating-target-with-mac/aem/assets/xf-info-popup.png)

Vous pouvez utiliser [!UICONTROL les fragments d’expérience] dans les activités [!DNL Target] à l’aide du [compositeur d’expérience visuelle](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC) et du [compositeur d’expérience d’après les formulaires](/help/main/c-experiences/form-experience-composer.md).

>[!TIP]
>
>Utilisez l’intelligence artificielle, le machine learning et les recommandations avec les [!UICONTROL fragments d’expérience] :
>
>* Pour utiliser pleinement la fonctionnalité d’IA et de ML de [!DNL Target], vous pouvez sélectionner [Affectation automatique](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) ou [Ciblage automatique](/help/main/c-activities/auto-target/auto-target-to-optimize.md) lors de la création d’une activité.
>
>* Les [!UICONTROL fragments d’expérience] ne sont pas pris en charge dans les activités [!DNL Recommendations]. Toutefois, pour utiliser les [!UICONTROL fragments d’expérience] pour les recommandations, vous pouvez créer une activité de [!UICONTROL test A/B] (incluant l’[!UICONTROL affectation automatique] et le [!UICONTROL ciblage automatique]) ou une activité de [!UICONTROL ciblage d’expérience] (XT) et [inclure des recommandations en tant qu’offre](/help/main/c-recommendations/recommendations-as-an-offer.md).

**Utiliser [!UICONTROL fragments d’expérience] à l’aide du VEC :**

1. Dans [!DNL Target], lors de la création ou de la modification d’une expérience dans le [Compositeur d’expérience visuelle](/help/main/c-experiences/experiences.md#experiences-overview), cliquez sur l’emplacement de la page où vous souhaitez insérer du contenu [!DNL AEM], puis cliquez sur **[!UICONTROL Remplacer le contenu]** > **[!UICONTROL Fragment d’expérience]** pour afficher la boîte de dialogue [!UICONTROL Fragment d’expérience].

   La boîte de dialogue [!UICONTROL Fragment d’expérience] affiche le contenu créé dans [!DNL AEM] qui est désormais disponible en mode natif dans [!DNL Target].

   >[!NOTE]
   >
   >L’option [!UICONTROL Remplacer le contenu] n’est pas disponible pour les images. Si vous voulez utiliser cette option avec une image, cliquez sur l’élément conteneur qui contient l’image souhaitée.

   ![image experience_fragment_list](/help/main/c-integrating-target-with-mac/aem/assets/experience_fragment_list.png)

1. Sélectionnez le [!UICONTROL fragment d’expérience] souhaité, puis cliquez sur **[!UICONTROL Ajouter]**.
1. Terminez la configuration de l’activité.

   Pour plus d’informations sur la configuration des différents types d’activités, reportez-vous aux rubriques suivantes :

   * **Test A/B :** [création d’un test A/B](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)
   * **Affectation automatique :** [Affectation automatique](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview)
   * **Ciblage automatique :** [ciblage automatique](/help/main/c-activities/auto-target/auto-target-to-optimize.md)
   * **Personnalisation automatisée (AP) :** [Création d’une activité de personnalisation automatisée](/help/main/c-activities/t-automated-personalization/create-ap-activity.md#create-ap-activity)
   * **Ciblage d’expérience (XT) :** [Création d’une activité de ciblage d’expérience](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md#create-xt-activity)
   * **Recommandations dans une activité de test A/B ou de ciblage d’expérience :** [Recommandations en tant qu’offre](/help/main/c-recommendations/recommendations-as-an-offer.md)

   Les [!UICONTROL fragments d’expérience] exportés au format JSON dans [!DNL Target] ne peuvent pas être utilisés dans les activités créées à l’aide du compositeur d’expérience visuelle. Seuls les [!UICONTROL fragments d’expérience] d’HTML sont pris en charge dans les activités basées sur le compositeur d’expérience visuelle. Si vous souhaitez utiliser les [!UICONTROL fragments d’expérience] JSON, utilisez-les dans les activités créées à l’aide du [Compositeur d’expérience d’après les formulaires](/help/main/c-experiences/form-experience-composer.md).

**Utiliser [!UICONTROL Fragments d’expérience] à l’aide du [!UICONTROL Compositeur d’expérience d’après les formulaires] :**

1. Dans [!DNL Target], lors de la création ou de la modification d’une expérience dans le [Compositeur d’expérience d’après les formulaires](/help/main/c-experiences/form-experience-composer.md#form-experience-composer), sélectionnez l’emplacement de la page où vous souhaitez insérer du contenu [!DNL AEM], cliquez sur l’icône **[!UICONTROL Plus de détails]** ( ![Icône Plus de détails](/help/main/assets/icons/MoreSmall.svg) ), puis sélectionnez **[!UICONTROL Modifier le fragment d’expérience]** pour afficher la boîte de dialogue [!UICONTROL Modifier le fragment d’expérience].

   ![image experience_fragment_list](/help/main/c-integrating-target-with-mac/aem/assets/experience_fragment_list.png)

   La boîte de dialogue [!UICONTROL Fragment d’expérience] affiche le contenu créé dans [!DNL AEM] qui est désormais disponible en mode natif dans [!DNL Target].

1. Sélectionnez le [!UICONTROL fragment d’expérience] souhaité, puis cliquez sur **[!UICONTROL Ajouter]**.
1. Terminez la configuration de l’activité.

## Informations supplémentaires

* [!DNL Target] recherche actuellement [!UICONTROL fragments d’expérience] à importer toutes les dix minutes. Le [!UICONTROL fragment d’expérience] importé doit être disponible dans [!DNL Target] dans les dix minutes qui suivent, mais cette période devrait être réduite à l’avenir.
* Le [!UICONTROL fragment d’expérience] est importé dans [!DNL Target] en tant qu’offre HTML ou JSON. La version « principale » du [!UICONTROL fragment d’expérience] reste dans [!DNL AEM]. Vous ne pouvez pas modifier le [!UICONTROL fragment d’expérience] dans [!DNL Target].
* Vous ne pouvez pas créer de [!UICONTROL fragments d’expérience] à l’aide de [!DNL Adobe Developer]. Créez [!UICONTROL des fragments d’expérience] à l’aide d’AEM, comme expliqué ci-dessus.
* Si vous mettez à jour votre [!UICONTROL fragment d’expérience] dans AEM, le [!UICONTROL fragment d’expérience] doit être publié et exporté vers [!DNL Target] de nouveau, afin que [!DNL Target] puisse utiliser les dernières modifications.

## Suppression de bibliothèques clientes et d’HTML superflues des [!UICONTROL fragments d’expérience] exportés vers [!UICONTROL Target]

Lors de l’utilisation d’offres de [!UICONTROL fragment d’expérience] avec [!DNL Target] sur une page fournie par AEM, la page ciblée contient déjà les bibliothèques clientes nécessaires. Notez également que les éléments HTML superflus dans l’offre ne sont pas non plus nécessaires.

Parfois, des pages HTML entières encapsulent le [!UICONTROL fragment d’expérience] et entraînent des problèmes. Assurez-vous que le [!UICONTROL fragment d’expérience] est une petite partie d’HTML et non une page HTML complète avec HTML, HEAD, BODY, etc.

Pour plus d’informations, consultez l’article de blog suivant : [AEM 6.5 : suppression des bibliothèques clientes des [!UICONTROL fragments d’expérience] exportés vers Target](https://www.linkedin.com/pulse/aem-65-removing-clientlibs-from-experience-fragments-exported-haser/){target=_blank}.

## Vidéo de formation : utilisation des [!UICONTROL fragments d’expérience] AEM avec [!DNL Adobe Target]

La vidéo suivante vous explique comment configurer et utiliser [!UICONTROL les fragments d’expérience] :

>[!VIDEO](https://video.tv.adobe.com/v/38081?captions=fre_fr)

>[!NOTE]
>
>La fonctionnalité de lien profond [!DNL AEM] évoquée à 4:54 a été supprimée.

Pour plus d’informations, voir [Utilisation de [!UICONTROL fragments d’expérience] avec Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/personalization/experience-fragment-target-offer-feature-video-use.html?lang=fr) sur la page *Vidéos et tutoriels AEM Sites*.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-experience-fragments-aem.md}}
