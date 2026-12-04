---
keywords: Ciblage;rapports AP;rapports personnalisation automatisée;ciblage automatique;rapport ciblage automatique;personnalisation;informations;segments automatisés;faq;forum aux questions
description: Découvrez comment différents segments définis par les modèles de personnalisation [!DNL Target] d’Adobe répondent aux offres/expériences dans l’activité en affichant le rapport Segments automatisés .
title: Qu’est-ce que le rapport Segments automatisés ?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="Voir ce qui est inclus dans Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: d21517b7-770b-4618-9899-7ac4948c2a8b
TQID: 'https://experienceleague.adobe.com/ZC68Nd--YErTUrEfPs3GOVUsG03-QiTjos81TPRr2Yg'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '1223'
ht-degree: 30%
---

# Rapport [!UICONTROL Segments automatisés] {#automated-segments-report}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment accéder au rapport **[!UICONTROL Segments automatisés]** et comment l’interpréter. Ce rapport montre comment différents visiteurs répondent aux offres et aux expériences d’une activité AP ou AT.

>[!ENDSHADEBOX]

Le rapport **[!UICONTROL Segments automatisés]** est l’un des deux rapports **[!UICONTROL Personalization Insights]** disponibles pour les utilisateurs des activités **[!UICONTROL Automated Personalization]** (AP) et **[!UICONTROL Ciblage automatique]** (AT). Les différents visiteurs réagissent différemment aux offres et aux expériences dans votre activité AP ou AT et ce rapport montre comment différents segments automatisés définis par les modèles de personnalisation [!DNL Target] y ont répondu.

