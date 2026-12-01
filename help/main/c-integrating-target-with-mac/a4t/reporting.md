---
keywords: analytics for target;a4t;analytics comme source des rapports;analytics
description: Découvrez comment utiliser Analytics pour [!DNL Target] (A4T). A4T permet d’accéder aux rapports Analytics pour les activités [!DNL Target] qui utilisent les mesures Analytics et les segments d’audience.
title: Rapports A4T
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: cab5dc5f-166a-468e-8382-ae734684afdd
TQID: 'https://experienceleague.adobe.com/oYF9-9IHLmdxfWV-k3FLYd26rkXgOE9CddNTldF9TSY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '1378'
ht-degree: 14%
---
# Rapports A4T {#a4t-reporting}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez le fonctionnement des rapports [!DNL Analytics for Target] (A4T) dans [!DNL Analytics] et [!DNL Target], et comment calculer le degré de confiance hors ligne pour les activités A4T.

>[!ENDSHADEBOX]

L’utilisation de [!DNL Adobe Analytics] comme source de création de rapports pour [!DNL Adobe Target] (A4T) permet d’accéder à [!DNL Analytics] rapports pour [!DNL Target] activités. Les rapports d’une activité peuvent être consultés dans [!DNL Analytics] et [!DNL Target]. Pour connaître les bonnes pratiques en matière de création de rapports avec [!DNL Analytics] pour [!DNL Target], consultez [cette page Adobe Express](https://express.adobe.com/page/Lo3Spm4oBOvwF/).

## Aperçu {#section_035A62D65608423285D8A5A54731E2C5}

Les rapports [!DNL Analytics] et [!DNL Target] mesurent les visiteurs et visiteuses qui accèdent au site (c’est-à-dire les personnes qui participent aux tests).

Chaque fois qu&#39;un visiteur voit du contenu d&#39;activité sur la page, [!DNL Target] effectue un appel direct serveur à serveur à [!DNL Analytics], y compris l&#39;activité et l&#39;expérience qu&#39;il a vues. [!DNL Target] appelle également [!DNL Analytics] chaque fois que la conversion est effectuée. [!DNL Analytics] ajoute la conversion en tant que nouvel événement [!DNL Analytics] spécifique nommé « Conversion d’activité », qui est suivi avec les autres données collectées par [!DNL Analytics].

Lorsque l’opération **[!UICONTROL Sélectionner]** est utilisée et que le rapport est trié sur *Participants*, seules les expériences ayant reçu des participants au cours de la période sélectionnée s’affichent dans les rapports.

>[!NOTE]
>
>Les rapports optimisés par [!DNL Target] ont une latence de quatre minutes. Pour les activités optimisées par A4T, dans les rapports [!DNL Target] et [!DNL Analytics], il peut s’écouler jusqu’à 24 heures après l’enregistrement initial de l’activité avant que les données du rapport ne puissent être divisées par expériences. Les données collectées au cours des premières 24 heures sont toujours exactes et sont affectées à la bonne expérience.

## Rapports dans Analytics {#analytics}

Une fois l’intégration A4T activée, [!DNL Analytics] fournit plusieurs dimensions et mesures pour les rapports A4T.

### Dimensions

| Dimension | Description |
|---|---|
| **[!UICONTROL Analytics for Target]** | Identifiant parent transmis par l’intégration. Le format de cette dimension est `Activity ID:Experience ID:3rd ID`. Les autres dimensions sont des classifications de cette dimension. |
| **[!UICONTROL Activités Target]** | Classification de la dimension **[!UICONTROL Analytics for Target]**. |
| **[!UICONTROL Expériences Target]** | Classification de la dimension **[!UICONTROL Analytics for Target]**. |
| **[!UICONTROL Activité Cible]** > **[!UICONTROL Expérience]** | Classification de la dimension **[!UICONTROL Analytics for Target]**. |
| **[!UICONTROL 3e ID]** | Peut être ignoré. |

### Mesures

| Mesure | Description |
|---|---|
| **[!UICONTROL Impressions d’activité]** | Correspond au nombre **[!UICONTROL Participants]** dans le rapport [!DNL Target]. |
| **[!UICONTROL Conversions d’activités]** | Correspond au nombre **[!UICONTROL Conversions personnalisées]** dans le rapport [!DNL Target]. |

Dans [!DNL Analysis Workspace], utilisez le panneau **[!UICONTROL Analytics for Target]** pour analyser les activités et expériences [!DNL Target] avec effet élévateur et degré de confiance. Pour plus d’informations, consultez [Panneau Analytics for Target (A4T)](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/a4t-panel.html?lang=fr).

>[!IMPORTANT]
>
>Si le rapport **[!UICONTROL Activités Target]** dans [!DNL Analytics] répertorie « non spécifiées » au lieu de répertorier les activités, une mise à jour du compte configuré est requise. Contactez l’assistance clientèle pour résoudre ce problème.

Pour obtenir des informations détaillées et des exemples, ouvrez le tutoriel [Analytics et Target : bonnes pratiques relatives à l’analyse](https://express.adobe.com/page/Lo3Spm4oBOvwF/), fourni par Adobe Experience League.

## Rapports dans [!DNL Target] {#section_C0D1F17F88374B6690BF904D7B83B42E}

Lorsque [!DNL Analytics] est utilisé comme source de création de rapports, les rapports dans [!DNL Target] affichent les données collectées à partir de [!DNL Analytics]. Le rapport diffère quelque peu des autres rapports [!DNL Target] :

* La liste **[!UICONTROL Audiences]** affiche les audiences disponibles pour la suite de rapports [!DNL Analytics].
* La liste **[!UICONTROL Mesure]** affiche chaque mesure disponible via [!DNL Analytics], y compris les mesures personnalisées ou calculées intégrées à [!DNL Analytics].
* Tout nombre qui augmente est indiqué comme positif dans le rapport, même lorsqu’une augmentation n’est pas souhaitée. Par exemple, même si l’objectif est un taux de rebond inférieur, un taux de rebond supérieur est indiqué comme gagnant avec l’effet élévateur le plus élevé. Tenez compte de ces mesures et d’autres mesures similaires, et déterminez si une augmentation ou une diminution est préférable, lors de la prise de décisions basées sur les rapports.

Une mesure ou une audience peut être appliquée au rapport dans [!DNL Target] une fois que l’activité a commencé ou même une fois le test terminé. Il n&#39;est pas nécessaire de savoir à l&#39;avance exactement ce qu&#39;il faut mesurer. Le rapport [!DNL Analytics] complet peut être consulté directement à partir de la page du rapport d&#39;activité.

## Création de l’activité {#section_311586E3FF5541E7A91D1A3CE5F9ACE3}

Lors de la création de l’activité, un objectif doit être spécifié pour l’activité sur la page **[!UICONTROL Paramètres]**. Cet objectif devient la mesure par défaut du rapport et est systématiquement répertorié en tant que première option dans le sélecteur de mesures. Les segments pour les rapports ne peuvent pas être sélectionnés comme dans une activité [!DNL Target] normale, car un test avec [!DNL Analytics] utilise [!DNL Adobe Analytics] segments au lieu de [!DNL Target] audiences. Pour la procédure complète, voir [Créer une activité qui utilise Analytics comme source de création de rapports](/help/main/c-integrating-target-with-mac/a4t/campaign-creation.md).

## Calculs de confiance hors ligne {#section_B34BD016C8274C97AC9564F426B9607E}

Les intervalles de confiance d’A4T peuvent être calculés hors ligne avec le fichier Excel [!DNL Target] [Calculateur de confiance complet](/help/main/assets/complete_confidence_calculator.xlsx). Le calcul nécessite une exportation de données de [!DNL Analytics].

### Méthode de calcul du degré de confiance {#offline-concept}

Pour A4T, un calcul de [test t de Welch](https://en.wikipedia.org/wiki/Welch%27s_t-test){target=_blank} est utilisé pour les variables continues (plutôt que pour les mesures binaires). Dans [!DNL Analytics], un visiteur est toujours suivi et chaque action entreprise est comptabilisée. Par conséquent, si un visiteur achète plusieurs fois ou atteint plusieurs fois une mesure de succès, les accès supplémentaires sont comptabilisés. La mesure devient ainsi une variable continue.

Pour effectuer le calcul du test t de Welch, la « somme des carrés » est nécessaire pour calculer la variance, qui est utilisée dans le dénominateur de la statistique t. [Les calculs statistiques dans les tests A/B](/help/main/c-reports/statistical-methodology/statistical-calculations.md) expliquent les détails des formules mathématiques utilisées. La somme des carrés peut être extraite de [!DNL Analytics]. Pour obtenir la somme des données des carrés, une exportation au niveau du visiteur est nécessaire pour la mesure en cours d’optimisation, pour une période d’échantillonnage.

Par exemple, lors de l’optimisation des pages vues par visiteur, exportez un échantillon du nombre total de pages vues par visiteur pendant une période spécifiée, peut-être deux jours (quelques milliers de points de données sont tout ce qui est nécessaire). Puis carrez chaque valeur et additionnez les totaux (l’ordre des opérations est ici critique). Cette valeur de « somme des carrés » est ensuite utilisée dans le calculateur de confiance complet. Utilisez la section « recettes » de cette feuille de calcul pour ces valeurs.

### Exporter les données au niveau du visiteur {#export-visitor-data}

Les étapes suivantes utilisent la fonctionnalité d’exportation de données [!DNL Analytics] pour demander les données au niveau du visiteur.

1. Connectez-vous à [!DNL Adobe Analytics].

1. Cliquez sur **[!UICONTROL Outils]** > **[!UICONTROL Data Warehouse]**.

1. Dans l’onglet **[!UICONTROL Demande de Data Warehouse]**, remplissez les champs. Pour plus d’informations sur chaque champ, voir « Description des demandes de Data Warehouse » dans [Data Warehouse](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/data-warehouse.html?lang=fr).

   +++ Champs de requête Data Warehouse

   | Champ | Instructions |
   |---|---|
   | **[!UICONTROL Nom de la demande]** | Spécifiez un nom pour la requête. |
   | **[!UICONTROL Date de création du rapport]** | Spécifiez une période et une granularité. |
   | **[!UICONTROL Segments disponibles]** | Appliquez un segment, le cas échéant. |
   | **[!UICONTROL Ventilations]** | Sélectionnez les dimensions souhaitées. La version standard est prête à l’emploi, tandis que la version personnalisée inclut des eVars et des props. |
   | **[!UICONTROL Mesures]** | Sélectionnez les mesures souhaitées. La mesure Standard est prête à l’emploi, alors que la mesure Personnalisée inclut des événements personnalisés. |
   | **[!UICONTROL Aperçu Du Rapport]** | Vérifiez les paramètres avant de planifier le rapport. |
   | **[!UICONTROL Planifier la livraison du rapport]** | Entrez une adresse e-mail à laquelle envoyer le fichier, nommez le fichier, puis sélectionnez **[!UICONTROL Envoyer immédiatement]**. |

   **[!UICONTROL Date de création de rapports]** : la bonne pratique consiste à ne pas sélectionner plus d’une heure ou d’un jour de données pour la première requête. Les fichiers Data Warehouse prennent plus de temps à traiter que la période demandée. Il est donc toujours recommandé de demander d’abord une petite période de données pour s’assurer que le fichier renvoie le résultat attendu. Ensuite, accédez au Gestionnaire de requêtes, dupliquez la requête et demandez à nouveau plus de données. En outre, si la granularité est définie sur une valeur autre que « Aucune », la taille du fichier augmente considérablement.

   ![Data Warehouse](/help/main/c-reports/assets/datawarehouse.png)

   **[!UICONTROL Répartitions]** : il est recommandé d’utiliser « Identifiant visiteur » si des informations sur le niveau de l’identifiant visiteur sont nécessaires, plutôt que « Identifiant visiteur Experience Cloud ».

   * L&#39;identifiant visiteur est l&#39;identifiant final utilisé par [!DNL Analytics]. Il s’agit d’un AID (si le client est un ancien client) ou d’un MID (si le client est nouveau ou a effacé les cookies depuis le lancement du service d’identification des visiteurs MC).
   * L’identifiant visiteur Experience Cloud est défini uniquement pour les clients qui sont nouveaux ou qui ont effacé les cookies depuis le lancement du service d’identification des visiteurs MC.

   **[!UICONTROL Aperçu Du Rapport]** :

   ![Data Warehouse 2](/help/main/c-reports/assets/datawarehouse2.png)

   **[!UICONTROL Planifier la diffusion]** : le fichier peut être diffusé par FTP dans les **[!UICONTROL Options de diffusion avancées]**.

   ![Planifier la livraison du rapport](/help/main/c-reports/assets/datawarehouse3.png)

   +++

1. Cliquez sur **[!UICONTROL Demander ce rapport]**.

   La livraison du fichier peut prendre jusqu’à 72 heures, selon le volume de données demandé. Vous pouvez vérifier à tout moment la progression de la requête en cliquant sur **[!UICONTROL Outils]** > **[!UICONTROL Data Warehouse]** > **[!UICONTROL Gestionnaire de requêtes]**. Pour demander à nouveau des données qui ont été demandées dans le passé, dupliquez l’ancienne demande à partir du **[!UICONTROL Gestionnaire de requêtes]**.

Pour plus d’informations sur [!DNL Data Warehouse], voir les liens suivants dans la documentation d’aide d’[!DNL Analytics] :

* [Créer une demande Data Warehouse](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/t-dw-create-request.html?lang=fr)
* [Bonnes pratiques relatives à Data Warehouse](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/data-warehouse-bp.html?lang=fr)

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-reporting.md}}
