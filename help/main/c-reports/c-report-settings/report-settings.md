---
keywords: Target;rapports;paramètres de rapport;paramètre prédéfini;paramètre cible prédéfini;mesure;audience;période;paramètres;téléchargement;vue tabulaire;vue graphique;effet élévateur moyen;effet élévateur;limites de l’effet élévateur;intervalle de confiance;confiance;contribution des emplacements;moyenne glissante;méthodologie de calcul
description: Découvrez comment configurer les paramètres des rapports dans Adobe Target, notamment les mesures, les audiences, les périodes, etc.
title: Comment Configurer Les Paramètres Des Rapports ?
feature: Reports
role: User
level: Beginner, Intermediate
exl-id: 337579d1-c678-43b6-9e80-b5abe159c2d3
TQID: 'https://experienceleague.adobe.com/Nz7EFST7BeVE2FqfFkbWnp-hRJug7HPlOodak73H-Uo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1932'
ht-degree: 15%
---
# Prise en main des paramètres des rapports {#report-settings}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment enregistrer les paramètres prédéfinis de rapport, choisir la mesure, l’audience et la période d’un rapport, et utiliser les paramètres, la vue Tableau et les options d’affichage graphique.

>[!ENDSHADEBOX]

Les paramètres du rapport déterminent les éléments qui apparaissent dans un rapport dans [!DNL Adobe Target], tels que la mesure, l&#39;audience, la période, la méthodologie de comptage et la vue. Les paramètres du rapport peuvent être enregistrés en tant que paramètres prédéfinis pour une utilisation ultérieure.

Pour afficher un rapport :

1. Cliquez sur **[!UICONTROL Activités]**, puis sélectionnez l’activité souhaitée dans la liste.

1. Cliquez sur l’onglet **[!UICONTROL Rapports]**.

   ![Interface utilisateur des rapports](/help/main/c-reports/c-report-settings/assets/report-ui-refresh.png)

## Paramètre prédéfini Target {#section_51F67341465045BEB4F1A2FB638A8EB1}

Après avoir configuré le rapport d’une activité individuelle selon vos besoins (mesures, périodes, audiences, paramètres avancés, etc.), vous pouvez enregistrer jusqu’à dix paramètres prédéfinis différents. Tous les utilisateurs [!DNL Target] peuvent afficher, modifier et supprimer les paramètres prédéfinis, quelle que soit la personne qui les a créés.

Vous pouvez également enregistrer la configuration en tant que paramètre prédéfini (favori) par défaut. Il s’agit de la vue qui s’affiche lorsque vous affichez le rapport de cette activité.

### Création et gestion des paramètres prédéfinis

1. Configurez le rapport de l’activité selon vos besoins.

   Les paramètres disponibles sont décrits dans les sections suivantes.

1. En regard de **[!UICONTROL Paramètre prédéfini de Target]**, cliquez sur l’icône **[!UICONTROL Plus d’options]** ( ![Icône Plus d’options](/help/main/assets/icons/MoreSmallListVert.svg) ) > **[!UICONTROL Enregistrer en tant que nouveau]**.

   La boîte de dialogue **[!UICONTROL Créer un paramètre prédéfini]** s’affiche.

   ![Boîte de dialogue Nouveaux paramètres prédéfinis](/help/main/c-reports/c-report-settings/assets/report_preset_dialog-new.png)

1. Ajoutez un **[!UICONTROL nom du préréglage]** et passez en revue les informations de la section **[!UICONTROL Filtres]** pour vous assurer que le rapport est configuré comme vous le souhaitez.

1. (Conditionnel) Pour faire de ce paramètre prédéfini votre vue de rapport par défaut, faites glisser le bouton (bascule) **[!UICONTROL Définir comme paramètre prédéfini par défaut]** vers la position Activé .

1. Cliquez sur **[!UICONTROL Créer]**.

