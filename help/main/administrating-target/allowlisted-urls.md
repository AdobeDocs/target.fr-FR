---
keywords: ;offre distante;administration;modèles d’URL;validation;activités;offres;caractère générique;regex
description: Découvrez comment afficher, rechercher, ajouter et supprimer des URL placées sur la liste autorisée pour les offres distantes dans la section Administration d’Adobe Target, y compris le comportement de validation et la portée à l’échelle du compte.
title: URL PLACÉES SUR LA LISTE AUTORISÉE
feature: Administration & Configuration
topic: Implementation
role: Admin
level: Intermediate
solution: Target
product: Target
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '235'
ht-degree: 0%
---
# URL PLACÉES SUR LA LISTE AUTORISÉE {#allowlisted-urls}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment afficher, rechercher, ajouter et supprimer les modèles d’URL placés sur la liste autorisée pour les offres distantes.

>[!ENDSHADEBOX]

Les URL Placées sur la liste autorisée définissent les modèles d’URL de confiance dans lesquels une organisation peut créer et exécuter des expériences [!DNL Adobe Target], y compris lorsque des offres distantes ou de redirection sont utilisées. La liste fonctionne avec [la gestion des hôtes](/help/main/administrating-target/hosts.md) et [les environnements](/help/main/administrating-target/environments.md), mais s’applique spécifiquement aux modèles d’URL d’offre distante autorisés et aux validations associées.

Pour gérer les URL placées sur la liste autorisée, cliquez sur **[!UICONTROL Administration]** > **[!UICONTROL URL Placées sur la liste autorisée]**.

![page des URL Placées sur la liste autorisée affichant la liste des URL, le champ de recherche et le contrôle Ajouter une URL](../administrating-target/assets/allowlist-1.png)

## Gérer les URLs placées sur la liste autorisée {#add-url}

Le tableau principal répertorie chaque modèle placé sur la liste autorisée dans une seule colonne. Les entrées prises en charge peuvent inclure des URL exactes, des chemins d’accès par des caractères génériques ou d’autres formats de modèle acceptés par l’entreprise pour les expériences distantes.

Pour ajouter une URL :

1. Cliquez sur **[!UICONTROL Ajouter une URL]**.

   ![](../administrating-target/assets/allowlist-2.png)

1. Dans la boîte de dialogue, saisissez l’URL ou le modèle que l’organisation doit autoriser.

   ![](../administrating-target/assets/allowlist-3.png)

1. Enregistrez les modifications.

   Une fois le modèle placé sur la liste autorisée, les utilisateurs peuvent créer ou exécuter des activités et des offres qui reposent sur cette URL, sous réserve des autres règles [!DNL Target].

Pour effectuer une recherche dans la liste, utilisez le champ **[!UICONTROL Rechercher des URL]** pour filtrer le tableau.

Pour supprimer une URL, recherchez la ligne du modèle qui n’est plus nécessaire et cliquez sur l’icône ![Supprimer](../administrating-target/assets/do-not-localize/Smock_Delete_18_N.svg).

![](../administrating-target/assets/allowlist-4.png)
