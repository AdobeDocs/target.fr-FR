---
keywords: activités;priorités exploitables;signaux;Collègue;à risque;prêt à prendre une décision;tendance au gagnant;tester les candidats;nettoyage
description: Découvrez comment utiliser les priorités exploitables dans Adobe Target pour trouver les tests A/B, les emplacements et les audiences qui nécessitent une décision ou une action, et comment les diagnostiquer avec un collègue.
title: Priorités réalisables
feature: Activities
role: User
level: Beginner
source-git-commit: 1380dfccf4f09fe66e5ff00072d43a6cc24cf69f
workflow-type: tm+mt
source-wordcount: '1803'
ht-degree: 0%
---
# Priorités réalisables {#actionable-priorities}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment utiliser les **[!UICONTROL priorités exploitables]** pour examiner les signaux que [!DNL Adobe Target] émet à propos de vos tests en direct, de vos emplacements et de vos audiences, et comment les diagnostiquer avec Coworker.

>[!ENDSHADEBOX]

La fonctionnalité **[!UICONTROL Priorités exploitables]** centralise les situations de votre compte [!DNL Target] qui nécessitent une décision ou une action, ce qui supprime la nécessité de passer en revue chaque activité individuellement. Chaque jour, [!DNL Target] analyse les données de votre compte et génère un signal pour chaque situation détectée. Chaque signal s’affiche sous la forme d’une carte qui décrit la situation et recommande l’étape suivante.

Pour accéder à ce menu, sélectionnez **[!UICONTROL Activités]** > **[!UICONTROL Priorités d’action]**.

![](assets/actionable-priorities-1.png)

## [!UICONTROL Attention requise]

L’onglet **[!UICONTROL Attention requise]** vous permet de surveiller vos tests en direct sans examiner chaque rapport. Deux situations vous coûtent des conversions ou du trafic. Lorsqu’un test a déjà une expérience gagnante, mais qu’il continue à fractionner le trafic, une partie de vos visiteurs voient toujours les expériences qui convertissent moins. Lorsqu’un test reçoit trop peu de trafic pour son nombre d’expériences, il se peut qu’il n’atteigne jamais un résultat concluant et le trafic qu’il reçoit n’apporte aucun apprentissage. Cet onglet identifie ces tests, de sorte que vous puissiez déployer l’expérience gagnante, ajuster le test ou modifier son affectation de trafic.

![](assets/actionable-priorities-2.png)

Chaque test en direct est évalué par rapport aux signaux suivants :

