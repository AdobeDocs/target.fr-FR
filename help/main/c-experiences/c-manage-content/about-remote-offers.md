---
keywords: offre distante;contenu mis en cache;contenu dynamique;type d’url
description: Découvrez comment créer des offres distantes qui diffusent du contenu hébergé en dehors de [!DNL Target] et comment choisir entre les offres distantes dynamiques et mises en cache.
title: Créer des offres distantes
feature: Experiences and Offers
role: User, Developer
level: Intermediate
exl-id: 6a5283ee-c1fb-49f7-8e7f-c23ccde26ade
TQID: 'https://experienceleague.adobe.com/maKcis5ROOKMcc3-axxGv1qJIQzC6o-Qc-Cjl8clQ1I'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1278'
ht-degree: 6%
---
# Créer des offres distantes {#create-remote-offers}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer des offres distantes qui diffusent du contenu hébergé en dehors de [!DNL Target] et comment choisir entre les offres distantes dynamiques et mises en cache.

>[!ENDSHADEBOX]

Une offre distante contient du contenu hébergé en dehors de [!DNL Adobe Target]. [!DNL Target] référence ce contenu et le diffuse sur des sites web. Le contenu peut résider dans un système de gestion de contenu (CMS) ou dans un autre système, pour des raisons de facilité d’utilisation ou de sécurité.

Voici quelques exemples d’offres distantes :

* Différentes versions des ventes croisées
* les messages des paniers dynamiques ;
* les formulaires ;
* les calculateurs ;
* les mises à jour de taux d’intérêt.
* Emails
* Les kiosques
* Assistants téléphoniques

>[!NOTE]
>
>Les offres distantes peuvent être créées sur la page **[!UICONTROL Offres]** > **[!UICONTROL Offres de code]** ou dans le [Compositeur d’expérience d’après les formulaires](/help/main/c-experiences/form-experience-composer.md). Ils ne peuvent pas être créés ni appliqués dans le **[!UICONTROL compositeur d’expérience visuelle]** (VEC), car le contenu est injecté dans les [!DNL Target] emplacements de requête, qui ne sont probablement pas appropriés pour une requête [!DNL Target] globale.

## Bonnes pratiques relatives à l’utilisation des offres distantes {#section_7718512D08E14121B6F6B8C38134F4BC}

Les bonnes pratiques suivantes s’appliquent aux offres distantes dans les activités .

* Les offres distantes sont prises en charge dans :

  * Activités A/B
  * Activités de ciblage d’expérience (XT)
  * Workflows basés sur des formulaires

