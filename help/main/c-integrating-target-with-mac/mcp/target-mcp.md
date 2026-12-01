---
solution: Target
product: target
title: Présentation du serveur MCP Adobe Target
description: Découvrez ce qu’est le serveur MCP Adobe Target, ce qu’il peut faire et comment il connecte Target à un assistant d’IA.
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
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '1057'
ht-degree: 0%
---
# [!DNL Adobe Target] Serveur MCP {#target-mcp}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez ce qu’est le serveur MCP [!DNL Adobe Target], ce qu’il peut faire et comment il connecte [!DNL Target] à un assistant d’IA.

>[!ENDSHADEBOX]

L’intégration MCP [!DNL Adobe Target] donne à un assistant d’IA un accès direct aux tests A/B et aux activités de personnalisation, pour les inspecter, les analyser et les gérer. Les données d’expérimentation et de personnalisation de [!DNL Target] sont disponibles par le biais de workflows en langage clair : audit du portfolio d’expériences, révision des rapports de performances, exploration des audiences et des offres, création d’activités et mise à jour, sans navigation dans l’interface utilisateur ni écriture d’appels d’API.

>[!AVAILABILITY]
>
>Le serveur MCP [!DNL Adobe Target] est actuellement pris en charge dans **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor** et **ChatGPT**. La prise en charge d’autres applications compatibles avec MCP sera ajoutée dans les prochaines versions.

## Qu’est-ce que le protocole de contexte de modèle ? {#mcp-overview}

Les équipes de marketing et d’optimisation s’appuient de plus en plus sur les applications de chat et les outils de développement, tels qu’Anthropic Claude, OpenAI ChatGPT, Cursor et Microsoft Copilot Studio, pour leur travail quotidien. Ces applications prennent en charge le **Model Context Protocol (MCP)**, un standard ouvert qui permet aux applications d&#39;exposer les outils back-end à des modèles de langage de grande taille (LLM) de manière uniforme.

[!DNL Adobe Target] fournit un serveur MCP qui rend les opérations d’expérimentation et de personnalisation disponibles dans toute application compatible MCP. [!DNL Adobe Target] agit comme couche de prise de décision et d’exécution, et l’assistant d’IA gère le raisonnement et l’explication. Les équipes obtiennent ensuite des informations d’optimisation sans parcourir plusieurs écrans de produit ni écrire de requêtes liées à l’API REST [!DNL Adobe Target].

>[!IMPORTANT]
>
>Le protocole MCP (Model Context Protocol) est une norme open source émergente qui peut présenter des risques pour la sécurité ou la fiabilité. Les intégrations de serveurs Adobe MCP et la documentation associée sont fournies « en l’état », sans garantie d’aucune sorte.
>
>La connexion des clients ou serveurs MCP aux produits Adobe est une configuration choisie par le client. Ce dernier est chargé d’évaluer la sécurité et l’adéquation de toute intégration MCP. Adobe n’est pas responsable des problèmes résultant d’une mauvaise configuration, d’une utilisation abusive du MCP, de vulnérabilités dans les implémentations tierces ou d’actions involontaires effectuées par le biais de workflows prenant en charge MCP.
>
>Pour réduire les risques, Adobe encourage à tester les intégrations dans un environnement Sandbox avant une utilisation productive et à examiner et valider soigneusement toutes les actions et réponses initiées par MCP avant de les confirmer ou de s’y fier.

## Fonctionnalités clés {#mcp-capabilities}

Le serveur MCP [!DNL Adobe Target] fournit un accès en lecture et écriture aux activités, audiences, offres et à la configuration de l’implémentation. L’intégration prend en charge les tâches suivantes :

* **Inspecter et auditer les expériences** : obtenez le statut, les performances, l’historique des modifications et les liens d’aperçu de l’assurance qualité de toute activité sans naviguer dans l’interface utilisateur.
* **Analyser les résultats** : récupérez les rapports de performances, de chiffre d’affaires et A4T pour les activités A/B, XT, AP et de ciblage automatique.
* **Explorer les activités** : répertorier, inspecter et analyser les activités A/B et XT.
* **Créer et mettre à jour des activités** : créez des activités A/B et de ciblage d’expérience, mettez à jour des configurations, gérez les divisions de trafic, ajoutez ou supprimez des variantes et contrôlez le statut de l’activité (activer, mettre en pause, désactiver).
* **Explorer et gérer les audiences et les offres** : répertorier, inspecter, créer et mettre à jour des audiences, des offres HTML et des offres JSON.
* **Gérer les recommandations** : répertorier, inspecter, créer et mettre à jour des critères, des collections, des conceptions, des promotions et des exclusions, et rechercher dans le catalogue de produits. Nécessite un droit [!DNL Target Premium].
* **Contrôler l’implémentation** : consultez les paramètres at.js, les jetons de réponse et l’historique des révisions de chaque entité.

