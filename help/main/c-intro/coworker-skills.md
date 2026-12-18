---
keywords: Adobe Target;Collègue;IA;compétences;expérimentation;Recommendations
title: Compétences des collègues pour Adobe Target
description: Découvrez les compétences des collègues disponibles pour Adobe Target, notamment la découverte d’activités, la création de tests, l’analyse, la composition de l’audience et le dépannage de Recommendations.
feature: Overview
role: User
level: Beginner, Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
source-git-commit: becb999cbae913fa02a5dc3b72e7fc3a8306f049
workflow-type: tm+mt
source-wordcount: '848'
ht-degree: 2%
---

# Compétences des collègues pour Adobe Target {#coworker-skills}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez les compétences de collègue disponibles pour Adobe Target, notamment les compétences pour explorer les activités et les audiences, créer et configurer des tests, analyser les performances, composer des audiences et gérer Recommendations.

>[!ENDSHADEBOX]

Les compétences de collègues aident les utilisateurs d’Adobe Target à utiliser le langage naturel pour explorer leurs programmes de test et de personnalisation, créer et configurer des activités, analyser les résultats et résoudre les problèmes de diffusion. Dans la conversation avec un collègue, décrivez la tâche, puis passez en revue les recommandations, la configuration ou l’analyse renvoyées avant d’entreprendre une action.

[!DNL Adobe Target] Les outils MCP et Coworker sont documentés séparément et fournissent différentes fonctionnalités :

