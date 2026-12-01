---
keywords: Analytics comme source de création de rapports;a4t;A4T;exigences
description: Découvrez comment configurer les exigences du compte d’utilisateur nécessaires à la création d’une activité Adobe Analytics dans Adobe [!DNL Target] à l’aide d’Analytics for [!DNL Target] (A4T).
title: Exigences d’autorisation des utilisateurs
feature: Analytics for Target (A4T)
role: Admin
level: Intermediate
solution: Target,Analytics
exl-id: f56fc525-92da-4814-86c1-18b3a2765f37
TQID: 'https://experienceleague.adobe.com/SGNIoARqe3yN4WvKF4JPIp0t0JCMiSgj--zrjt-ZXJQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '375'
ht-degree: 6%
---
# Exigences d’autorisation des utilisateurs {#a4t-permissions}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez les exigences du compte utilisateur pour la création d’une activité basée sur [!DNL Adobe Analytics] dans [!DNL Adobe Target] (A4T).

>[!ENDSHADEBOX]

La création d’une activité basée sur [!DNL Analytics] dans [!DNL Target] nécessite un compte d’utilisateur [!DNL Analytics] et un compte d’utilisateur [!DNL Target]. Les deux comptes doivent être configurés avant qu’une suite de rapports puisse être sélectionnée lorsqu’une activité [!DNL Analytics] est définie. Le tableau suivant résume les exigences et les sections qui suivent décrivent comment y répondre.

| Produit | Exigence |
|---|---|
| [!DNL Adobe Experience Cloud] | Les comptes utilisateur [!DNL Analytics] et [!DNL Target] sont liés à Adobe ID et l’utilisateur est membre d’un ou de plusieurs groupes [!DNL Experience Cloud] ayant accès à [!DNL Analytics] et [!DNL Target]. |
| [!DNL Adobe Analytics] | L’utilisateur a accès à la suite de rapports et l’accès est accordé au groupe [!DNL Web Services Access]. |
| [!DNL Adobe Target] | Aucun privilège supplémentaire n’est requis. |

## Adobe Experience Cloud {#section_3931A2FAD38F4A4FA92CC77B92AF3F0D}

Les tâches suivantes relient les comptes d’utilisateurs et configurent leur appartenance à un groupe. Effectuez-les dans [!DNL Adobe Experience Cloud] [Admin Console](https://adminconsole.adobe.com).

### Liaison de comptes de solution à Adobe ID

Les comptes utilisateur [!DNL Analytics] et [!DNL Target] doivent être liés à Adobe ID.

Pour plus d&#39;informations, voir [Liaison d&#39;organisations et de comptes](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=fr).

### Configuration de l’appartenance au groupe Experience Cloud

L&#39;utilisateur doit être membre d&#39;un ou plusieurs groupes [!DNL Experience Cloud] ayant accès à [!DNL Analytics] et [!DNL Target].

Pour plus d’informations, voir [Gestion des utilisateurs et des produits Experience Cloud](https://experienceleague.adobe.com/docs/core-services/interface/manage-users-and-products/admin-getting-started.html?lang=fr).

## Adobe Analytics {#section_8F404FDE9A634534AB0AA4CB3075582B}

Pour utiliser A4T sur une suite de rapports donnée, l’utilisateur doit avoir accès à cette suite de rapports, et l’accès doit être accordé au groupe [!DNL Web Services Access]. Les étapes suivantes vérifient l’accès à la suite de rapports et configurent l’accès au groupe.

1. Dans **[!UICONTROL Admin Console]**, cliquez sur un profil de produit **[!DNL Analytics]**, puis sur l’onglet **[!UICONTROL Autorisations]**. Cet onglet répertorie les suites de rapports auxquelles le profil a accès.

1. Assurez-vous que la suite de rapports à utiliser dans [!DNL Target] figure parmi celles répertoriées dans le profil de produit de l’utilisateur.

   L’illustration suivante présente un profil de produit qui a accès à toutes les suites de rapports :

   ![Onglet Autorisations Admin Console](/help/main/c-integrating-target-with-mac/a4t/assets/permissions-tab.png)

1. Configurez l&#39;accès au groupe **[!UICONTROL Accès aux services Web]**. Cet accès est requis pour utiliser [!DNL Analytics] comme source de création de rapports pour [!DNL Target].

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-account-reqs.md}}
