---
keywords: Ciblage;filtre d’audience;audiences;filtre
description: Découvrez comment utiliser les filtres d'audience dans [!DNL Adobe Target] pour afficher les données des visiteurs qui partagent des caractéristiques.
title: Filtres d’audiences pour la création de rapports
feature: Audiences
role: User
level: Intermediate
exl-id: af8dae97-4b10-4edb-a0e6-0d8daf2f0d22
TQID: https://experienceleague.adobe.com/7h16ay64Y1IVu2CbkEJny-rnGms80q8X7G6gOM1P900
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: b6f5758b-84f7-4943-8b05-1297a046943c
    internal-label: Experience target
  - id: e73b329c-f712-4a22-abe7-bfbf3be6d0f9
    internal-label: Multivariate test
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '503'
ht-degree: 15%
---
# Filtres d’audiences pour la création de rapports {#audience-filters}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment utiliser les filtres d’audience pour comparer les performances des expériences de groupes spécifiques de visiteurs et les directives à suivre lors de leur configuration.

>[!ENDSHADEBOX]

Les filtres d&#39;audience (ou audiences) dans [!DNL Adobe Target] sont des groupes de visiteurs qui partagent une caractéristique ou un ensemble de caractéristiques spécifique. Ils spécifient les audiences utilisées pour le compte rendu des performances, de sorte que les performances d’une audience puissent être comparées au trafic global. Par exemple, ils indiquent si les gagnants étaient différents pour les différentes sources de trafic, par rapport au trafic général. Les filtres d’audience permettent de découvrir des audiences qui doivent potentiellement être ciblées avec un contenu différent, car dans de nombreux cas, un seul gagnant ne correspond pas à tout le trafic.

Par exemple, les visiteurs qui accèdent à une page à partir d’un certain moteur de recherche peuvent constituer une seule audience. D’autres audiences peuvent être basées sur le sexe, l’âge, le lieu, le statut d’enregistrement, l’historique d’achats ou tout autre détail relatif aux visiteurs et visiteuses pouvant être collecté. Les filtres d’audience divisent le trafic des visiteurs et comparent les performances de l’expérience pour chaque segment de trafic.

## Instructions {#guidelines}

Lorsque vous prévoyez d’utiliser des filtres d’audiences pour une activité, tenez compte des recommandations suivantes :

* **Les visiteurs peuvent se trouver dans plusieurs audiences.** Si deux audiences sont configurées (par exemple, « nouveaux visiteurs » et « visiteurs de Google ») et qu’une personne répond aux deux critères, elle est comptabilisée et suivie dans les deux audiences. Ainsi, le total des visiteurs dans les audiences ne correspond pas au nombre de visiteurs d’une activité.
* **Configurez les audiences avant de lancer l&#39;activité.** Les données d’audience ne peuvent pas être récupérées rétroactivement. Lorsque les filtres d’audience ne sont pas configurés avant le début de l’activité, puis sont utilisés après l’exécution de l’activité pendant un certain temps, les données du temps déjà écoulé ne sont pas collectées.
* **Commencez par deux à quatre audiences.** Concentrez-vous sur les informations de base, telles que la source du trafic.
* **Renommez les audiences selon les besoins.** Une audience peut être renommée sans affecter les données, afin que le nom de l’audience soit plus significatif pour les résultats collectés, même si l’activité est active.
* **Saisissez des valeurs précises.** Les valeurs des filtres d’audience sont sensibles à la casse. Par exemple, pour une audience qui filtre les villes, utilisez une condition « OR » pour inclure d’éventuelles variations d’orthographe et de majuscules, telles que « Vienne », « Vienne », « wien » et « Wien ».
* **Les audiences créées à partir de la liste [!UICONTROL Audiences] sont réutilisables.** Les audiences créées dans le cadre d’une activité ne peuvent pas être réutilisées.

## Configurer des audiences et créer des rapports sur celles-ci {#set-up-audiences}

Le tableau suivant répertorie les tâches de configuration et de création de rapports sur les audiences, avec les pages qui les décrivent :

| Tâche | Rubrique |
|--- |--- |
| Créez l’activité ou le test approprié. | [Activités et tests](/help/main/c-intro/target-key-concepts.md) |
| Créez des audiences, si nécessaire. | [Création d’un audience](/help/main/c-target/c-audiences/create-audience.md) |
| Combinez plusieurs audiences, si nécessaire. | [Combinaison de plusieurs audiences](/help/main/c-target/combining-multiple-audiences.md) |
| Appliquez des audiences sur la page Objectifs et paramètres de l’activité. | Test A/B, ciblage d’expérience et test multivarié : [Objectifs et paramètres](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#ab-goals-and-settings)<br>Automated Personalization : [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<br>Recommandations : [Paramètres d’activité de Recommendations](/help/main/c-recommendations/t-create-recs-activity/recs-activity-settings.md)<br>Paramètres d’activité : [Paramètres d’activité](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_DCBDC354261F420EBD4B43EA34947BAC) |
| Affichez les rapports avec des informations sur les filtres d’audience. | [Paramètres des rapports](/help/main/c-reports/c-report-settings/report-settings.md) |

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-managing-audience-filters.md}}
