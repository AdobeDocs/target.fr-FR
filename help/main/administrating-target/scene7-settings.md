---
keywords: scene7;dynamic media classic;gestion des ressources numériques;ressources;dam;bibliothèque de contenu;permuter l’image
description: Connectez Adobe Target à Adobe Dynamic Media Classic (Scene7) afin que les auteurs puissent utiliser les offres d’images et permuter des images provenant de ressources Experience Cloud dans les activités .
landing-page-description: Configurez la configuration de Scene7 dans Administration pour activer les offres d’image, les workflows de gestion des ressources numériques de la bibliothèque de contenu et les actions de permutation d’image dans le VEC et le compositeur d’expérience d’après les formulaires.
short-description: Configurez la configuration de Scene7 dans Administration pour activer les offres d’image, les workflows de gestion des ressources numériques de la bibliothèque de contenu et les actions de permutation d’image dans le VEC et le compositeur d’expérience d’après les formulaires.
title: Configuration De Dynamic Media Classic (Scene7)
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: 315670ca-a4d1-4808-b3ec-f2ac195c281a
TQID: 'https://experienceleague.adobe.com/LKbjwlGIxrgaU-2i6Ddn1wi-VjsSmpQPAxYkFHRNOYQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: da3860b0-d637-47df-bef0-273751180266
    internal-label: Digital asset management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '530'
ht-degree: 3%
---
# Configuration De Dynamic Media Classic (Scene7) {#scene7-settings}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez ce que l’intégration de Dynamic Media Classic (Scene7) active, les comptes et ressources qu’elle prend en charge et comment la connecter à [!DNL Target].

>[!ENDSHADEBOX]

Utilisez l’onglet **[!UICONTROL Configuration de Scene7]** sous **[!UICONTROL Administration]** pour connecter [!DNL Adobe Target] à [!DNL Adobe Dynamic Media Classic] (anciennement [!DNL Scene7]). L’intégration apporte la gestion des ressources numériques (DAM) dans la **[!UICONTROL bibliothèque de contenu]** et permet des workflows de permutation d’image dans les activités .

Pour connaître la place de cet onglet dans les autres tâches d&#39;administration, consultez [Prise en main de l&#39;administration de Target](/help/main/administrating-target/administrating-target.md). Pour localiser **[!UICONTROL Administration]** dans l’interface, consultez [Comprendre l’ [!DNL Target] interface utilisateur](/help/main/c-intro/understand-the-target-ui.md).

{{permissions-update}}

## Ce que l’intégration permet {#what-it-enables}

Lorsque la **[!UICONTROL Configuration de Scene7]** est configurée, les auteurs peuvent utiliser les images chargées dans le dossier de ressources [!DNL Adobe Experience Cloud] dans les activités [!DNL Target]. L’option **[!UICONTROL Permuter l’offre d’image]** apparaît dans le workflow d’activité, y compris dans le [compositeur d’expérience visuelle et le compositeur d’expérience d’après les formulaires](/help/main/c-experiences/experiences.md#experiences-overview). Pour connaître le comportement de permutation dans le VEC, consultez les [options du compositeur d’expérience visuelle](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md). Lorsque ce paramètre n’est pas configuré, l’**[!UICONTROL offre de permutation d’image]** n’est pas disponible lors de la création de l’activité.

L’intégration fournit les ressources qui font partie des activités du dossier de ressources Experience Cloud. Il n’expose **pas** chaque ressource dans [!DNL Dynamic Media Classic] pour une utilisation dans [!DNL Target] activités.

Après la configuration, gérez les offres d’images dans la bibliothèque **[!UICONTROL Offres]**. Pour plus d&#39;informations, voir [Gérer le contenu](/help/main/c-experiences/c-manage-content/manage-content.md).

## Compte et informations d’identification {#account-and-credentials}

Un compte [!DNL Dynamic Media] existant est saisi dans la page **[!UICONTROL Configuration de Scene7]** avec ses informations d’identification.

Adobe ne met plus en service de comptes [!DNL Dynamic Media Classic] à utilisation restreinte et gratuits pour les nouveaux [!DNL Target] clients ou utilisateurs. Les informations d’identification de connexion existantes pour cette intégration continuent à fonctionner. Pour toute question sur le compte, contactez un représentant [!DNL Adobe].

## Instructions d’utilisation {#usage-guidelines}

Gardez à l’esprit les contraintes suivantes lors de l’utilisation d’images avec cette intégration :

* **Offres d’image, et non URL de stockage :** [!DNL Dynamic Media] Les URL de stockage et les URL de diffusion publiées sont différentes. Ne créez pas d’offres à partir de liens de stockage, car la diffusion échoue. Utilisez plutôt des [offres d’image](/help/main/c-experiences/c-manage-content/manage-content.md) et des workflows de permutation d’image.
* **URL publiques dans le code personnalisé :** Pour référencer une URL d’image publique directement dans une offre ou un code personnalisé, hébergez l’image sur les propres serveurs web de l’organisation et utilisez cette URL. Impossible d&#39;obtenir une URL publiée pour une image téléchargée dans Experience Cloud en vue d&#39;une utilisation en dehors des workflows de ciblage [!DNL Target], car cette utilisation n&#39;est pas autorisée par contrat.
* **Ressources éligibles :** Seules les ressources chargées dans le dossier de ressources Experience Cloud (et les workflows pris en charge par cette intégration) sont incluses dans la portée, et non le catalogue [!DNL Dynamic Media Classic] complet.

## Configuration de Scene7 dans Target {#configure-scene7}

Procédez comme suit pour connecter [!DNL Dynamic Media Classic] ([!DNL Scene7]) :

1. Cliquez Sur **[!UICONTROL Administration]** > **[!UICONTROL Configuration De Scene7]**.
1. Saisissez les informations du compte [!DNL Dynamic Media Classic] :

   | Champ | Description |
   |---|---|
   | **Région** | Région du compte [!DNL Dynamic Media] : Amérique du Nord, Europe ou Asie. |
   | **Dossier ad hoc** | Emplacement du contenu en dehors du dossier cible chargé manuellement dans [!DNL Dynamic Media]. |
   | **Adresse e-mail** | Adresse e-mail utilisée pour se connecter à [!DNL Dynamic Media Classic] ([!DNL Scene7]). |
   | **Mot De Passe** | Mot de passe utilisé pour se connecter à [!DNL Dynamic Media Classic] ([!DNL Scene7]). |

   ![Champs de configuration Scene7](/help/main/administrating-target/assets/scene7-1.png)

1. Cliquez sur **[!UICONTROL Envoyer]**.

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-scene7-settings.md}}
