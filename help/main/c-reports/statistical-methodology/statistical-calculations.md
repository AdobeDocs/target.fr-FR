---
keywords: rapports;méthodologie statistique;calculs statistiques;statistiques;moyenne;taux de conversion;chiffre d’affaires par visiteur;rpv;intervalle de confiance;effet élévateur;test de richesse;calculs hors ligne
description: Découvrez les calculs statistiques utilisés dans les [!UICONTROL activités de test A/B] manuelles dans [!DNL Adobe Target].
title: Comment puis-je connaître les calculs statistiques utilisés dans les activités de [!UICONTROL test A/B] ?
feature: Reports
role: User
level: Experienced
exl-id: 5f7377b9-0567-4b6f-8968-4696b2088d0a
TQID: 'https://experienceleague.adobe.com/LEFFg6KjhxYM0jMRGOPcHwLzZ07SOBh-Faf3JK3Pfn4'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '1531'
ht-degree: 0%
---
# Calculs statistiques dans les tests A/B {#statistical-calculations}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment [!DNL Adobe Target] calcule le taux de conversion, l’effet élévateur et le degré de confiance des tests A/B manuels avec le test t de Welch et les méthodologies bayésiennes.

>[!ENDSHADEBOX]

Cet article documente les calculs statistiques détaillés utilisés dans les tests A/B manuels dans [!DNL Adobe Target]. Il fournit des définitions pour les mesures de décision **[!UICONTROL Taux de conversion]**, **[!UICONTROL Intervalle de confiance du taux de conversion]**, **[!UICONTROL Effet élévateur]**, **[!UICONTROL Intervalle de confiance de l’effet élévateur]**, **[!UICONTROL Confiance]** et **[!UICONTROL Bayésien]**.

## Méthodologies statistiques

Une activité de **[!UICONTROL Test A/B]** (manuel) prend en charge deux méthodologies statistiques, que vous sélectionnez par activité dans [Objectifs et paramètres](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_statistical-methodology) :

