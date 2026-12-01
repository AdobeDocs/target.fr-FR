---
keywords: rapports;télécharger les rapports;csv;mesure de succès;détails de commande
description: Découvrez comment télécharger des données des activités Adobe [!DNL Target] au format CVS pour les importer rapidement dans Excel, Access ou d'autres programmes d'analyse de données.
title: Comment Télécharger Les Données D’Un Rapport Dans Un Fichier CSV ?
feature: Reports
role: User
level: Intermediate
exl-id: b4387184-8730-4367-8bc3-52d8fbe2583e
TQID: 'https://experienceleague.adobe.com/-1FEosKnw-h8hRoK-VTO9VZsi5vIghnMnZp-fUUXo2U'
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
source-git-commit: 9e4196027195539cbd7ececa1ebc02f463636c4f
workflow-type: tm+mt
source-wordcount: '738'
ht-degree: 35%
---
# Téléchargement des données dans un fichier CSV

Téléchargez les données au format .csv pour les importer rapidement dans [!DNL Excel], [!DNL Access] ou d’autres programmes d’analyse de données.

Pour télécharger les données dans un fichier CSV, procédez comme suit :

1. Cliquez sur **[!UICONTROL Activités]**, puis sélectionnez l’activité souhaitée dans la liste.

   Si vous avez de nombreuses activités, cliquez sur l’icône Filtrer ( ![icône Filtrer](/help/main/assets/icons/Filter.svg) ) pour filtrer la liste en sélectionnant des options dans les listes déroulantes [!UICONTROL Type], [!UICONTROL Statut], [!UICONTROL Reporting Source], [!UICONTROL Experience Composer], [!UICONTROL Type de mesures] et [!UICONTROL Activity Source].

1. Cliquez sur l’onglet **[!UICONTROL Rapports]**.
1. Cliquez sur l’icône **[!UICONTROL Télécharger]** ( ![Icône Télécharger](/help/main/assets/icons/Download.svg) ), puis sélectionnez un type de rapport à télécharger pour analyse dans Excel et d’autres outils.

   * [!UICONTROL Exporter les rapports au format CSV]
   * [!UICONTROL Exportation des détails des commandes au format CSV]

## [!UICONTROL Exportation du rapport au format CSV] {#section_38BD9743EB254453B5F4A0A6F2720CD3}

Le rapport [!UICONTROL Mesures de succès] vous montre des informations sur vos mesures de succès et les mesures suivantes qui ne sont pas disponibles dans l’interface utilisateur [!DNL Target] :

* Temps moyen avant conversion en heures, afin que vous sachiez en combien de temps le visiteur moyen parvient au point de conversion.
* Somme des recettes, quadratique, pour le calcul de fiabilité statistique hors ligne.

Les données sont enregistrées jusqu’au terme de l’activité.

