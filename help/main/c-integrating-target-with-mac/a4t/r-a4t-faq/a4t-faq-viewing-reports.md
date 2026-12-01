---
keywords: faq;questions fréquentes;analytics pour target;a4T;rapport;rapports;afficher des rapports;création de rapports;méthodologie de calcul;impressions;visiteurs;visites;mesure par défaut;conversions des activités;non spécifié
description: Trouvez des réponses aux questions fréquentes sur l’affichage des rapports lors de l’utilisation d’Analytics for [!DNL Target] (A4T). A4T active la création de rapports Analytics pour les activités [!DNL Target].
title: FAQ sur l’affichage des rapports - A4T
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: a02eeb34-3975-424b-a046-e51f10ae1823
TQID: 'https://experienceleague.adobe.com/H1hpX9csogL5grp85Zn1HZleM9GF85W5LU-y-k9MSyc'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '2641'
ht-degree: 14%
---
# FAQ sur l’affichage des rapports - A4T {#a4t-faq-viewing-reports}

>[!BEGINSHADEBOX]

**Sur cette page :** découvrez les réponses aux questions fréquentes sur l’affichage des rapports lorsque [!DNL Analytics] est utilisé comme source de création de rapports pour [!DNL Target] (A4T), y compris les activités de [!DNL Analysis Workspace], de comptage et d’attribution, de persistance et de [!UICONTROL ciblage automatique].

>[!ENDSHADEBOX]

Cette page répond aux questions fréquentes sur l’affichage des rapports lorsque [!DNL Adobe Analytics] est utilisé comme source de création de rapports pour [!DNL Adobe Target] (A4T).

## Analysis Workspace et segments

+++ Affichage des données d’activité de Target dans Analysis Workspace

[!DNL Analysis Workspace] peut être utilisé pour analyser [!DNL Target] activités et expériences. Le panneau [Analytics for Target](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/a4t-panel.html?lang=fr) affiche l’effet élévateur et le degré de confiance pour jusqu’à trois mesures de succès. Les tableaux et les visualisations peuvent être utilisés pour analyser plus en détail les données.

