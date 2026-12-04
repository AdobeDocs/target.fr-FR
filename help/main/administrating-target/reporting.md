---
keywords: rapport;rapports;reporting;solution experience cloud;fuseau horaire;fuseau horaire;devise;exclure les adresses IP;effet élévateur estimé dans le chiffre d’affaires;effet élévateur dans le chiffre d’affaires;priorités affinées;affiné
description: Utilisez [!DNL Target], [!DNL Adobe Analytics] ou [!DNL Adobe Customer Journey Analytics] comme source de création de rapports, spécifiez le fuseau horaire et le format de devise par défaut, ajoutez des adresses IP à exclure des rapports, etc.
title: Configurer les rapports dans [!DNL Target]
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: fd83e60e-64a6-4d0e-909f-480d13bac32b
TQID: 'https://experienceleague.adobe.com/Vdi1o6bvCbgrhWUrJfCOyxqN3JkhEe3Rd9J-3NmLVyY'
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
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '686'
ht-degree: 6%
---
# Configurer les rapports dans [!DNL Target] {#reporting}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment configurer les paramètres de création de rapports à l’échelle du compte : la solution de création de rapports, le fuseau horaire et la devise, les adresses IP à exclure, l’effet élévateur estimé pour le chiffre d’affaires et les priorités affinées.

>[!ENDSHADEBOX]

Configurez les paramètres généraux utilisés dans les rapports [!DNL Adobe Target]. Ces paramètres s&#39;appliquent à l&#39;ensemble du compte [!DNL Target].

{{permissions-update}}

Pour accéder à la page de configuration du **[!UICONTROL reporting]**, cliquez sur **[!UICONTROL Administration]** > **[!UICONTROL Reporting].**

>[!NOTE]
>
>Les paramètres de fuseau horaire, de devise et d&#39;adresses IP à exclure s&#39;appliquent aux activités qui utilisent les rapports [!DNL Target]. Ces paramètres ne s’appliquent pas aux activités qui utilisent [Analytics for Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) ou [!DNL Customer Journey Analytics] comme source de création de rapports.

![Page de rapport](/help/main/administrating-target/assets/reporting.png)

Les paramètres suivants sont disponibles sur cette page, en plus de la [solution de création de rapports](#solution) :

* **Fuseau horaire pour la création de rapports :** Spécifiez le fuseau horaire à utiliser pour la création de rapports.
* **Devise pour la création de rapports :** Indiquez la devise à utiliser pour la création de rapports.
* **IP à exclure des données de rapports [!DNL Target] :** indiquez les adresses IP à exclure des données de rapports, en saisissant chaque adresse IP sur une nouvelle ligne. Par exemple, l’exclusion des adresses internes de la société permet de s’assurer que les données de rapport reflètent les interactions des clients sur le site web.
* **Afficher l’effet élévateur estimé dans le chiffre d’affaires :** L’effet élévateur estimé dans le chiffre d’affaires peut être affiché lorsqu’une valeur monétaire est saisie pour l’objectif. [!DNL Target] peut estimer l’effet élévateur sur les recettes qui serait obtenu si tous les utilisateurs visualisaient l’expérience gagnante. La fonctionnalité d’effet élévateur estimé est désactivée par défaut.

  Seuls [!DNL Experience Cloud] utilisateurs administrateurs peuvent activer ou désactiver cette fonctionnalité. Lorsque l’effet élévateur estimé est désactivé, les champs correspondants n’apparaissent pas dans l’interface. La désactivation de la fonction ne provoque pas de perte de données, y compris les données utilisées pour les estimations, car les estimations sont basées sur les données collectées, que la fonction soit activée ou non. Pour plus d’informations, voir [Effet élévateur d’estimation dans les recettes](/help/main/administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md).

* **Activer les priorités affinées :** autorise les entrées de priorité numérique comprises entre 0 et 999. Selon les paramètres, l’interface utilisateur et les options de **[!UICONTROL Priorité]** varient : les paramètres hérités de Faible, Medium ou Élevé sont disponibles, ou des priorités affinées comprises entre 0 et 999 peuvent être activées.

  Le niveau de priorité est utilisé lorsque plusieurs activités sont affectées à un emplacement identique avec une même audience. Si deux activités ou davantage sont affectées au même emplacement, l’activité dont le niveau de priorité est le plus élevé s’affiche.

## Solution de reporting {#solution}

Définissez les options qui déterminent les données utilisées pour les résultats et les rapports.

Select de la source de création de rapports pour les activités : [!DNL Target], [!DNL Adobe Analytics] ou [!DNL Adobe Customer Journey Analytics]. La source de création de rapports peut également être sélectionnée par activité dans le workflow en trois parties guidé lors de la création de l’activité.

Le paramètre au niveau du compte détermine les activités qui peuvent être créées et activées :

| Paramètre au niveau du compte | Activités pouvant être créées et activées |
|---|---|
| **[!DNL Adobe Target]** | Activités qui utilisent la création de rapports [!DNL Target] |
| **[!DNL Adobe Analytics]** | Activités qui utilisent les rapports [!DNL Analytics] (A4T) |
| **[!DNL Adobe Customer Journey Analytics]** | Activités qui utilisent la création de rapports [!DNL Customer Journey Analytics] |
| **[!UICONTROL Select par activité]** | Toute activité prise en charge par la source de création de rapports sélectionnée |

Pour utiliser une activité avec une source de création de rapports différente du paramètre au niveau du compte, définissez le paramètre sur **[!UICONTROL Select par activité]**.

Certains types d’activité comportent des exceptions :

* **[!UICONTROL Automated Personalization]** (AP) : la création et l’activation sont autorisées, quelle que soit la source de création de rapports sélectionnée. Les activités AP ne sont pas prises en charge lorsque [!DNL Analytics] ([Adobe Analytics comme source de création de rapports pour Adobe Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md)) ou [!DNL Customer Journey Analytics] ([Adobe Customer Journey Analytics comme source de création de rapports](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md)) est choisi pour une activité. Même lorsque l&#39;un d&#39;eux est spécifié comme source de création de rapports, [!DNL Target] est utilisé comme source de création de rapports pour les activités AP.
* **[!UICONTROL Ciblage automatique]** : la création et l’activation sont autorisées, quelle que soit la source de création de rapports sélectionnée au niveau du compte. Les activités de ciblage automatique ne sont pas prises en charge lorsque [!DNL Customer Journey Analytics] est choisi comme source de création de rapports pour une activité. Lorsque [!DNL Customer Journey Analytics] est spécifié comme source de création de rapports pour les activités de ciblage automatique, [!DNL Target] ou [!DNL Analytics] peut être utilisé comme source de création de rapports.
* **[!UICONTROL Affectation automatique]** : ces activités peuvent utiliser [!DNL Customer Journey Analytics] comme source de création de rapports. Voir [Créer une activité qui utilise [!DNL Customer Journey Analytics] comme source de création de rapports](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md#create-an-activity-that-uses-customer-journey-analytics-as-the-reporting-source).

Pour obtenir une matrice des activités prises en charge, voir [Types d’activités pris en charge](/help/main/c-integrating-target-with-mac/a4t/a4t.md#section_F487896214BF4803AF78C552EF1669AA) pour [!DNL Analytics] (A4T) et [Types d’activités pris en charge](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md#supported-activities) pour [!DNL Customer Journey Analytics].

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-reporting.md}}
