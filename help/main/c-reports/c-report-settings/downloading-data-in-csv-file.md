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
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '705'
ht-degree: 16%
---
# Télécharger des données dans un fichier CSV {#download-csv}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment télécharger les données de rapport au format CSV, ce que contient chaque rapport exporté et les limites qui s&#39;appliquent.

>[!ENDSHADEBOX]

Le téléchargement des données de rapport au format .csv vous permet de les importer rapidement dans [!DNL Excel], [!DNL Access] ou d’autres programmes d’analyse de données.

## Bonnes pratiques

* Transmettez le paramètre `orderTotal` pour enregistrer une commande.
* Les valeurs transmises par le biais du paramètre mbox `ProductPurchasedId` sont répertoriées dans le rapport **[!UICONTROL Détails de la commande]**.
* Inclure un `orderID` et un `orderTotal`, de sorte que les commandes en double soient automatiquement ignorées.

## Avertissements {#section_49B9590904A645B18E694B4EFFFC1DEF}

Les avertissements suivants s’appliquent à l’option **[!UICONTROL Télécharger]** :

| Avertissement | Détails |
|--- |--- |
| Rapports disponibles au téléchargement | Vous pouvez télécharger les deux rapports pour les activités de **[!UICONTROL test A/B]**, **[!UICONTROL Automated Personalization]**, **[!UICONTROL ciblage d’expérience]** et **[!UICONTROL multivarié]**. Vous ne pouvez pas télécharger le rapport **[!UICONTROL Mesures de succès]** pour les activités **[!UICONTROL Recommendations]**. |
| Expériences sans données | Les expériences auxquelles aucune donnée n’est associée ne sont pas enregistrées dans le rapport téléchargé. |
| Audiences | Les audiences appliquées dans l’interface utilisateur de création de rapports [!DNL Target] ne sont pas transférées vers le rapport téléchargé. |
| Mesures multiples | Les rapports générés pour le téléchargement de fichiers .csv sont incohérents si l’activité utilise plusieurs mesures. Le rapport téléchargeable n’est généré qu’en fonction des paramètres du rapport et prend en compte la même valeur pour toutes les autres mesures utilisées. La source de vérité est toujours le rapport affiché dans l’interface utilisateur [!DNL Target]. |

## Téléchargement d’un rapport

Deux rapports peuvent être téléchargés. Select celui qui correspond à l’analyse que vous souhaitez effectuer.

1. Cliquez sur **[!UICONTROL Activités]**, puis sélectionnez l’activité souhaitée dans la liste. Pour filtrer une longue liste d&#39;activités, consultez [Afficher un rapport](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B).
1. Cliquez sur l’onglet **[!UICONTROL Rapports]**.
1. Cliquez sur l’icône **[!UICONTROL Télécharger]** ( ![Icône Télécharger](/help/main/assets/icons/Download.svg) ), puis sélectionnez le type de rapport à télécharger pour analyse dans [!DNL Excel] et d’autres outils :

   * [**[!UICONTROL Exportation du rapport au format CSV]**](#section_38BD9743EB254453B5F4A0A6F2720CD3)
   * [**[!UICONTROL Exportation des détails des commandes au format CSV]**](#section_96B3F578F91F4CA3AFE38BACA2A0F11E)

   ![Menu de téléchargement](assets/download.png)

## [!UICONTROL Exportation du rapport au format CSV] {#section_38BD9743EB254453B5F4A0A6F2720CD3}

Le rapport **[!UICONTROL Mesures de succès]** fournit des informations sur vos mesures de succès, ainsi que sur les mesures suivantes qui ne sont pas disponibles dans l’interface utilisateur [!DNL Target] :

* Le temps moyen jusqu’à la conversion en heures, qui indique le temps nécessaire au visiteur moyen pour atteindre le point de conversion.
* Somme des revenus, au carré, pour les calculs de confiance statistique hors ligne.

Les données sont enregistrées jusqu&#39;à la fin de l&#39;activité.

>[!NOTE]
>
>Le rapport CSV inclut uniquement des données brutes. Il n’inclut pas les mesures calculées telles que le chiffre d’affaires par visiteur, l’effet élévateur ou le degré de confiance utilisé pour les tests A/B. Pour calculer ces mesures, téléchargez le fichier Excel [!DNL Target] [Calculateur de confiance complet](/help/main/assets/complete_confidence_calculator.xlsx) et saisissez les valeurs de l’activité, ou consultez [Calculs statistiques dans des tests A/B](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

## [!UICONTROL Exportation des détails des commandes au format CSV] {#section_96B3F578F91F4CA3AFE38BACA2A0F11E}

Le rapport **[!UICONTROL Détails de la commande]** fournit des informations sur vos commandes. Cela ne fonctionne que si vous avez des commandes. Le tableau suivant décrit les informations qu’il contient :

| Informations | Détails |
|--- |--- |
| Date et heure de la commande | Date et heure auxquelles la commande a été passée. |
| Montant de la commande | Disponible si vous avez inséré une mbox Placer une commande. |
| Indicateur de commande | Indique les commandes en double ou extrêmes. Pour connaître les règles qui déterminent quand une commande est marquée comme extrême, voir [Exclure les valeurs extrêmes](/help/main/c-reports/c-report-settings/excluding-extreme-orders.md#exclude-extreme-values). |
| ID de produit | La longueur totale des identifiants de produit, concaténés avec des virgules, ne doit pas dépasser 255 caractères. Dans le cas contraire, les identifiants ne s’affichent pas correctement dans le rapport. Par exemple, si votre commande contient des produits avec les identifiants « aa, bb », la longueur totale est « aa, bb » = 5. |
| Expérience | Dans le rapport **[!UICONTROL Détails de la commande]** pour les activités de **[!UICONTROL test A/B]**, **[!UICONTROL ciblage d’expérience]** (XT) et **[!UICONTROL test multivarié]** (MVT), la colonne **[!UICONTROL Expérience]** contient l’expérience `localId`. Il s’agit de la valeur de sortie de `$campaign.recipe.id` dans les jetons de l’offre.Les activités <br>**[!UICONTROL Automated Personalization &#x200B;]**(AP) n’ont pas de colonne&#x200B;**[!UICONTROL &#x200B; Experience &#x200B;]**. La colonne&#x200B;**[!UICONTROL &#x200B; Nom de l’algorithme &#x200B;]**&#x200B;a été remplacée par la terminologie « Contrôle » ou « Ciblé », comme indiqué ailleurs dans [!DNL Target].<br>**[!UICONTROL Les activités Recommendations]** n’ont pas été affectées. |

>[!NOTE]
>
>* Le rapport de commande comprend quatre semaines de données pour l’environnement par défaut (groupe d’hôtes) et deux semaines de données pour tous les autres environnements qui ne sont pas des environnements par défaut.
>* Les mesures de chiffre d’affaires qui sont définies sur **[!UICONTROL Incrémentent le nombre et conservent l’utilisateur dans les détails de commande du journal d’activité]** uniquement pour la première commande effectuée par le même visiteur. Toutes les commandes suivantes augmentent le nombre de conversions, mais elles n&#39;ajoutent pas de chiffre d&#39;affaires aux ventes à prix coûtant, aux ventes à valeur ajoutée ou aux ventes, et elles ne sont pas incluses dans le rapport **[!UICONTROL Détails de la commande]**.


{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-downloading-data-in-csv-file.md}}
