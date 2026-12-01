---
keywords: spa vec;triggerView;vues;at.js 2.x;react;applications d’une seule page
description: Découvrez comment installer at.js 2.x et appeler triggerView() sur les vues d’une application monopage afin que les marketeurs puissent les utiliser dans le compositeur d’expérience visuelle d’Adobe [!DNL Target].
title: Implémenter des vues pour le VEC SPA
feature: Visual Experience Composer (VEC)
role: Developer
level: Experienced
exl-id: 2eadb51c-4532-44af-8489-af74e9c8d130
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
source-wordcount: '604'
ht-degree: 4%
---
# Implémenter des vues pour le VEC SPA {#implement-views}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment installer at.js 2.x et appeler `triggerView()` sur les vues d’une application monopage, afin que les marketeurs puissent les utiliser dans le [!DNL Adobe Target] **[!UICONTROL Compositeur d’expérience visuelle]** (VEC).

>[!ENDSHADEBOX]

Le VEC détecte uniquement les vues définies dans le code de la SPA. Cette configuration de développeur ponctuelle met les vues à la disposition des spécialistes marketing, qui les utilisent ensuite pour exécuter des tests A/B et XT dans le compositeur d’expérience visuelle.

## Installation d’at.js 2.x

at.js 2.x a été développé en tenant compte des SPA. Les versions antérieures d’at.js ne prennent pas en charge les vues et le VEC pour les SPA.

Téléchargez at.js 2.x à partir de l’interface [!DNL Target] dans **[!UICONTROL Administration]** > **[!UICONTROL Implémentation]**.

![Boîte de dialogue Détails de mise en œuvre](/help/main/c-experiences/assets/imp-200.png)

at.js 2.x peut également être déployé par le biais de balises dans [Adobe Experience Platform](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/implement-target-using-adobe-launch.html?lang=fr){target=_blank}. Toutefois, l’extension [!DNL Adobe Target] pour les balises n’est actuellement pas à jour ni prise en charge.

## Appel de triggerView() sur chaque vue {#trigger-view}

Une fois les vues de la SPA qui exécutent un test A/B ou XT définies, appelez la fonction [triggerView()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-triggerview-atjs-2.html){target=_blank} d’at.js 2.x pour chaque vue, avec le nom de la vue transmis en tant que paramètre. Cet appel permet aux spécialistes marketing de concevoir et d’exécuter des tests pour ces vues dans le compositeur d’expérience visuelle.

Lorsque `triggerView()` n’est pas appelé pour une vue, le compositeur d’expérience visuelle ne détecte pas cette vue. Les marketeurs ne peuvent donc pas l’utiliser dans un test A/B ou XT.

**`adobe.target.triggerView(viewName, options)`**

La fonction utilise deux paramètres :

* `viewName` (chaîne, obligatoire) : toute chaîne qui représente la vue. Ce nom s’affiche dans le panneau **[!UICONTROL Modifications]** du compositeur d’expérience visuelle, où les marketeurs créent des actions et exécutent leurs activités A/B et XT. Le nom doit respecter les règles suivantes :

  * Il ne comporte pas d’espaces de fin et n’est pas vide.
  * Il est unique pour toutes les pages.
  * Elle ne commence ni ne se termine par `/` (voir l&#39;avertissement ci-dessous).
  * La même vue n’est pas déclenchée plusieurs fois de suite avec l’option `{page: true}`.

* `options` (objet, facultatif) : contient l&#39;option suivante :

  * `page` (booléen, facultatif) : contrôle si l’appel compte comme une impression. Le tableau suivant répertorie les valeurs.

>[!WARNING]
>
>Le nom de la vue est généralement extrait du chemin d&#39;URL et « home » et « `/home` » sont des noms de vue différents.

| Valeur `page` | Effet |
|---|---|
| **TRUE** (par défaut) | Des notifications sont envoyées aux serveurs Edge pour incrémenter le nombre d’impressions. |
| **FALSE** | Les notifications ne sont pas envoyées pour incrémenter le nombre d’impressions. Utilisez cette valeur pour effectuer le rendu uniquement d’un composant d’une page avec une offre. |

Les exemples suivants appellent `triggerView()` dans React pour l’hypothétique SPA d’e-commerce.

+++ Site d’accueil

Pour exécuter des tests A/B sur l’ensemble du site d’accueil, la vue peut être nommée « accueil », qui est extraite de l’URL.

![Site d’accueil dans React](/help/main/c-experiences/assets/react1.png)

```javascript
function targetView() {
  var viewName = window.location.hash; // or use window.location.pathName if router works on path and not hash

  viewName = viewName || 'home'; // view name cannot be empty

  // Sanitize viewName to get rid of any trailing symbols derived from URL
  if (viewName.startsWith('#') || viewName.startsWith('/')) {
    viewName = viewName.substr(1);
  }

  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

// react router v4
const history = syncHistoryWithStore(createBrowserHistory(), store);
history.listen(targetView);

// react router v3
<Router history={hashHistory} onUpdate={targetView} >
```

+++

+++ Site du produit

Pour personnaliser la deuxième ligne du site de produits, par exemple en changeant la couleur de l&#39;étiquette de prix en rouge après qu&#39;un visiteur clique sur **[!UICONTROL Charger plus]**, la Vue est déclenchée lorsque l&#39;utilisateur clique sur ce bouton.

![Site de produits dans React](/help/main/c-experiences/assets/react4.png)

```javascript
function targetView(viewName) {
  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

class Products extends Component {
  render() {
    return (
      <button type="button" onClick={this.handleLoadMoreClicked}>Load more</button>
    );
  }

  handleLoadMoreClicked() {
    var page = this.state.page + 1; // assuming page number is derived from component's state
    this.setState({page: page});
    targetView('PRODUCTS-PAGE-' + page);
  }
}
```

+++

+++ Passage en caisse

Pour personnaliser le contenu en fonction des préférences de diffusion sélectionnées, une vue est créée pour chaque préférence : « Diffusion normale » lorsque **[!UICONTROL Diffusion normale]** est sélectionnée et « Diffusion express » lorsque **[!UICONTROL Diffusion express]** est sélectionnée.

![Extraire dans React](/help/main/c-experiences/assets/react6.png)

```javascript
function targetView(viewName) {
  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

class Checkout extends Component {
  render() {
    return (
      <div onChange={this.onDeliveryPreferenceChanged}>
        <label>
          <input type="radio" id="normal" name="deliveryPreference" value={"Normal Delivery"} defaultChecked={true}/>
          <span> Normal Delivery (7-10 business days)</span>
        </label>

        <label>
          <input type="radio" id="express" name="deliveryPreference" value={"Express Delivery"}/>
          <span> Express Delivery* (2-3 business days)</span>
        </label>
      </div>
    );
  }
  onDeliveryPreferenceChanged(evt) {
    var selectedPreferenceValue = evt.target.value;
    targetView(selectedPreferenceValue);
  }
}
```

+++

Une fois les vues implémentées, les marketeurs peuvent créer des activités pour elles. Pour plus d’informations, voir [Créer des activités dans le compositeur d’expérience visuelle](/help/main/c-experiences/spa-visual-experience-composer.md#create-spa-activities).

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-implement-views.md}}
