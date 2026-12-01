---
solution: Target
product: target
title: 'Serveur Adobe Target MCP : cas d’utilisation et procédures pas à pas'
description: Explorez les cas d’utilisation courants et les procédures pas à pas des invites pour le serveur Adobe Target MCP.
feature: Integrations
topic: Experimentation, Personalization, Artificial Intelligence
role: User, Developer
level: Beginner, Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: e40476928a33591d0812ff466314bc714cfe131b
workflow-type: tm+mt
source-wordcount: '895'
ht-degree: 0%
---
# Serveur MCP [!DNL Adobe Target] - cas d&#39;utilisation et procédures pas à pas {#target-mcp-use-cases}

>[!AVAILABILITY]
>
>Le serveur MCP [!DNL Adobe Target] est disponible pour tous les clients dans **Public Beta**. Il est actuellement pris en charge dans **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor** et **ChatGPT**.

Cette page vous montre ce que vous pouvez accomplir avec le serveur MCP [!DNL Adobe Target] à l&#39;aide d&#39;invites en langage naturel, des recherches rapides aux tâches d&#39;analyse et de création de rapports en plusieurs étapes.

>[!IMPORTANT]
>
>Le protocole MCP (Model Context Protocol) est une norme open source émergente qui peut présenter des risques pour la sécurité ou la fiabilité. Les intégrations de serveurs Adobe MCP et la documentation associée sont fournies « en l’état », sans garantie d’aucune sorte.
>
>La connexion des clients ou serveurs MCP aux produits Adobe est une configuration choisie par le client. Ce dernier est chargé d’évaluer la sécurité et l’adéquation de toute intégration MCP. Adobe n’est pas responsable des problèmes résultant d’une mauvaise configuration, d’une utilisation abusive du MCP, de vulnérabilités dans les implémentations tierces ou d’actions involontaires effectuées par le biais de workflows prenant en charge MCP.
>
>Pour réduire les risques, Adobe encourage à tester les intégrations dans un environnement Sandbox avant une utilisation productive et à examiner et valider soigneusement toutes les actions et réponses initiées par MCP avant de les confirmer ou de s’y fier.

## Cas d’utilisation {#mcp-use-cases}

Les exemples suivants montrent comment interagir avec le serveur MCP [!DNL Adobe Target] en utilisant le langage naturel :

| Objectif | Exemple d’invite |
|---|---|
| **Audit du statut de l’expérience** | « Quels tests A/B sont actuellement actifs sur la page d’accueil ? Indiquez-moi le statut, l’affectation du trafic et la durée d’exécution de chacun d’eux. » |
| **Révision des performances** | « Montrez-moi tous les tests actifs qui ont atteint une signification statistique : quelles expériences gagnent ? » |
| **Analyse du chiffre d’affaires** | « Obtenez le rapport des commandes et des recettes pour les AT4821 d’activité et résumez quelle expérience génère le plus de recettes par visiteur. » |
| **Rapports A4T** | « Extrayez le rapport A4T pour mon test d’optimisation du passage en caisse et résumez les données de conversion côté Analytics. » |
| **Informations sur l’activité** | « Obtenez des informations pour mon test &#39;Summer Sale Banner&#39; — à quoi ressemble la performance et y a-t-il des anomalies ? » |
| **Gestion de l’audience** | « Répertoriez toutes les audiences ciblant les utilisateurs mobiles et montrez-moi à quelles activités elles sont associées. » |
| **QA et aperçu** | « Générer des URL d’aperçu d’AQ pour les 12345 d’activité afin que je puisse examiner toutes les variantes avant l’activation. » |
<!-- | **Recommendations review** | "List all Recommendations criteria configured in this account and summarize the algorithm types in use." | -->
| **Audit de l’implémentation** | « Quelle version d’at.js est configurée et quels jetons de réponse sont actuellement actifs ? » |
| **Audit des modifications** | « Afficher toutes les modifications apportées à l’activité 98765 au cours des 30 derniers jours et qui les a effectuées. » |
| **Créer un test A/B** | « Créez un test A/B appelé « Test d’image du héros de la page d’accueil » avec deux expériences : « Contrôle » et « Variante » ciblant la mbox du héros de la page d’accueil. » |
| **Créer une offre** | « Créez une offre HTML appelée « Bannière de vente d’été » avec une bannière promotionnelle « 20 % de réduction sur tous les articles d’été ». » |
| **Créer une audience** | « Créez une audience appelée « Visiteurs mobiles de Californie » ciblant les utilisateurs mobiles en Californie. » |
| **Créer une activité XT** | « Créez une activité de ciblage d’expérience appelée « Geo Personalization » qui présente différentes bannières principales aux visiteurs de différentes régions. » |
| **Planifier une activité** | « Mettez à jour le planning de l’activité 12345 pour qu’elle commence le 1er juin et se termine le 30 juin. » |
| **Activer ou mettre en pause** | « Activer l’activité 12345 » ou « Mettre en pause le test héros de la page d’accueil ». |
| **Mettre à jour la répartition du trafic** | « Modifier la répartition du trafic pour l’activité 12345 en 70 % de contrôle et 30 % de variante A. » |
| **Ajouter une variante** | « Ajoutez une nouvelle variante appelée « Thème des vacances » à l’activité A/B 12345 utilisant le 67890 d’offres. » |