1. Pour utiliser un paramètre prédéfini existant, effectuez l’une des opérations suivantes :

   * **Select un paramètre prédéfini :** Select le paramètre prédéfini souhaité à partir de la liste déroulante **[!UICONTROL Paramètre prédéfini Target]**.
   * **Modifiez un paramètre prédéfini :** Select le paramètre prédéfini, puis modifiez la configuration du rapport selon vos besoins. Après avoir modifié la configuration et cliqué sur **[!UICONTROL Enregistrer]**, un astérisque ( &#42; ) s’affiche après le nom du paramètre prédéfini pour indiquer que celui-ci a été modifié. Pour créer un nouveau paramètre prédéfini à partir des modifications, cliquez sur l’icône **[!UICONTROL Plus d’options]** ( ![Icône Plus d’options](/help/main/assets/icons/MoreSmallListVert.svg) ) > **[!UICONTROL Mettre à jour]**.

     ![Boîte de dialogue Nouveaux paramètres prédéfinis](/help/main/c-reports/c-report-settings/assets/report_preset.png)

   * **Supprimer un paramètre prédéfini :** Select le paramètre prédéfini, cliquez sur l’icône **[!UICONTROL Plus d’options]** ( ![Icône Plus d’options](/help/main/assets/icons/MoreSmallListVert.svg) ) > **[!UICONTROL Supprimer]**, puis cliquez de nouveau sur **[!UICONTROL Supprimer]** pour confirmer. Les préréglages supprimés ne peuvent pas être récupérés.

### Gestion des erreurs de préréglage

Les alertes et les messages dans les rapports indiquent lorsqu’un préréglage devient non valide. L’alerte ou le message vous indique de choisir une audience, une mesure, un groupe d’hôtes ou une expérience différents pour rendre un paramètre prédéfini valide.

Un préréglage peut devenir non valide dans les cas suivants :

* Une audience de rapport a été supprimée de l’activité mais est référencée dans la définition de paramètre prédéfini.
* Une ou plusieurs mesures ont été supprimées, mais sont référencées dans la définition du préréglage. Par exemple, vous pouvez supprimer une ou plusieurs mesures de l’activité, puis ajouter de nouvelles mesures.
* Un ou plusieurs groupes d’hôtes (environnements) n’existent pas, mais sont référencés dans la définition du préréglage.
* Une ou plusieurs expériences ont été supprimées après la création du paramètre prédéfini, mais sont référencées dans la définition du paramètre prédéfini.
* Les entités référencées existent toujours, mais ont été mises à jour de manière à modifier la signification de la définition du paramètre prédéfini. Supposons, par exemple, que vous créiez un préréglage nommé « Chiffre d’affaires sur Chrome » et que vous mettiez ensuite à jour l’activité pour mesurer la mesure **[!UICONTROL Conversion]** au lieu de **[!UICONTROL Chiffre d’affaires]**. Cette mise à jour invalide sémantiquement la définition du préréglage.

## Barre d’outils du rapport {#report-toolbar}

La barre d’outils du rapport vous permet de choisir ce que le rapport affiche et comment il est enregistré, actualisé ou téléchargé.

![Barre d&#39;outils du rapport](/help/main/c-reports/c-report-settings/assets/report-toolbar.png)

| # | Champ | Détails |
|--- |--- |--- |
| 1 | **[!UICONTROL Préréglages]** | Select un paramètre prédéfini enregistré dans la liste déroulante. Voir [Création et gestion des paramètres prédéfinis](#create-and-manage-presets). |
| 2 | **[!UICONTROL Autres options]** ( ![Icône Autres options](/help/main/assets/icons/MoreSmallListVert.svg) ) | Accédez aux options **[!UICONTROL Enregistrer en tant que nouveau]** et **[!UICONTROL Supprimer]**. |
| 3 | **[!UICONTROL Mesure du rapport]** | Select une ou plusieurs [mesures de succès](/help/main/c-activities/r-success-metrics/success-metrics.md#overview) différentes à afficher dans le graphique et le graphique. Par défaut, la mesure principale est celle qui est déterminée dans la configuration des mesures de succès lorsque vous créez l’activité. Si vous modifiez la configuration et enregistrez à nouveau l’activité, la mesure principale pour le compte rendu des performances est mise à jour. Pour plus d’informations sur la sélection de plusieurs mesures, voir [Afficher plusieurs mesures dans un rapport](/help/main/c-reports/c-report-settings/view-multiple-metrics.md#view-multiple-metrics). |
| 4 | **[!UICONTROL Audience]** | Modifiez l’audience affichée dans le rapport. Pour plus d’informations, consultez la page [Audiences](/help/main/c-target/target.md#concept_A782F8481A5041EBA75103CB26376522). |
| 5 | **[!UICONTROL Plage De Dates Prédéfinie]** | Choisissez une période prédéfinie. Voir [Période](#date-range). |
| 6 | **[!UICONTROL Date de début]** | Affiche la date de début de la période actuelle du rapport. |
| 7 | **[!UICONTROL Date De Fin]** | Affiche la date de fin de la période actuelle du rapport. Cliquez sur l’icône **[!UICONTROL Calendrier]** ( ![icône de calendrier](/help/main/assets/icons/Calendar.svg) ) pour sélectionner de nouvelles dates de **[!UICONTROL début]** et de **[!UICONTROL fin]**. |
| 8 | **[!UICONTROL Paramètres des rapports]** ( ![Icône Paramètres des rapports](/help/main/assets/icons/Setting.svg) ) | Configurez la méthodologie de comptage, le contrôle, l’environnement, etc. Voir [Paramètres des rapports](#section_D99CE462107D45CABE0960F820E1E972). |
| 9 | **[!UICONTROL Télécharger]** ( ![Icône de téléchargement](/help/main/assets/icons/Download.svg) ) | Téléchargez les données du rapport au format [!DNL .csv] pour les importer rapidement dans Excel, Access ou d&#39;autres programmes d&#39;analyse de données. Pour plus d’informations, voir [Téléchargement de données au format CSV](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md). |
| 10 | **[!UICONTROL Actualiser]** ( ![Icône Actualiser](/help/main/assets/icons/Refresh.svg) ) | Actualisez la vue Tableau et Graphique du rapport sans actualiser la page entière, sa configuration ou sa période. |

### Période {#section_A410A768403C4E01891F95CB357E63ED}

Vous pouvez sélectionner la plage **[!UICONTROL 7 derniers jours]**, **[!UICONTROL 15 derniers jours]** ou **[!UICONTROL 30 derniers jours]**, ou la plage **[!UICONTROL Début de l’activité]** et **[!UICONTROL Début de l’activité - Fin de l’activité]**. Ces plages sont glissantes : si la date de début de l&#39;activité est inférieure au nombre de jours choisi, le calendrier affiche la plage à partir de la date de début. La plage est reportée une fois que la date de début est plus ancienne que le nombre de jours choisi, à mesure que la durée de l&#39;activité augmente.

Les rapports comportent les restrictions de date suivantes :

| Rapport | Restriction |
|--- |--- |
| Tous les rapports | La date de début doit être comprise dans les deux dernières années. |
| Rapports de groupe d’offres | Limité à 99 jours à compter de ce jour. |
| Rapports horaires | Limité à 15 jours. |

### Paramètres des rapports {#section_D99CE462107D45CABE0960F820E1E972}

Les options disponibles varient en fonction du type d’activité sélectionné. Pour configurer les paramètres du rapport :

1. Cliquez sur l’icône **[!UICONTROL Paramètres des rapports]** (![Icône Paramètres des rapports](/help/main/assets/icons/Setting.svg) ) (**8** dans l’illustration).

1. Effectuez les modifications souhaitées, comme décrit dans les options suivantes :

   +++ Méthodologie de calcul

   Select de la méthodologie souhaitée : **[!UICONTROL Visiteurs]**, **[!UICONTROL Visites]** ou **[!UICONTROL Impressions d’activité]**.

   La méthodologie de comptage peut également être choisie pour le graphique du rapport, lorsque vous affichez un rapport en mode graphique. Pour ce faire, cliquez sur la liste déroulante **[!UICONTROL Mon objectif de Principal]**, puis sélectionnez la méthodologie de comptage. La méthodologie est identique à celle sélectionnée dans la boîte de dialogue **[!UICONTROL Paramètres des rapports]**. La méthodologie de comptage des graphiques n’est pas prise en charge pour les activités **[!UICONTROL Automated Personalization]** (AP).

   Tenez compte des avertissements suivants :

   * Pour les [**[!UICONTROL activités de ciblage automatique &#x200B;]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md), il n’est pas possible de sélectionner&#x200B;**[!UICONTROL &#x200B; Visiteurs &#x200B;]**&#x200B;comme méthode de comptage. Le&#x200B;**[!UICONTROL &#x200B; ciblage automatique &#x200B;]**&#x200B;est le seul type d’activité que vous ne pouvez pas tracer pour les visiteurs.
   * Pour les activités qui utilisent [Analytics comme source de création de rapports (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md), vous ne pouvez pas tracer de manière cumulative les visiteurs, les visites ou les impressions.

   +++

   +++ Contrôle

   Select expérience de contrôle à utiliser pour calculer et comparer l’effet élévateur.

   +++

   +++ Environnement

   Select de l’environnement (groupe d’hôtes) à utiliser pour le rapport. Pour plus d’informations, voir [Hôtes](/help/main/administrating-target/hosts.md#hosts).

   Si votre organisation utilise [Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform/landing/home.html?lang=fr){target=_blank} (AEP) pour envoyer des données de mesures à [!DNL Target], l’environnement du flux de données AEP doit correspondre à l’environnement dans les paramètres de votre rapport [!DNL Target].

   +++

   +++ Exclusion des valeurs extrêmes

   Le bouton (bascule) **[!UICONTROL Exclure les valeurs extrêmes]** s’applique uniquement aux activités avec les types de mesures **[!UICONTROL Chiffre d’affaires]** et **[!UICONTROL Engagement]**. Pour plus d’informations, voir [Exclusion des commandes extrêmes](/help/main/c-reports/c-report-settings/excluding-extreme-orders.md#exclude-extreme-values).

   +++

   +++ Réinitialisation des données du rapport

   Cliquez sur **[!UICONTROL Réinitialiser les données du rapport]** pour supprimer les anciennes données de rapport. Les visiteurs actuels restent dans l’activité. Cette option est disponible uniquement pour les utilisateurs disposant des autorisations **[!UICONTROL Approbateur]**.

   >[!IMPORTANT]
   >
   >Cette opération est définitive et ne peut pas être annulée.

   +++

   +++ Dimension

   Select la dimension : Chiffre d’affaires par visiteur (RPV), Taux de commande, Valeur de commande moyenne (AOV) ou Ventes totales.

   +++

1. Cliquez ensuite sur **[!UICONTROL Enregistrer]**.

## Afficher les options

Selon le type d’activité, vous pouvez afficher le rapport dans différents formats. Select de l’icône souhaitée :

| Affichage | Détails |
|--- |--- |
| **[!UICONTROL Vue Tableau]** ( ![Icône Vue Tableau](/help/main/assets/icons/Table.svg) ) | Affiche le rapport sous forme de tableau. |
| **[!UICONTROL Vue Graphique]** ( ![Icône Vue Graphique](/help/main/assets/icons/GraphTrend.svg) ) | Affiche le rapport sous forme de graphique. |
| **[!UICONTROL Segments automatisés]** ( ![Icône Segments automatisés](/help/main/assets/icons/AutomatedSegment.svg) ) | Affiche le rapport [Segments automatisés](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md). Disponible uniquement pour les activités **[!UICONTROL Automated Personalization]** (AP) et **[!UICONTROL Ciblage automatique]** (AT). |
| **[!UICONTROL Attributs importants]** ( ![Icône Attributs importants](/help/main/assets/icons/ViewList.svg) ) | Affiche le rapport [Attributs importants](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md). Disponible uniquement pour les activités **[!UICONTROL Automated Personalization]** (AP) et **[!UICONTROL Ciblage automatique]** (AT). |

## Options du mode Tableau

### Effet élévateur moyen, limites de l’effet élévateur et intervalle de confiance {#section_0D87615B1D3344B3858BA494EEBC16FB}

Les rapports incluent plusieurs points de données et visualisations qui montrent les limites de l’effet élévateur et le niveau de confiance associé à votre activité. Ces éléments vous aident à déterminer un gagnant plus précisément. Pour plus d&#39;informations, voir [Calculs statistiques dans les tests A/B](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

Tenez compte des points suivants :

* Cette fonctionnalité est disponible uniquement lorsque vous affichez des rapports en mode **[!UICONTROL Tableau]**.
* Cette fonctionnalité n’est pas disponible pour les activités utilisant [Analytics comme source de rapports (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md).

### Contribution des emplacements {#section_5832F126AC114AE1ABFFF4D9B904393B}

Cliquez sur l’icône [**[!UICONTROL Contribution de l’emplacement]**](/help/main/c-reports/multivariate-test-reports/location-contribution-report.md) ( ![Icône Contribution de l’emplacement](/help/main/assets/icons/LocationContribution.svg) ) pour changer le rapport afin d’afficher la contribution par emplacement pour les activités de test multivarié (MVT).

## Options de la vue Graphique

Les options suivantes ne sont disponibles que lorsque vous affichez le rapport dans la vue **[!UICONTROL Graphique]**.

### Expériences {#section_3A450DE1FA7E43F0AAB73165EC3D1C34}

Select ou désélectionnez les expériences sur le côté gauche du graphique pour afficher ou masquer les expériences correspondantes dans le graphique.

### Moyenne cumulée {#section_59066693158C4433B87D07402C2BC6CD}

La moyenne glissante reflète les conversions cumulées (du début de la fenêtre de création de rapports à la date représentée sur le graphique) divisées par les visiteurs cumulés.

Select la vue graphique souhaitée dans la liste déroulante. Le nom de cette liste déroulante varie en fonction de la vue sélectionnée. Il s’agit de l’une des options suivantes :

* **[!UICONTROL Moyenne cumulée]**
* **[!UICONTROL Effet Élévateur Moyen En Cours]**
* **[!UICONTROL Quotidienne]**
* **[!UICONTROL Effet Élévateur Quotidien]**

Par défaut, le graphique est tracé en mode **[!UICONTROL Quotidien]**. Pour changer de mode, cliquez sur la liste déroulante **[!UICONTROL Quotidien]**, puis sélectionnez une option cumulative. Le nom de cette liste déroulante varie en fonction du mode sélectionné.

Il existe quatre modes pour les activités de **[!UICONTROL ciblage automatique]** : **[!UICONTROL contrôle quotidien]**, **[!UICONTROL ciblé quotidien]**, **[!UICONTROL contrôle cumulé]** et **[!UICONTROL ciblé cumulé]**.

### Ordre de traçage

L&#39;ordre par défaut dans lequel le graphe est tracé dépend du type d&#39;activité :

| Type d’activité | Commande |
|--- |--- |
| **[!UICONTROL Test A/B]** (y compris l’**[!UICONTROL affectation automatique]** et **[!UICONTROL Automated Personalization]**) | Ordre de création de l’expérience, par ordre décroissant. |
| **[!UICONTROL Ciblage d’expérience]** (XT) | Ordre des expériences dans l’activité. |
| **[!UICONTROL Test multivarié]** (MVT) | Ordre alphabétique par nom d’expérience. |
| **[!UICONTROL Recommandations]** | Ordre de création de l’expérience, par ordre décroissant. |

### Graphiques avec plus de 16 expériences

Si une activité comporte moins de 16 expériences, chaque expérience est tracée dans une couleur différente dans le graphique.

Si une activité comporte plus de 16 expériences, les lignes de couleur des 16 premières expériences s’affichent dans le graphique (certaines lignes se chevauchent, il semble donc qu’il y en ait moins de 16). Les lignes pour les 16 premières expériences peuvent être affichées à tout moment. Un point coloré en regard de chaque nom d’expérience dans le volet **[!UICONTROL Expériences]** sur le côté gauche indique que la ligne de tracé de l’expérience s’affiche dans la couleur correspondante.

Les expériences restantes sont grisées dans le volet **[!UICONTROL Expériences]** et aucune ligne de tracé correspondante ne s’affiche dans le graphique. Si vous faites défiler l’écran vers le bas dans le volet **[!UICONTROL Expériences]**, les noms des 17e à 26e expériences sont grisés, comme illustré ci-dessous :

Si vous passez la souris sur une expérience grisée, une nouvelle ligne de tracé grise correspondant à cette expérience s’affiche temporairement dans le graphique.

Pour afficher la ligne de tracé d’une expérience grisée en couleur, désélectionnez une expérience qui s’affiche en couleur en cliquant sur son nom, puis sélectionnez l’expérience grisée de votre choix en cliquant sur son nom. Supposons, par exemple, que vous souhaitiez afficher la ligne de tracé pour l’expérience R et que vous ne souhaitiez pas afficher la ligne pour l’expérience P. Cliquez sur le nom de l’expérience P pour le désélectionner, puis cliquez sur le nom de l’expérience R pour le sélectionner, comme illustré ci-dessous :

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-report-settings.md}}
