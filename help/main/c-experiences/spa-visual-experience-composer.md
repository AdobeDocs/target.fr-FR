---
keywords: vec pour application d’une seule page;react;angular;react.js;compositeur d’expérience visuelle pour application d’une seule page;options du compositeur d’expérience pour application d’une seule page;applications d’une seule page;application d’une seule page;spa;options du compositeur mobile;vue cible
description: Découvrez comment utiliser le VEC SPA dans Adobe [!DNL Target] pour créer des tests et personnaliser le contenu des SPA vous-même sans dépendances de développement continu.
title: Prise en main du compositeur d’expérience visuelle pour SPA
feature: Visual Experience Composer (VEC)
role: User, Developer
level: Experienced
exl-id: fd3dcfaa-e5c6-45a1-8229-9c206562e5b0
TQID: 'https://experienceleague.adobe.com/SilMhoqEp7o5GvyO2vzBt83e8EmiULUvo14Y-E-PcJA'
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
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 1379069678c1705b3268c68de6c1999878eebd78
workflow-type: tm+mt
source-wordcount: '1030'
ht-degree: 13%
---
# Prise en main du compositeur d’expérience visuelle pour SPA {#spa-vec}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment utiliser le [!DNL Adobe Target] **[!UICONTROL compositeur d’expérience visuelle]** (VEC) pour créer des activités de test A/B et de ciblage d’expérience sur des applications monopages.

>[!ENDSHADEBOX]

Le **[!UICONTROL compositeur d’expérience visuelle]** (VEC) permet aux marketeurs de créer eux-mêmes des activités et de personnaliser des expériences sur des applications multi-pages traditionnelles, via la mbox globale de [!DNL Adobe Target]. Cette approche repose sur la récupération des offres au chargement de la page ou par le biais d’appels au serveur ultérieurs, ce qui introduit une latence, comme illustré dans le diagramme suivant. Pour les applications monopages (SPA), cette latence dégrade l’expérience utilisateur et les performances des applications.

![Cycle de vie traditionnel par rapport au cycle de vie d’une application d’une seule page](/help/main/c-experiences/assets/trad-vs-spa.png)

Le compositeur d’expérience visuelle (VEC) pour applications d’une seule page (SPA) permet aux marketeurs de créer des tests et de personnaliser le contenu sans dépendances de développement continu. Il peut être utilisé pour créer des activités de [test A/B](/help/main/c-activities/t-test-ab/test-ab.md) et de [ciblage d’expérience](/help/main/c-activities/t-experience-target/experience-target.md) (XT) sur des frameworks populaires, tels que React et Angular.

## Vues et applications sur une seule page {#spa-views}

Le compositeur d’expérience visuelle (VEC) pour les SPA repose sur un concept appelé Vues : un groupe logique d’éléments visuels qui constituent ensemble une expérience SPA. Une SPA est considérée comme passant par les vues, au lieu des URL, en fonction des interactions utilisateur. Une vue peut représenter l&#39;ensemble d&#39;un site ou un groupe d&#39;éléments visuels au sein d&#39;un site.

Le tableau suivant répertorie les exemples de vues d’un hypothétique site d’e-commerce implémenté dans React. Les liens ouvrent le site de démonstration dans un nouvel onglet du navigateur.