| Méthodologie | Détails | Disponibilité |
|--- |--- |--- |
| [Test t de Welch](#welchs-t-test) | Méthodologie fréquentiste qui signale un pourcentage de **[!UICONTROL confiance]** et un intervalle de confiance, en fonction d’un test d’hypothèse de taille d’échantillon fixe. | Utilisé pour les activités avec un objectif principal de **[!UICONTROL chiffre d’affaires]** ou **[!UICONTROL engagement]**. |
| [Bayésien](#bayesian-statistics) | Méthodologie qui indique les résultats sous forme de probabilités, telles que **[!UICONTROL Chance de contrôler le temps]** et intervalles crédibles, calculés à partir de la loi a posteriori complète de la mesure d’objectif de chaque expérience. | Disponible uniquement pour les activités dont la mesure d’objectif principale est **[!UICONTROL Conversion]**. |

## test en t de Welch {#welchs-t-test}

Les sections suivantes expliquent les calculs sous-jacents aux colonnes du rapport, comme illustré ci-dessous.

![Rapport cible affichant le [!UICONTROL taux de conversion], l’[!UICONTROL effet élévateur moyen et l’intervalle de confiance] et le [!UICONTROL degré de confiance] d’une activité de test A/B.](/help/main/c-reports/statistical-methodology/img/target_report.png)

### Taux de conversion et chiffre d’affaires par visiteur (RPV)

L’illustration suivante présente le **[!UICONTROL taux de conversion]**, l’**[!UICONTROL intervalle de confiance du taux de conversion]** et le nombre de **[!UICONTROL conversions]** dans un rapport [!DNL Target]. Par exemple, la première ligne indique que, pour l’expérience A, le **[!UICONTROL taux de conversion]** est de 25,81 %, l’**[!UICONTROL intervalle de confiance]** est de ±7,7 % et 32 conversions ont été enregistrées. Étant donné que 124 visiteurs ont vu l’expérience, cela équivaut à 32/124 = 25,81 %.

<p style="text-align:center;"><img width="25%" src="img/conv_rate.png"></p>

Le taux de conversion, ou **moyenne**, *μ<sub>ν</sub>*, de chaque expérience *ν* dans une expérience est défini comme le rapport de la somme de la mesure par rapport au nombre d’unités affectées à cette mesure, *N<sub>ν</sub>* :

<p style="text-align:center;"><img width="125px" src="img/mean_definition.png"></p>

Dans cette formule :

* *Y<sub>iv</sub>* est la valeur de la mesure pour chaque unité *i* affectée à une expérience donnée *ν*.

* La somme des unités *i* dépend du choix de la méthode de comptage :

  * Si **[!UICONTROL Visiteurs]** sont utilisés comme méthode de comptage, chaque unité est un visiteur unique, défini comme un participant unique à l’activité pendant toute la durée de l’activité.
  * Si **[!UICONTROL Visites]** sont utilisées comme méthode de comptage, chaque unité est une visite unique, définie comme un participant unique à une expérience au cours d’une session [!DNL Target] (avec un `sessionId` unique). Lorsque `sessionId` change ou que le visiteur atteint l’étape de conversion, une nouvelle visite est comptabilisée.
  * Si la méthode de comptage **[!UICONTROL Impressions d’activité]** est utilisée, chaque unité est une impression unique, définie comme chaque fois qu’un visiteur charge une page de l’activité.

### Intervalle de confiance de la moyenne (taux de conversion)

L’intervalle de confiance du taux de conversion est la plage des taux de conversion possibles qui est cohérente avec les données sous-jacentes.

Lorsque vous exécutez une expérience, le taux de conversion d’une expérience est une *estimation* du taux de conversion « vrai ». Pour quantifier l’incertitude dans cette estimation, [!DNL Target] utilise un intervalle de confiance. [!DNL Target] signale toujours un intervalle de confiance de 95 %, ce qui signifie qu’à la fin, 95 % des intervalles de confiance calculés incluent le taux de conversion réel de l’expérience.

Un intervalle de confiance à 95 % du taux de conversion *μ<sub>ν</sub>* est défini comme la plage de valeurs :

<p style="text-align:center;"><img width="30%" src="img/confidence_interval.png"></p>

L’erreur standard pour la moyenne est définie comme suit :

<p style="text-align:center;"><img width="75px" src="img/se_conv_continuous.png"></p>

Une estimation non biaisée de l’écart type échantillon est utilisée :

<p style="text-align:center;"><img width="200px" src="img/stdev_definition.png"></p>

Lorsque la campagne est une campagne de taux de conversion (c’est-à-dire lorsque la mesure de conversion est binaire), l’erreur standard se réduit à :

<p style="text-align:center;"><img width="150px" src="img/se_conv.png"></p>

### Effet élévateur

L’illustration suivante présente l’**[!UICONTROL effet élévateur]** et l’**[!UICONTROL intervalle de confiance de l’effet élévateur]** dans un rapport [!DNL Target]. Le nombre représente la moyenne de la plage des limites de l’effet élévateur, et la flèche indique si l’effet élévateur est positif ou négatif. La flèche s’affiche en gris jusqu’à ce que le degré de confiance atteigne 95 %. Une fois le degré de confiance franchi ce seuil, la flèche est verte ou rouge, en fonction d’une courbe d’élévation positive ou négative.

<p style="text-align:center;"><img width="35%" src="img/lift.png"></p>

L’effet élévateur entre une expérience *ν* et l’expérience de contrôle *ν<sub>0</sub>* est le « delta » relatif dans les taux de conversion, défini comme :

<p style="text-align:center;"><img width="15%" src="img/lift_definition.png"></p>

Les taux de conversion individuels sont tels que définis ci-dessus. Plus simplement :

```
Lift(Experience N) = (Performance_Experience_N - Performance_Control)/ Performance_Control
```

Si le taux de conversion de l’expérience de contrôle *ν<sub>0</sub>* est de 0, il n’y a pas d’effet élévateur.

### [!DNL Confidence Interval of Lift]

Le graphique en boîte de la colonne **[!UICONTROL Effet élévateur moyen et intervalle de confiance]** représente la valeur moyenne et l’intervalle de confiance **[!UICONTROL de l’effet élévateur à 95 %]**. L’indicateur est gris lorsque l’intervalle de confiance d’une expérience de non-contrôle chevauche l’intervalle de confiance de l’expérience de contrôle. Le graphique à boîtes est vert ou rouge lorsque l’intervalle de confiance d’une expérience est supérieur ou inférieur à l’intervalle de confiance de l’expérience de contrôle.

L’erreur standard de l’effet élévateur entre une expérience *ν* et l’expérience de contrôle *ν<sub>0</sub>* est définie comme suit :

<p style="text-align:center;"><img width="35%" src="img/se_lift.png" alt="métrique-moyen"></p>

L’intervalle de confiance à 95 % de l’effet élévateur est alors :

<p style="text-align:center;"><img width="40%" src="img/lift_CI.png"></p>

Ce calcul utilise la méthode « Delta », qui est décrite [&#x200B; plus en détail dans ce document](/help/main/assets/confidence_interval_lift.pdf).

### [!UICONTROL Confiance]

La dernière colonne d&#39;un rapport [!DNL Target] affiche le degré de confiance. Un nombre **[!UICONTROL Confiance]** est signalé en regard de l’expérience actuellement en tête ou gagnante. Ce chiffre est signalé uniquement jusqu’à ce que le **[!UICONTROL degré de confiance]** de l’expérience principale atteigne au moins 60 %. Si deux expériences sont présentes dans l’activité, le nombre représente le niveau de confiance selon lequel l’expérience est plus performante que l’autre expérience. Si plus de deux expériences sont présentes, le nombre représente le niveau de confiance selon lequel l’expérience fonctionne mieux que l’expérience « de contrôle » définie. Si l’expérience « Contrôle » gagne, aucun chiffre de **[!UICONTROL Confiance]** n’est signalé.

Le degré de confiance d’une expérience est une probabilité (exprimée en pourcentage) d’obtenir un résultat aussi extrême que celui observé, étant donné que l’hypothèse nulle est vraie. En termes de p-values, la confiance affichée est *1 - p-value*. Intuitivement, un degré de confiance plus élevé signifie qu’il est moins probable que les expériences de contrôle et de non-contrôle aient des taux de conversion égaux.

[!DNL Target] effectue un **test t de Welch** bilatéral entre l’expérience de test et l’expérience de contrôle afin de tester si les moyennes des deux expériences sont identiques. La taille des échantillons et les variances des deux groupes ne sont généralement pas connues pour être identiques avant l’exécution de l’expérience. [!DNL Target] vous permet également d’envoyer des pourcentages inégaux de trafic à chaque expérience. Pour ces raisons, la variance de chaque expérience n&#39;est pas supposée égale, et le test t de Welch est choisi au lieu du test t de Student.

Le calcul se compose de quatre étapes :

1. Calculez la statistique *t*. Il est défini comme la différence des moyennes de deux variables aléatoires indépendantes, *ν* et *ν<sub>0</sub>*, divisée par l’erreur standard de la différence :

   <p style="text-align:center;"><img width="100px" src="img/t_value.png"></p>

   Ici, *μ<sub>v</sub>* et *μ<sub>v0</sub>* sont les moyennes de *ν* et *ν<sub>0</sub>* respectivement, et l’erreur standard de la différence entre *μ<sub>v</sub>* et *μ<sub>v0</sub>* est donnée par :

   <p style="text-align:center;"><img width="150px" src="img/standard_error_diff.png"></p>

   Ici, *σ<sup>2</sup><sub>v</sub>* et *σ<sup>2</sup><sub>v<sub>0</sub></sub>* sont les variances des deux expériences *ν* et *ν<sub>0</sub>* respectivement, et *N<sub>v</sub>* et *N<sub>v<sub>0</sub></sub>* sont les tailles d’échantillon de *ν* et *ν<sub>0</sub>* respectivement.

1. Calculer les degrés de liberté. Pour le test en t de Welch, les degrés de liberté sont calculés comme suit :

   <p style="text-align:center;"><img width="180px" src="img/degree_of_freedom.png"></p>

   Les degrés de liberté de *ν* et *ν<sub>0</sub>* sont définis comme suit :

   <p style="text-align:center;"><img width="100px" src="img/df_v.png"></p>

   <p style="text-align:center;"><img width="100px" src="img/df_v0.png"></p>

1. Calculez la valeur-p à partir de la zone située dans les extrémités de la loi *t* :

   <p style="text-align:center;"><img width="20%" src="img/p_value.png"></p>

1. Calculer le degré de confiance signalé dans [!DNL Target] :

   <p style="text-align:center;"><img width="20%" src="img/confidence.png"></p>

## statistiques bayésiennes {#bayesian-statistics}

Au lieu de calculer une valeur-p à partir d’une loi approximative, le rapport d’une activité **[!UICONTROL bayésienne]** exprime les résultats sous forme de probabilités, calculées à partir de la loi a posteriori complète de la mesure d’objectif de chaque expérience. Par conséquent, vous pouvez surveiller un rapport **[!UICONTROL bayésien]** en continu, car il n&#39;y a pas de pénalité statistique pour vérifier les résultats avant qu&#39;une taille d&#39;échantillon fixe ne soit atteinte, et il peut converger plus rapidement sur des échantillons plus petits que le test en t de **[!UICONTROL Welch]**.

La méthodologie **[!UICONTROL bayésienne]** permet également aux spécialistes du marketing d’alimenter une hypothèse basée sur leur expérience passée et les résultats de la variante de contrôle.

La méthodologie **[!UICONTROL bayésienne]** est disponible uniquement pour les activités dont la mesure d’objectif principale est **[!UICONTROL Conversion]**. Les activités avec un objectif principal de **[!UICONTROL chiffre d’affaires]** ou **[!UICONTROL engagement]** utilisent toujours le test en t de **[!UICONTROL Welch]**. Pour plus d&#39;informations sur la sélection d&#39;une méthodologie, consultez [Objectifs et paramètres](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_statistical-methodology).

### Effet élévateur moyen et intervalle crédible

<p style="text-align:center;"><img width="35%" src="img/bayesian_1.png"></p>

L’effet élévateur moyen et l’intervalle crédible mesurent ensemble l’amélioration des performances et son incertitude dans une activité **[!UICONTROL bayésienne]**. L’effet élévateur moyen est le pourcentage moyen de changement entre un traitement et le témoin, tandis que l’intervalle de crédibilité définit la plage dans laquelle l’effet élévateur réel se situe à une probabilité spécifiée.

### [!UICONTROL Chance de battre le contrôle]

<p style="text-align:center;"><img width="35%" src="img/bayesian_2.png"></p>

**[!UICONTROL Chance de battre le contrôle]** indique la probabilité que la mesure d’objectif d’une expérience dépasse l’expérience **[!UICONTROL Contrôle]**, par exemple « 92 % de chance B bat A ». Il s’agit de la mesure de décision principale pour une activité **[!UICONTROL bayésienne]** : une expérience de challenger est candidate pour remplacer **[!UICONTROL Contrôle]** lorsque sa **[!UICONTROL Chance de battre le contrôle]** atteint le seuil de décision de l’activité.

## Effectuer des calculs hors ligne

Le rapport CSV [téléchargé](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md) ne comprend que des données brutes. Il n’inclut pas les mesures calculées, telles que le chiffre d’affaires par visiteur, l’effet élévateur ou le degré de confiance utilisé pour les tests A/B.

Pour calculer ces quantités statistiques, téléchargez le fichier Excel [!DNL Target] [Calculateur de confiance complet](/help/main/assets/complete_confidence_calculator.xlsx) et saisissez les valeurs de l’activité.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-statistical-methodology-statistical-calculations.md}}
