---
keywords: options du compositeur d’expérience visuelle;options du compositeur d’expérience;options d’expérience;modifier le texte;modifier le html;modifier le texte/html;modifier la couleur d’arrière-plan;insérer un élément;modifier le lien;lien du compositeur d’expérience visuelle;modifier la classe css;modifier la classe css;permuter l’offre;permuter l’image;permuter l’image;supprimer l’élément;supprimer l’élément;masquer l’élément;réorganiser;déplacer l’élément;redimensionner l’élément;redimensionner l’élément;développer l’élément;élargir la sélection;naviguer sur le lien;naviguer;lien;annuler;lien;annuler;rétablir;annuler;annuler;annuler;annuler;annuler les événements personnalisés;événements personnalisés;événements personnalisés;composants web
description: Explorez les options disponibles dans le [!DNL Adobe Target] [!UICONTROL compositeur d’expérience visuelle] (VEC).
title: Options du compositeur d’expérience visuelle
feature: Visual Experience Composer (VEC)
role: User
level: Intermediate
exl-id: 50993d6c-5025-488a-8b33-9ed7c142de6e
TQID: 'https://experienceleague.adobe.com/pC9GSE2Uf3f-WCG72O6gUxVwgYY18y6frQ0VCk-jvpA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '2045'
ht-degree: 3%
---
# [!UICONTROL Options du compositeur d’expérience visuelle] {#vec-options}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez les options du [!DNL Adobe Target] **[!UICONTROL compositeur d’expérience visuelle]** (VEC) mis à jour : les rails, la zone de travail **[!UICONTROL Conception]**, les options de modification des images, du texte et d’HTML, ainsi que le chemin d’accès DOM.

>[!ENDSHADEBOX]

Le **[!UICONTROL compositeur d’expérience visuelle]** mis à jour (VEC) a été introduit dans la version 25.2.1 de [!DNL Adobe Target Standard/Premium]. Cette page décrit son interface et les options qu’elle propose.

>[!TIP]
>
>Pour découvrir en quoi le compositeur d’expérience visuelle mis à jour diffère du compositeur d’expérience visuelle hérité, consultez [Modifications du compositeur d’expérience visuelle](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md).

>[!IMPORTANT]
>
>Le **[!UICONTROL compositeur d’expérience visuelle]** mis à jour nécessite l’extension [!DNL Adobe Experience Cloud] [[!UICONTROL Visual Editing Helper]](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md), disponible sur [!DNL Chrome Web Store].

Le compositeur d’expérience visuelle s’ouvre lorsqu’une activité est créée ou modifiée.

![Compositeur d’expérience visuelle](/help/main/c-experiences/c-visual-experience-composer/assets/new-vec.png)

## Présentation de l’interface utilisateur du compositeur d’expérience visuelle

Les sections suivantes décrivent les options du compositeur d’expérience visuelle mis à jour pour une activité de test **[!UICONTROL A/B]**. Les options disponibles varient selon le type d’activité.

### Rail [!UICONTROL Expériences]

Le rail **[!UICONTROL Expériences]**, situé sur le côté gauche du VEC, gère les expériences de l’activité : il les affiche, les crée, les renomme et les supprime.

![Rail Expériences](/help/main/c-experiences/c-visual-experience-composer/assets/experiences-panel.png)

Les options suivantes sont disponibles dans le rail **[!UICONTROL Expériences]** :

* **Afficher une expérience** : cliquez sur l’expérience pour l’afficher dans la zone de travail de **[!UICONTROL Conception]**.
* **Ajouter une expérience** : cliquez sur l’icône **[!UICONTROL Ajouter]** ( ![Ajouter une icône](/help/main/assets/icons/Add.svg) ) pour créer une expérience, puis configurez-la selon vos besoins.
* **Renommer une expérience** : cliquez sur l’icône **[!UICONTROL Renommer]** ( ![Icône Renommer](/help/main/assets/icons/Rename.svg) ) pour afficher la boîte de dialogue **[!UICONTROL Renommer l’expérience]**. Indiquez le nouveau nom, puis cliquez sur **[!UICONTROL Enregistrer]**.
* **Dupliquer, supprimer ou rediriger une expérience** : cliquez sur l’icône **[!UICONTROL Plus d’actions]** ( ![Icône Plus d’actions](/help/main/assets/icons/MoreSmall.svg) ), puis choisissez **[!UICONTROL Dupliquer]**, **[!UICONTROL Supprimer]** ou **[!UICONTROL Rediriger vers l’URL]**.

