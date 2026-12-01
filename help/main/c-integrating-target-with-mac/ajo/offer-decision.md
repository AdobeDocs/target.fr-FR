---
keywords: options du compositeur d’expérience visuelle;options du compositeur d’expérience;options d’expérience;décision d’offre;offer decisioning;ajo;parcours optimizer
description: Découvrez comment ajouter une décision d’offre créée dans [!DNL Adobe Journey Optimizer] à une activité.
title: Utilisation des décisions d’offre
feature: Integrations
role: User
level: Intermediate
exl-id: cec46d5c-bb5e-4cc9-8785-370f158d3f8e
badge: label="Hérité" type="Informative"
TQID: https://experienceleague.adobe.com/xEae4As4rNbPv-an3Iu8PCMzxftSAmN4iu0PEq6VDFQ
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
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
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '1008'
ht-degree: 2%
---
# Utilisation des décisions d’offre {#offer-decision}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment ajouter une décision d’offre créée dans [!DNL Adobe Journey Optimizer] à une activité [!DNL Target], y compris les exigences, les exemples de cas d’utilisation et les limitations.

>[!ENDSHADEBOX]

[!DNL Adobe Target] avec [!DNL Adobe Journey Optimizer] décisions d’offre détermine et diffuse la meilleure offre suivante aux visiteurs sur le web et les appareils mobiles.

