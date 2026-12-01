---
solution: Target
product: target
title: Prise en main du serveur Adobe Target MCP
description: Découvrez comment connecter le serveur Adobe Target MCP à votre assistant d’IA, notamment les conditions préalables, la configuration du client et le dépannage.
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
source-wordcount: '743'
ht-degree: 0%
---
# Prise en main du serveur MCP [!DNL Adobe Target] {#target-mcp-get-started}

>[!AVAILABILITY]
>
>Le serveur MCP [!DNL Adobe Target] est disponible pour tous les clients dans **Public Beta**. Il est actuellement pris en charge dans **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor** et **ChatGPT**.

Cette page vous présente tout ce dont vous avez besoin pour connecter le serveur MCP [!DNL Adobe Target] à votre assistant IA et vérifier votre configuration.

>[!IMPORTANT]
>
>Le protocole MCP (Model Context Protocol) est une norme open source émergente qui peut présenter des risques pour la sécurité ou la fiabilité. Les intégrations de serveurs Adobe MCP et la documentation associée sont fournies « en l’état », sans garantie d’aucune sorte.
>
>La connexion des clients ou serveurs MCP aux produits Adobe est une configuration choisie par le client. Ce dernier est chargé d’évaluer la sécurité et l’adéquation de toute intégration MCP. Adobe n’est pas responsable des problèmes résultant d’une mauvaise configuration, d’une utilisation abusive du MCP, de vulnérabilités dans les implémentations tierces ou d’actions involontaires effectuées par le biais de workflows prenant en charge MCP.
>
>Pour réduire les risques, Adobe encourage à tester les intégrations dans un environnement Sandbox avant une utilisation productive et à examiner et valider soigneusement toutes les actions et réponses initiées par MCP avant de les confirmer ou de s’y fier.

## Conditions préalables {#mcp-prerequisites}

Avant de connecter le serveur MCP [!DNL Adobe Target] à votre client MCP, vérifiez les points suivants :

* Vous disposez d’une licence [!DNL Adobe Target] active (abonnement Adobe Experience Cloud) avec une organisation Adobe Experience Platform.
* Vous disposez d&#39;une application compatible avec MCP prise en charge (actuellement Claude Web, Claude Desktop, Claude Code, Cursor ou ChatGPT).
* Vous disposez des autorisations [!DNL Adobe Target] configurées dans Adobe Admin Console. Le rôle requis dépend des opérations que vous souhaitez effectuer :
  * **Rôle d&#39;observateur** ou supérieur : accès à tous les outils en lecture seule (inspecter, générer un rapport, effectuer un audit)
  * **Éditeur** ou version ultérieure : accès aux outils de lecture et aux outils d’écriture (création, mise à jour)
  * Rôle **Approbateur** : accès à tous les outils, y compris l&#39;activation et la désactivation

## Connecter le serveur MCP [!DNL Adobe Target] {#mcp-connect}

>[!NOTE]
>
>Le serveur MCP [!DNL Adobe Target] utilise OAuth 2.0 pour l’authentification. Lorsque vous utilisez un outil MCP pour la première fois, vous êtes redirigé vers Adobe Experience Cloud afin de vous connecter, de sélectionner votre organisation et d’accorder les autorisations demandées. Aucune information d’identification statique n’est requise.

**Pour se connecter depuis Claude Desktop ou Claude Web :**

1. Ouvrez les paramètres de votre client MCP et ajoutez un nouveau serveur MCP.
1. Saisissez l&#39;URL du serveur : `https://targetmcp.adobe.io/mcp`
1. Lorsque vous y êtes invité, saisissez la connexion OAuth Adobe IMS avec vos informations d’identification Adobe Experience Cloud.
1. Une fois authentifiés, tous les outils sont immédiatement disponibles. Essayez de « Répertorier toutes les activités Target actives » pour vérifier la connexion.

**Pour se connecter à partir du code Claude :**

Ajoutez les éléments suivants à votre configuration MCP de code Claude :

