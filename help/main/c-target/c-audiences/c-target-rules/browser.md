---
keywords: options du navigateur;type;type de navigateur;langue du navigateur;langue;version;version du navigateur
description: Découvrez comment créer des audiences dans [!DNL Adobe Target] pour cibler les utilisateurs qui utilisent un navigateur spécifique ou des options de navigateur spécifiques lorsqu’ils visitent votre page.
title: Puis-je cibler les visiteurs en fonction du type de navigateur ?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 8420bbe3-b58a-4ddb-89bb-0265dab6b5fc
TQID: https://experienceleague.adobe.com/D7cLw1OVT61u8SgkjpzEvWylcX1uz14Ia4rf8jAJyXs
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 8f73984fe921e25296d5b7d30f186936c127a3ea
workflow-type: tm+mt
source-wordcount: '831'
ht-degree: 21%
---
# [!UICONTROL Navigateur] {#browser}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment cibler ou exclure des visiteurs dans une audience en fonction du navigateur qu’ils utilisent, de sa langue ou de sa version, et comment les attributs iPad et iPhone ont été mis à jour.

>[!ENDSHADEBOX]

La catégorie [!UICONTROL Navigateur] du créateur d’audiences cible les utilisateurs qui utilisent un navigateur spécifique ou des options de navigateur spécifiques lorsqu’ils visitent une page. Les navigateurs suivants peuvent être ciblés :

* **[!UICONTROL Chrome]**
* **[!UICONTROL Firefox]**
* **[!UICONTROL Safari]**
* **[!UICONTROL Internet Explorer]**
* **[!UICONTROL Microsoft Edge]**
* **[!UICONTROL Opéra]**
* [!DNL iPad]
* [!DNL iPhone]

## Choisir comment cibler les navigateurs {#how-to-target}

Il existe deux manières de cibler les navigateurs.

### Audience préconfigurée {#pre-built-audience}

Utilisez l’audience préconfigurée pour cibler uniquement les visiteurs qui utilisent un navigateur spécifique pour visiter le site. Par exemple, pour une extension [!DNL Chrome], ciblez uniquement [!DNL Chrome] utilisateurs.

Lors de la configuration de l’activité, sélectionnez le navigateur dans la liste déroulante. Cette option cible l’activité uniquement pour les visiteurs qui utilisent le navigateur spécifié.

![Utilisateurs de Target Chrome](/help/main/c-target/c-audiences/c-target-rules/assets/target-chrome.png)

### Règle d’audience de navigateur personnalisée {#customized-rule}

Une audience personnalisée cible plusieurs navigateurs ou définit des règles ou des exclusions pour des navigateurs spécifiques, des versions de navigateur ou des langues de navigateur. Cette fonctionnalité offre une grande flexibilité lors du ciblage d’une activité en fonction des attributs du navigateur.

1. Dans l’interface [!DNL Target], cliquez sur **[!UICONTROL Audiences]** > **[!UICONTROL Créer une audience]**.

1. Nommez l’audience et ajoutez une description facultative.

1. Faites glisser **[!UICONTROL Navigateur]** dans le volet du créateur d’audiences.

   ![Règles > Navigateur](assets/target_browser.png)

1. Cliquez sur **[!UICONTROL Select]**, puis sélectionnez l&#39;une des options suivantes. Pour plus d&#39;informations, voir [Options de navigateur](#browser-options).

   * **Type :** cibler ou exclure un navigateur spécifique.
   * **Langue :** cible ou exclut certains navigateurs configurés pour utiliser des langues spécifiques.
   * **Version :** cibler ou exclure certaines versions de navigateur.

1. (Facultatif) Configurez des règles supplémentaires pour l’audience.

1. Cliquez sur **[!UICONTROL Done]** (Terminé).

L’exemple suivant illustre une audience qui comprend [!DNL Microsoft Edge] utilisateurs des versions 91 ou 92 :

![Target Edge 91 ou 92](assets/target_edge.png)

## Options du navigateur {#browser-options}

Ciblez ou excluez les participants à l’activité en fonction de leur type, langue ou version de navigateur. De nombreuses options sont connectées avec un OU.

| Option | Utilisez-le pour | Opérateurs |
| --- | --- | --- |
| **[!UICONTROL Type]** | Ciblez ou excluez un navigateur spécifique. Sélectionnez un ou plusieurs navigateurs. | **[!UICONTROL Est égal à]** cible les navigateurs sélectionnés. **[!UICONTROL Est différent de]** exclut les navigateurs sélectionnés. |
| **[!UICONTROL Langue]** | Ciblez ou excluez certains navigateurs configurés pour utiliser des langues spécifiques. Sélectionnez une ou plusieurs langues. | **[!UICONTROL Est égal à]** cible les langues de navigateur sélectionnées. **[!UICONTROL Est différent de]** exclut les langues de navigateur sélectionnées. |
| **[!UICONTROL Version]** | Ciblez ou excluez certaines versions de navigateur. | **[!UICONTROL Est égal à]**, **[!UICONTROL N’est pas égal à]**, **[!UICONTROL Est supérieur à]**, **[!UICONTROL Est supérieur ou égal à]**, **[!UICONTROL Est inférieur à]** et **[!UICONTROL Est inférieur ou égal à]** |

### Langue {#language}