* [Prêt pour la décision](#decision-ready) pour un test qui a une expérience gagnante.
* [Tendance vers le gagnant](#trending-to-winner) pour un test dont l’expérience principale approche le seuil de confiance.
* [À risque](#at-risk) pour un test qui ne produira probablement pas de résultat concluant.

Chaque test reçoit au plus un de ces signaux.

Les signaux de cet onglet s&#39;appliquent uniquement aux tests A/B suivants :

* Tests A/B manuels qui sont actifs, qui ont été activés pour la première fois il y a au moins 14 jours et qui n’ont pas de date de fin ou de date de fin dans le futur.
* Tests utilisant la méthode statistique standard [!DNL Target]. Les tests qui utilisent le reporting bayésien sont exclus.
* Tests avec une mesure d’objectif de conversion ou de chiffre d’affaires.
* Les tests qui utilisent [[!DNL Analytics for Target] (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) comme source de création de rapports sont évalués sur les données [!DNL Analytics].
* Les tests qui utilisent [[!DNL Customer Journey Analytics]](../c-integrating-target-with-mac/cja/target-reporting-in-cja.md) comme source de création de rapports sont évalués sur les données [!DNL Customer Journey Analytics].

Une expérience n’est comparée au contrôle qu’une fois qu’elle a reçu au moins 1 000 visiteurs.

### [!UICONTROL Prêt pour la décision]

![](assets/actionable-priorities-3.png)

Ce signal indique qu’un test a une expérience gagnante. Un challenger est considéré comme gagnant lorsqu&#39;il remplit les conditions suivantes :

* Il dépasse le contrôle sur la mesure d’objectif d’au moins 1 %.
* Il atteint un degré de confiance d’au moins 95 %. Ce seuil augmente avec le nombre d’expériences par rapport, par exemple, à 97,5 % pour un test avec trois expériences.
* Son degré de confiance est resté égal ou supérieur au seuil fixé pour les deux dernières vérifications hebdomadaires.
* Le test a atteint la taille d’échantillon d’un test correctement planifié.

Tant que le test continue à fractionner le trafic, les visiteurs qui convertiraient mieux sur l’expérience gagnante sont dirigés vers d’autres expériences. L’action recommandée consiste à déployer l’expérience gagnante sur l’ensemble de votre trafic afin de sécuriser l’amélioration. Si vous terminez le test à la place, vos visiteurs verront votre contenu par défaut, qui peut différer de l’expérience de contrôle.

Chaque carte affiche le degré de confiance atteint par l’expérience gagnante et l’action recommandée. La valeur **[!UICONTROL Effet élévateur]** indique combien l’expérience gagnante est plus performante que le contrôle, en pourcentage de la valeur du contrôle.

Pour préparer le déploiement de l’expérience gagnante avec Coworker, sélectionnez **[!UICONTROL Planifier le déploiement avec Coworker]** sur la carte.

Le signal n&#39;est pas encore généré dans les cas suivants:

* Le degré de confiance dépasse le seuil, mais le test n’a pas atteint la taille d’échantillon prévue.
* Le degré de confiance a dépassé le seuil au cours de la semaine en cours uniquement et le test contient des données depuis au moins deux semaines.
* La confiance est retombée en dessous du seuil.

Dans ce cas, le signal est généré lors d’une exécution quotidienne ultérieure, une fois la condition remplie.

### [!UICONTROL À risque]

![](assets/actionable-priorities-4.png)

Ce signal indique qu&#39;il est peu probable qu&#39;un test produise un résultat concluant avec sa configuration actuelle. Un test est considéré comme à risque dans les cas suivants :

* Le contrôle compte moins de 1 000 visiteurs.
* Aucune expérience n’a atteint 80 % de confiance et le contrôle n’a pas encore de conversions ou nécessiterait plus de 90 jours pour atteindre la signification.

Seuls les tests avec une mesure d’objectif de conversion sont évalués pour ce signal.

Les actions recommandées consistent à augmenter l’affectation du trafic du test, à supprimer des expériences afin que le trafic soit concentré sur moins d’expériences si le test en comporte trois ou plus, ou à revoir la portée du test avec son propriétaire. Lorsque le test ne reçoit aucun visiteur, vérifiez que son emplacement, son audience et son planning correspondent à votre trafic en direct.

Chaque carte affiche le nom de l’activité, le temps écoulé depuis la détection du signal, la raison pour laquelle le test est à risque et l’action recommandée. Pour analyser le test avec [Coworker](/help/main/c-intro/coworker-skills.md), sélectionnez **[!UICONTROL Diagnostiquer avec Coworker]** sur la carte.

### [!UICONTROL Tendance vers le gagnant]

![](assets/actionable-priorities-5.png)

Ce signal indique qu’un test présente une expérience de pointe prometteuse, mais que son résultat n’est pas encore concluant. Un test a tendance à être gagnant lorsqu’il remplit les conditions suivantes :

* L’expérience principale surpasse le contrôle d’au moins 1 %.
* Son degré de confiance est d&#39;au moins 80%, mais inférieur au seuil requis pour identifier un gagnant. Ce seuil est de 95 % pour un test comportant deux expériences, et augmente avec le nombre d’expériences.
* Sa confiance est restée dans les 5 points de pourcentage au cours des quatre dernières semaines.
* Le test n’a pas encore atteint le nombre de visiteurs requis, mais peut l’atteindre dans les 90 jours.

L’action recommandée consiste à envisager de basculer l’activité sur [[!UICONTROL Affectation automatique]](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md), ce qui oriente davantage de trafic vers l’expérience principale pendant que le test est terminé. Ce commutateur augmente les conversions pendant le reste du test, mais ne produit pas de résultat plus rapide. Conservez le test A/B manuel si votre objectif est de classer toutes les expériences ou d’obtenir un résultat statistiquement significatif.

Chaque carte affiche le nom de l’activité, le temps écoulé depuis la détection du signal et l’expérience principale, qui n’est pas encore concluante. Vous pouvez également vérifier le degré de confiance **[!UICONTROL actuel]** de l’expérience principale. Pour passer en revue le test avec Coworker, sélectionnez **[!UICONTROL Vérifier avec Coworker]** sur la carte.

## [!UICONTROL Candidats Au Test]

L’onglet **[!UICONTROL Candidats au test]** identifie les possibilités de commencer à tester ou à personnaliser le contenu. Les emplacements occupés qu’aucune activité n’utilise et les fonctionnalités payantes que votre compte n’utilise pas représentent le trafic et la valeur que votre programme d’optimisation ne capture pas encore. Cet onglet répertorie ces opportunités, afin que vous puissiez décider où créer votre prochaine activité.

L&#39;onglet contient les signaux suivants :

* [Testez le candidat](#test-candidate) pour un emplacement qui reçoit un trafic important, mais qu’aucune activité n’utilise.
* [Personnalisation inutilisée](#unused-personalization) pour un compte autorisé à bénéficier des fonctionnalités de personnalisation, mais qui ne les utilise pas.

![](assets/actionable-priorities-6.png)

### [!UICONTROL Tester le candidat]

Ce signal indique qu’un emplacement reçoit un trafic important, mais qu’aucune activité ne l’utilise. Ce trafic n’a donc jamais été testé. Un emplacement est répertorié s’il répond aux conditions suivantes :

* Elle a reçu en moyenne au moins 10 000 demandes par jour au cours des 90 derniers jours.
* Il reçoit toujours le trafic, avec au moins une demande au cours des 14 derniers jours.
* Il n’est utilisé par aucune activité, à l’exception des activités terminées ou archivées.

La mbox globale et les mbox dont le nom contient des termes tels que flag, feature, config, tracking ou param, sont exclues, car elles ne sont pas utilisées pour diffuser du contenu.

Il est recommandé de créer un test à cet emplacement. Un test sur un emplacement qui reçoit déjà du trafic est le moyen le plus rentable de savoir quel contenu convertit le mieux.

Chaque carte affiche le nom de l’emplacement, le temps écoulé depuis la détection du signal et le nombre de requêtes reçues par l’emplacement au cours des 90 derniers jours. Vous pouvez vérifier le **[!UICONTROL trafic]** moyen de l’emplacement, en requêtes par jour. Pour concevoir un test avec Coworker, sélectionnez **[!UICONTROL Concevoir un test avec Coworker]** sur la carte.

### [!UICONTROL Personnalisation inutilisée]

Ce signal indique que votre compte a droit à la fois à [!DNL Automated Personalization] et à [!DNL Recommendations], mais n’a aucune activité de l’un ou l’autre, hormis celles qui ont été supprimées. Les activités inactives, terminées et archivées sont prises en compte. Par conséquent, une seule activité [!DNL Recommendations] ou [!DNL Automated Personalization] qui n’a pas été supprimée empêche ce signal. Votre compte reçoit au maximum un signal de ce type.

L’action recommandée consiste à créer une activité de l’un ou l’autre type, de sorte que les fonctionnalités incluses dans vos droits produisent des résultats.

La carte affiche le temps écoulé depuis la détection du signal et indique que votre compte n’utilise pas les fonctions de personnalisation auxquelles il a droit. Pour explorer les options de personnalisation avec Coworker, sélectionnez **[!UICONTROL Explorer avec Coworker]** sur la carte.

## [!UICONTROL Nettoyage]

L&#39;onglet **[!UICONTROL Nettoyage]** identifie les éléments que vous pouvez supprimer ou réutiliser. Ces éléments ne nécessitent pas d’action immédiate. La bannière **[!UICONTROL Qu’est-ce qui vaut la peine d’être nettoyée]** en haut de l’onglet résume les éléments détectés et la mosaïque sous la bannière indique le nombre d’audiences inutilisées.

![](assets/actionable-priorities-7.png)

Ce tableau Audiences inutilisées répertorie les [!DNL Target] audiences qui remplissent les conditions suivantes :

* La dernière création et modification de l’audience remonte à plus de 60 jours.
* Aucune activité n’utilise l’audience, directement ou dans une audience combinée, à l’exception des activités terminées ou archivées.

Les audiences qui ne peuvent pas être supprimées de l’interface [!DNL Target], telles que les audiences de [!DNL Adobe Experience Platform] ou [!DNL Audience Manager], sont exclues. La liste affiche les 20 audiences qui n’ont pas été modifiées depuis le plus longtemps. Il peut donc y avoir d’autres audiences inutilisées.

Pour chaque audience, la liste affiche les informations suivantes :

* **[!UICONTROL Date de création]**
* **[!UICONTROL Date de la dernière modification]**
* **[!UICONTROL Jours depuis la modification]** : nombre de jours depuis la dernière modification de l’audience. Cette valeur n’indique pas quand une activité a utilisé l’audience pour la dernière fois.

La suppression des audiences inutilisées facilite la navigation dans votre bibliothèque d’audiences. Vous pouvez également réutiliser une audience dans un nouveau test. Select le nom d’une audience pour l’ouvrir, puis réutiliser l’[audience](/help/main/c-target/c-audiences/audiences.md) dans une activité ou la supprimer. Passez en revue chaque audience individuellement avant de la supprimer et évitez de supprimer des audiences en bloc. Pour consulter la liste avec un collègue, sélectionnez **[!UICONTROL Examiner avec un collègue]**.

## Remarque

* Les signaux sont actualisés une fois par jour. Chaque exécution remplace les signaux de la journée précédente.

* Les signaux s’appliquent à l’ensemble de votre compte.

* Chaque type de signal affiche un maximum de 20 éléments. Lorsque davantage de signaux sont détectés, les éléments suivants sont conservés :

  * **[!UICONTROL Prêt pour la décision]** : tests avec l’effet élévateur le plus élevé.
  * **[!UICONTROL Tendance vers le gagnant]** et **[!UICONTROL À risque]** : tests avec le trafic quotidien le plus élevé par expérience.
  * **[!UICONTROL Candidat de test]** : emplacements comportant le plus grand nombre de requêtes quotidiennes.
  * **[!UICONTROL Audiences inutilisées]** : les audiences qui n’ont pas été modifiées le plus longtemps.

* Si votre accès est limité à des espaces de travail spécifiques, seuls les signaux de ces espaces de travail s’affichent, en plus des signaux d’emplacement et de compte.
