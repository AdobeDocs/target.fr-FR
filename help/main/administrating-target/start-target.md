---
keywords: Administration, rôle d’approbateur, approbateur
description: Effectuez les premières tâches que les administrateurs d’Adobe Target doivent effectuer après avoir reçu l’invitation par e-mail à Adobe Experience Cloud.
title: Premières étapes de l’administrateur
feature: Administration & Configuration
role: Admin
level: Beginner
exl-id: b60236da-20ae-4bab-b261-6a33d2f70e23
TQID: 'https://experienceleague.adobe.com/GfadY-knTwzXCB-n1AZ9u3PtoAyJokn1OXu3elRhgXk'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc950ec2e0a310083200c85bfbfa5a8c977b094a
workflow-type: tm+mt
source-wordcount: '421'
ht-degree: 4%
---
# Premières étapes de l’administrateur {#start-target}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez les premières tâches qu’un administrateur [!DNL Target] effectue après avoir reçu l’invitation à l’utilisateur [!DNL Adobe Experience Cloud].

>[!ENDSHADEBOX]

Les premières tâches consistent à recevoir une invitation, à accepter l&#39;invitation et à lier le compte [!DNL Target], puis à affecter le rôle **[!UICONTROL Approbateur]**. Après ces tâches, configurez les utilisateurs pour [!DNL Target Standard] ou [!DNL Target Premium] comme décrit dans [Gérer les utilisateurs](/help/main/administrating-target/c-user-management/c-user-management/user-management.md).

Une fois prêt à configurer les valeurs par défaut du compte, consultez [Prise en main de l’administration de Target](/help/main/administrating-target/administrating-target.md). Pour obtenir de l’aide sur la recherche de **[!UICONTROL Administration]** dans l’interface utilisateur, consultez [Comprendre l’ [!DNL Target] interface utilisateur](/help/main/c-intro/understand-the-target-ui.md).

## Être invité à [!DNL Target] {#get-invited}

Un administrateur système dans [!DNL Adobe Admin Console] doit ajouter l’administrateur en tant qu’utilisateur dans [!DNL Target] en l’invitant à rejoindre. L’administrateur système doit également les ajouter à un ou plusieurs profils de produit spécifiques au rôle (groupes d’utilisateurs). Les deux tâches sont effectuées dans le [Adobe Admin Console](https://adminconsole.adobe.com).

Pour obtenir des conseils détaillés, consultez [Découvrez comment gérer les utilisateurs et les profils de produit](https://helpx.adobe.com/fr/enterprise/using/users.html) dans la documentation Adobe Enterprise.

Une fois que l’administrateur système a effectué ces étapes, un e-mail d’invitation est envoyé.

## Acceptation de l’invitation {#accept-invitation}

Une fois l’invitation à rejoindre le [!DNL Adobe Experience Cloud] reçue, acceptez-la, connectez-vous et acceptez le **[!UICONTROL Contrat de licence de l’utilisateur final]** (CLUF).

Procédez comme suit pour accepter l’invitation et lier [!DNL Target] au compte [!DNL Experience Cloud] :

1. Acceptez l’invitation à rejoindre [!DNL Adobe Experience Cloud].
1. Lorsque vous y êtes invité, créez une Adobe ID si elle n’existe pas encore ou connectez-vous avec l’Adobe ID existante.
1. Acceptez les **[!UICONTROL conditions d&#39;utilisation]**.
1. Consultez le résumé des étapes effectuées jusqu’à présent, puis cliquez sur **[!UICONTROL Continuer vers Experience Cloud]**.
1. Connectez-vous à [!DNL Adobe Experience Cloud] et cliquez sur **[!UICONTROL Lier le compte]**.

   >[!NOTE]
   >
   >Si le compte n&#39;est pas lié, [!DNL Target] n&#39;est pas accessible.

   Tous les **[!UICONTROL produits Experience Cloud]** apparaissent sur la page de liaison. Cliquez sur **[!UICONTROL Lier Target]**, puis entrez le nom d&#39;utilisateur et le mot de passe [!DNL Target].
1. Cliquez sur **[!UICONTROL Continuer vers Experience Cloud]**.

   À ce stade, il se peut qu’il n’y ait pas encore de profils de produit avec des droits à lier. L’administrateur système peut les affecter dans le [!DNL Adobe Admin Console].
1. Si vous le souhaitez, regardez la vidéo qui présente le [!DNL Adobe Experience Cloud].
1. Pour actualiser les privilèges et ouvrir le produit, déconnectez-vous de [!DNL Adobe Experience Cloud], puis reconnectez-vous.

La tâche suivante consiste à [attribuer le rôle d&#39;approbateur](#assign-approver).

## Attribuer le rôle d’approbateur {#assign-approver}

Après avoir accepté l’invitation et s’être connecté, vérifiez que [!DNL Target] apparaît dans le compte [!DNL Experience Cloud], puis attribuez le rôle **[!UICONTROL Approbateur]** pour [!DNL Target].

Les conseils dépendent de la licence de l’organisation :

* Pour une licence [Target Standard](/help/main/c-intro/intro.md#section_ACD5EFF17AAB4E979CBEFA0145CCD905), consultez [Découvrez comment spécifier des rôles et des autorisations](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#roles-permissions).
* Pour une licence [Target Premium](/help/main/c-intro/intro.md#premium), voir [Étape 6 : spécifier les rôles et autorisations](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#specify-roles).



{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-start-target.md}}