>[!NOTE]
>
>Le rapport CSV inclut uniquement des données brutes et n’inclut pas de mesures calculées telles que les recettes par visiteur, l’effet élévateur ou le degré de confiance utilisé pour les tests A/B. Pour calculer ces mesures calculées, téléchargez le fichier Excel [!DNL Target] [Calculateur de confiance complet](/help/main/assets/complete_confidence_calculator.xlsx) pour saisir la valeur de l’activité ou passez en revue [les calculs statistiques dans les tests A/B](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

## [!UICONTROL Exportation des détails des commandes au format CSV] {#section_96B3F578F91F4CA3AFE38BACA2A0F11E}

Le rapport [!UICONTROL Détails de la commande] affiche des informations sur vos commandes, notamment :

* Date et heure de la commande
* Montant de la commande (si vous avez inséré une mbox Passer une commande)

  Le rapport [!UICONTROL Détails de la commande] ne fonctionne que si vous avez des commandes.

* Indicateur de commande (commandes en double ou extrêmes)

  Un ordre est marqué comme extrême s’il est supérieur à +/- 3 écarts types par rapport à la valeur d’ordre moyenne. Ce calcul utilise le dernier mois de données (jusqu’au moment où le calcul a été effectué). Les commandes extrêmes d’une activité sont exclues une fois que celle-ci a été exécutée pendant une heure ou après 15 commandes, selon le critère qui survient en premier. Pour plus d’informations, voir [Exclusion des commandes extrêmes](/help/main/c-reports/c-report-settings/excluding-extreme-orders.md#task_2AE7743FFCDD466DAEEB720BE5F33DAA).

* ID de produit

  La longueur totale des ID de produit, concaténés avec des virgules, ne doit pas dépasser 255 caractères ou les ID ne s’affichent pas correctement dans le rapport. Si, par exemple, votre commande comprend des produits avec les identifiants « aa, bb », alors la longueur totale est « aa,bb » = 5.

* Expérience

  Dans le rapport [!UICONTROL Détails de la commande] pour les activités de [!UICONTROL test A/B], [!UICONTROL ciblage d’expérience] (XT) et [!UICONTROL test multivarié] (MVT), la colonne [!UICONTROL Expérience] contient l’expérience `localId`. Il s’agit de la valeur de sortie de `$campaign.recipe.id` dans les jetons de l’offre.

  Il n’existe pas de colonne [!UICONTROL Expérience] pour les activités d’[!UICONTROL Automated Personalization]. La colonne [!UICONTROL Nom de l’algorithme] actuelle a été remplacée par la terminologie « Contrôle » ou « Ciblé », comme indiqué ailleurs dans [!DNL Target].

  Cela n’a aucun impact sur les activités de [!UICONTROL Recommandations].

>[!NOTE]
>
>* Le rapport de commande comprend quatre semaines de données pour l’environnement par défaut (groupe d’hôtes) et deux semaines de données pour tous les autres environnements qui ne sont pas des environnements par défaut.
>* Les mesures de revenus qui sont définies sur « [!UICONTROL Incrémenter le décompte et maintenir l’utilisateur dans les détails de commande de journal &#x200B;] » uniquement pour la première commande effectuée par le même visiteur. Toutes les commandes suivantes augmentent le nombre de conversions, mais n&#39;ajoutent pas de chiffre d&#39;affaires à RPV/AOV/Sales, et ne sont pas incluses dans le rapport [!UICONTROL Détails de commande].

## Bonnes pratiques

* Pour enregistrer un enregistrement de commande, le paramètre `orderTotal` doit être transmis.
* Les valeurs transmises par le biais du paramètre mbox `ProductPurchasedId` sont répertoriées dans le rapport [!UICONTROL Détails de la commande].
* Une bonne pratique consiste à inclure un `orderID` et un `orderTotal`. Ainsi, les commandes en double seront automatiquement ignorées.

## Avertissements {#section_49B9590904A645B18E694B4EFFFC1DEF}

Les informations suivantes s&#39;appliquent à l&#39;option [!UICONTROL Télécharger] :

* Vous pouvez télécharger les deux rapports pour les activités de [!UICONTROL test A/B], [!UICONTROL Automated Personalization], [!UICONTROL ciblage d’expérience] et [!UICONTROL multivarié]. Vous ne pouvez pas télécharger le rapport [!UICONTROL Mesures de succès] pour les activités [!UICONTROL Recommendations].
* L’option [!UICONTROL Télécharger] n’est pas disponible pour les activités de [!UICONTROL test A/B] et de [!UICONTROL ciblage d’expérience] créées avant la version 15.7.1 de [!DNL Target] (juillet 2015).
* Les expériences auxquelles aucune donnée n’est associée ne sont pas enregistrées dans le rapport téléchargé.
* Les audiences appliquées dans l’interface utilisateur de création de rapports [!DNL Target] ne sont pas transférées vers le rapport de téléchargement.
* Les rapports générés pour le téléchargement de fichiers .csv sont incohérents si l’activité utilise plusieurs mesures. Le rapport téléchargeable n’est généré qu’en fonction des paramètres du rapport et prend en compte la même valeur pour toutes les autres mesures utilisées. La source de vérité est toujours le rapport affiché dans l’interface utilisateur de [!DNL Target].

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-downloading-data-in-csv-file.md}}