## Cas d’utilisation : présentation {#mcp-use-case-walkthroughs}

Les procédures pas à pas suivantes montrent comment effectuer des tâches courantes à l&#39;aide d&#39;invites en langage naturel avec le serveur MCP [!DNL Adobe Target].

+++Création d’un test A/B

**Invite :**
« Créez un test A/B appelé « Test d’image du héros de la page d’accueil » avec deux expériences : « Contrôle » montrant le héros actuel et « Variante » montrant une nouvelle image du héros sur le thème de l’été. Ciblez la mbox de la page d’accueil. »

L’assistant d’IA utilise l’outil `create_ab_activity` pour créer l’activité avec la configuration que vous avez décrite. L’outil renvoie le nouvel identifiant d’activité et une confirmation des expériences créées.

+++

+++Vérification des performances de l’activité

**Invite :**
« Affichez-moi les mesures de performances de mon activité « Optimisation du flux de passage en caisse » au cours des 30 derniers jours. »

L’assistant d’IA utilise `get_ab_performance_report` ou `get_xt_performance_report` (selon le type d’activité) pour récupérer les taux de conversion, le nombre de visiteurs et d’autres mesures pour la fenêtre temporelle spécifiée.

+++

+++Gestion des offres

**Invite :**
« Créez une offre HTML appelée « Bannière de vente d’été » avec une bannière promotionnelle indiquant « 20 % de réduction sur tous les articles d’été ». »

L’assistant d’IA utilise l’outil `create_target_offer` pour créer l’offre avec le contenu HTML spécifié et renvoie une confirmation avec le nouvel identifiant d’offre.

+++

+++Création d’une audience

**Invite :**
« Créez une audience appelée « Visiteurs mobiles de Californie » qui cible les utilisateurs sur les appareils mobiles situés en Californie. »

L’assistant d’IA utilise l’outil `create_target_audience` avec les règles de ciblage appropriées dérivées de votre description.

+++

+++Génération des liens d’aperçu de l’AQ

**Invite :**
« Générer des URL d’aperçu pour les 12345 d’activité afin que je puisse tester chaque expérience. »

L’assistant d’IA utilise l’outil `preview_activity` pour générer des URL cliquables qui contournent le ciblage d’audience et vous permettent d’afficher chaque expérience directement dans votre navigateur.

+++

+++Création d&#39;une activité de ciblage d&#39;expérience

**Invite :**
« Créez une activité de ciblage d’expérience appelée « Geo Personalization » qui présente différentes bannières principales aux visiteurs de différentes régions. »

L’assistant d’IA utilise `create_xt_activity` pour créer l’activité avec un mappage d’expérience basé sur l’audience en fonction des régions que vous décrivez.

+++

+++Planification d’une activité

**Invite :**
« Mettez à jour le planning des 12345 d’activité pour qu’elles commencent le 1er mai et se terminent le 31 mai. »

L’assistant d’IA utilise l’outil `update_activity_schedule` pour appliquer les nouvelles dates de début et de fin à l’activité.

+++

## Ressources connexes {#mcp-use-cases-related}

* [Aperçu](target-mcp.md)
* [Prise en main](target-mcp-get-started.md)
* [Référence des outils du serveur MCP](target-mcp-tools-reference.md)
* [Documentation du protocole ModelContext](https://modelcontextprotocol.io/introduction){target="_blank"}
* [Référence de l’API d’administration [!DNL Adobe Target]](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp-use-cases.md}}