### Paramètres/configuration de l’activité {#settings}

Cliquez sur l’icône **[!UICONTROL Configurer]** ( ![Icône Configurer](/help/main/assets/icons/Setting.svg) ) en haut de la zone de travail **[!UICONTROL Conception]** pour afficher le menu des propriétés de l’activité.

![Options de configuration des activités](/help/main/c-experiences/c-visual-experience-composer/assets/configure-options.png)

Les options disponibles sont les suivantes :

* **[!UICONTROL Propriétés]** : attribuez des propriétés à l’activité ou supprimez des propriétés. **[!UICONTROL Propriétés]** est une fonctionnalité [[!DNL Target Premium]](/help/main/c-intro/intro.md#premium). Pour plus d’informations, voir [Autorisations des utilisateurs d’Enterprise](/help/main/administrating-target/c-user-management/property-channel/property-channel.md).
* **[!UICONTROL Diffusion de pages]** : diffusez la même expérience sur des pages similaires du site. Cette option convient aux pages qui partagent un modèle ou des éléments similaires, à des fins de test de variations dans des éléments de page à structure similaire ou sur un domaine entier. Pour plus d’informations, voir [Inclure la même expérience sur des pages similaires](/help/main/c-experiences/c-visual-experience-composer/temtest.md).
* **[!UICONTROL Préférences du site]** : configurez les préférences du site pour spécifier comment [!DNL Target] génère les sélecteurs CSS. Pour plus d’informations, voir _Sélecteurs CSS_ dans [Configurer le [!UICONTROL compositeur d’expérience visuelle]](/help/main/administrating-target/visual-experience-composer-set-up.md).
* **Ajouter des pages supplémentaires** : ajoutez des pages à l’activité pour créer une activité multipage, une histoire racontée sur plusieurs pages, avec une conception spécifique à chaque page. Pour plus d&#39;informations, voir [Activité multipage](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md).
* **Audience unique** : utilisez une seule audience pour l’activité.
* **Audiences multiples** : attribuez plusieurs audiences à l’activité. Cliquez sur l’icône Ajouter des audiences ( ![icône Ajouter](/help/main/assets/icons/Add.svg) ), puis sélectionnez une ou plusieurs audiences dans la liste. Les audiences peuvent également être [combinées](/help/main/c-target/combining-multiple-audiences.md) ou [créées](/help/main/c-target/c-audiences/create-audience.md) à partir de la boîte de dialogue **[!UICONTROL Ajouter des audiences]**.

### [!UICONTROL Conception]/[!UICONTROL Parcourir] les modes

Utilisez les bascules **[!UICONTROL Conception]**/**[!UICONTROL Parcourir]** situées en haut de la zone de travail **[!UICONTROL Conception]** pour basculer entre le mode de conception et le mode de navigation.

![Boutons bascule de conception et de navigation](/help/main/c-experiences/c-visual-experience-composer/assets/design-browse-mode.png)

Le mode **[!UICONTROL Parcourir]** navigue sur le site pour sélectionner la vue ou la page à mettre à jour. Le mode **[!UICONTROL Conception]** ajoute ou modifie les modifications.

### [!UICONTROL Annuler]/[!UICONTROL Rétablir]

Cliquez sur l’icône **[!UICONTROL Annuler]** ( ![Icône Annuler](/help/main/assets/icons/Undo.svg) ) pour annuler les modifications.

![Icône Annuler dans le VEC](/help/main/c-experiences/c-visual-experience-composer/assets/undo.png)

Pour rétablir une action, développez le groupe de boutons **[!UICONTROL Annuler]**/**[!UICONTROL Rétablir]** et choisissez **[!UICONTROL Rétablir]**.

### Rail [!UICONTROL Composants] {#components}

Le rail **[!UICONTROL Composants]** insère des composants dans la page web. Les composants insérés peuvent être modifiés selon les besoins.

![Rail des composants](/help/main/c-experiences/c-visual-experience-composer/assets/components-panel.png)

>[!NOTE]
>
>Lorsque le rail **[!UICONTROL Modifications]** s’affiche dans cette zone au lieu du rail **[!UICONTROL Composants]**, cliquez sur l’icône **[!UICONTROL Afficher les composants]** ( ![Afficher l’icône des composants](/help/main/assets/icons/Add.svg) ). L’icône **[!UICONTROL Afficher les composants]** et l’icône **[!UICONTROL Afficher les modifications]** ( ![Afficher le rail des modifications](/help/main/assets/icons/History.svg) ) font office de bascules pour afficher les options appropriées.
>
>Pour réduire le rail **[!UICONTROL Composants]** et agrandir la zone de travail **[!UICONTROL Conception]**, cliquez sur l’icône **[!UICONTROL Afficher les composants]** ( ![Afficher l’icône Composants](/help/main/assets/icons/Add.svg) ) lorsque le rail est ouvert.

Pour ajouter un nouveau composant à une expérience :

1. Cliquez sur le composant à ajouter pour le mettre en surbrillance.

   Les composants disponibles sont regroupés dans des conteneurs logiques :

   * **[!UICONTROL De Base]**
     * **[!UICONTROL Diviseur]**
     * **[!UICONTROL HTML]**
     * **[!UICONTROL Image]**
   * **[!UICONTROL Texte]**
     * **[!UICONTROL En-tête]**
     * **[!UICONTROL Paragraphe]**
     * **[!UICONTROL Lien]**
   * **[!UICONTROL Dynamique]**
     * [[!UICONTROL Recommandation]](/help/main/c-recommendations/recommendations-as-an-offer.md)
     * [[!UICONTROL Fragment D’Expérience]](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md)
     * [[!UICONTROL Offre HTML]](/help/main/c-experiences/c-manage-content/manage-content.md)

1. Faites glisser le composant sur un élément de page existant dans la zone de travail **[!UICONTROL Conception]**.
1. Choisissez de remplacer l’élément sélectionné ou d’insérer le composant avant ou après celui-ci.

### Rail [!UICONTROL Modifications]

Pour ouvrir le rail **[!UICONTROL Modifications]**, cliquez sur l’icône **[!UICONTROL Afficher les modifications]** ( ![Afficher le rail Modifications](/help/main/assets/icons/History.svg) ) dans le rail **[!UICONTROL Composants]**.

![Rail des modifications](/help/main/c-experiences/c-visual-experience-composer/assets/modifications-panel.png)

>[!NOTE]
>
>L’icône **[!UICONTROL Afficher les composants]** ( ![Afficher l’icône des composants](/help/main/assets/icons/Add.svg) ) et l’icône **[!UICONTROL Afficher les modifications]** ( ![Afficher le rail des modifications](/help/main/assets/icons/History.svg) ) agissent comme des bascules pour afficher les options appropriées.
>
>Pour réduire le rail **[!UICONTROL Modifications]** et agrandir la zone de travail **[!UICONTROL Conception]**, cliquez sur l’icône **[!UICONTROL Afficher les modifications]** lorsque le rail est ouvert.

Le rail **[!UICONTROL Modifications]** affiche toutes les modifications apportées à la page dans le **[!UICONTROL Compositeur d’expérience visuelle]** (VEC) et autorise des modifications supplémentaires, telles que le sélecteur CSS, la mbox et le code personnalisé.

Cliquez sur l’icône **[!UICONTROL Plus d’options]** ( ![Icône Plus d’actions](/help/main/assets/icons/MoreSmall.svg) ) dans l’en-tête du rail pour ajouter une modification, supprimer toutes les modifications ou supprimer toutes les modifications non valides. Cliquez sur **[!UICONTROL Sélectionner]** pour effectuer des opérations en bloc : **[!UICONTROL Appliquer à toutes les pages]** ou **[!UICONTROL Supprimer]**.

Cliquez sur l’icône **[!UICONTROL Plus d’options]** ( ![Icône Plus d’actions](/help/main/assets/icons/MoreSmall.svg) ) à côté d’une modification pour afficher ses informations, les supprimer ou les appliquer à d’autres vues.

### Zone de travail de [!UICONTROL conception]

La zone de travail de **[!UICONTROL conception]** permet de sélectionner des fenêtres d’affichage, notamment l’ajustement à l’écran, le **[!UICONTROL Bureau]**, la **[!UICONTROL Tablette]**, le **[!UICONTROL Paysage mobile]** et le **[!UICONTROL Portrait mobile]**. Par défaut, la zone de travail s’adapte à la page à l’écran, ainsi que les fenêtres d’affichage définies dans la section [Administration](/help/main/administrating-target/visual-experience-composer-set-up.md).

![Options de la fenêtre d’affichage](/help/main/c-experiences/c-visual-experience-composer/assets/viewports.png)

Cliquez sur les icônes de zoom avant ( ![Icône de zoom avant](/help/main/assets/icons/ZoomIn.svg) ) ou arrière ( ![Icône de zoom arrière](/help/main/assets/icons/ZoomOut.svg) ).

Cliquez sur un élément de page dans la zone de travail **[!UICONTROL Conception]** pour ouvrir un menu avec les options disponibles pour ce type d&#39;élément et afficher un chemin DOM au bas de la page pour parcourir la structure de la page.

Le compositeur d’expérience visuelle regroupe ses actions en options de menu, afin d’accélérer le travail :

![Menu Options du VEC](/help/main/c-experiences/c-visual-experience-composer/assets/vec-options.png)

>[!NOTE]
>
>Les options disponibles dépendent du type d’activité et de l’élément créé ou modifié. Pour plus d’informations sur la modification des images et des offres dans une activité de **[!UICONTROL Test A/B]**, voir [Modifier des éléments à l’aide de la zone de travail de [!UICONTROL Conception]](#design).

### Rail [!UICONTROL Propriétés]

Le rail **[!UICONTROL Propriétés]** modifie les propriétés de l’élément sélectionné, qu’il s’agisse d’un élément HTML ou d’un objet spécifique à [!DNL Target], tel qu’une recommandation ou une offre.

![Rail des propriétés](/help/main/c-experiences/c-visual-experience-composer/assets/properties-panel.png)

Les icônes situées en haut du rail modifient le code d’HTML ou suppriment, dupliquent ou masquent l’élément. Les modifications résultantes apparaissent dans le rail **[!UICONTROL Modifications]**.

Pour agrandir la zone de travail **[!UICONTROL Conception]**, réduisez le rail **[!UICONTROL Propriétés]** avec l’icône **[!UICONTROL Afficher/Masquer les propriétés]** ( ![Icône Propriétés](/help/main/assets/icons/Propertie.svg) ) à droite du rail. Cliquez à nouveau sur l’icône pour afficher le rail.

## Modifier les éléments à l&#39;aide de la zone de travail [!UICONTROL Conception] {#design}

Avec les rails **[!UICONTROL Composants]**, **[!UICONTROL Modifications]** et **[!UICONTROL Propriétés]**, la zone de travail **[!UICONTROL Conception]** fournit les outils nécessaires pour créer les expériences d’une activité. Les sections suivantes décrivent comment modifier des images et du texte.

Les images et le texte partagent les parties suivantes du compositeur d’expérience visuelle dans une activité de test **[!UICONTROL A/B]** :

* **[!UICONTROL Composants] cadre** : insérez les éléments répertoriés dans la section [[!UICONTROL Rail des composants]](#components) en sélectionnant des composants dans le cadre sur le côté gauche.
* **Icônes en haut du cadre** : modifiez l’HTML ( ![Insérez l’icône HTML](/help/main/assets/icons/Code.svg) ), dupliquez l’élément ( ![Icône Dupliquer](/help/main/assets/icons/Duplicate.svg) ), supprimez-la ( ![Icône Supprimer](/help/main/assets/icons/Delete.svg) ) ou masquez-la ( ![Masquer l’icône](/help/main/assets/icons/VisibilityOff.svg) ). Pour plus d’informations sur la modification d’HTML, voir [Modifier HTML](#html).
* **[!UICONTROL Propriétés] du volet** : le volet situé à droite configure d’autres propriétés de l’élément.

### Options d’image

Lorsqu’une image est sélectionnée dans une activité **[!UICONTROL Test A/B]**, le compositeur d’expérience visuelle ressemble à l’illustration suivante :

![VEC avec image sélectionnée](/help/main/c-experiences/c-visual-experience-composer/assets/vec-image.png)

Le menu situé en haut de l’image effectue les opérations suivantes :

* Insérez un lien ( ![Icône Insérer un lien](/help/main/assets/icons/Link.svg) ).
* Modifiez l’image ( ![Icône Choisir l’image](/help/main/assets/icons/Images.svg) ).
* Ajoutez une personnalisation ( ![icône Ajouter Personalization](/help/main/assets/icons/PersonalizationField.svg) ).
* Supprimez l’image ( ![Icône Supprimer](/help/main/assets/icons/Delete.svg) ).

Les options du cadre de droite effectuent les opérations suivantes :

* Modifiez la classe CSS.
* Configurez les propriétés de l’image (source, titre, texte secondaire).
* Modifiez l’URL du lien.
* Configurez la taille de l’image (hauteur et largeur). Cliquez sur **[!UICONTROL Afficher les options avancées]** pour configurer la taille minimale et maximale, la largeur, la hauteur, le débordement et l&#39;ajustement de l&#39;objet.
* Configurez la position de l’image sur la page (absolue, fixe, relative, statique ou rémanente).
* Configurez l’espacement de l’élément, y compris la marge et la marge intérieure.
* Paramétrez les effets de l&#39;élément (opacité). Cliquez sur **[!UICONTROL Afficher les options avancées]** pour configurer les valeurs sépia, niveaux de gris, contraste, luminosité et flou de l’image. L’image peut également être inversée ou pivotée.
* Configurez les styles intégrés de l’image.

### Options de texte

Lorsque du texte est sélectionné dans une activité **[!UICONTROL Test A/B]**, le compositeur d’expérience visuelle ressemble à l’illustration suivante :

![VEC avec texte sélectionné](/help/main/c-experiences/c-visual-experience-composer/assets/vec-text.png)

Cliquez sur l’icône **[!UICONTROL Afficher les modifications]** ( ![Afficher l’icône Modifications](/help/main/assets/icons/History.svg) ) pour afficher les modifications apportées à l’expérience.

Le menu situé en haut de l’élément de texte effectue les opérations suivantes :

* Configurez les propriétés du texte (niveau titre, paragraphe, guillemet ou espace).
* Sélectionnez la couleur du texte ( ![Icône Couleur du texte](/help/main/assets/icons/TextColor.svg) ).
* Configurez les attributs du texte (gras, italique, souligné ou barré) ( ![Icône Choisir les attributs de texte](/help/main/assets/icons/Text.svg) ).
* Paramétrez l&#39;alignement du texte (gauche, centre, droite ou justify) ( ![Icône d&#39;alignement du texte](/help/main/assets/icons/TextAlignCenter.svg) ).
* Insérez un lien ( ![Icône Insérer un lien](/help/main/assets/icons/Link.svg) ).
* Remplacez le contenu par une offre HTML, un [fragment d’expérience](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md) ou une [recommandation](/help/main/c-recommendations/recommendations-as-an-offer.md).
* Modifiez l’HTML ( ![Icône Insérer HTML](/help/main/assets/icons/Code.svg) ).
* Ajoutez une personnalisation ( ![icône Ajouter Personalization](/help/main/assets/icons/PersonalizationField.svg) ).
* Supprimez le texte ( ![Icône Supprimer](/help/main/assets/icons/Delete.svg) ).

Les options du cadre de droite effectuent les opérations suivantes :

* Modifiez la classe CSS.
* Configurez la couleur et l’image d’arrière-plan du texte.
* Configurer la typographie du texte (style de titre, taille de police, épaisseur de police, hauteur de ligne, alignement, couleur du texte et style de texte : gras, italique, souligné ou barré).
* Configurez les listes, y compris les listes à puces, numérotées ou A, B, C.
* Choisissez la couleur de la bordure.
* Configurez la taille de la zone de texte (hauteur et largeur). Cliquez sur **[!UICONTROL Afficher les options avancées]** pour configurer la taille minimale et maximale, la largeur, la hauteur, le débordement et l&#39;ajustement de l&#39;objet.
* Configurez la position de la zone de texte sur la page (absolue, fixe, relative, statique ou rémanente) et définissez le nombre de pixels à partir du haut, de la droite, du bas et de la gauche.
* Configurez l’espacement de l’élément, y compris la marge et la marge intérieure.
* Paramétrez les effets de l&#39;élément (opacité). Cliquez sur **[!UICONTROL Afficher les options avancées]** pour configurer les valeurs sépia, niveaux de gris, contraste, luminosité et flou. Le texte peut également être inversé ou pivoté.
* Configurez les styles intégrés.

## Modifier HTML {#html}

L’éditeur HTML gère le code HTML et le JavaScript personnalisé, qui peuvent être modifiés et injectés.

Les activités **[!UICONTROL A/B]** et **[!UICONTROL Ciblage d’expérience]** offrent une mise en forme de texte enrichi pour le texte et HTML, telle que la police, le style de police, l’alignement du texte et d’autres options standard. Lorsqu’HTML est modifié, l’affichage du code et l’affichage de modification avec enrichissement sont tous deux disponibles.

Les balises HTML 5 suivantes peuvent être imbriquées :

| Baliser | Balises imbriquées autorisées |
| --- | --- |
| `<a>` | `<h1-h6>`, `<p>`, `<ul>`, `<ol>`, `<menu>`, `<div>`, `<figure>`, `<figcaption>` |
| `<ins>` | `<h1-h6>`, `<p>`, `<ul>`, `<ol>`, `<menu>` |
| `<del>` | `<ul>`, `<ol>`, `<menu>`, `<h1-h6>`, `<p>` |
| `<label>` | `<p>` |

## Navigation dans les éléments à l’aide du chemin d’accès DOM {#dom-path}

Cliquez sur un élément de la page pour ouvrir le menu Options du compositeur d’expérience visuelle et afficher le chemin d’accès DOM correspondant au bas de la page.

![Chemin d’accès DOM](/help/main/c-experiences/c-visual-experience-composer/assets/dom-path-refresh.png)

Lorsque le chemin d’accès DOM ne s’affiche pas, cliquez sur l’icône **[!UICONTROL Afficher le DOM]** ( ![Afficher l’icône DOM](/help/main/assets/icons/LayersBringToFront.svg) ).

Le chemin d’accès DOM indique le type, l’identifiant et la classe de l’élément sélectionné. Le déplacement vers le haut ou vers le bas du chemin d’accès sélectionne l’élément parent, frère ou enfant nécessaire.

La fonction Chemin d’accès DOM est également disponible lorsque vous définissez le [suivi des clics](/help/main/c-activities/r-success-metrics/click-tracking.md).

## Informations supplémentaires sur l’interface utilisateur mise à jour

* [[!DNL Target Standard/Premium] 25.2.1 (17 février 2025) notes de mise à jour](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-2) : résumé des principales modifications de l’interface utilisateur dans [!DNL Target] pour **[!UICONTROL activités]**, **[!UICONTROL recommandations]** et le **[!UICONTROL compositeur d’expérience visuelle]** (VEC).
* [[!DNL Target Standard/Premium] 25.1.1 (9 janvier 2025) notes de mise à jour](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-1) : résumé des principales modifications de l’interface utilisateur dans [!DNL Target] pour la **[!UICONTROL bibliothèque des offres]**.
* [Comprendre l [!DNL Target] interface utilisateur](/help/main/c-intro/understand-the-target-ui.md) : un bref aperçu pour vous familiariser avec [!DNL Target], avec des liens vers des informations plus détaillées et des instructions détaillées.
* [[!UICONTROL Modifications du compositeur d’expérience visuelle]](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md) : différences entre les versions héritées et mises à jour du compositeur d’expérience visuelle.
* [[!DNL Target] FAQ sur la mise à jour de l’interface utilisateur](/help/main/c-intro/updated-ui-faq.md) : réponses aux questions courantes sur la nouvelle interface utilisateur [!DNL Target] et le **[!UICONTROL compositeur d’expérience visuelle]** (VEC), y compris les modifications de navigation, l’emplacement des fonctionnalités et l’obsolescence du bouton (bascule) de la version temporaire de l’interface utilisateur.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-visual-experience-composer-viztarget-options.md}}