Les décisions d’offre créées dans [!DNL Adobe Journey Optimizer] peuvent être ajoutées aux activités [!DNL Target] (test A/B manuel **[!UICONTROL 3&rbrace; ou**&#x200B;[!UICONTROL &#x200B; Ciblage d’expérience &#x200B;]&#x200B;**) à l’aide du**&#x200B;[!UICONTROL &#x200B; compositeur d’expérience visuelle &#x200B;]&#x200B;**(VEC) ou du**&#x200B;[!UICONTROL &#x200B; compositeur basé sur les formulaires &#x200B;]&#x200B;**, pour tester et diffuser des offres personnalisées aux visiteurs sur les canaux entrants optimisés par [!DNL Target].]**

Pour plus d’informations sur [!DNL Adobe Journey Optimizer] et les décisions d’offre, voir [Prise en main de Journey Optimizer](https://experienceleague.adobe.com/docs/journey-optimizer/using/get-started/get-started.html?lang=fr) et [À propos de la gestion des décisions](https://experienceleague.adobe.com/docs/journey-optimizer/using/offer-decisioning/get-started-decision/starting-offer-decisioning.html?lang=fr).

## Conditions {#requirements}

Les exigences suivantes s’appliquent à l’utilisation des décisions d’offre dans [!DNL Target].

| Exigence | Détails |
|---|---|
| Mise en œuvre | Implémentation de [!DNL Adobe Target Standard] ou [!DNL Adobe Target Premium] à l’aide du [SDK Web Adobe Experience Platform](https://experienceleague.corp.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=fr){target=_blank}. La fonctionnalité n’est pas disponible lorsque [!DNL Target] est implémenté avec at.js ou d’autres SDK [!DNL Target]. |
| [!DNL Adobe Journey Optimizer] | [!DNL Adobe Journey Optimizer Ultimate] (AJO + Offer Decisioning) ou [!DNL Adobe Experience Platform] et le module complémentaire de service applicatif **[!UICONTROL Offer Decisioning]**. |
| Types d’activités | L’intégration [!DNL Target]/[!DNL Adobe Journey Optimizer] prend uniquement en charge les [activités de **[!UICONTROL test A/B]**](/help/main/c-activities/t-test-ab/test-ab.md#types) et [**[!UICONTROL ciblage d’expérience]**](/help/main/c-activities/t-experience-target/experience-target.md) (XT) manuelles. La fonctionnalité n’est pas disponible pour d’autres types d’activités. |

## Exemples de cas d’utilisation {#sample-use-cases}

Les exemples suivants montrent comment l’intégration [!DNL Target]/[!DNL Adobe Journey Optimizer] peut être utilisée pour diffuser les décisions d’offre dans les activités [!DNL Target].

### Marchandisage sportif

Un spécialiste marketing d’une ligue sportive souhaite personnaliser le contenu de la page d’accueil (sur les sites web mobile et de bureau). Le contenu est personnalisé en fonction de plusieurs dimensions et une offre de franchise liée aux achats est présentée. Les dimensions sont les suivantes :

* L&#39;équipe préférée du visiteur
* Activité récente d’un athlète ou d’un joueur (par exemple, mouvement d’équipe, mise à jour de contrat ou blessures)

Par exemple, une expérience personnalisée est fournie pour chacune des régions suivantes : Dortmund, Francfort et Bochum, ainsi que pour les utilisateurs qui sont des fans implicites et explicites de ces équipes. En tant que mesures, le marketeur examine les visites et les clics sur le site de marchandisage.

Le marketeur conçoit une activité de **[!UICONTROL Test A/B]** (partage 50/50) entre l&#39;expérience par défaut et l&#39;expérience personnalisée (qui inclut une décision d&#39;offre avec des offres pour chaque région et équipe). Cette activité détermine la conversion et l’effet élévateur pour l’expérience personnalisée par rapport au contrôle.

### Plateformes de streaming de jeux

Un spécialiste marketing d’une organisation de jeux souhaite proposer une offre personnalisée pour une plateforme de streaming de jeux aux utilisateurs d’ordinateurs et de téléphones mobiles provenant de différentes régions : Allemagne, France, Mexique et Brésil. Lorsqu’un visiteur accède au site web de bureau ou mobile à partir de l’une de ces zones géographiques, une offre de diffusion en continu du jeu est diffusée dans la langue locale et avec un prix correspondant dans la devise locale.

Dans [!DNL Adobe Journey Optimizer], une offre de page d’accueil personnalisée héroïque peut être créée pour chacune des zones géographiques ciblées, ainsi qu’une offre de secours avec un héros de page d’accueil par défaut. Une décision d’offre qui incorpore ces offres et leurs règles d’éligibilité peut ensuite être créée. Ensuite, dans [!DNL Target], une activité [!DNL Experience Targeting] (XT) peut être créée et cette décision d’offre peut être insérée dans le site web de bureau ou mobile pour offrir une expérience personnalisée aux visiteurs et visiteuses.

## Créer une expérience qui utilise une décision d’offre {#create-experience}

Pour tester et diffuser des offres personnalisées, ajoutez une décision d’offre à une expérience d’une activité [!DNL Target].

1. Lors de la modification ou de la création d’une activité **[!UICONTROL Test A/B]** ou **[!UICONTROL Ciblage d’expérience]** (XT) manuelle dans le **[!UICONTROL Compositeur d’expérience visuelle]** (VEC), cliquez sur un élément de page pour afficher le menu [options](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md).

   Menu ![Options du compositeur d’expérience visuelle](assets/options-menu1.png)

   >[!NOTE]
   >
   >Une expérience qui utilise **[!UICONTROL Décisions d’offre]** peut également être créée dans le [**[!UICONTROL Compositeur d’expérience d’après les formulaires]**](/help/main/c-experiences/form-experience-composer.md).

1. Cliquez sur **[!UICONTROL Remplacer le contenu]**, puis sur **[!UICONTROL Décision d&#39;offre]**.

   L’option **[!UICONTROL Décision d’offre]** est disponible uniquement lors de la modification ou de la création d’activités [de **[!UICONTROL test A/B manuel]**](/help/main/c-activities/t-test-ab/test-ab.md#types) ou [**[!UICONTROL de ciblage d’expérience]**](/help/main/c-activities/t-experience-target/experience-target.md) (XT). Cette option n’est pas disponible pour les autres types d’activités. Les options disponibles dans le menu varient en fonction de l’élément sélectionné.

   Menu ![Options du compositeur d’expérience visuelle](assets/options-menu.png)

1. Dans le rail **[!UICONTROL Ajouter une décision d’offre]** sur le côté droit du compositeur d’expérience visuelle, sélectionnez le sandbox souhaité, puis cliquez sur **[!UICONTROL Sélectionner la décision d’offre]**.

   Un [sandbox](https://experienceleague.adobe.com/docs/experience-platform/sandbox/ui/overview.html?lang=fr){target=_blank} dans [!DNL Adobe Experience Platform] partitionne une instance dans des environnements virtuels. Par exemple, un environnement de production et un environnement d’évaluation peuvent exister. Un [emplacement](https://experienceleague.adobe.com/docs/journey-optimizer/using/offer-decisioning/create-components/creating-placements.html?lang=fr){target=_blank} dans [!DNL Adobe Journey Optimizer] permet de s’assurer que le contenu d’offre approprié s’affiche au bon endroit.

   ![Listes déroulantes Sandbox et Emplacements dans la boîte de dialogue Ajouter une décision d’offre](/help/main/c-integrating-target-with-mac/ajo/assets/sandbox-placement.png)

1. Sélectionnez l’emplacement et la décision d’offres de votre choix, puis cliquez sur **[!UICONTROL Ajouter]**.

   ![Boîte de dialogue Sélectionner la décision d’offre](/help/main/c-integrating-target-with-mac/ajo/assets/select-offer-decision.png)

1. Le site web s’affiche dans le compositeur d’expérience visuelle, où la décision d’offre nouvellement créée s’affiche dans le rail **[!UICONTROL Modifications]**. Il est possible de cliquer sur une offre sous **[!UICONTROL Aperçu de l’offre]** au bas du rail **[!UICONTROL Décision d’offre]** pour examiner la décision d’offre.

   <!--You can examine the various offers contained in the offer by clicking the appropriate icon at the bottom of the [!UICONTROL Offer Preview] dialog box, including the fallback offer. A fallback offer is the default offer displayed when a visitor is not eligible for any of the personalized offers in the collection.-->

   ![Aperçu de l’offre](assets/offer-preview2.png)

1. Terminez la création de l’activité en suivant les étapes **[!UICONTROL Ciblage]** et **[!UICONTROL Objectifs et paramètres]** du workflow en trois parties.

   >[!IMPORTANT]
   >
   >Pour vous assurer que l&#39;activité [!DNL Target] est personnalisée, assurez-vous que les dates de début et de fin de l&#39;activité actuelle sont synchronisées avec les dates de début et de fin de la décision d&#39;offre dans [!DNL Adobe Journey Optimizer]. Si les dates de début et de fin [!DNL Target] se trouvent en dehors de la période de la décision d’offre, le contenu [!DNL Target] par défaut s’affiche pour les visiteurs.

## Remarques et limitations {#limitations}

Tenez compte des informations suivantes lorsque vous utilisez des décisions d’offre :

* [[!UICONTROL Analytics comme source de création de rapports]](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T) ne peut pas être utilisé lorsque des décisions d’offre sont utilisées dans une activité. Choisissez [!DNL Target] comme source de création de rapports sur la page **[!UICONTROL Objectifs et paramètres]** lors de la configuration de l’activité si les décisions d’offre sont utilisées dans l’activité.
* Les offres avec le type de contenu texte/html ne prennent pas en charge la diffusion de contenu deliveryURL. L’URL de diffusion est prise en charge uniquement par le [compositeur d’expérience d’après les formulaires](/help/main/c-experiences/form-experience-composer.md), où le client est chargé de récupérer et de composer explicitement le contenu.
* Les rapports [!DNL Target] ne fournissent pas de rapports au niveau de la décision d’offre.
* La visualisation de [liens d’assurance qualité](/help/main/c-activities/c-activity-qa/activity-qa.md) pour les [!DNL Target] expériences contenant des décisions d’offre affecte le capping de la fréquence défini dans [!DNL Adobe Journey Optimizer] pour ces décisions d’offre.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-ajo-offer-decision.md}}