<table>
<thead><tr><th>Page</th><th>Ce que couvre la vue</th><th>Nom de la vue</th><th>Exemple</th></tr></thead>
<tbody>
<tr><td>Site d’accueil</td><td>L'ensemble du site d'accueil, qui comprend une image de héros qui promeut une vente de Pâques et les produits les plus récents.</td><td><code>home</code></td><td><img src="/help/main/c-experiences/assets/home.png" alt="Capture d’écran du site principal" width="600"></td></tr>
<tr><td>Site du produit</td><td>L'intégralité de la page de produits ou les quatre produits affichés sur cette page lorsqu'ils sont regroupés sous la forme d'une vue.</td><td><code>products</code></td><td><img src="/help/main/c-experiences/assets/product-site.png" alt="Capture d’écran du site de produit" width="600"><img src="/help/main/c-experiences/assets/product-site-2.png" alt="Capture d’écran du site de produits avec les quatre produits regroupés en tant que Vue" width="600"></td></tr>
<tr><td>Site de produits après avoir cliqué sur <strong>Charger plus</strong></td><td>Uniquement la deuxième ligne de produits. L’URL ne change pas.</td><td><code>PRODUCTS-PAGE-2</code></td><td><img src="/help/main/c-experiences/assets/product-site-3.png" alt="Capture d’écran du site de produits avec la deuxième ligne de produits." width="600"></td></tr>
<tr><td>Passage en caisse</td><td>Les options de diffusion (diffusion normale ou diffusion express).</td><td><code>View Delivery Preferences</code></td><td><img src="/help/main/c-experiences/assets/checkout.png" alt="Capture d’écran de passage en caisse" width="600"></td></tr>
<tr><td>Passage en caisse avec <strong>Diffusion normale</strong> sélectionnée</td><td>Une vue pour chaque préférence de diffusion, afin de personnaliser le contenu en fonction de la sélection.</td><td><code>Normal Delivery</code></td><td><img src="/help/main/c-experiences/assets/checkout-normal.png" alt="Capture d’écran de passage en caisse avec diffusion normale sélectionnée" width="600"></td></tr>
<tr><td>Passage en caisse avec <strong>livraison express</strong> sélectionnée</td><td>Une vue pour chaque préférence de diffusion, afin de personnaliser le contenu en fonction de la sélection.</td><td><code>Express Delivery</code></td><td><img src="/help/main/c-experiences/assets/checkout-express.png" alt="Capture d’écran de passage en caisse avec diffusion express sélectionnée" width="600"></td></tr>
</tbody>
</table>

Grâce à ces vues, les spécialistes du marketing peuvent exécuter un test A/B pour déterminer si le fait de changer la couleur d&#39;un bouton du bleu au rouge lorsque **[!UICONTROL Diffusion express]** est sélectionnée augmente les conversions, par rapport au fait de conserver le bouton bleu pour les deux options de diffusion.

## Configurer et utiliser le VEC SPA {#spa-vec-workflow}

L’utilisation du compositeur d’expérience visuelle sur une application monopage implique une configuration unique du développeur, suivie de la création d’activités par les spécialistes marketing. Les pages suivantes décrivent la configuration du développeur et les scénarios avancés, tandis que la section suivante décrit comment créer des activités :

* [Implémenter des vues pour le VEC SPA](/help/main/c-experiences/spa-implement-views.md) : installez at.js 2.x et appelez `triggerView()` pour chaque vue.
* [Rubriques avancées pour le VEC SPA](/help/main/c-experiences/spa-advanced-topics.md) : récupérez les vues avec des données de profil à jour, utilisez Analytics for Target (A4T) et configurez les paramètres de diffusion de page.

## Créer des activités dans le VEC {#create-spa-activities}

Lorsque `adobe.target.triggerView()` est implémenté sur la SPA avec les noms d’affichage transmis en tant que paramètres (voir [Implémenter des affichages pour le compositeur d’expérience visuelle de SPA](/help/main/c-experiences/spa-implement-views.md)), le compositeur d’expérience visuelle détecte ces affichages et les utilisateurs peuvent créer des actions et des modifications pour leurs activités A/B ou XT.

>[!NOTE]
>
>Le compositeur d’expérience visuelle pour les SPA est le même que celui utilisé sur les pages web normales. Des fonctionnalités supplémentaires sont disponibles à l’ouverture d’une SPA qui implémente `triggerView()`.

Deux améliorations ont été apportées au panneau [Modifications](/help/main/c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md) et aux actions pour permettre au VEC de fonctionner avec des SPA.

* **Panneau Modifications :** le panneau **[!UICONTROL Modifications]** capture les actions créées pour une vue et regroupe toutes les actions d’une vue sous cette vue.
* **Actions :** cliquer sur une action met en surbrillance l&#39;élément du site auquel l&#39;action s&#39;applique. Chaque action créée sous une Vue comporte un menu qui s&#39;ouvre avec les **[!UICONTROL Plus]** (**...**) , avec les options affichées dans la capture d’écran suivante.

