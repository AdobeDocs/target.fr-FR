---
keywords: faq;questions fréquentes;analytics for target;a4t;provisionnement;provisionnement;Adobe Experience Cloud
description: Trouvez des réponses aux questions fréquentes sur l’approvisionnement d’Analytics pour [!DNL Target] (A4T), qui vous permet d’utiliser les rapports Analytics pour les activités [!DNL Target].
title: Où puis-je trouver des informations sur l’approvisionnement initial d’A4T ?
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate
exl-id: 4b098444-3e5b-45e3-b635-1857c2c8d183
TQID: 'https://experienceleague.adobe.com/O2NhhiytLUaXarno3zH4DHi4EechHxUCMr8QifbEltw'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '479'
ht-degree: 57%
---
# FAQ sur l&#39;approvisionnement initial - A4T

Cette rubrique contient les réponses aux questions fréquentes sur l’approvisionnement de [!DNL Adobe Analytics] en tant que source de création de rapports pour [!DNL Adobe Target] (A4T).

## Comment configurer une activité A4T multi-page ?

+++Réponse
Pour implémenter un cas d’utilisation A4T multipage de base :

* Implémentez les bibliothèques JavaScript pour Target et Analytics sur l’URL/la page de destination de l’activité. Implémenter les deux solutions regroupe les données Target avec les données Analytics pour chaque visiteur. Ces données restent dans Analytics jusqu’à ce qu’elles expirent. Le délai d’expiration est défini par défaut sur 90 jours.

* Pour les autres pages du site, où seules les mesures Analytics doivent faire l’objet d’un suivi, implémentez Analytics sur ces pages. Il n’est pas nécessaire d’implémenter Target sur ces pages. Les mesures Analytics capturées sur ces pages sont automatiquement associées à l’activité Target initialement qualifiée par l’utilisateur, en fonction des informations Target associées à ce visiteur à partir de l’étape précédente.

+++

## Comment puis-je savoir si A4T est activé sur mon compte [!DNL Target] ? {#section_4437D284448F4313BF953D4B6EDBACA6}

+++Réponse
Pour qu’une suite de rapports puisse être sélectionnée lors de la définition d’une activité Analytics, vous avez besoin d’un compte utilisateur Analytics et, également, d’un compte utilisateur Target. Les comptes d’utilisateur doivent être configurés comme décrit dans la documentation. Voir [Exigences D’Autorisation De L’Utilisateur](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md#concept_4BC06CAB00BF46FF9362AFE98656B083).

Une fois que vous êtes membre d’un ou de plusieurs groupes Experience Cloud qui ont accès à Analytics et Target, ainsi qu’à toutes les suites de rapports, vous devriez voir l’option permettant de créer un test A/B à l’aide d’Analytics sous **[!UICONTROL Créer une activité]**.

Si des problèmes de mise en service se produisent, vérifiez que A4T a été configuré correctement.

+++

## Pourquoi mes suites de rapports ne se chargent-elles pas ? {#section_6CC8B2B3568A46C499895EB9811FDC2E}

+++Réponse
Vérifiez les éléments suivants si l’un de ces problèmes survient :

* Vérifiez que vos comptes Analytics et Target sont liés dans Experience Cloud.
* Certains clients utilisent plusieurs connexions d’entreprise Analytics dans la même entreprise Experience Cloud. Si vous utilisez plusieurs connexions, assurez-vous que la dernière société Analytics à laquelle vous vous êtes connecté est celle qui est liée au compte Target pour l’intégration.
* Si vous êtes connecté à Experience Cloud depuis plusieurs heures, il arrive que la session Analytics expire. Déconnectez-vous puis connectez-vous à nouveau pour réessayer.

+++

## Pourquoi les options Analytics ne s’affichent-elles pas dans Target ? {#section_EDD996AFB08B4DB196DD934BE55BF48D}

+++Réponse
Voir « Pourquoi mes suites de rapports ne se chargent-elles pas ? » Ci-dessus. La cause à l’origine de ce problème est la même.

+++

## Pourquoi les rapports A4T ne s’affichent-ils pas dans Analytics ? {#section_FEB41E7B7E4F4F78897E4D9F021DEA59}

+++Réponse
Voir « Pourquoi mes suites de rapports ne se chargent-elles pas ? » ci-dessus. La cause à l’origine de ce problème est la même.

+++

## Pourquoi mes rapports dans [!DNL Target] sont-ils vides ? {#section_3837104757464CB488C5A83014A669A1}

+++Réponse
Voir « Pourquoi mes suites de rapports ne se chargent-elles pas ? » ci-dessus. La cause à l’origine de ce problème est la même.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-initial-provisioning.md}}
