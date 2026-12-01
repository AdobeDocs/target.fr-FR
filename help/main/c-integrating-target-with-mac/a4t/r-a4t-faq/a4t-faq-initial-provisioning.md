---
keywords: faq;questions fréquentes;analytics for target;a4t;provisionnement;provisionnement;Adobe Experience Cloud
description: Trouvez des réponses aux questions fréquentes sur l’approvisionnement d’Analytics pour [!DNL Target] (A4T), qui active la création de rapports Analytics pour les activités [!DNL Target].
title: FAQ sur la configuration initiale - A4T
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
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '410'
ht-degree: 9%
---
# FAQ sur la configuration initiale - A4T {#a4t-faq-initial-provisioning}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment configurer une activité A4T à plusieurs pages, comment vérifier que A4T est activé et comment résoudre les problèmes d’approvisionnement.

>[!ENDSHADEBOX]

Cette page répond aux questions fréquentes sur l’approvisionnement de [!DNL Adobe Analytics] en tant que source de création de rapports pour [!DNL Adobe Target] (A4T).

+++ Configuration d’une activité A4T multipage

Un cas d’utilisation de base de A4T multi-pages est implémenté comme suit :

* Implémentez les bibliothèques JavaScript pour [!DNL Target] et [!DNL Analytics] sur l’URL ou la page de destination de l’activité. La mise en œuvre des deux solutions regroupe les données [!DNL Target] avec les données [!DNL Analytics] pour chaque visiteur. Ces données restent dans [!DNL Analytics] jusqu’à leur expiration, l’expiration par défaut étant définie sur 90 jours.

* Pour les pages restantes du site, où seules les mesures [!DNL Analytics] doivent être suivies, implémentez [!DNL Analytics]. Il n’est pas nécessaire d’implémenter [!DNL Target] sur ces pages. Les [!DNL Analytics] mesures capturées sur ces pages sont automatiquement associées à l’activité [!DNL Target] pour laquelle le visiteur s’est initialement qualifié, en fonction des [!DNL Target] informations jointes à ce visiteur à partir de la page de destination.

+++

+++ Vérifier si A4T est activé sur un compte Target {#section_4437D284448F4313BF953D4B6EDBACA6}

Pour pouvoir sélectionner une suite de rapports lorsqu’une activité [!DNL Analytics] est définie, un compte d’utilisateur [!DNL Analytics] et un compte d’utilisateur [!DNL Target] sont requis. Les comptes utilisateur doivent être configurés comme décrit dans Autorisations pour A4T[&#128279;](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md#a4t-permissions).

Une fois que l’utilisateur est membre d’un ou de plusieurs groupes [!DNL Experience Cloud] ayant accès à [!DNL Analytics] et [!DNL Target], et qu’il a accès à toutes les suites de rapports, l’option de création d’un test A/B qui utilise [!DNL Analytics] doit apparaître sous **[!UICONTROL Créer une activité]**.

Si des problèmes de mise en service se produisent, vérifiez que A4T a été configuré correctement.

+++

+++ Les suites de rapports ne se chargent pas, les options Analytics ou les rapports A4T sont manquants ou les rapports Target sont vides

Les problèmes suivants ont la même cause première :

* Les suites de rapports ne se chargent pas.
* Les options [!DNL Analytics] n’apparaissent pas dans [!DNL Target].
* Les rapports A4T n’apparaissent pas dans [!DNL Analytics].
* Les rapports dans [!DNL Target] sont vides.

Vérifiez les points suivants lorsque l’un de ces problèmes se produit :

* Assurez-vous que les comptes [!DNL Analytics] et [!DNL Target] sont liés dans le [!DNL Experience Cloud].
* Certains clients utilisent plusieurs identifiants de société [!DNL Analytics] dans la même société [!DNL Experience Cloud]. Avec plusieurs connexions, assurez-vous que la dernière société [!DNL Analytics] connectée à est celle qui est liée au compte [!DNL Target] pour l’intégration.
* Après plusieurs heures de connexion à [!DNL Experience Cloud], la session [!DNL Analytics] peut parfois expirer. Déconnectez-vous puis connectez-vous à nouveau pour réessayer.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-initial-provisioning.md}}
