---
solution: Target
product: target
title: Prise en main du serveur Adobe Target MCP
description: Découvrez comment connecter le serveur MCP Adobe Target à un assistant d’IA, y compris les conditions préalables, la configuration du client et le dépannage.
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
source-wordcount: '771'
ht-degree: 0%
---
# Prise en main du serveur MCP [!DNL Adobe Target] {#target-mcp-get-started}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment connecter le serveur MCP [!DNL Adobe Target] à un assistant d’IA, vérifier la connexion et résoudre les problèmes de connexion courants.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>Le serveur MCP [!DNL Adobe Target] est disponible pour tous les clients dans **Public Beta**. Il est actuellement pris en charge dans **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor** et **ChatGPT**.

La connexion du serveur MCP [!DNL Adobe Target] à un assistant d’IA rend les outils [!DNL Target] disponibles dans cet assistant, de sorte que les activités, audiences et offres puissent être inspectées et gérées par le biais d’invites.

>[!IMPORTANT]
>
>Le protocole MCP (Model Context Protocol) est une norme open source émergente qui peut présenter des risques pour la sécurité ou la fiabilité. Les intégrations de serveurs Adobe MCP et la documentation associée sont fournies « en l’état », sans garantie d’aucune sorte.
>
>La connexion des clients ou serveurs MCP aux produits Adobe est une configuration choisie par le client. Ce dernier est chargé d’évaluer la sécurité et l’adéquation de toute intégration MCP. Adobe n’est pas responsable des problèmes résultant d’une mauvaise configuration, d’une utilisation abusive du MCP, de vulnérabilités dans les implémentations tierces ou d’actions involontaires effectuées par le biais de workflows prenant en charge MCP.
>
>Pour réduire les risques, Adobe encourage à tester les intégrations dans un environnement Sandbox avant une utilisation productive et à examiner et valider soigneusement toutes les actions et réponses initiées par MCP avant de les confirmer ou de s’y fier.

## Conditions préalables {#mcp-prerequisites}

Les conditions suivantes doivent être remplies avant que le serveur MCP [!DNL Adobe Target] soit connecté à un client MCP :

* Une licence [!DNL Adobe Target] active (abonnement Adobe Experience Cloud) avec une organisation Adobe Experience Platform.
* Une application compatible avec MCP prise en charge (actuellement Claude Web, Claude Desktop, Claude Code, Cursor ou ChatGPT).
* Autorisations [!DNL Adobe Target] configurées dans Adobe Admin Console. Le rôle requis dépend des opérations à effectuer :
  * **Rôle d&#39;observateur** ou supérieur : accès à tous les outils en lecture seule (inspecter, générer un rapport, effectuer un audit)
  * **Éditeur** ou version ultérieure : accès aux outils de lecture et d&#39;écriture (création, mise à jour)
  * Rôle **Approbateur** : accès à tous les outils, activation et désactivation comprises

## Connecter le serveur MCP [!DNL Adobe Target] {#mcp-connect}

Chaque client MCP enregistre le serveur avec la même URL et la première utilisation d’un outil termine l’authentification.

>[!NOTE]
>
>Le serveur MCP [!DNL Adobe Target] utilise OAuth 2.0 pour l’authentification. Lors de la première utilisation d’un outil MCP [!DNL Target], le navigateur redirige vers Adobe Experience Cloud pour la connexion, la sélection de l’organisation et l’octroi des autorisations demandées. Aucune information d’identification statique n’est requise.

**Pour se connecter depuis Claude Desktop ou Claude Web :**

1. Ouvrez les paramètres du client MCP et ajoutez un serveur MCP.
1. Saisissez l&#39;URL du serveur : `https://targetmcp.adobe.io/mcp`
1. Lorsque vous y êtes invité, effectuez la connexion OAuth Adobe IMS avec les informations d’identification Adobe Experience Cloud.
1. Une fois l’authentification terminée, tous les outils sont disponibles. Pour vérifier la connexion, essayez l’invite « Répertorier toutes les activités Target actives ».

**Pour se connecter à partir du code Claude :**

Ajoutez les éléments suivants à la configuration MCP de Claude Code :

```json
{
  "mcpServers": {
    "adobe-target": {
      "url": "https://targetmcp.adobe.io/mcp"
    }
  }
}
```

Lors de la première utilisation, exécutez le flux du navigateur OAuth lorsque vous y êtes invité.

**Pour vous connecter à partir du curseur :**

1. Ouvrez le **curseur** et accédez à **Paramètres** > **MCP** > **Ajouter un nouveau serveur MCP global**.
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

1. Enregistrez la configuration. Le serveur MCP [!DNL Target] apparaît alors parmi les serveurs MCP disponibles.

## Résolution des problèmes {#mcp-troubleshooting}

+++Le flux OAuth échoue ou ne redirige pas correctement

1. Déconnectez-vous complètement d’Adobe Experience Cloud.
1. Effacez les cookies du navigateur pour les domaines adobe.com.
1. Réessayez le flux d’authentification.
1. Sélectionnez l’organisation appropriée lorsque vous y êtes invité.
+++

+++Les activités ou les données de la mauvaise organisation s’affichent

1. Déconnectez-vous complètement d’Adobe Experience Cloud.
1. Déconnectez et reconnectez le serveur MCP dans les paramètres du client.
1. Sélectionnez l’organisation appropriée avec soin pendant la réauthentification.
+++

+++Un outil renvoie un message d’erreur

1. Vérifiez que l’utilisateur possède le rôle [!DNL Adobe Target] requis pour l’opération (voir [Conditions préalables](#mcp-prerequisites)). Les outils en lecture seule nécessitent un niveau Observateur ou supérieur, les outils d’écriture un niveau Éditeur ou supérieur et l’activation et la désactivation un niveau Approbateur.
1. Vérifiez que les ressources référencées (activités, offres, audiences) existent dans l’organisation.
1. Vérifiez que les identifiants d’activité et d’autres identifiants sont corrects.
+++

+++Impossible de se connecter au serveur MCP

1. Vérifiez la connexion Internet.
1. Vérifiez que l’URL du serveur MCP est saisie correctement dans la configuration client.
1. Supprimez le serveur et ajoutez-le à nouveau dans les paramètres du client MCP.
+++

## Sécurité et autorisations {#mcp-security}

Le serveur MCP [!DNL Adobe Target] peut uniquement accéder aux données que le compte utilisateur Adobe est autorisé à afficher ou à modifier. Toutes les opérations respectent les attributions de rôle [!DNL Target] et les autorisations d’espace de travail de cet utilisateur.

Le serveur demande les portées OAuth suivantes :

* `AdobeID` : identité Adobe de base
* `openid` : authentification OpenID Connect
* `additional_info.projectedProductContext` : découverte du client
* `read_organizations` : opérations au niveau de l’organisation
* `additional_info.roles` : contrôle d’accès en fonction du rôle

Les jetons OAuth sont validés par rapport à Adobe IMS à chaque requête et ne sont pas stockés de manière persistante par le serveur MCP. Toutes les communications utilisent HTTPS.

## Ressources connexes {#mcp-get-started-related}

* [Aperçu](target-mcp.md)
* [Cas d’utilisation et procédures pas à pas](target-mcp-use-cases.md)
* [Référence des outils du serveur MCP](target-mcp-tools-reference.md)
* [Documentation du protocole ModelContext](https://modelcontextprotocol.io/introduction){target="_blank"}
* [Référence de l’API d’administration [!DNL Adobe Target]](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp-get-started.md}}