Le serveur MCP [!DNL Adobe Target] expose 62 outils dans 11 catégories, de la création de rapports et d’activités à la gestion de l’audience, en passant par les aperçus d’AQ et la configuration de Recommendations. Pour consulter la référence complète des paramètres, voir [Référence des outils du serveur MCP](target-mcp-tools-reference.md).

Pour obtenir des exemples de tâches avec le serveur MCP [!DNL Adobe Target], y compris des procédures pas à pas d&#39;invite, consultez [Cas d&#39;utilisation et procédures pas à pas](target-mcp-use-cases.md).

Pour la connexion du serveur MCP [!DNL Adobe Target] à un assistant AI, y compris les conditions préalables, la configuration spécifique au client et le dépannage, consultez [Prise en main](target-mcp-get-started.md).

## Questions fréquentes {#mcp-faq}

+++Quels clients MCP sont pris en charge ?

Le serveur MCP [!DNL Adobe Target] est actuellement disponible pour **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor** et **ChatGPT**. Il est possible que la prise en charge d’autres applications compatibles avec MCP soit ajoutée dans les prochaines versions.
+++

+++Quels [!DNL Adobe Target] objets sont disponibles via MCP ?

Le serveur MCP donne accès aux activités (A/B, XT, AP), aux audiences, aux offres, aux propriétés, aux mbox, aux jetons de réponse, à la configuration at.js, aux rapports A4T, à l’historique des révisions des entités et à la configuration de Recommendations (critères, collections, conceptions, promotions, exclusions et recherche catalogue). Ses 62 outils couvrent les opérations de lecture et d’écriture. Les outils Recommendations nécessitent un droit [!DNL Target Premium] et ne sont pas disponibles sur d’autres comptes.
+++

+++Le serveur MCP peut-il créer ou modifier des activités ?

Oui. Le serveur MCP prend en charge les opérations d’écriture, notamment la création d’activités A/B et de ciblage d’expérience, la mise à jour des configurations d’activité, la gestion des divisions de trafic, l’ajout ou la suppression de variantes, ainsi que l’activation, la suspension et la désactivation d’activités. Les opérations d’écriture nécessitent le rôle Éditeur ou une version ultérieure, tandis que l’activation et la désactivation nécessitent le rôle Approbateur .
+++

+++Un accès développeur est-il requis pour utiliser le serveur MCP ?

Non. Le serveur MCP est conçu pour les personnes spécialisées dans le marketing et la technologie. Les marketeurs interagissent avec lui par le biais d’invites en langage naturel dans tout client MCP pris en charge, et les développeurs peuvent l’utiliser dans des outils tels que Claude Code ou Cursor.
+++

+++Les données [!DNL Adobe Target] sont-elles envoyées au fournisseur client MCP ?

Lorsqu’une invite est envoyée, le client MCP peut envoyer le contexte approprié, y compris les données [!DNL Adobe Target] renvoyées par le serveur MCP, à son modèle pour traitement. Consultez les politiques de confidentialité et de gestion des données du fournisseur client MCP avant de vous connecter aux données de production. La gestion des données d’Adobe est régie par la [Politique de confidentialité d’Adobe](https://www.adobe.com/fr/privacy.html) et les [Conditions de protection des données](https://www.adobe.com/go/dpt-ww).
+++

+++Les opérations d’écriture peuvent-elles entraîner des modifications involontaires des activités en direct ?

Les outils d’écriture incluent des annotations de sécurité et des points de contrôle de confirmation, de sorte qu’aucune action de changement d’état ne s’exécute sans confirmation explicite de l’utilisateur. Adobe recommande de tester les intégrations dans un environnement sandbox avant d’utiliser des outils d’écriture en production et d’examiner attentivement toutes les actions déclenchées par MCP avant de les confirmer.
+++

+++Quelles autorisations sont requises dans [!DNL Adobe Target] ?

Le rôle **Observateur** ou supérieur accorde l&#39;accès à tous les outils en lecture seule. Le rôle **Éditeur** ou supérieur est requis pour les outils d’écriture (créer, mettre à jour). Le rôle **Approbateur** est requis pour les outils de changement d&#39;état (activer, désactiver). En cas de doute sur le niveau d&#39;accès actuel, contactez l&#39;administrateur [!DNL Adobe Target].
+++

+++Le serveur MCP peut-il fonctionner sur plusieurs organisations ou propriétés Target ?

Le serveur MCP limite les opérations à l’organisation associée aux informations d’identification Adobe IMS authentifiées. Ayant accès à plusieurs propriétés au sein de cette organisation, l’outil `list_target_properties` les répertorie et les requêtes suivantes peuvent être filtrées par propriété.
+++

## Ressources connexes {#mcp-related}

* [Prise en main](target-mcp-get-started.md)
* [Cas d’utilisation et procédures pas à pas](target-mcp-use-cases.md)
* [Référence des outils du serveur MCP](target-mcp-tools-reference.md)
* [Documentation du protocole ModelContext](https://modelcontextprotocol.io/introduction){target="_blank"}
* [Référence de l’API d’administration [!DNL Adobe Target]](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}
* [Documentation du curseur](https://docs.cursor.com/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp.md}}