Pour connaître les exigences auxquelles une activité doit satisfaire pour afficher le rapport, consultez les [Considérations](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#considerations).

## Accès au rapport {#section_8E8F997AAAF44A1B9EE06EB6FB652801}

Pour accéder au rapport, suivez les étapes décrites dans [Accéder aux rapports](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#access-the-reports) et cliquez sur l’icône **[!UICONTROL Segments automatisés]** ( ![Rapport Segments automatisés](/help/main/assets/icons/AutomatedSegment.svg) ). Le rapport n’est disponible que 15 jours au moins après l’activation de l’activité.

Les périodes disponibles sont de 15 jours, 30 jours et 60 jours. Lorsque vous téléchargez le rapport au format CSV, le téléchargement inclut des segments automatisés supplémentaires au-delà des principaux segments inclus dans l’interface utilisateur, ainsi que la manière dont ces segments se comportent par rapport à vos offres ou expériences.

## Interprétation du rapport

Le tableau suivant explique comment interpréter le rapport et en décrit les éléments :

| Élément | Détails |
|--- |--- |
| Panneau de la partie gauche | Le panneau de gauche répertorie jusqu’à 100 des segments automatisés les plus grands identifiés par les [!DNL Target] modèles de personnalisation pour cette activité. Un segment automatisé est semblable à une audience, mais il est défini par les modèles de personnalisation [!DNL Target] plutôt que par le marketeur. Chaque segment automatisé est constitué de valeurs spécifiques (ou plages de valeurs) d’attributs spécifiques.<br>Les segments automatisés peuvent se chevaucher. Les segments automatisés peuvent être définis par un, deux, trois ou quatre attributs. Consultez les exemples ci-dessous pour plus de détails.<br>Pour en savoir plus sur les modèles de personnalisation [!DNL Target], consultez [Algorithme Forêt aléatoire](/help/main/c-activities/t-automated-personalization/algo-random-forest.md). Pour en savoir plus sur les attributs utilisés par les modèles pour créer les segments automatisés, consultez [Collecte de données pour les algorithmes Personalization de Target](/help/main/c-activities/t-automated-personalization/ap-data.md). |
| Graphiques du milieu | Les graphiques centraux affichent les performances du contenu de votre activité pour le segment automatisé mis en surbrillance. Lorsque vous cliquez sur différents segments dans le panneau de gauche, les graphiques du milieu sont mis à jour. |
| Graphiques circulaires | Les secteurs en haut du panneau central indiquent la taille du segment automatisé, ainsi que le nombre total de visites personnalisées dans l’activité. Les visites personnalisées incluent uniquement le trafic pour lequel le modèle de personnalisation [!DNL Target] a sélectionné l’offre ou l’expérience. Ils excluent le trafic de contrôle, le trafic fourni par le modèle gagnant global et le trafic aléatoire utilisé pour poursuivre l’entraînement des modèles. La taille du segment est basée uniquement sur des visites personnalisées.<br>![Graphique en secteurs](/help/main/c-reports/assets/pie.png) |
| Graphique à barres à axe double | Le graphique à barres à axe double inclut des informations de visite et de conversion selon l’offre ou l’expérience pour ce segment automatisé spécifique. |
| Barre rose | La barre rose représente le taux de conversion et utilise l’axe inférieur du graphique. Vous pouvez survoler la barre avec le curseur pour obtenir plus d’informations. |
| Barre bleue | La barre bleue représente le nombre de visites et utilise l’axe supérieur du graphique. Vous pouvez survoler la barre avec le curseur pour obtenir plus d’informations. |
| Ligne pointillée grise | La ligne pointillée grise représente le taux de conversion de toutes les visites personnalisées dans l’activité, toutes les offres ou expériences et tous les segments automatisés. |

### Exemple de segment automatisé 1

Ce segment automatisé est défini en fonction d’un seul attribut uniquement. Les visiteurs inclus dans ce segment automatisé ont vu cette activité AP un jour de la semaine en dehors des heures de travail standard ou lors d’un week-end.

![Exemple de rapport Segments automatisés 1](/help/main/c-reports/assets/automated_segment_example_1.png)

### Exemple de segment automatisé 2

Ce segment automatisé est défini en fonction de deux attributs. Les visiteurs inclus dans ce segment automatisé qui ont vu cette activité AP ont eu moins de trois pages vues dans leur visite actuelle et se trouvaient géographiquement basés à la latitude 42.57 et 47.29 (approximativement entre le New Hampshire/l’Oregon et Washington/le Maine pour une société basée aux États-Unis).

![Exemple de rapport Segments automatisés 2](/help/main/c-reports/assets/automated_segment_example_2.png)

## Questions fréquentes

Les questions suivantes s’appliquent au rapport **[!UICONTROL Segments automatisés]**. Pour les questions qui s’appliquent aux deux rapports **[!UICONTROL Personalization Insights]**, voir [Questions fréquentes](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#frequently-asked-questions).

+++ Qu’est-ce qu’un segment automatisé ?

Un segment automatisé est semblable à une audience, mais il est défini par les modèles de personnalisation [!DNL Target] plutôt que par le marketeur.

Un segment automatisé est constitué de valeurs spécifiques (ou plages de valeurs) d’attributs spécifiques. Voir les exemples dans [Interprétation du rapport](#interpret-the-report). Les segments automatisés ne s’excluent pas mutuellement : il existe un chevauchement entre eux.

Pour en savoir plus sur l’algorithme de personnalisation Forêt aléatoire, qui est la base des modèles de personnalisation [!DNL Target], voir [Algorithme Forêt aléatoire](/help/main/c-activities/t-automated-personalization/algo-random-forest.md).

+++

+++ Que décide l’ordre des segments automatisés ?

Un score est calculé pour chaque segment, en fonction de sa taille et de la différence de son comportement par rapport au contenu de votre activité. La combinaison de ces entrées détermine l’ordre des segments automatisés, de sorte que les segments plus volumineux avec des différences plus importantes dans leur réponse aux différents contenus apparaissent plus près du haut de la liste de segments.

L’ordre des attributs dans une carte de segment n’est basé sur aucune logique. L&#39;ordre des cartes est basé uniquement sur le classement décrit ci-dessus.

+++

+++ Pourquoi toutes les cartes d’une expérience AP à plusieurs cartes affichent-elles le même taux de conversion lors de l’utilisation de « Toute carte ayant fait l’objet d’un clic » ?

Dans **[!UICONTROL Automated Personalization]**, l’optimisation et le compte rendu des performances sont évalués au niveau de l’expérience, et non au niveau de la carte ou du composant individuel. La mesure de succès **[!UICONTROL Toute carte cliquée]** enregistre une conversion lorsqu’un visiteur clique sur au moins une carte de l’expérience.

Puisque le clic est attribué à l’expérience dans son ensemble, toutes les cartes de cette expérience peuvent afficher les mêmes nombres de conversions et taux de conversion dans les rapports, y compris **[!UICONTROL Segments automatisés]**. Ce comportement est attendu et reflète la manière dont **[!UICONTROL Automated Personalization]** optimise les combinaisons de contenu plutôt que les cartes individuelles.

+++

+++ Pourquoi seules certaines de mes offres ou expériences s’affichent-elles dans le rapport Segments automatisés ?

Les activités AP et AT génèrent un modèle par offre (dans le cas de AP) et un modèle par expérience (dans le cas de AT). Ces activités commencent à traiter du trafic personnalisé et à créer vos **[!UICONTROL Informations sur la personnalisation]** avec pas plus de deux modèles construits. Si vous ne voyez pas toutes vos offres ou expériences dans **[!UICONTROL Personalization Insights]**, il est probable que les modèles ne soient pas créés pour ces offres ou expériences spécifiques. Pour vérifier, affichez le rapport **[!UICONTROL Résumé]** de votre activité. Une icône d’horloge en regard d’une offre ou d’une expérience indique que son modèle n’est pas encore créé.

+++

+++ Pourquoi le trafic total de visiteurs dans le rapport Segments automatisés ne correspond-il pas à mon rapport Synthèse des AP ou AT ?

Les rapports **[!UICONTROL Personalization Insights]** incluent uniquement les visiteurs qui ont vu un élément de contenu sélectionné par les [!DNL Target] modèles de personnalisation. Ils ne prennent pas en compte le trafic de contrôle ou le trafic qui est fourni par le modèle gagnant global. Ce type de trafic est appelé trafic personnalisé.

Le rapport de synthèse des performances dans AP et AT comprend le trafic de contrôle par rapport au trafic ciblé. Le trafic ciblé inclut le trafic personnalisé, ainsi que le trafic qui a été traité à l’aide du modèle gagnant global et un certain trafic traité de manière aléatoire utilisé pour continuer à apprendre.

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-automated-segments-report.md}}
