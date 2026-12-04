---
keywords: scintillement,prémasquage,prémasquage,personnalisation,implémentation,antiscintillement,VEC,compositeur d’expérience visuelle
description: Découvrez comment le prémasquage du contenu réduit le scintillement en masquant uniquement les régions que la personnalisation Adobe Target active modifiera, à l’aide d’un paramètre au niveau du compte, d’une bibliothèque de pages allégée et de contrôles par activité.
title: Prémasquage du contenu pour les expériences personnalisées
feature: Administration & Configuration
role: Admin
level: Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '640'
ht-degree: 0%
---
# Prémasquage du contenu pour les expériences personnalisées {#content-pre-hiding}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment le pré-masquage du contenu réduit le scintillement et comment l’activer pour un compte et pour des activités individuelles.

>[!ENDSHADEBOX]

Lorsqu’un visiteur charge une page, le contenu par défaut peut apparaître brièvement, puis être remplacé par du contenu personnalisé provenant de [!DNL Adobe Target]. Ce commutateur visible est souvent appelé **scintillement** et il s’agit d’un problème d’expérience courant pour les programmes de personnalisation.

Le pré-masquage du contenu gère le scintillement en masquant uniquement les parties de la page que les activités personnalisent pendant le chargement de la page, afin que les clients et clientes voient moins de scintillement et moins de temps vide à l’écran.

## Fonctionnement du pré-masquage du contenu

Le pré-masquage du contenu fonctionne à partir de la valeur par défaut du compte via l’implémentation de la page et les choix par activité :

1. Le pré-masquage du contenu est activé pour que le compte définisse la valeur par défaut globale. Cette option est désactivée par défaut. Pour plus d&#39;informations, voir [Activer le pré-masquage du contenu pour le compte](#content-pre-hiding-enable-account).
1. La bibliothèque de pré-masquage du contenu est ajoutée à `<head>` de toutes les pages sur lesquelles s’exécutent les activités de personnalisation.
1. [!DNL Target] crée un ensemble de règles à partir des activités **[!UICONTROL compositeur d’expérience visuelle]** et **[!UICONTROL compositeur d’expérience amélioré]** en direct. L’ensemble de règles répertorie les sélecteurs et les régions que la diffusion peut modifier. Les activités, le code personnalisé et les expériences de redirection du compositeur basé sur les formulaires **&#x200B;**&#x200B;ne sont pas pris en charge.
1. La bibliothèque récupère cet ensemble de règles à partir du réseau CDN Adobe et prémasque les éléments correspondants uniquement pendant que le contenu personnalisé est toujours en cours de chargement.
1. Dans **[!UICONTROL Objectifs et paramètres]**, le **[!UICONTROL pré-masquage du contenu]** peut être désactivé pour des activités individuelles, mais uniquement s’il est activé au niveau du compte. Pour plus d&#39;informations, voir [Activer le pré-masquage du contenu pour une activité](#content-pre-hiding-activity).

## Activer le pré-masquage du contenu pour le compte {#content-pre-hiding-enable-account}

>[!IMPORTANT]
>
>Seul un **administrateur** peut activer le pré-masquage du contenu pour l’instance.

Le pré-masquage du contenu est désactivé pour l’instance tant qu’il n’est pas activé. Utilisez **[!UICONTROL Administration]** > **[!UICONTROL Implémentation]** pour activer la fonctionnalité, définir les valeurs par défaut et accéder au téléchargement pour l’équipe d’implémentation.

1. Dans [!DNL Target], cliquez sur **[!UICONTROL Administration]** > **[!UICONTROL Implémentation]**.
1. Dans le menu Pré-masquage du contenu **[!UICONTROL 1&rbrace;, activez l’option Pré-masquage du contenu .]**

   ![](assets/content-pre-hiding-1.png)

1. Si nécessaire, mettez à jour le **[!UICONTROL délai d’expiration du masquage préalable]** en secondes.
1. Cliquez sur **[!UICONTROL Enregistrer]** pour appliquer les paramètres de gestion du scintillement à l’instance.
1. Cliquez sur **[!UICONTROL Télécharger]**, puis ajoutez le fichier à la page `<head>` afin qu’il se charge avant [!DNL at.js] ou le [!DNL Web SDK]. Pour obtenir des instructions d’implémentation complètes, consultez [SDK de pré-masquage du contenu](https://experienceleague.adobe.com/fr/docs/target-dev/developer/client-side/prehide-sdk).

   ![](assets/content-pre-hiding-2.png)

L’instance utilise désormais les paramètres de masquage préalable du contenu enregistré et de délai d’expiration par défaut pour les activités qui souscrivent.

## Activation du pré-masquage du contenu pour une activité {#content-pre-hiding-activity}

Lorsque le pré-masquage est activé pour l’instance, chaque activité peut s’inscrire ou se désinscrire dans **[!UICONTROL Objectifs et paramètres]**. Les activités pour lesquelles le pré-masquage est activé sont incluses dans le comportement ciblé lorsqu’elles sont en ligne. [!DNL Target] crée ensuite un ensemble de règles allégé à partir des activités actives créées dans le **[!UICONTROL compositeur d’expérience visuelle]** (VEC), décrivant les sélecteurs et les zones que la diffusion peut modifier.

Lors de la création ou de la modification d’une activité :

1. Ouvrez l’activité pour activer l’option de pré-masquage.
1. Cliquez sur la liste déroulante **[!UICONTROL Modifier l’activité]** et sélectionnez **[!UICONTROL Modifier les objectifs et paramètres]**.

   ![](assets/content-pre-hiding-3.png)

1. Dans le menu **[!UICONTROL Prémasquage du contenu]**, activez l’option **[!UICONTROL Activer le prémasquage de contenu]** pour activer ou désactiver le prémasquage de l’activité.

   ![](assets/content-pre-hiding-4.png)

1. Cliquez sur **[!UICONTROL Enregistrer et fermer]**.

Une fois l’activité enregistrée et au fur et à mesure que les activités sont activées ou désactivées, l’ensemble de règles est mis à jour afin que le pré-masquage reste aligné sur ce qui est réellement diffusé, sans modifications du code de page pour chaque lancement. Du côté des visiteurs, la bibliothèque récupère l’ensemble de règles du réseau CDN Adobe à chaque chargement de page et prémasque les éléments correspondants uniquement lorsque cela est nécessaire jusqu’à ce que le contenu personnalisé soit prêt.

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-content-pre-hiding.md}}