Pour obtenir des informations détaillées et des exemples, ouvrez le tutoriel [Analytics et Target : bonnes pratiques relatives à l’analyse](https://express.adobe.com/page/Lo3Spm4oBOvwF/), fourni par [!UICONTROL Adobe Experience League].

+++

+++ Application de segments dans Analysis Workspace

Les segments sont le plus souvent utilisés en haut d’un panneau, dans la zone de dépôt de segments. Le segment est appliqué à tous les tableaux et visualisations du panneau. Cette technique est particulièrement utile pour observer l’impact du test sur un sous-ensemble de personnes (par exemple, l’impact du test sur les personnes au Royaume-Uni).

Un segment peut également être superposé directement dans le tableau à structure libre. Pour conserver les calculs d’effet élévateur et de confiance dans le panneau A4T, le segment doit être recouvert sur l’ensemble du tableau. Les segments au niveau des colonnes ne sont actuellement pas pris en charge dans le panneau.

+++

+++ Modèle Attribution IQ utilisé dans Analysis Workspace

Lorsque des impressions et des conversions d’activité [!DNL Target] sont utilisées dans [!DNL Analysis Workspace], le modèle Attribution IQ « Touche identique » est le modèle par défaut appliqué aux mesures afin d’assurer un comptage précis. Ce modèle fonctionne bien dans 99 % des cas. Cependant, cette attribution standard peut être remplacée dans Attribution IQ.

+++

+++ Expériences non liées renvoyées lorsqu’un segment d’accès est appliqué à une activité Target

La variable [!DNL Target] envoyée à [!DNL Analytics] dispose d’une période d’expiration de 90 jours par défaut. Cette période d’expiration peut être ajustée par l’assistance clientèle si nécessaire. Lorsque les visiteurs et visiteuses parcourent le site tout au long de cette fenêtre d’expiration, ils ou elles font partie de nombreuses activités [!DNL Target], qui se rassemblent toutes dans la dimension .

Lorsqu’un segment est appliqué pour qu’une activité soit présente dans un accès, toutes les expériences qui font partie de cette activité sont renvoyées, *plus* toutes les autres expériences qui persistent sur cet accès.

+++

+++ Suivi des impressions d’activité dans Analysis Workspace

Les impressions d’activité sont comptabilisées avec précision dans [!DNL Analysis Workspace] lorsque le modèle d’attribution Même touche est appliqué.

1. Dans l’interface utilisateur [!DNL Target], cliquez sur **[!UICONTROL Afficher dans Analytics]**.

1. Ajoutez la colonne **[!UICONTROL Impressions d’activité]** au rapport [[!DNL Analytics Workspace]](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/home.html?lang=fr){target=_blank}.

1. Sur la colonne **[!UICONTROL Impressions d’activité]**, cliquez sur l’icône **[!UICONTROL Engrenage]**.

1. Cliquez sur **[!UICONTROL Utiliser un modèle d’attribution non par défaut]**.

1. Sélectionnez **[!UICONTROL Modèle Touche Identique]** > **[!UICONTROL Appliquer]**.

+++

## Comptage et attribution

+++ Mesure de normalisation (méthodologie de comptage) : visiteurs, visites ou impressions d’activité

Il existe plusieurs options pour normaliser les mesures dans les rapports A4T. Cette mesure, également appelée méthode de comptage, devient le dénominateur du calcul de l’effet élévateur. Elle affecte également la manière dont les données sont agrégées avant l’application du calcul du degré de confiance.

* ***Visiteurs uniques*** s’incrémentent une fois lorsqu’un utilisateur se qualifie pour la première fois pour une activité.
* ***Visites*** s’incrémentent pour chaque session une fois qu’un utilisateur (visiteur unique) entre dans une activité, même si l’activité n’est pas consultée lors des visites ultérieures.
* ***Les impressions d’activité*** s’incrémentent chaque fois que le contenu de l’activité est diffusé. (Mesuré par [!DNL Target].)

Lorsqu’un visiteur visualise une page contenant une activité, une variable contenant le nom de cette activité est définie pour ce visiteur.

Tenez compte des points suivants :

* Les mesures précédentes se déclenchent lorsqu’un utilisateur remplit les conditions d’une activité et que le contenu est renvoyé par [!DNL Target]. Cela ne signifie pas pour autant que l’utilisateur a forcément vu l’offre. Si une expérience d’activité se trouve sous le pli et que l’utilisateur ne fait pas défiler la page vers le bas, l’offre a été diffusée par [!DNL Target], mais n’a pas été vue par l’utilisateur.
* **[!UICONTROL Les impressions d’activité]** (mesurées par [!DNL Target]) et **[!UICONTROL les instances]** (mesurées par [!DNL Analytics]) sont égales, sauf s’il existe plusieurs appels de mbox sur la même page dans la même activité. Cela entraîne le comptage de plusieurs impressions d’activité, mais d’une seule instance.

Pour plus d’informations, consultez [Comment configurer des rapports A4T dans Analysis Workspace pour les activités de ciblage automatique](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-target-activities.html?lang=fr) dans *Tutoriels Adobe Target*.

+++

+++ Les impressions et conversions d’activité sont plus élevées dans Analysis Workspace que dans Reports &amp; Analytics.

[!DNL Reports & Analytics] applique un modèle d’attribution de même touche aux « impressions d’activité » et aux « conversions d’activité », tandis que [!DNL Analysis Workspace] affiche les mesures brutes, qui peuvent sembler exagérées en raison de la persistance de la dimension [!DNL Target].

Pour évaluer des mesures **[!UICONTROL Impressions d’activité]** et **[!UICONTROL Conversions d’activité]** précises dans [!DNL Analysis Workspace], assurez-vous que le modèle d’attribution **[!UICONTROL Même touche]** est appliqué aux deux mesures. Les modèles peuvent être appliqués en cliquant sur l’engrenage des paramètres de colonne, en activant **[!UICONTROL Modèles d’attribution non par défaut]**, puis en sélectionnant **[!UICONTROL Touche identique]**. Pour plus d’informations sur l’attribution, consultez [Présentation d’Attribution IQ](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/attribution.html?lang=fr) dans le *Guide des outils Analytics*.

+++

+++ Signification de « conversions d’activité » lorsqu’une mesure Analytics est sélectionnée lors de la configuration de l’activité

Les « conversions d’activité » sont vides si une mesure [!DNL Analytics] a été sélectionnée en tant que mesure de conversion de l’activité.

+++

+++ Différents nombres de visiteurs uniques dans Analytics et A4T

Lorsqu’un test A/B est exécuté, qui utilise le [test t de Welch](https://en.wikipedia.org/wiki/Welch%27s_t-test){target=_blank} (la mesure de confiance) pour choisir un gagnant du test, l’une des hypothèses est qu’il existe un horizon temporel fixe. Le test n&#39;est pas statistiquement valide, sauf si cette taille d&#39;échantillon fixe est respectée.

La mesure **[!UICONTROL Visiteurs uniques]** est différente dans [!DNL Analytics] et [!DNL Target] uniquement lorsqu’une période plus courte que le test réel est affichée. Si la taille de l’échantillon n’a pas été atteinte, le test n’est pas aussi fiable. Pour plus d&#39;informations, consultez la section [Comment ne pas exécuter un test A/B](https://www.evanmiller.org/how-not-to-run-an-ab-test.html) sur le site Web de [Evan Miller](https://www.evanmiller.org/index.html).

La mesure **[!UICONTROL Visiteurs uniques]** affiche le nombre de personnes qui ont été exposées au test et qui ont visité le site au cours de la période spécifiée. Ces personnes font partie du test et devraient être comptées. Pour ne voir que le nombre de personnes exposées au cours d’une seule semaine, créez un segment de visiteurs qui ont eu une impression d’activité et appliquez-la au rapport.

La durée pendant laquelle la variable [!DNL Target] persiste peut être réduite à une session. Cependant, cela pose problème pour les tests où l’événement de conversion est moins susceptible de se produire au cours de la même session.

+++

+++ Le même visiteur a été comptabilisé dans plusieurs expériences dans Analytics

Un même visiteur peut être comptabilisé dans plusieurs expériences dans [!DNL Analytics] pour les raisons suivantes :

* Le profil [!DNL Target] a expiré, mais le cookie [!DNL Analytics] est toujours présent. Dans ce cas, [!DNL Target] réévalue l’utilisateur mais [!DNL Analytics] considère que le visiteur est la même personne.
* Si le visiteur utilise `mbox3rdPartyId`, lorsque le visiteur anonyme est fusionné avec le profil d’ID tiers, [!DNL Target] peut placer le visiteur dans une expérience différente pour qu’elle corresponde à l’ID tiers. Pour plus d’informations, voir [Synchronisation de profil en temps réel pour mbox3 à identifiant tiers](/help/main/c-target/c-visitor-profile/3rd-party-id.md#concept_BF4113593F614987B1D3E359AE1C5732).
* Il est possible que [!DNL Analytics] suive différents appareils lorsque le même visiteur de manière différente que [!DNL Target] ne suit ces appareils : la configuration de l’identifiant tiers dans [!DNL Target] est différente de celle dans [!DNL Analytics].

+++

## Données et persistance non spécifiées

+++ « Non spécifié » dans les rapports Analytics

Dans d’autres rapports, « non spécifié » signifie que les données ne satisfaisaient pas à une règle de classification, mais dans A4T, cela ne devrait jamais se produire. Si « non spécifié » s’affiche, cela signifie que le service de classification ne s’est pas encore exécuté. Les données d’activité apparaissent généralement entre 24 et 72 heures dans les rapports. Bien que les activités n’apparaissent pas dans ce rapport avant cette date, toutes les données du visiteur liées à ces activités sont capturées et apparaissent lorsque la classification est terminée.

Après la période de classification, les données apparaissent dans ces rapports environ une heure après avoir été collectées à partir du site Web. Toutes les mesures, segments et valeurs des rapports proviennent de la suite de rapports sélectionnée lors de la configuration de l’activité.

Si une classification a été effectuée pour l’activité et qu’une ligne « Non spécifié » est toujours affichée dans le rapport, assurez-vous que le rapport n’utilise pas une mesure non-[!DNL Target] pour afficher les données. Sauf si le rapport utilise une mesure spécifique à [!DNL Target], cette ligne « Non spécifié » contient des événements pour les appels qui ne sont pas associés à [!DNL Target]. Cette ligne ne contient aucune information associée à [!DNL Target] (par exemple, des visiteurs, des visites ou des impressions).

+++

+++ Mesures cibles envoyées à Analytics une fois l’activité désactivée

La variable [!DNL Target] envoyée à [!DNL Analytics] dispose d’une période d’expiration de 90 jours par défaut. Cette période d’expiration peut être ajustée par l’assistance clientèle si nécessaire. Cependant, ce paramètre est global pour toutes les activités. Il ne doit donc pas être ajusté pour un seul cas.

Les variables [!DNL Target] peuvent être envoyées à [!DNL Analytics] après la période d’expiration, car l’expiration est de 90 jours, mais uniquement si cet utilisateur ne voit jamais une autre activité [!DNL Target] compatible avec A4T. Si un utilisateur revient sur le site au 45 e jour et voit une autre activité, le compteur de la valeur entière de l’eVar A4T est réinitialisé à 90 jours. Cela signifie que la première campagne à partir du jour 1 peut maintenant persister pendant 45 + 90 = 135 jours. Si l’utilisateur ou l’utilisatrice ne cesse de revenir, les mesures d’activités beaucoup plus anciennes peuvent apparaître dans les rapports. Lorsque les utilisateurs suppriment des cookies et ne reviennent pas sur le site, les nombres dans cette activité chutent, mais ils peuvent toujours être affichés.

Cela signifie que les activités continuent d’obtenir des pages vues, des visites, etc., jusqu’à 90 jours après la fin de l’activité, pour les visiteurs qui ont intégré l’activité alors qu’elle était active. Cependant, la mesure **[!UICONTROL Impressions d’activité]** ne doit afficher aucune impression après la fin de l’activité.

Il s’agit d’un comportement normal et attendu. La variable A4T fonctionne comme toute autre eVar : la valeur est associée à l’utilisateur jusqu’à ce qu’elle atteigne le délai d’expiration (90 jours). Par conséquent, si une activité n’est active que pendant deux semaines, la valeur reste associée à l’utilisateur pendant au moins les 90 jours suivants.

Il est recommandé d’afficher les rapports de cette activité uniquement pour la période pendant laquelle l’activité était active. Les dates sont correctement définies par défaut lorsque l’activité est affichée dans [!DNL Analytics]. Par conséquent, à moins que la date n’ait été prolongée manuellement, cela ne devrait pas poser de problème du point de vue du compte rendu des performances.

Par exemple, supposons que la variable A4T expire après 90 jours et que le test soit actif du 1er au 15 janvier.

Le 1er janvier, l’utilisateur consulte le site et voit l’activité XYZ une fois, puis cinq pages ensuite. Au cours des deux semaines suivantes, l’utilisateur ne revient pas sur le site. Les données de cet utilisateur sont de la forme suivante :

| Nom de l’activité | Instances (Impressions) | Pages vues | Visites | Visiteurs uniques |
|--- |--- |--- |--- |--- |
| XYZ | 1 | 5 | 1 | 1 |

L’utilisateur revient le 1er février, consulte cinq pages supplémentaires, ne rencontre aucune activité [!DNL Target] supplémentaire et l’activité d’origine n’est plus active. Même si l’activité n’est plus active, l’utilisateur continue à être suivi par le biais de la persistance des eVars. Les données ressemblent maintenant à ce qui suit :

| Nom de l’activité | Instances (Impressions) | Pages vues | Visites | Visiteurs uniques |
|--- |--- |--- |--- |--- |
| XYZ | 1 | 10 | 2 | 1 |

L’utilisateur revient sur le site le 1er mars et voit une nouvelle activité, l’activité ABC. Il voit également cinq pages. L’activité XYZ suit toujours l’utilisateur au fil de la persistance, puis l’activité ABC est définie sur cet utilisateur. Deux éléments de ligne apparaissent donc dans le compte rendu des performances :

| Nom de l’activité | Instances (Impressions) | Pages vues | Visites | Visiteurs uniques |
|--- |--- |--- |--- |--- |
| XYZ | 1 | 15 | 3 | 1 |
| ABC | 1 | 5 | 1 | 1 |

L’utilisateur revient alors le 1er avril, consulte cinq autres pages et effectue un achat. L’expiration de 90 jours de cette première valeur eVar est réinitialisée le 1er avril, ce qui se reflète dans les rapports. Toutes les activités [!DNL Target] que l’utilisateur voit reçoivent le crédit pour la conversion, mais le nombre total de conversions est dédupliqué :

| Nom de l’activité | Instances (Impressions) | Pages vues | Visites | Visiteurs uniques | Commandes |
|--- |--- |--- |--- |--- |--- |
| XYZ | 1 | 20 | 4 | 1 | 1 |
| ABC | 1 | 10 | 2 | 1 | 1 |
| Total | 2 | 20 | 3 | 1 | 1 |

Les deux expériences ont été vues avant la conversion, de sorte qu’elles sont toutes deux « créditées » pour la commande. Cependant, une seule commande a été passée dans le système, et le total en tient compte. Pour les rapports [!DNL Target], une activité [!DNL Target] n’est pas comparée à une autre activité pour déterminer celle qui réussit le mieux. Il n’est donc pas important que toutes les activités que l’utilisateur a vues aient été créditées. Les résultats de deux éléments au sein d’une seule activité sont comparés. Il n’est pas possible pour un utilisateur ou une utilisatrice de voir différentes expériences dans la même activité, de sorte que la contamination croisée du crédit de commande n’est pas un problème.

Pour plus d’informations, voir [Variables de conversion (eVar)](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/conversion-variables/conversion-var-admin.html?lang=fr) dans le *Guide d’administration d’Analytics*.

+++

+++ Plus d’impressions après la désactivation de l’activité

Une source d’impressions dans le rapport d’une activité A4T après la désactivation peut être le trafic en mode QA. Normalement, [!DNL Target] ne consigne pas les événements pour une activité désactivée, mais [!DNL Analytics] ne peut pas savoir si les impressions proviennent du mode assurance qualité. Lorsque le rapport d’activité [!DNL Target] est récupéré à partir de [!DNL Analytics], il affiche ces impressions. Cela fonctionne comme prévu, car les clients ont besoin d’un moyen de vérifier les rapports A4T avec le mode QA même si l’activité n’est pas active.

+++

## Paramètres des activités et suites de rapports

+++ Paramètres avancés non accessibles pour les mesures d’objectif

Pour les activités qui utilisent [!DNL Analytics] comme source de création de rapports (A4T), la mesure d’objectif utilise les paramètres **[!UICONTROL Incrémenter le nombre et conserver l’utilisateur dans l’activité]** et **[!UICONTROL À chaque impression]**. Ces paramètres ne sont *pas* configurables.

Pour plus d’informations, voir « Paramètres avancés non accessibles pour les mesures d’objectif » dans la [FAQ sur les définitions de mesures - A4T](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md).

+++

+++ Suites de rapports virtuelles

Bien que les suites de rapports virtuelles ne soient pas incluses dans la liste **[!UICONTROL Suite de rapports]**, toutes les données A4T partagées avec une suite de rapports liée à une suite de rapports virtuelle dans [!DNL Analytics] ont accès à ces données. Notez que toute audience créée à partir d’une suite de rapports virtuelle ne peut pas être repartagée sur [!DNL Target].

+++

+++ Modifier le pourcentage d&#39;allocation du trafic après l&#39;activation de l&#39;activité

La modification du pourcentage d’affectation du trafic dans une activité après l’activation peut entraîner des rapports incohérents dans [!DNL Analytics], car la modification n’affecte que les nouveaux visiteurs. Les visiteurs récurrents ne sont pas affectés.

Il est recommandé d’arrêter l’activité existante, puis de créer une activité au lieu de modifier le pourcentage après l’activation. Les rapports relatifs à la nouvelle activité commencent par les nouveaux visiteurs. Les données des visiteurs récurrents n’entraînent pas de création de rapports incohérents.

+++

## Ciblage automatique

+++ Comptage des visites et affectation du crédit de conversion dans une activité de ciblage automatique qui utilise A4T

Lorsqu’un visiteur remplit les conditions pour une activité A4T, affiche du contenu dans cette activité ou effectue une conversion dans cette activité, [!DNL Target] envoie des données d’événement à [!DNL Analytics]. Ces données d’événement permettent à [!DNL Analytics] d’attribuer les événements de conversion et d’autres événements de parcours de navigation qui se produisent sur la page aux activités et expériences [!DNL Target] pertinentes.

Gardez les points suivants à l’esprit lors de l’affichage des rapports [!DNL Analytics] :

* En règle générale, il est recommandé que la période de création de rapports commence à la date de début de l’activité.
* Si une conversion se produit en dehors de la fenêtre du rapport, elle n’est pas visible dans [!DNL Analytics].
* Dans la partie « ciblée » du trafic pour les activités de [!UICONTROL ciblage automatique], les visiteurs peuvent voir différentes expériences d’une session à l’autre. Par exemple, le profil ou le contexte d’un visiteur peut avoir changé et les algorithmes de machine learning de [!DNL Target] décident que le visiteur est plus susceptible d’effectuer une conversion sur une nouvelle expérience. À mesure que les visiteurs passent d’une expérience à l’autre, le nombre de visites augmente pour chaque expérience vue. Cela diffère des activités de test A/B normales, où les expériences sont visibles pour un visiteur à travers les visites.
* Si un visiteur voit plusieurs expériences au cours des visites, toute conversion est toujours attribuée à la dernière expérience qu’il a vue. Comme mentionné, le nombre de visites incrémente pour chaque expérience que le visiteur a vue. Cela peut réduire artificiellement les taux de conversion par expérience lors de l’affichage d’expériences sous la dimension **[!UICONTROL Ciblé]** dans les rapports [!DNL Adobe Analytics].

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-viewing-reports.md}}
