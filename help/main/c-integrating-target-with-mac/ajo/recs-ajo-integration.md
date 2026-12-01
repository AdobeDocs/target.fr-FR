---
keywords: ajo;adobe parcours optimizer;intégration target d’adobe parcours optimizer;recommandations;recommandations target;intégration
description: Intégrer [!DNL Adobe Target Recommendations] à [!DNL Adobe Journey Optimizer].
title: Intégration de Target Recommendations et de Adobe Journey Optimizer
feature: Integrations
role: User
level: Intermediate
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=fr#premium newtab=true" tooltip="Voir ce qui est inclus dans Target Premium."
badgeBeta: label="Beta" type="Informative" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=fr#beta newtab=true?lang=fr" tooltip="Quelles sont les fonctionnalités de Beta dans [!DNL Adobe Target] ?"
hide: true
hidefromtoc: true
exl-id: 81bbbd51-47fc-4e23-a1cb-7c18fea1c159
TQID: https://experienceleague.adobe.com/JA--Ll80bDZwn9WtGqIb-z3YxyJLOvOYPzuhZeKA17w
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '701'
ht-degree: 3%
---
# Intégrer [!DNL Adobe Target Recommendations] et [!DNL Adobe Journey Optimizer] {#recs-ajo-integration}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment [!DNL Adobe Target Recommendations] s&#39;intègre à [!DNL Adobe Journey Optimizer], y compris les exigences et les exemples de cas d&#39;utilisation.

>[!ENDSHADEBOX]

Cette page fournit des cas d’utilisation et des conseils pour l’intégration de [!DNL Adobe Target Recommendations] à [!DNL Adobe Journey Optimizer], afin de fournir des expériences client connectées, contextuelles et personnalisées.

L’intégration permet de générer plus de conversions et montre l’impact des e-mails contenant des recommandations personnalisées.

## Conditions {#requirements}

Les exigences suivantes s’appliquent à l’intégration [!DNL Target Recommendations] et [!DNL Adobe Journey Optimizer].

| Exigence | Détails |
|---|---|
| [!DNL Adobe Target] | [[!DNL Adobe Target Premium]](/help/main/c-intro/intro.md#premium) implémenté à l’aide de [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/fr/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank}. Cette fonctionnalité n’est pas disponible avec une licence [!DNL Target Standard] ou lorsque [!DNL Target] est implémenté avec at.js ou d’autres SDK [!DNL Target]. |
| [!DNL Adobe Journey Optimizer] | [[!DNL Adobe Journey Optimizer]](https://experienceleague.adobe.com/fr/docs/journey-optimizer/using/ajo-home){target=_blank}. |

## Exemples de cas d’utilisation {#sample-use-cases}

Les cas d&#39;utilisation suivants sont quelques-uns des cas d&#39;utilisation possibles pour l&#39;intégration de [!DNL Target Recommendations] à [!DNL Adobe Journey Optimizer].

### E-mail personnalisé après l’abandon du panier

[!DNL Adobe Journey Optimizer] envoie un e-mail personnalisé après l’abandon du panier. Ce cas d’utilisation est basé sur la visite d’un client sur un site web, le placement d’articles dans son panier, puis sa sortie du site sans terminer le processus d’achat.

Après une période spécifiée, peut-être quelques heures ou un jour, une action personnalisée dans [!DNL Journey Optimizer] effectue un appel à [!DNL Target Recommendations] pour déterminer le contenu du panier abandonné à l’aide d’un algorithme de [recommandations basées sur le panier](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md). [!DNL Journey Optimizer] envoie ensuite à ce visiteur un e-mail personnalisé pour lui rappeler que le processus d’achat n’a pas été terminé, ainsi que des images et des liens vers les articles abandonnés.

Par exemple, un visiteur visite le site web d’une entreprise de vêtements et place deux manteaux d’hiver et un sweat dans son panier. Le visiteur est alors distrait et quitte le site web, ou n’est pas sûr des achats et ferme le navigateur ou l’application.

### Courrier électronique en masse après les visites du site pour rappeler aux visiteurs quels éléments ont été consultés

[!DNL Adobe Journey Optimizer] envoie un e-mail en bloc après les visites du site pour rappeler aux visiteurs quels éléments ont été consultés. Ce cas d’utilisation est basé sur la visite des visiteurs et visiteuses sur un site web, l’affichage de divers articles, puis leur sortie du site ou de l’application sans placer d’articles dans le panier.

Après une période spécifiée, une action personnalisée dans [!DNL Journey Optimizer] effectue un appel à [!DNL Target Recommendations] pour déterminer les éléments que chaque visiteur a consultés, à l’aide de [!DNL Adobe Experience Cloud Identifier] (ECID) de chaque visiteur, du profil [!DNL Target] du visiteur et d’un algorithme [basé sur l’utilisateur](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md). [!DNL Adobe Journey Optimizer] envoie ensuite à chaque membre de l’audience qualifiée un e-mail personnalisé avec des images et des liens vers les éléments que le visiteur a consultés, afin que ce dernier revienne et effectue un achat.

Dans ce scénario, l’**[!UICONTROL identifiant visiteur Experience Cloud]** (ECID) et le contenu du profil [!DNL Target] de chaque visiteur sont utilisés pour générer la recommandation en fonction de l’algorithme récemment consulté.

Par exemple, un visiteur visite un site web de vente au détail et consulte plusieurs montres. Le profil [!DNL Target] de ce visiteur est mis à jour avec une liste des montres consultées. En utilisant l’ECID et le profil [!DNL Target] du visiteur, [!DNL Target] envoie la recommandation à [!DNL Journey Optimizer]. [!DNL Journey Optimizer] envoie ensuite un e-mail contenant des images et des liens vers les montres que ce visiteur a consultées, à l’aide de l’algorithme récemment consulté. Un autre visiteur reçoit un e-mail personnalisé contenant des images et des liens vers les éléments qu’il a consultés. Chaque e-mail est personnalisé pour chaque visiteur.

### Envoi d’e-mails en masse aux visiteurs qualifiés après des visites du site pour suggérer des articles populaires

[!DNL Adobe Journey Optimizer] envoie un e-mail en bloc aux visiteurs qualifiés après les visites du site pour suggérer des éléments populaires. Ce cas d’utilisation est basé sur la visite d’un visiteur ou d’une visiteuse sur un site web, mais sans afficher d’éléments particuliers. L’e-mail est envoyé en bloc à tous les visiteurs qui remplissent les critères d’une audience particulière.

Par exemple, un visiteur ne voit aucune montre particulière. Peut-être le visiteur a-t-il simplement cliqué sur le site et consulté des pages de catégories ou des entrées de blog. Par conséquent, le profil [!DNL Target] ne dispose pas d&#39;informations spécifiques sur les éléments récemment consultés. Dans ce cas, [!DNL Target Recommendations] utilise une [recommandation de sauvegarde](/help/main/c-recommendations/c-algorithms/backup-recs.md) afin que [!DNL Journey Optimizer] puisse envoyer un e-mail avec des images et des liens vers des éléments populaires sur le site web, pour que le visiteur revienne et effectue éventuellement un achat.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-ajo-recs-ajo-integration.md}}