* [MCP Target](/help/main/c-integrating-target-with-mac/mcp/target-mcp-tools-reference.md) documente les outils individuels exposés par le serveur MCP direct, y compris leurs types d&#39;activités pris en charge, leurs paramètres, leurs autorisations et leur portée en lecture ou en écriture.
* [Coworker](https://experienceleague.adobe.com/fr/docs/cx-enterprise-ai/experience-cloud-ai/coworker/chat/use-cases/overview#target-activities-and-audiences) fournit une couche d’orchestration en langage naturel distincte qui peut combiner des fonctionnalités et appliquer des workflows supplémentaires.

Le tableau suivant présente une comparaison de haut niveau des fonctionnalités associées.

| Fonction | MCP Target | Coworker |
|---|---|---|
| Liste des expériences en cours d’exécution, des audiences, des offres ou des éléments récemment modifiés | Oui | Oui |
| Création d’une activité Automated Personalization | Non | Non |
| Création d’une audience cible | Oui | Oui |
| Créez une activité de compositeur d’expérience visuelle Target, une activité de ciblage d’expérience ou un test A/B | Oui | Oui |
| Création d’une activité Target Recommendations | Oui | Oui |
| Création d’une offre HTML ou JSON dans Target | Oui | Oui |
| Recherchez un élément de page décrit en langage clair et prévisualisez une modification avant d’enregistrer | Non | Oui |
| Utilisation d’un fragment de contenu AEM dans une activité Target | Non | Oui |
| Recommandez ce qui fonctionne et ce qui doit être testé ensuite | Aucun conseil ou conseil générique | Oui |

## Plug-in Target {#target-plugin}

Les compétences suivantes sont disponibles sous le plug-in **Target**.

| Compétence | Ce qu&#39;il fait | Exemples d’invites |
|---|---|---|
| **Parcourir Les Entités Cible** | Permet la découverte, le contrôle et le comptage des entités Target en lecture seule, y compris les activités, les audiences, les offres et la configuration associée. | « Répertoriez mes activités actives.« <br>« Combien d’activités sont en cours d’exécution ?« <br>« Affichez-moi les audiences et les offres utilisées par cette activité. » |
| **Verdict De L’Activité Target** | Détermine si une activité est prête à être expédiée, si elle doit attendre davantage de données, si elle doit s’arrêter ou si elle doit être corrigée. Pour cela, vous utilisez des calculs d’importance et des contrôles de configuration. | « Dois-je envoyer ce test ? »<br>« Cette activité est-elle prête à s’arrêter ? »<br>« La configuration d’activité actuelle présente-t-elle des problèmes ? » |
| **Gérer Les Entités Cible** | Crée et configure des activités et des offres, génère des URL d’assurance qualité et crée ou optimise du contenu d’offre. | « Créez un test A/B pour la page d’accueil.« <br>« Créez une offre pour l’expérience des visiteurs récurrents.« <br>« Générez une URL d’assurance qualité pour cette activité. » |
| **Compositeur D’Expérience Visuelle Target** | Crée et modifie les activités du compositeur d’expérience visuelle et leurs audiences de diffusion de pages, avec des aperçus avant et après. | « Créez un test A/B du compositeur d’expérience visuelle pour la page d’accueil. »<br>« Modifiez le titre principal dans mon activité de compositeur d’expérience visuelle.« <br>« Créez une audience de diffusion de page pour cette activité de compositeur d’expérience visuelle. » |
| **Page Cible** | Lit une page web, trouve les éléments que vous décrivez et planifie les modifications avec un aperçu avant et après et votre approbation avant d’enregistrer. | « Que se passe-t-il sur `<URL>` ? »<br>« Recherchez le CTA de la page d’accueil principale. »<br>« Changez le texte CTA principal en Shop Summer. » |
| **Configurer L’Activité Cible** | Les guides terminent la création de l’activité A/B, ciblage d’expérience ou compositeur d’expérience visuelle, y compris les conditions préalables, la planification, l’assurance qualité et l’activation. | « Aidez-moi à créer mon premier test. »<br>« De quoi ai-je besoin avant de créer une activité de ciblage d’expérience ? »<br>« Découvrez-moi comment planifier, contrôler la qualité et activer cette activité. » |
| **Intelligence Target** | Audits Ciblez les programmes sur les risques, les collisions, les erreurs de configuration, les problèmes d’hygiène et les gains rapides. | « Auditer mes activités Target. »<br>« Rechercher des collisions ou des risques de configuration dans mes activités. »<br>« Quels gains rapides peuvent améliorer l’hygiène de mon programme Target ? » |
| **Stratégie Target** | Analyse les données historiques de Target pour identifier les modèles gagnants et recommande des tests futurs. | « Sur quoi dois-je tester en fonction des résultats précédents ? »<br>« Quels modèles apparaissent dans mes tests les plus performants ? »<br>« Recommandez un test de suivi en fonction des résultats de cette activité. » |
| **Calculer La Taille Du Test Cible** | Planifie la taille de l’échantillon A/B/n, la durée et l’effet élévateur détectable pour les mesures de conversion et de chiffre d’affaires, avec la correction de Bonferroni pour plusieurs comparaisons. | « De quelle taille d’échantillon ai-je besoin ? »<br>« Combien de temps dois-je exécuter ce test A/B pour détecter une augmentation de 5 % ? »<br>« Quelle augmentation détectable puis-je mesurer avec ce trafic ? » |
| **Rapport Portfolio Target** | Fournit des cumuls de performances en lecture seule et à l’échelle du programme, ainsi qu’une analyse des tendances et de l’élan des activités. | « Quels sont mes tests les plus performants et les moins performants ? »<br>« Afficher les tendances des performances de mes activités. »<br>« Quelles activités ont gagné ou perdu de l’élan récemment ? » |
| **Composer L’Audience Cible** | Crée ou modifie des audiences natives pour Target à partir de descriptions en langage naturel ou de règles explicites. | « Créez une audience pour les visiteurs mobiles récurrents.« <br>« Modifiez cette audience afin d’inclure les visiteurs provenant d’une recherche organique.« <br>« Créez une audience cible pour les visiteurs qui ont consulté la page de tarification. » |
| **Gérer Les Recommandations Target** | Gère et fonctionne avec les activités et configurations de Target Recommendations. | « Créez une activité Recommendations.« <br>« Affichez-moi mes activités et configurations Recommendations.« <br>« Mettez à jour les paramètres de cette activité Recommendations. » |
| **Diagnostiquer Les Recommandations Target** | Diagnostique les problèmes de diffusion, de configuration, de catalogue et de flux de Recommendations. | « Pourquoi mes recommandations n’apparaissent-elles pas ? »<br>« Diagnostiquez la configuration de flux et de catalogue pour cette activité Recommendations.« <br>« Des problèmes de diffusion ou de configuration affectent-ils mes recommandations ? » |

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-coworker-skills.md}}