![Panneau Modifications](/help/main/c-experiences/assets/modifications.png)

| Option | Description |
| --- | --- |
| Info | Affiche les détails de cette action. |
| Modifier | Modifie directement les propriétés de l’action. |
| Appliquer à d’autres vues | Applique l’action à une ou plusieurs vues qui existent dans le panneau **[!UICONTROL Modifications]** ou à une ou plusieurs vues qui ont été parcourues et auxquelles vous avez accédé dans le compositeur d’expérience visuelle. L’action ne doit pas nécessairement exister dans le panneau **[!UICONTROL Modifications]**.<br>**Remarque** : après cette opération, accédez à l’affichage dans le VEC avec **[!UICONTROL Parcourir]** pour vérifier si l’action est valide. Une erreur s&#39;affiche lorsque l&#39;action ne peut pas être appliquée à la vue. |
| Supprimer la modification | Supprime l’action. |

>[!NOTE]
>
>De nombreuses actions peuvent être effectuées avant le chargement de la page dans le compositeur d’expérience visuelle, ou même lorsque le chargement de la page échoue. Les actions qui ne peuvent pas être modifiées avant le chargement du site sont désactivées dans l’interface.

Pour des scénarios plus avancés, consultez [Rubriques avancées pour le VEC SPA](/help/main/c-experiences/spa-advanced-topics.md).

## Activités prises en charge

| Type d’activité | Pris en charge ? |
| --- | --- |
| [Test A/B](/help/main/c-activities/t-test-ab/test-ab.md) | Oui |
| [Recommandations en tant qu’offre](/help/main/c-recommendations/recommendations-as-an-offer.md)<br>dans les activités de test A/B et de ciblage d’expérience (XT) | Oui |
| [affectation automatique](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Oui |
| [Ciblage d’expérience](/help/main/c-activities/t-experience-target/experience-target.md) | Oui |
| [Test multivarié](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Non |
| [ciblage automatique](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | Non |
| [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | Non |
| [Recommandations](/help/main/c-recommendations/recommendations.md) | Non |

Le VEC SPA ne prend pas en charge le ciblage automatique, mais les activités A/B de ciblage automatique peuvent toujours être exécutées sur un site où at.js 2.x est installé et `triggerView()` est implémenté.

## Intégrations prises en charge

| Intégration | Pris en charge ? |
| --- | --- |
| [Analytics for Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) | Oui |
| [Audiences Experience Cloud](/help/main/c-integrating-target-with-mac/mmp.md) | Oui |
| [Attributs du client](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/customer-attributes.html?lang=fr){target=_blank} | Oui |
| [Fragments d’expérience AEM](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md) | Oui |

## Fonctionnalités prises en charge {#supported-features}

| Fonctionnalité | Pris en charge ? |
| --- | --- |
| [Espaces de travail et propriétés](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) | Oui |
| [Liens d’assurance qualité](/help/main/c-activities/c-activity-qa/activity-qa.md) | Oui |
| [Compositeur d’expérience d’après les formulaires](/help/main/c-experiences/form-experience-composer.md) | Non |
| [Code personnalisé &#x200B;](/help/main/c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md) | Oui |
| [Options du compositeur d’expérience visuelle](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md) | Toutes |
| [Suivi des clics](/help/main/c-activities/r-success-metrics/click-tracking.md) | Oui |
| [Diffusion multi-activité](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md) | Oui |

## Vidéo de formation : utilisation du compositeur d’expérience visuelle pour les applications monopages dans Adobe Target

>[!VIDEO](https://video.tv.adobe.com/v/34769?captions=fre_fr)

Pour plus d’informations, consultez [Utilisation du compositeur d’expérience visuelle pour les applications monopages (SPA VEC) dans Adobe Target](https://helpx.adobe.com/target/kt/using/visual-experience-composer-for-single-page-applications-feature-video-use.html).

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-visual-experience-composer.md}}