```json
{
  "mcpServers": {
    "adobe-target": {
      "url": "https://targetmcp.adobe.io/mcp"
    }
  }
}
```

Terminez le flux du navigateur OAuth lorsque vous y êtes invité lors de la première utilisation.

**Pour vous connecter à partir du curseur :**

1. Ouvrez le **curseur** et accédez à **Paramètres** → **MCP** → **Ajouter un nouveau serveur MCP global**.
1. Ajoutez la configuration suivante :

```json
{
  "mcpServers": {
    "target": {
      "type": "streamable-http",
      "url": "https://targetmcp.adobe.io/mcp"
    }
  }
}
```

1. Enregistrez la configuration. Le serveur MCP [!DNL Target] apparaîtra dans vos serveurs MCP disponibles.

>[!TIP]
>
>Si des activités ou des données provenant de la mauvaise organisation s’affichent, déconnectez-vous complètement d’Adobe Experience Cloud, reconnectez le serveur MCP et sélectionnez soigneusement l’organisation appropriée pendant la réauthentification.

## Résolution des problèmes {#mcp-troubleshooting}

+++Le flux OAuth échoue ou ne redirige pas correctement

1. Déconnectez-vous complètement d’Adobe Experience Cloud.
1. Effacez les cookies de navigateur pour les domaines adobe.com.
1. Réessayez le flux d’authentification.
1. Veillez à sélectionner l’organisation appropriée lorsque vous y êtes invité.
+++

+++Les activités ou les données de la mauvaise organisation s’affichent

1. Déconnectez-vous complètement d’Adobe Experience Cloud.
1. Déconnectez et reconnectez le serveur MCP dans les paramètres de votre client.
1. Sélectionnez l’organisation appropriée avec soin lors de la réauthentification.
+++

+++Un outil renvoie un message d’erreur

1. Vérifiez que vous disposez du rôle requis dans [!DNL Adobe Target] pour l’opération que vous tentez d’effectuer (voir [Conditions préalables](#mcp-prerequisites)). Les outils en lecture seule nécessitent un niveau Observateur ou supérieur ; les outils d’écriture nécessitent un niveau Éditeur ou supérieur ; l’activation et la désactivation nécessitent un approbateur.
1. Vérifiez que les ressources référencées (activités, offres, audiences) existent dans votre organisation.
1. Vérifiez que les identifiants d’activité et d’autres identifiants sont corrects.
+++

+++Impossible de se connecter au serveur MCP

1. Vérifiez votre connexion Internet.
1. Vérifiez que l’URL du serveur MCP est saisie correctement dans votre configuration client.
1. Essayez de supprimer et de rajouter le serveur dans les paramètres de votre client MCP.
+++

## Sécurité et autorisations {#mcp-security}

Le serveur MCP [!DNL Adobe Target] peut uniquement accéder aux données que votre compte utilisateur Adobe est autorisé à afficher ou à modifier. Toutes les opérations respectent vos attributions de rôles [!DNL Target] et vos autorisations d’espace de travail.

Le serveur demande les portées OAuth suivantes :

* `AdobeID` - Identité Adobe de base
* `openid` — Authentification OpenID Connect
* `additional_info.projectedProductContext` — Découverte du client
* `read_organizations` — Opérations au niveau de l&#39;organisation
* `additional_info.roles` - Contrôle d&#39;accès en fonction du rôle

Les jetons OAuth sont validés par rapport à Adobe IMS à chaque requête, ne sont pas stockés de manière persistante par le serveur MCP et toutes les communications utilisent HTTPS.

## Ressources connexes {#mcp-get-started-related}

* [Aperçu](target-mcp.md)
* [Cas d’utilisation et procédures pas à pas](target-mcp-use-cases.md)
* [Référence des outils du serveur MCP](target-mcp-tools-reference.md)
* [Documentation du protocole ModelContext](https://modelcontextprotocol.io/introduction){target="_blank"}
* [Référence de l’API d’administration [!DNL Adobe Target]](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp-get-started.md}}