Par exemple, si une offre n’est disponible qu’en anglais, ciblez les navigateurs dont la langue est définie sur l’anglais. Si une page n’est pas activée pour le double octet, excluez les navigateurs définis sur les langues d’Asie de l’Est.

L’inclusion ou l’exclusion d’une langue de navigateur peut fournir un ciblage des visiteurs plus précis que le ciblage basé sur la géographie dans les cas où la langue est plus importante que l’emplacement. Par exemple, pour proposer un article écrit en anglais, ciblez les pays anglophones ou ciblez les navigateurs définis sur l’anglais. Le ciblage du navigateur permet aux anglophones vivant dans un pays dont l’anglais n’est pas la langue première de consulter l’article.

Les langues de navigateur suivantes peuvent être ciblées ou exclues : anglais, français, allemand, japonais, coréen, portugais, russe, espagnol et chinois traditionnel.

### Version {#version}

Par exemple, si une page ne s’affiche pas correctement dans [!DNL Internet Explorer] version 11 ou antérieure, créez une audience qui exclut ces versions. Configurez une règle où le type de navigateur est égal à [!DNL Internet Explorer] et ajoutez une deuxième règle où la version est inférieure ou égale à 11.

Seules les versions majeures peuvent être saisies dans le champ de texte. La version spécifiée comprend toutes les versions mineures qui lui sont associées. Par exemple, si la version 10 est spécifiée, les visiteurs de la version 10.1 sont également inclus.

### Audiences créées à l’aide de l’interface utilisateur [!DNL Target] {#ui}

Les paramètres suivants peuvent être utilisés à l’avenir :

* **Pour les correspondances de navigateur[!DNL Apple]** : **[!UICONTROL Mobile]** > **[!UICONTROL Fournisseur de l’appareil]** **[!UICONTROL correspondances]** [!DNL Apple]

  ![Apple](/help/main/r-release-notes/assets/apple.png)

* **Pour les correspondances du navigateur avec la tablette** : **[!UICONTROL Mobile]** > **[!UICONTROL est une tablette]** > **[!UICONTROL true]**

  ![mobile is tablet](/help/main/r-release-notes/assets/is-tablet.png)

* **Pour les correspondances de navigateur avec iPad** : **[!UICONTROL Mobile]** > **[!UICONTROL Nom marketing de l’appareil]** **[!UICONTROL correspond]** [!DNL iPad] à un conteneur Et avec **[!UICONTROL Mobile]** > **[!UICONTROL Est une tablette]** est [!DNL true]

  ![iPad](/help/main/r-release-notes/assets/ipad.png)

* **Pour les correspondances de navigateur avec iPhone** : **[!UICONTROL Mobile]** > **[!UICONTROL Le nom marketing de l’appareil]** **[!UICONTROL correspond]** [!DNL iPhone] à un conteneur Et avec **[!UICONTROL Mobile]** > **[!UICONTROL Le téléphone mobile]** est [!DNL true]

  ![iPhone](/help/main/r-release-notes/assets/iphone.png)

De nombreux autres paramètres sont possibles, par exemple lorsque les conditions sont annulées. Voici quelques exemples de conditions annulées :

* **Pour le navigateur, cela ne correspond pas à iPhone** : **[!UICONTROL Mobile]** > **[!UICONTROL Le fournisseur de l&#39;appareil]** **[!UICONTROL ne correspond pas]** **[!UICONTROL Apple]** avec un conteneur OR avec **[!UICONTROL Mobile]** > **[!UICONTROL Le téléphone mobile]** est **[!UICONTROL faux]**

  ![Pas de téléphone mobile](/help/main/r-release-notes/assets/mobile-phone-false.png)

* **Pour le navigateur, cela ne correspond pas à iPad** : **[!UICONTROL Mobile]** > **[!UICONTROL Le fournisseur de l&#39;appareil]** **[!UICONTROL ne correspond pas]** **[!UICONTROL Apple]** avec un conteneur OR avec **[!UICONTROL Mobile]** > **[!UICONTROL Est une tablette]** est **[!UICONTROL faux]**

  ![Pas de comprimé](/help/main/r-release-notes/assets/tablet-false.png)

### Audiences créées à l’aide de scripts de profil {#profile-scripts}

Si `user.browserType` est utilisé dans les audiences [!DNL Target Classic] héritées ou dans les scripts de profil, effectuez les modifications suivantes :

* **BrowserType est iPhone :** remplacez `user.browserType=="iphone"` par `profile.mobile.deviceVendor == "Apple" && profile.mobile.isMobilePhone`.
* **BrowserType n&#39;est pas iPhone :** remplacez `user.browserType!="iphone"` par `profile.mobile.deviceVendor != "Apple" || !profile.mobile.isMobilePhone`.
* **BrowserType est iPad :** remplacez `user.browserType=="ipad"` par `profile.mobile.deviceVendor == "Apple" && profile.mobile.isTablet`.
* **BrowserType n&#39;est pas iPad :** remplacez `user.browserType!="ipad"` par `profile.mobile.deviceVendor != "Apple" || !profile.mobile.isTablet`.

## Vidéo de formation {#training-video}

+++ Création d’audiences

Cette vidéo contient des informations sur l’utilisation des catégories d’audience :

* Créer des audiences
* Définir des catégories d’audiences

>[!VIDEO](https://video.tv.adobe.com/v/3507772?captions=fre_fr)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-browser.md}}