* Les offres distantes ne sont pas prises en charge dans :

  * [Fonctionnalités Premium](/help/main/c-intro/intro.md#premium) : Automated Personalization (AP), ciblage automatique et Recommendations
  * Multivariate Testing (MVT), qui repose sur le compositeur d’expérience visuelle, et le compositeur d’expérience visuelle ne prend pas en charge les offres distantes

* Lorsque l&#39;offre réside dans le même domaine que les [!DNL Target] requêtes, l&#39;option **[!UICONTROL Mise en cache sur site]** autorise les URL relatives pour l&#39;emplacement de l&#39;offre. Lorsque l’activité passe des serveurs d’évaluation à la production, le contenu reste alors accessible sans modification manuelle de l’URL.

* Pour un test impliquant des données générées dynamiquement par le serveur, l&#39;option **[!UICONTROL Dynamique sur site]** peut être le bon choix.
* Pour tester uniquement l’aspect du contenu d’offre distante existant, utilisez le **[!UICONTROL compositeur d’expérience visuelle]** afin de modifier l’aspect du contenu renvoyé par le système de gestion de contenu.
* La [matrice de sélection des offres distantes](#reference_B23BEDD29DDD47709A7651AFD27E776B) permet de choisir le type d’offre le mieux adapté à un cas spécifique. Pour toute question, consultez le représentant du compte.

## [!UICONTROL URL dynamiques sur site] et [!UICONTROL URL dynamiques sur site] {#url-type}

Le type d&#39;URL d&#39;une offre distante détermine si le contenu est diffusé à partir de [!DNL Target] ou du système qui l&#39;héberge.

### [!UICONTROL URL mise en cache sur site] {#onsite-cached}

Le contenu d’une offre distante mise en cache est diffusé à partir de [!DNL Target].

Toutes les deux heures, [!DNL Target] récupère le contenu sur l’URL distante et le stocke dans [!DNL Target]. Lorsque des visiteurs chargent un site avec une expérience qui inclut l’offre distante, [!DNL Target] diffuse l’offre.

Les offres distantes mises en cache offrent une sécurité renforcée : un utilisateur connecté à [!DNL Target] ne peut pas modifier le contenu. Pour modifier le contenu, connectez-vous au système de gestion de contenu ou à un autre système et modifiez-le.

Une offre distante mise en cache accepte une URL absolue ou relative.

### [!UICONTROL URL dynamique sur site] {#onsite-dynamic}

Une offre distante dynamique est diffusée à partir du système de gestion de contenu ou d’un autre système plutôt qu’à partir de [!DNL Target].

Au lieu du contenu mis en cache régulièrement et diffusé par [!DNL Target] chaque fois que les visiteurs chargent le site, une offre distante dynamique appelle le système qui héberge le contenu. Des informations spécifiques peuvent être transmises dans cet appel. De ce fait, l’offre renvoyée peut être dynamique ou différente pour chaque utilisateur. Par exemple, lorsqu’un utilisateur se connecte à un site web de carte de crédit avec une expérience qui inclut une offre distante dynamique, des paramètres contenant les informations de compte de l’utilisateur peuvent être transmis dans l’URL. Le site web peut ensuite fournir des informations spécifiques à l’utilisateur, telles que le solde du compte.

Pour ajouter une ou plusieurs [!DNL Target] requêtes ou paramètres de requête, cliquez sur **[!UICONTROL Ajouter un paramètre]**.

### Fonctionnement des offres distantes dynamiques {#concept_CC2A969420B34364A9FA78C1CE251818}

Les offres distantes dynamiques utilisent la technologie de page dynamique du site pour transmettre des valeurs à l’offre.

L’offre s’exécute après le rendu de la page. Un iFrame invisible rassemble les données, les copie hors du cadre et les insère sur la page avec les valeurs transmises.

![Diagramme des cinq étapes d&#39;une offre distante dynamique entre le navigateur du visiteur, le site web et Target](assets/remote_offer_howitworks_2.png)

1. Le navigateur du visiteur demande une page au serveur.
1. Le navigateur effectue le rendu de la page, y compris des mbox.
1. L&#39;appel `mboxCreate` inclut les paramètres nécessaires pour effectuer le rendu du contenu dynamique.
1. [!DNL Target] renvoie une URL avec l’emplacement du contenu dynamique et de ses paramètres, et définit un iFrame dans la zone de mbox.
1. Le navigateur demande l’URL et effectue le rendu du contenu dans la page.

### Matrice de sélection des offres distantes {#reference_B23BEDD29DDD47709A7651AFD27E776B}

La matrice de sélection des offres à distance permet de choisir le type d’offre à distance : **[!UICONTROL Mise en cache sur site]** ou **[!UICONTROL Dynamique sur site]**.

| Fonctionnalité | Mise en cache sur site | Dynamique sur site |
|--- |--- |--- |
| Mises à jour chaque fois qu’un visiteur émet une requête | Non | Oui |
| Mises à jour du contenu | Mis en cache toutes les deux heures | Mise à jour immédiate à chaque requête |
| Durée de chargement | Plus rapide | Plus lent en raison du traitement des requêtes |
| JavaScript visible dans la page | Oui | Non, mais peut transmettre par URL |
| Les offres peuvent inclure du code JavaScript | Oui | Oui |
| URL de l’offre | Absolue ou relative | Relatif |
| Ordinateur émettant la requête | Serveurs Adobe | L’ordinateur du visiteur, qui transporte les cookies du visiteur |

## Créez une offre distante à partir de la page [!UICONTROL Offres de code] {#create-from-code-offers}

Une offre distante créée sur la page **[!UICONTROL Offres de code]** fait référence à du contenu hébergé dans un CMS ou dans un autre système, de sorte que [!DNL Target] puisse diffuser ce contenu dans des activités.

1. Cliquez sur **[!UICONTROL Offres]**, puis sélectionnez l’onglet **[!UICONTROL Offres (code)]**.
1. Cliquez Sur **[!UICONTROL Créer Une Offre]** > **[!UICONTROL Offre Distante]**.

   ![Boîte de dialogue Modifier l’offre de redirection avec une offre de redirection sélectionnée et le bouton Ajouter](assets/remote_offer_2.png)

1. Dans la boîte de dialogue **[!UICONTROL Créer une offre distante]** , saisissez un nom explicite pour l’offre.

   Un nom explicite permet aux utilisateurs de localiser rapidement l’offre dans la bibliothèque **[!UICONTROL Offres]**.

1. (Conditionnel) Pour un [[!DNL Target Premium] compte](/help/main/c-intro/intro.md#premium), sélectionnez l’[espace de travail](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#create-workspace).

1. Sélectionnez le type d’URL : **[!UICONTROL Mise en cache sur site]** ou **[!UICONTROL Dynamique sur site]**. Voir [URL dynamiques sur site et mises en cache](#url-type).

   ![Boîte de dialogue Modifier l’offre de redirection avec une offre de redirection sélectionnée et le bouton Ajouter](assets/remote_offer_1.png)

1. Saisissez l’URL distante de l’offre.

1. Cliquez sur **[!UICONTROL Créer]**.

## Créez une offre distante dans le [!UICONTROL Compositeur d’expérience d’après les formulaires] {#create-from-form-composer}

Une offre distante peut également être créée lorsqu’une activité est créée dans le [Compositeur d’expérience d’après les formulaires](/help/main/c-experiences/form-experience-composer.md), pour utiliser le contenu hébergé directement à un emplacement de cette activité.

1. Lors de la création de l’activité, sélectionnez l’emplacement d’affichage de la section **[!UICONTROL Contenu]**.

1. Cliquez sur la liste déroulante **[!UICONTROL Contenu]**, cliquez sur l’icône **[!UICONTROL Plus d’actions]** ( ![Icône Plus d’actions](/help/main/assets/icons/MoreSmallList.svg) ), puis cliquez sur **[!UICONTROL Modifier l’offre distante]**.

   ![Boîte de dialogue Modifier l’offre de redirection avec une offre de redirection sélectionnée et le bouton Ajouter](assets/remote_offer_3.png)

1. Cliquez Sur **[!UICONTROL Créer Une Offre]** > **[!UICONTROL Offre Distante]**.

   ![Boîte de dialogue Modifier l’offre de redirection avec une offre de redirection sélectionnée et le bouton Ajouter](assets/remote_offer_4.png)

1. Saisissez un nom explicite pour l’offre.

   Un nom explicite permet aux utilisateurs de localiser rapidement l’offre dans la bibliothèque **[!UICONTROL Assets]**.

1. (Conditionnel) Pour un [[!DNL Target Premium] compte](/help/main/c-intro/intro.md#premium), sélectionnez l’[espace de travail](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#create-workspace).

1. Sélectionnez le type d’URL : **[!UICONTROL Mise en cache sur site]** ou **[!UICONTROL Dynamique sur site]**. Voir [URL dynamiques sur site et mises en cache](#url-type).

   ![Boîte de dialogue Modifier l’offre de redirection avec une offre de redirection sélectionnée et le bouton Ajouter](assets/remote_offer_1.png)

1. Saisissez l’URL distante de l’offre.

1. Cliquez sur **[!UICONTROL Créer]**.

## Utilisation des offres distantes dans les activités {#use-remote-offers}

Les offres distantes sont appliquées avec le [[!UICONTROL Compositeur d’expérience d’après les formulaires]](/help/main/c-experiences/form-experience-composer.md), une interface non visuelle pour la création d’expériences et d’offres. Le compositeur est utile dans les activités **[!UICONTROL Tests A/B]**, **[!UICONTROL Ciblage d’expérience]** (XT), **[!UICONTROL Automated Personalization]** (AP) et **[!UICONTROL Recommendations]** lorsque le **[!UICONTROL compositeur d’expérience visuelle]** n’est pas disponible ou pratique, par exemple pour créer des expériences qui utilisent des offres distantes. Les offres distantes ne peuvent actuellement pas être appliquées dans le **[!UICONTROL compositeur d’expérience visuelle]** (VEC).

1. Créez ou modifiez une activité dans le **[!UICONTROL Compositeur d’expérience d’après les formulaires]**.

   Consultez [Compositeur d’expérience d’après les formulaires](/help/main/c-experiences/form-experience-composer.md) pour obtenir des instructions détaillées.

1. Spécifiez l’emplacement et ajoutez les ajustements d’audience nécessaires.

1. Cliquez sur la liste déroulante **[!UICONTROL Contenu]**, cliquez sur l’icône **[!UICONTROL Plus d’actions]** ( ![Icône Plus d’actions](/help/main/assets/icons/MoreSmallList.svg) ), puis cliquez sur **[!UICONTROL Modifier l’offre distante]**.

   ![Boîte de dialogue Modifier l’offre de redirection avec une offre de redirection sélectionnée et le bouton Ajouter](assets/remote_offer_3.png)

1. Sélectionnez l’offre distante dans la boîte de dialogue **[!UICONTROL Modifier l’offre distante]**, puis cliquez sur **[!UICONTROL Ajouter]**.

1. Terminez la configuration de l’activité.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-about-remote-offers.md}}
