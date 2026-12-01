---
keywords: notes de mise à jour;notes de version préliminaire;améliorations futures;correctifs futurs;fonctionnalités futures;version à venir
description: Consultez une liste des fonctionnalités, améliorations et correctifs inclus dans les versions antérieures d’Adobe Target.
title: Quelles sont les fonctionnalités incluses dans les versions précédentes ?
feature: Release Notes
exl-id: e4d261a1-d3aa-46ea-b1ce-efa76a90dc71
TQID: 'https://experienceleague.adobe.com/cjheajZKokzwCNspfQckh6PHh5ecetdj7vZrrq9IqXw'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
  - id: c5abb976-5170-45d6-bcac-66d15d10a4d4
    internal-label: Release notes
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: c4147b6e-073b-4d3c-9ab1-d60f2f4434ef
    internal-label: Behavioral data
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: e6ff21d3-dec6-4298-8590-7c749fffaf78
    internal-label: Content and assets
  - id: e9001ce2-5245-4a8e-8601-dd958009072f
    internal-label: Web experience
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 32d9f9b0ebb37f558bce5ea327eba5c7388cfd20
workflow-type: tm+mt
source-wordcount: '6542'
ht-degree: 4%
---
# Notes de mise à jour pour les versions antérieures

Notes de mise à jour pour les versions antérieures dʼ[!DNL Adobe Target], comprenant des notes de mise à jour de [!DNL Target Standard/Premium], la plateforme [!DNL Target] et la bibliothèque JavaScript [!DNL Target] (at.js).

Les notes de mise à jour sont répertoriées dans l’ordre décroissant de leur date (mois et année) de publication.

[!BADGE Nouveau]{type=Positive} marque une nouvelle fonctionnalité ou une amélioration. Les numéros de problème, tels que TGT-12345, sont destinés à une utilisation interne à [!DNL Adobe].

>[!NOTE]
>
>Consultez les [Notes de mise à jour Target (actualisées)](/help/main/r-release-notes/release-notes.md) pour plus d’informations sur les versions de Target du mois en cours (plateforme et Target Standard/Premium).

## Notes de mise à jour - 2026

## [!DNL Target Standard/Premium] 26.9.8 (30 Septembre 2026)

### Fonctionnalités

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>Exemple de calculateur de taille</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Le calculateur de taille d’échantillon vous permet de planifier des expériences avant le lancement en estimant le trafic requis, la durée du test, le nombre d’expériences ou l’effet minimal que vous pouvez détecter de manière fiable. Disponible à partir du menu Activités , il utilise vos entrées pour vous aider à déterminer les ressources et le temps d’exécution nécessaires à votre test.</p>
<p>La fonctionnalité de calcul de taille d’échantillon est actuellement disponible en version bêta.</p>
<p>Pour plus d’informations, consultez la <a href="../c-activities/sample-size-calculator.md">documentation détaillée</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>Informations d’IA</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Les informations d’IA fournissent des apprentissages d’expérience générés par l’IA et des opportunités d’optimisation pour les activités de test A/B avec affectation manuelle du trafic. Une fois qu’une expérience atteint une signification statistique, les informations mettent en évidence les attributs de l’expérience gagnante qui ont probablement contribué à ses performances. Les opportunités suggérées comprennent de nouvelles idées d’expérience, des hypothèses et des conseils d’implémentation pour améliorer les taux de conversion.</p>
<p>La fonctionnalité d’informations sur l’IA est actuellement disponible en version bêta.</p>
<p>Pour plus d’informations, consultez la <a href="../c-activities/ai-insights.md">documentation détaillée</a>.</p>
</td>
</tr>
</tbody>
</table>

### Améliorations

| Zone | Changement | Problème |
|---|---|---|
| [!UICONTROL Administration] | **Impossible d&#39;accorder des autorisations d&#39;IA aux utilisateurs**<br> Les utilisateurs disposant d&#39;un accès d&#39;administrateur de produit et d&#39;administrateur système ne pouvaient pas accorder d&#39;autorisations d&#39;IA à d&#39;autres utilisateurs. La tentative d’activation de l’autorisation AI a entraîné une erreur `Unauthorized`, même lorsque l’IA était activée pour l’organisation. | TGT-56261 |

## [!DNL Target Standard/Premium] 26.9.7 (28 Septembre 2026)


| Zone | Changement | Problème |
|---|---|---|
| [!UICONTROL Recommandations] | **Erreur « Entrée utilisateur non valide » dans le compositeur d’expérience visuelle**<br> Lors de la modification d’une activité Recommendations dans le compositeur d’expérience visuelle, une erreur « Entrée utilisateur non valide » s’est produite lors de la tentative d’enregistrement et de fermeture de l’activité. |  |


## [!DNL Target Standard/Premium] 26.9.6 (24 Septembre 2026)

| Zone | Changement | Problème |
|---|---|---|
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **Boucle de redirection sans fin lors de l’accès à une page authentifiée par l’authentification unique via le compositeur d’expérience visuelle**<br> Lorsqu’une URL de page chargée dans le compositeur d’expérience visuelle a été soumise à un flux de redirection SSO/connexion, le compositeur d’expérience visuelle est entré dans une boucle de redirection sans fin et n’a jamais atteint la page prévue. | TGT-56233 |

## [!DNL Target Standard/Premium] 26.9.5 (21 Septembre 2026)

### Fonctionnalité

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>Prémasquage du contenu</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Le pré-masquage du contenu permet de réduire le scintillement de la page en masquant uniquement les sections que la personnalisation Adobe Target est sur le point de modifier, offrant ainsi une expérience plus fluide lors du chargement du contenu. Cette approche évite de masquer la page entière et permet de minimiser l’effort d’implémentation lorsque de nouvelles activités sont lancées.</p>
<p>Publiée précédemment en disponibilité limitée, cette fonctionnalité est désormais disponible dans tous les environnements (disponibilité générale).</p>
<p>Pour plus d’informations, consultez la <a href="../administrating-target/content-pre-hiding.md">documentation détaillée</a>.</p>
</td>
</tr>
</tbody>
</table>

### Améliorations

| Zone | Changement | Problème |
|---|---|---|
| [!UICONTROL Analytics for Target] | **Lien de rapport A4T non généré dans l’interface utilisateur de [!DNL Target]**<br> Pour les activités [!DNL A4T], le lien de rapport n’a pas été généré dans la section **[!UICONTROL Rapports]**, même si les données de rapport sous-jacentes étaient visibles dans l’interface utilisateur de [!DNL Target] et dans l’interface utilisateur de [!DNL Adobe Analytics]. | TGT-56247 |

## [!DNL Target Standard/Premium] 26.9.4 (17 Septembre 2026)

| Zone | Changement | Problème |
|---|---|---|
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | Contrôle **[!UICONTROL Insérer avant] inaccessible pour [!DNL Experience Fragments] sur l’élément de page le plus haut**<br> Dans le compositeur d’expérience visuelle, la sélection de l’élément le plus haut sur une page a fait défiler la page vers le haut, ce qui a provoqué le rendu du contrôle **[!UICONTROL Insérer avant]** au-dessus de la fenêtre d’affichage visible, où il n’a pas pu être sélectionné. | TGT-55829 |

## [!DNL Target Standard/Premium] 26.9.3 (16 Septembre 2026)

| Zone | Changement | Problème |
|---|---|---|
| [!UICONTROL Création de rapports] | **Les valeurs [!UICONTROL Lift] et [!UICONTROL Confiance] sont manquantes dans certains [!DNL A4T Auto-Target] rapports**<br> Pour les activités [!DNL A4T Auto-Target] utilisant l’objectif d’optimisation **[!UICONTROL Maximiser le taux de conversion des visites]**, la mesure de rapport **[!UICONTROL Ma mesure de Principal]** par défaut n’a pas été résolue correctement, laissant **[!UICONTROL Lift]** et **[!UICONTROL Confiance]** vides. | TGT-56137 |
| [!UICONTROL Analytics for Target] | Le champ **[!UICONTROL Source de création de rapports] est désormais en lecture seule pour les activités actives sans accès à [!DNL Analytics]**<br> Auparavant, lorsque le propriétaire d’une activité active n’avait pas accès à [!DNL Adobe Analytics], le champ **[!UICONTROL Source de création de rapports]** et son champ associé restaient modifiables. | TGT-56089 |

## [!DNL Target Standard/Premium] 26.9.2 (8 Septembre 2026)


| Zone | Changement | Problème |
|---|---|---|
| [!UICONTROL Recommandations] | L’interface utilisateur de **[!DNL New]code incorrectement les URL de flux**<br> Lors de la création d’un flux de recommandations à partir d’une URL dans la nouvelle interface de [!DNL Target], l’URL de flux était codée de manière incorrecte, ce qui entraînait l’échec de la création du flux avec une erreur inconnue. | TGT-56084 |
| [!UICONTROL Création de rapports] | **Le rapport Segments automatisés n’affiche pas systématiquement les valeurs d’attribut**<br> Le rapport Segments automatisés affiche de manière incohérente les valeurs d’attribut et les plages pour les activités [!DNL Automated Personalization] et [!DNL Auto-Target]. Certains segments automatisés n’affichaient que le nom de l’attribut au lieu de la valeur ou de la plage associée. | TGT-55855 |

## [!DNL Target Standard/Premium] 26.9.1 (1Er Septembre 2026)

| Zone | Changement | Problème |
|---|---|---|
| [!UICONTROL Audience] | **Échec de l’enregistrement d’une activité avec une audience d’activité seule**<br> Lorsqu’une activité A/B utilise une règle d’audience d’activité seule (étendue localement) et une modification du code personnalisé, la copie et l’enregistrement de la copie échouent avec une erreur « ID d’audience non valides ». | TGT-55785 |

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>[!DNL Adobe Target] Serveur MCP — Outils de recommandations (Beta publique)</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Le serveur MCP [!DNL Adobe Target] expose désormais des outils de recommandations. Vous pouvez ainsi répertorier, inspecter, créer et mettre à jour des critères, des collections, des conceptions, des promotions et des exclusions, et rechercher le catalogue de produits directement depuis votre assistant d’IA.</p>
<p>Cette fonctionnalité nécessite un client compatible avec Recommendations avec <strong>Target Premium</strong> ; elle n’est pas disponible sur les comptes autres que Premium.</p>
<p>Pour plus d'informations, voir <a href="../c-integrating-target-with-mac/mcp/target-mcp-tools-reference.md">Référence des outils de serveur MCP</a>.</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.8.5 (18 Août 2026)

| Zone | Changement | Problème |
|---|---|---|
| Recommandations | **Filtre de valeur nulle pour les exclusions et les collections**<br> Vous pouvez désormais utiliser les opérateurs **Valeur présente** et **Valeur non présente** lors de la définition des règles d’exclusion et des filtres de collection dans [!DNL Recommendations]. | TGT-55790 |
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **Les éléments de mesures de clics ne s’affichent pas dans l’éditeur du compositeur d’expérience visuelle après l’enregistrement de l’activité**<br> Correction d’un problème en raison duquel les mesures de clics précédemment configurées ne s’affichaient pas lorsque vous modifiiez les objectifs et les mesures d’une activité dans le [!UICONTROL Compositeur d’expérience visuelle], même si les mesures continuaient à être suivies correctement dans les rapports d’activité. | TGT-55826 |
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **Message « Aucune modification » intermittente dans le VEC**<br> Correction d’un problème en raison duquel le panneau **[!UICONTROL Modifications]** affichait par intermittence « Aucune modification » pour les modifications existantes dans les activités de ciblage d’expérience actives. | TGT-55842 |

## [!DNL Target Standard/Premium] 26.8.3 (13 Août 2026)

| Zone | Changement | Problème |
|---|---|---|
| Activités, offres et audiences | **Modification activée pour les activités, offres et audiences créées par l’API/le MCP**<br> Les activités, offres et audiences créées via l’API d’administration [!DNL Adobe Target] et le MCP [!DNL Target] peuvent désormais être modifiés dans l’interface utilisateur [!DNL Target]. Une fois qu’une activité créée par l’API est modifiée dans l’interface utilisateur, elle est traitée comme une activité modifiée par l’interface utilisateur. Les actions précédemment restreintes, y compris [!UICONTROL Copier] et [!UICONTROL Supprimer], deviennent disponibles, sous réserve de vos autorisations et du statut de l’activité. | TGT-55116 |

## [!DNL Target Standard/Premium] 26.8.2 (11 Août 2026)

| Zone | Changement | Problème |
|---|---|---|
| Audiences | **Impossible de copier et d’enregistrer une modification de code personnalisé dans une activité à l’aide d’une audience d’activité unique**<br> Correction d’un problème en raison duquel la copie d’une activité qui utilisait une audience d’activité unique ne pouvait pas être enregistrée avec un message d’erreur « ID d’audience non valides » après l’ajout d’une modification de code personnalisé. | TGT-55785 |
| Localisation | **Caractères multi-octet corrompus dans l’URL de l’activité**<br> Correction d’un problème où les caractères multi-octet dans l’URL de l’activité semblaient corrompus dans le [!UICONTROL compositeur d’expérience visuelle] et dans l’onglet **[!UICONTROL Collisions]**. | TGT-55708 |
| Localisation | **Message d’erreur non localisé lors de l’ouverture d’une conception supprimée**<br> Correction d’un problème en raison duquel la ressource **[!UICONTROL Demandée était introuvable]** Le message d’erreur n’était pas localisé lorsque vous tentez d’ouvrir une conception qui a été supprimée par un autre utilisateur. | TGT-50902 |

## [!DNL Target Standard/Premium] 26.8.1 (4 Août 2026)

| Zone | Changement | Problème |
|---|---|---|
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **Icônes tronquées dans le panneau [!UICONTROL Audiences d’expérience]**<br> Correction d’un problème en raison duquel les icônes **[!UICONTROL Ajouter]** et développer/réduire étaient masquées ou tronquées dans le panneau **[!UICONTROL Audiences d’expérience]** lors de la création de l’activité. | TGT-55372 |

## [!DNL Target Standard/Premium] 26.7.5 (30 Juillet 2026)

| Zone | Changement | Problème |
|---|---|---|
| Activités | Les **statistiques bayésiennes pour les [!DNL A/B Test (Manual)] activités**<br>[!DNL A/B Test (Manual)] prennent désormais en charge les statistiques bayésiennes comme alternative au test en t de Welch. Choisissez la méthodologie statistique dans [!UICONTROL Objectifs et paramètres] : le rapport d’une activité bayésienne affiche des mesures de décision basées sur la probabilité, telles que [!UICONTROL Chance de battre le contrôle], et des intervalles crédibles au lieu de l’intervalle de confiance fréquentiste. |  |
| Activités | Création de rapports **[!DNL Customer Journey Analytics]pour les activités [!DNL Auto-Allocate]**<br>[!DNL Auto-Allocate] peut désormais utiliser [!DNL Customer Journey Analytics] comme source de création de rapports, en plus des activités [!DNL Target] et [!DNL Adobe Analytics] (A4T). |  |
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **Impossible de sélectionner ou de modifier les offres HTML dans l’activité**<br> Correction d’un problème en raison duquel l’ajout de certaines offres HTML ou de fragments d’expérience à une activité entraînait le blocage du [!UICONTROL Compositeur d’expérience visuelle], empêchant la sélection ou la modification des offres. | TGT-55732 |

## [!DNL Target Standard/Premium] 26.7.4 (23 Juillet 2026)

| Zone | Changement | Problème |
|---|---|---|
| Création de rapports | **Graphique de taux de conversion non disponible pour une audience mobile spécifique**<br> Correction d’un problème en raison duquel le graphique [!UICONTROL Taux de conversion] ne s’affichait pas pour certaines audiences mobiles. | TGT-55611 |
| Création de rapports | **L’objectif de conversion « a affiché une mbox » ne fonctionnait pas lorsqu’il était sélectionné dans la liste déroulante**<br> Correction d’un problème en raison duquel la sélection d’une mbox dans la liste déroulante de [!UICONTROL Objectifs et paramètres] pour un objectif de conversion « a affiché une mbox » enregistrait incorrectement le nom de la mbox, empêchant l’enregistrement des conversions. | TGT-55588 |
| Audiences | **Problème de mise en page sur la page Bibliothèque d’audiences**<br> Correction d’un problème de mise en page qui se produisait lorsque les filtres étaient activés sur la page [!UICONTROL Bibliothèque d’audiences] alors que la navigation latérale était réduite. | TGT-55502 |
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **La version mobile ne se charge pas correctement**<br> Correction d’un problème en raison duquel le [!UICONTROL compositeur d’expérience visuelle] ne permettait pas d’actualiser la vue mobile, l’empêchant de se charger correctement. | TGT-54408 |
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **Les actions de modification ne fonctionnent pas**<br> Correction d’un problème en raison duquel la modification ou la suppression d’une modification de la vue [!UICONTROL Modifier l’expérience] ne fonctionnait pas. | TGT-55250 |
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **Le mode de navigation ne répond plus après le chargement de l’activité**<br> Correction d’un problème en raison duquel le mode de [!UICONTROL navigation] ne répondait plus pour les expériences contenant une modification, empêchant la navigation et la création ultérieures. | TGT-55306 |
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **Impossible de sélectionner des éléments dans Salesforce LWC (Shadow DOM)**<br> Correction d’un problème en raison duquel le [!UICONTROL compositeur d’expérience visuelle] ne pouvait pas sélectionner les éléments imbriqués dans les composants web Salesforce Lightning à l’aide de Shadow DOM, ce qui entraînait une erreur « sélecteur introuvable ». | TGT-54956 |
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **Des offres en double sont apparues dans le [!UICONTROL compositeur d’expérience visuelle]**<br>Correction d’un problème en raison duquel des modifications et des offres étaient par intermittence dupliquées dans l’interface utilisateur de création d’activités. | TGT-55685 |
| Administration | **L’assistant de génération de contenu a été renommé [!UICONTROL Générer du contenu]**<br>La fonctionnalité de génération de contenu « Assistant IA » a été renommée [!UICONTROL Générer du contenu] sur [!DNL Target] surfaces d’interface utilisateur. | TGT-55689 |
| Recommandations | **Les recommandations basées sur la popularité à l’aide des attributs de profil**<br>[!DNL Target] prennent désormais en charge le regroupement dynamique des recommandations de popularité, les plus consultés et les meilleurs vendeurs, en fonction des attributs de profil du visiteur tels que le pays, la langue préférée ou le niveau d’adhésion. (TAPER-7614) |  |
| Recommandations | **Incohérence de la collection de recommandations entre [!UICONTROL les collections] et la configuration de l’activité**<br> Correction d’un problème où une collection de [!UICONTROL Recommendations] renvoyait des entités supplémentaires non qualifiantes lors de l’affichage de la configuration de l’activité par rapport à la vue [!UICONTROL Recommendations] > [!UICONTROL les collections]. | TGT-55554 |

## [!DNL Target Standard/Premium] 26.7.2 (16 Juillet 2026)

| Zone | Changement | Problème |
|---|---|---|
| Activités | **Informations d’objectif incorrectes sur la page [!UICONTROL Aperçu de l’activité]**<br> Correction d’un problème en raison duquel la page [!UICONTROL Aperçu de l’activité] pour les activités [!DNL Automated Personalization] affichait des objectifs supplémentaires au lieu de l’objectif d’optimisation. | TGT-55553 |
| Activités | **Écran ne répondant pas lors de la navigation dans les pages en mode [!UICONTROL Parcourir]**<br> Correction d’un problème en raison duquel l’écran ne répondait plus lors de la navigation entre les pages en mode [!UICONTROL Parcourir]. | TGT-55565 |
| Page d’accueil | **Modification de l’interface utilisateur pour [!UICONTROL Meilleures performances] et [!UICONTROL Enregistrements]**<br>Mise à jour de l’interface utilisateur pour les meilleures performances et enregistrement de l’expérience. | TGT-54975 |
| Audiences | **Chaînes non localisées dans la boîte de dialogue [!UICONTROL Créer un script de profil]**<br> Correction d’un problème en raison duquel les chaînes de la boîte de dialogue [!UICONTROL Créer un script de profil] n’étaient pas localisées. | TGT-51527 |

## [!DNL Target Standard/Premium] 26.7.1 (9 Juillet 2026)

| Zone | Changement | Problème |
|---|---|---|
| Activités | **Affichage de la source incohérent sur les [!UICONTROL activités], [!UICONTROL audiences] et [!UICONTROL offres] pages**<br> Correction d’un problème en raison duquel la source s’affichait de manière incohérente sur les [!UICONTROL activités], [!UICONTROL audiences] et [!UICONTROL offres] pages. | TGT-55247 |
| Activités | **Modification de la source d’activité lors de la modification via l’interface utilisateur**<br> Correction d’un problème en raison duquel la modification d’une activité via l’interface utilisateur modifiait la source d’activité d’origine. | TGT-55248 |
| Audiences | **Espace de travail par défaut incorrect lors de la modification d’une audience**<br> Correction d’un problème où l’espace de travail par défaut était incorrect après la modification d’une audience. | TGT-55510 |
| Création de rapports | **Échec du téléchargement d’un fichier CSV pour les rapports de mai**<br> Correction d’un problème en raison duquel le téléchargement d’un rapport CSV pour le mois de mai échouait. | TGT-55524 |

## [!DNL Target Standard/Premium] 26.6.8 (24 Juin 2026)

| Zone | Changement | Problème |
|---|---|---|
| Activités | **Le filtre Source pour l’API et le MCP a créé des ressources**<br> Correction d’un problème en raison duquel le filtrage par [!UICONTROL l’API Adobe Target] ou [!UICONTROL le MCP Adobe Target] ne fonctionnait pas sur les pages de liste des activités, audiences et offres. | TGT-55236 |
| Activités | **Valeurs de filtre source d’activité**<br> Correction d’un problème en raison duquel le filtre source [!UICONTROL API Adobe Target] ou [!UICONTROL MCP Adobe Target] n’affichait pas les nouvelles audiences créées par l’API. | TGT-55237 |
| Localisation | **Chaînes non localisées dans la fenêtre modale [!UICONTROL Créer une offre JSON]**<br> Correction d’un problème en raison duquel les chaînes de la fenêtre modale [!UICONTROL Créer une offre JSON], y compris [!UICONTROL Name] et [!UICONTROL Workspace], n’étaient pas localisées lors de la création de l’activité. | TGT-50084 |
| Localisation | **Message toast non localisé dans une activité [!UICONTROL Recommendations]**<br> Correction d’un problème en raison duquel un message toast non localisé s’affichait lors de l’ajout de recommandations dans une activité [!UICONTROL Recommendations] basée sur des formulaires. | TGT-50463 |
| Localisation | **Chaîne non localisée dans les boîtes de dialogue [!UICONTROL Collections] et [!UICONTROL Exclusions]**<br> Correction d’un problème en raison duquel la chaîne « Payload de l’élément » n’était pas localisée dans les boîtes de dialogue [!UICONTROL Collections] et [!UICONTROL Exclusions] dans les [!UICONTROL Recommandations]. | TGT-51542 |
| Localisation | **Chaîne « Approver » non localisée dans l’onglet [!UICONTROL Audiences]**<br> Correction d’un problème en raison duquel la chaîne « Approver » n’était pas localisée dans la colonne [!UICONTROL Workspace] de la page [!UICONTROL Bibliothèque d’audiences]. | TGT-51751 |

## [!DNL Target Standard/Premium] 26.6.5 (17 Juin 2026)

| Zone | Changement | Problème |
|---|---|---|
| Activités | **Erreur lorsqu’une activité utilise des audiences supprimées à la source**<br> Correction d’un problème en raison duquel une erreur s’affichait indiquant qu’une activité utilise une ou plusieurs audiences supprimées à la source. | TGT-55272 |
| [!UICONTROL Analytics for Target] (A4T) | **Rapports A4T non visibles**<br> Correction d’un problème en raison duquel les rapports [!UICONTROL Analytics for Target] (A4T) ne s’affichaient pas. | TGT-55432 |

## [!DNL Target Standard/Premium] 26.6.4 (16 Juin 2026)

| Zone | Changement | Problème |
|---|---|---|
| Activités | **[!UICONTROL Enregistrer et fermer] dans l’interface utilisateur [!DNL Target] mise à jour**<br> L’option **[!UICONTROL Enregistrer et fermer]** a été restaurée dans l’interface utilisateur [!DNL Target] mise à jour. | TGT-55152 |
| Activités | **Les URL d’assurance qualité dans l’interface utilisateur [!DNL Target] mise à jour**<br> Correction d’un problème en raison duquel les URL d’assurance qualité ne fonctionnaient pas correctement dans l’interface utilisateur [!DNL Target] mise à jour. ([TGT-55110](https://jira.corp.adobe.com/browse/TGT-55110)) |  |
| Localisation | **Format de pourcentage non localisé dans les rapports graphiques d’aperçu d’activité**<br> Correction d’un problème en raison duquel le format de pourcentage n’était pas localisé dans le graphique dans la **[!UICONTROL vue graphique]** sur l’onglet **[!UICONTROL Rapports]** de la page **[!UICONTROL Aperçu d’activité]**. | TGT-50100 |
| Localisation | **Caractères japonais dans l’URL de l’activité**<br> Correction d’un problème en raison duquel les caractères japonais dans l’URL de l’activité semblaient corrompus sur la page **[!UICONTROL Aperçu de l’activité]** et dans la liste des activités après l’enregistrement d’une activité. | TGT-53459 |
| Localisation | **Horodatage non localisé dans le nom d’activité par défaut**<br> Correction d’un problème où l’horodatage n’était pas localisé dans le titre de l’activité lorsque vous conserviez le nom d’activité par défaut lors de la création de l’activité. | TGT-53273 |
| [!UICONTROL Recommandations] | **Caractères multi-octet dans l’URL après la création des flux**<br> Correction d’un problème où les caractères multi-octet semblaient corrompus dans l’URL après la création des flux. | TGT-54793 |

<!--
* **Blank page or CORS errors with Enhanced Experience Composer.** Fixed an issue where the [!UICONTROL Visual Experience Composer] could fail to load when Enhanced Experience Composer (EEC) was enabled. (TGT-54576)

|Area|Change|Issue|
|---|---|---|
|[!UICONTROL Visual Experience Composer] (VEC)|**Click tracking for Experience B**<br>Fixed an issue where click tracking was not saved for **[!UICONTROL Experience B]** in the [!UICONTROL Visual Experience Composer].|TGT-54843|
-->

## [!DNL Target Standard/Premium] 26.6.3 (11 Juin 2026)

| Zone | Changement | Problème |
|---|---|---|
| Localisation | **Premier jour de la semaine non localisé dans les modaux du calendrier d’audience lors de la création de l’activité**<br> Correction d’un problème en raison duquel le premier jour de la semaine n’était pas localisé dans le calendrier dans les modaux **[!UICONTROL Créer]**, **[!UICONTROL Modifier]** et **[!UICONTROL Dupliquer l’audience]** lors de la création de l’activité. | TGT-50510 |
| Localisation | **Format de pourcentage non localisé dans les rapports de présentation d’activité**<br> Correction d’un problème en raison duquel le format de pourcentage n’était pas localisé dans un tableau de l’onglet **[!UICONTROL Rapports]** de la page **[!UICONTROL Présentation d’activité]**. | TGT-50094 |
| Localisation | **Format de nombre non localisé dans la boîte de dialogue [!UICONTROL Créer un critère]**<br> Correction d’un problème où le format de nombre n’était pas localisé dans la boîte de dialogue **[!UICONTROL Créer un critère]** dans **[!UICONTROL Recommandations]**. | TGT-52250 |

## [!DNL Target Standard/Premium] 26.6.1 (4 Juin 2026)

| Zone | Changement | Problème |
|---|---|---|
| Activités | **URL d’activité incomplète sur [!UICONTROL Présentation de l’activité]**<br>Correction d’un problème en raison duquel [!UICONTROL la Présentation de l’activité] n’affichait pas l’URL complète d’une activité. | TGT-54029 |
| Activités | **Format de date non localisé dans les rapports d’activité**<br> Correction d’un problème en raison duquel le format de date n’était pas localisé sur l’onglet **[!UICONTROL Rapports]** lorsque vous avez choisi une option **X derniers jours** dans la liste déroulante **[!UICONTROL Plage de dates prédéfinie]**. | TGT-51637 |
| Activités | **Impossible d’enregistrer une activité basée sur un formulaire avec certains caractères GB18030 dans [!UICONTROL Emplacement]**<br>Correction d’un problème en raison duquel vous ne pouviez pas enregistrer une activité basée sur un formulaire lorsque le champ&#x200B;**[!UICONTROL &#x200B; Emplacement &#x200B;]**&#x200B;contenait des caractères GB18030 spécifiques. | TGT-46980 |
| [!UICONTROL Audiences] | **Calendrier non localisé dans le flux Créer une audience pour le chinois simplifié et traditionnel**<br> Correction d’un problème où le calendrier dans les champs **[!UICONTROL Début]** et **[!UICONTROL Fin]** des attributs **[!UICONTROL Période]** n’était pas localisé dans les paramètres régionaux Chinois simplifié (CHS) et Chinois traditionnel (CHT) pendant le flux Créer une audience. | TGT-50619 |
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **Infobulles non localisées dans le créateur d’activités mis à jour**<br> Correction de problèmes de localisation en raison desquels les infobulles d’informations **[!UICONTROL Affinements]** et **[!UICONTROL Contenu]** n’étaient pas localisées dans le créateur d’activités [!UICONTROL Compositeur d’expérience visuelle] mis à jour. | TGT-53721 |
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **Délocalisé [!UICONTROL Tous les visiteurs] dans [!UICONTROL Audiences d’expérience]**<br>Correction d’un problème en raison duquel la chaîne&#x200B;**[!UICONTROL &#x200B; Tous les visiteurs &#x200B;]**&#x200B;dans&#x200B;**[!UICONTROL &#x200B; Audiences d’expérience &#x200B;]**&#x200B;dans le rail de gauche n’était pas localisée dans le [!UICONTROL Compositeur d’expérience visuelle]. | TGT-50086 |
| [!UICONTROL Rapports] | **Format de date non localisé dans la fenêtre [!UICONTROL Créer un paramètre prédéfini]**<br> Correction d’un problème en raison duquel le format de date dans le champ **[!UICONTROL Période]** de la fenêtre **[!UICONTROL Créer un paramètre prédéfini]** n’était pas localisé. | TGT-49239 |
| Localisation | **GB18030 l’affichage des caractères dans plusieurs zones**<br> Correction de problèmes en raison desquels certains caractères de zone d’utilisation privée s’affichaient incorrectement sous forme de lettres dans l’interface utilisateur **[!UICONTROL Audience]**, **[!UICONTROL Administration]** > **[!UICONTROL Propriétés]**, la configuration des fenêtres d’affichage mobiles et les notifications toast. | TGT-49622, TGT-49623, TGT-49624 ET TGT-49625 |

## [!DNL Target Standard/Premium] 26.5.2 (14 Mai 2026)

| Zone | Changement | Problème |
|---|---|---|
| Administration | **Validation Regex pour les URL autorisées**<br> Correction d’un problème en raison duquel des expressions régulières non valides pouvaient être saisies dans le champ **[!UICONTROL URL autorisées]** sans validation appropriée. | TGT-55095 |
| Audiences | **Boutons dans la boîte de dialogue [!UICONTROL Modifier l’audience]**<br> Correction d’un problème en raison duquel les boutons de la boîte de dialogue **[!UICONTROL Modifier l’audience]** ne s’affichaient plus correctement. | TGT-54638 |

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>[!DNL Adobe Target] Serveur MCP (Public Beta)</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>[!DNL Adobe Target] fournit désormais un serveur MCP (Model Context Protocol) qui surfacie les opérations d’expérimentation, de personnalisation et de création de rapports directement dans toute application compatible MCP. Grâce à cette intégration, les personnes spécialisées dans le marketing et la technologie peuvent inspecter les tests A/B, analyser les rapports de performances et explorer les audiences et les offres, le tout à l’aide d’invites en langage naturel au lieu de parcourir plusieurs écrans d’interface utilisateur ou d’écrire des requêtes concernant l’API REST [!DNL Adobe Target]. Cette fonctionnalité est actuellement disponible dans <strong>Claude Web</strong>, <strong>Claude Desktop</strong>, <strong>Claude Code</strong>, <strong>Cursor</strong> et <strong>ChatGPT</strong>.</p>
<p>Cette fonctionnalité est disponible pour tous les clients dans Public Beta.</p>
<p>Pour plus d’informations, voir [[!DNL Adobe Target] serveur MCP](../c-integrating-target-with-mac/mcp/target-mcp.md).</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.5.3 (21 Mai 2026)

| Zone | Changement | Problème |
|---|---|---|
| [!UICONTROL Nouveautés de la page] | **Nouvelle [!UICONTROL Page des nouveautés]**<br> Ajout d&#39;une nouvelle page des nouveautés **[!UICONTROL Nouveautés]** dans l&#39;interface utilisateur de [!DNL Adobe Target] pour vous aider à découvrir les dernières fonctionnalités, améliorations et mises à jour sans quitter le produit. | TGT-55137 |
| Activités | **Mauvaise expérience sélectionnée lors de la modification du ciblage dans les [!UICONTROL activités Automated Personalization]**<br> Correction d’un problème en raison duquel une mauvaise expérience pouvait être sélectionnée lors de la modification de l’étape **[!UICONTROL Ciblage]** dans une activité [!UICONTROL Automated Personalization] (AP). | TGT-55176 |
| Activités | **Date antérieure de fermeture d&#39;une activité planifiée**<br> Correction d&#39;un problème qui empêchait de sélectionner une date antérieure pour fermer une activité planifiée. | TGT-55163 |

<!--
* **Blank page or CORS errors with Enhanced Experience Composer.** Fixed an issue where the [!UICONTROL Visual Experience Composer] could fail to load when Enhanced Experience Composer (EEC) was enabled. (TGT-54576)

|Area|Change|Issue|
|---|---|---|
|[!UICONTROL Visual Experience Composer] (VEC)|**Click tracking for Experience B**<br>Fixed an issue where click tracking was not saved for **[!UICONTROL Experience B]** in the [!UICONTROL Visual Experience Composer].|TGT-54843|
-->

## [!DNL Target Standard/Premium] 26.5.1 (7 Mai 2026)

| Zone | Changement | Problème |
|---|---|---|
| Activités | **[!UICONTROL Vue Graphique] désynchronisée du tableau et téléchargée**<br> Correction d’un problème en raison duquel les rapports d’activité pouvaient afficher des mesures manquantes ou nulles dans la **[!UICONTROL Vue Graphique]** pour certaines périodes, même si la **[!UICONTROL Vue Tableau]** et le rapport téléchargé affichaient toujours les valeurs correctes. | TGT-54998 |
| [!UICONTROL Audiences] | **La liste d’utilisation de l’audience n’était pas entièrement rendue**<br> Correction d’un problème en raison duquel la section **[!UICONTROL Utilisation]** dans les détails de l’audience ne pouvait afficher qu’un sous-ensemble d’activités mappées même si des activités supplémentaires étaient associées à cette audience. | TGT-55094 |
| [!UICONTROL Administration] | **Confirmation plus claire de l’obscurcissement de l’adresse IP du dernier octet**<br> Lorsque vous modifiez **[!UICONTROL Obscurcir les adresses IP des visiteurs]** en **[!UICONTROL Dernier octet]** dans **[!UICONTROL Administration]** > **[!UICONTROL Implémentation]**, la boîte de dialogue de confirmation explique désormais que [!DNL Target] masque le dernier octet de l’adresse IP du visiteur. | TGT-44821 |
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **Page vierge ou incomplète avec le compositeur d’expérience avancé (EEC)**<br> Correction d’un problème en raison duquel le [!UICONTROL compositeur d’expérience visuelle] ne pouvait pas charger le site dans l’éditeur lorsque le **[!UICONTROL compositeur d’expérience amélioré]** était activé. | TGT-54576 |

## [!DNL Target Standard/Premium] 26.4.4 (28 Avril 2026)

| Zone | Changement | Problème |
|---|---|---|
| Activités | **Erreur avec le filtre d’audience dans les rapports**<br> Correction d’un problème en raison duquel la modification du filtre d’audience dans **[!UICONTROL Objectifs et paramètres]** provoquait une erreur dans la section Création de rapports de l’interface utilisateur [!DNL Target]. | TGT-55006 |
| Activités | **Trier les activités par priorité**<br> Ajout du tri par priorité dans la liste des activités à l’aide de l’en-tête de colonne **[!UICONTROL Priorité]**, avec un ordre croissant et décroissant cohérent avec les autres colonnes triables. | TGT-54948 |
| Activités | **Les propriétés d’activité supplémentaires ne sont pas conservées après l’enregistrement**<br> Correction d’un problème en raison duquel certaines sélections de **[!UICONTROL Propriétés]** ne persistaient pas après l’enregistrement et la réouverture d’une activité. | TGT-53889 |
| Localisation | **Libellés japonais pour les [!UICONTROL opérateurs de règle de diffusion de pages]**<br> Correction de chaînes illisibles ou corrompues pour les libellés d’opérateur de règle de diffusion de pages dans l’interface utilisateur japonaise. | TGT-53097 |
| API | **Prise en charge de l’API de création de rapports [!DNL GraphQL] pour `segmentId`**<br>Ajout de `segmentId` à l’API de création de rapports [!DNL GraphQL]. | TGT-55021 |
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **Modifications affichées sur la mauvaise expérience dans l’éditeur**<br> Correction d’un problème en raison duquel une suppression ou une autre modification pouvait apparaître sur la mauvaise expérience après le passage d’une expérience à l’autre dans le [!UICONTROL Compositeur d’expérience visuelle]. | TGT-54955 |
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **Modifications supprimées lors de la suppression de l’insertion HTML**<br> Correction d’un problème en raison duquel la suppression du bloc **[!UICONTROL HTML]** supplémentaire ajouté avec **[!UICONTROL Insérer avant]** ou **[!UICONTROL Insérer après]** supprimait également une modification liée qui n’avait pas de sélecteur CSS. | TGT-54530 |

## [!DNL Target Standard/Premium] 26.4.3 (9 Avril 2026)

| Zone | Changement | Problème |
|---|---|---|
| Activités | **Emplacement manquant dans certaines activités**<br> Correction d’un problème en raison duquel **[!UICONTROL Emplacement]** manquait dans certaines activités. | TGT-54951 |
| Activités | **Ordre des colonnes des mesures de rapports**<br> L’interface [!DNL Target] mise à jour permet de réorganiser les mesures de rapports sans effacer la sélection complète et sans ajouter à nouveau des mesures dans l’ordre. Auparavant, les utilisateurs devaient désélectionner toutes les mesures et les sélectionner à nouveau dans l’ordre souhaité, ce qui prenait du temps lorsque de nombreuses mesures étaient activées et lors de l’ajustement du positionnement des colonnes pour limiter le défilement horizontal. | TGT-53044 |

<!--
|Area|Change|Issue|
|---|---|---|
|[!UICONTROL Visual Experience Composer] (VEC)|**Click tracking for Experience B**<br>Fixed an issue where click tracking was not saved for **[!UICONTROL Experience B]** in the [!UICONTROL Visual Experience Composer].|TGT-54843|
-->

## [!DNL Target Standard/Premium] 26.4.2 (7 Avril 2026)

| Zone | Changement | Problème |
|---|---|---|
| Activités | **Le code personnalisé conservé lors de l’application à des vues supplémentaires**<br> Correction d’un problème en raison duquel le code personnalisé appliqué à une **[!UICONTROL vue]** pouvait être supprimé lors de l’ajout ou de l’enregistrement de code personnalisé pour une autre **[!UICONTROL vue]** dans la même **[!UICONTROL activité]**. | TGT-53933 |

## [!DNL Target Standard/Premium] 26.4.1 (2 Avril 2026)

| Zone | Changement | Problème |
|---|---|---|
| Activités | **Attributs d’audience visibles dans la vue Activités**<br> Correction d’un problème où les détails des règles d’audience affichés à partir d’une **[!UICONTROL Activité]** n’affichaient pas certains attributs qui s’affichaient lors de l’ouverture de la même audience à partir de la section **[!UICONTROL Audiences]**. | TGT-54742 |
| Activités | **Exporter au format CSV sur la page de liste des activités**<br> Ajout d’une action **[!UICONTROL Exporter au format CSV]** afin que vous puissiez exporter des listes d’activités à partir de l’interface utilisateur, y compris lorsque des filtres sont appliqués, sans vous fier uniquement aux API pour les exportations de routine. | TGT-51466 |
| Activités | **Modifications de l’expérience marquées lorsque les sélecteurs sont introuvables**<br> Les modifications de l’expérience exécutent désormais une vérification d’existence du sélecteur ; lorsqu’un sélecteur est introuvable sur la page, la modification est marquée comme non valide. | TGT-54815 |
| Activités | **[!UICONTROL Activités de personnalisation automatisée]**<br> Correction de problèmes de chargement des activités et de l’interface qui empêchaient les utilisateurs de créer, de modifier ou de gérer de manière fiable des activités de personnalisation automatisée, ce qui bloquait la configuration des campagnes et retardait les cas d’utilisation de la personnalisation. | TGT-54421 |
| Audiences | **Nom et description de l’audience visibles lors de la création d’audiences à partir d’une activité**<br> Correction d’un problème où les champs **[!UICONTROL Nom]** et **[!UICONTROL Description]** de l’audience ne se démarquaient pas clairement lors de la création ou de la modification d’une audience à partir du flux d’activité, par rapport à la création de l’audience directement sous **[!UICONTROL Audiences]**. | TGT-54837 |
| Statistiques | **[!UICONTROL Activités en direct] sur Insights**<br> Correction d’un problème en raison duquel la mesure **[!UICONTROL Activités en direct]** sur le tableau de bord Insights pouvait signaler un total plus élevé que le nombre d’activités qui apparaissaient comme en direct dans **[!UICONTROL Toutes les activités]**. | TGT-54788 |
| Recommandations | **Listes d’ID longues dans [!UICONTROL Exclusions globales]**<br>Correction d’un problème en raison duquel le collage ou la saisie d’une longue liste d’ID dans&#x200B;**[!UICONTROL &#x200B; Exclusions globales &#x200B;]**&#x200B;pouvait être tronqué dans l’interface mise à jour par rapport à l’ancienne, ce qui entraînait une liste d’exclusions incomplète. | TGT-54422 |
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **Indicateur d’état du compositeur d’expérience avancé (EEC) dans le [!UICONTROL Compositeur d’expérience visuelle]**<br>L’indicateur EEC indique si le compositeur d’expérience amélioré est activé. Sa présentation a été révisée afin qu’elle ne ressemble plus à un bouton bascule interactif, car elle sert uniquement d’affichage d’état non interactif. | TGT-54828 |
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **Rail de gauche réductible dans le [!UICONTROL compositeur d’expérience visuelle]**<br>Le rail de gauche peut désormais être réduit lorsqu’une activité est ouverte pour modification. Cela améliore l’accès aux&#x200B;**[!UICONTROL &#x200B; composants &#x200B;]**&#x200B;et&#x200B;**[!UICONTROL &#x200B; propriétés &#x200B;]**&#x200B;pour les activités qui incluent plusieurs audiences et pages, y compris sur des affichages plus petits. | TGT-54269 |

## [!DNL Target Standard/Premium] 26.3.7 (26 Mars 2026)

| Zone | Changement | Problème |
|---|---|---|
| Audiences | **Précision des libellés de la source d’audience dans l’interface Audiences**<br> Correction d’un problème où les audiences provenant de la destination Adobe Target v2 dans Adobe Experience Platform pouvaient apparaître avec **Adobe Experience Cloud** comme source au lieu de **Adobe Experience Platform**. Cette mise à jour améliore la cohérence source-libellé lors du filtrage et de la révision des audiences. | TGT-54802 |

## [!DNL Target Standard/Premium] 26.3.6 (23 Mars 2026)

| Zone | Changement | Problème |
|---|---|---|
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **Écran gris intermittent après l’authentification dans la nouvelle interface utilisateur du compositeur d’expérience visuelle**<br> Correction d’un problème en raison duquel les utilisateurs pouvaient voir par intermittence un écran gris après s’être connectés au nouveau compositeur d’expérience visuelle, ce qui empêchait toute modification ultérieure. Cette mise à jour améliore la fiabilité du chargement après authentification. | TGT-54626 |

## [!DNL Target Standard/Premium] 26.3.4 (19 Mars 2026)

| Zone | Changement | Problème |
|---|---|---|
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **Sélection du mode Conception/Navigation visible dans l’éditeur web du compositeur d’expérience visuelle**<br> Ce correctif résout un problème en raison duquel le basculement entre les modes Conception, Parcourir et Aperçu fonctionnait correctement, mais le mode actif n’était pas clairement indiqué dans l’interface. Le mode sélectionné est maintenant mis en surbrillance de façon visible afin que vous puissiez voir dans quel mode vous vous trouvez. | TGT-54790 |
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **Les URL de réseau privé dans le compositeur d’expérience visuelle (Chrome)**<br> Chrome peuvent bloquer des pages sur un réseau privé à moins que l’accès au réseau local ne soit autorisé. Le **[!UICONTROL compositeur d’expérience visuelle]** demande désormais cette autorisation dans le cadre utilisé par Experience Cloud. Chrome peut donc afficher une invite d’autorisation au lieu d’échouer silencieusement. Une fois l’accès autorisé, les URL internes peuvent se charger dans le VEC lorsque votre environnement le prend en charge. | TGT-54346 |

## [!DNL Target Standard/Premium] 26.3.2 (10 Mars 2026)

| Zone | Changement | Problème |
|---|---|---|
| Activités | **Les modifications apportées aux offres directes dans l’expérience ne sont pas enregistrées**<br> Ce correctif résout un problème où les modifications apportées aux offres directes dans une expérience d’activité n’étaient pas enregistrées. Auparavant, lorsque les utilisateurs ouvraient une offre directe, apportaient des modifications et les enregistraient, les modifications semblaient reflétées initialement, mais étaient perdues lors de la réouverture de l’offre. Le correctif garantit que les modifications apportées aux offres directes sont correctement enregistrées et conservées lorsque l’offre est rouverte. | TGT-54653 |
| Mise en œuvre | **Ajout du bouton (bascule) Gestion du scintillement dans l’écran Implémentation**<br> Un nouveau bouton (bascule) a été ajouté à l’écran [!UICONTROL Implémentation] pour contrôler l’activation du paramètre Gestion du scintillement. Ce bouton permet aux administrateurs de configurer la gestion du scintillement directement à partir de l’écran Implémentation . | TGT-52247 |
| Aperçu | **Afficher le nom complet de l’audience et de l’expérience dans la page de Présentation**<br> Cette amélioration met à jour la page de [!UICONTROL Présentation] pour afficher le nom complet des audiences et des expériences. Auparavant, les noms longs étaient tronqués et pas entièrement visibles, ce qui obligeait les utilisateurs à triple-cliquer pour sélectionner tout le texte pour afficher le nom complet. La mise à jour garantit que les noms complets de l’audience et de l’expérience sont visibles, ce qui facilite l’identification et la révision des configurations d’activité. | TGT-53323 |
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **Les modifications du compositeur d’expérience visuelle ne sont pas reflétées sur les sites utilisant Shadow DOM (composants web Salesforce Lightning)**<br> Ce correctif résout un problème en raison duquel les modifications apportées dans Adobe Target (comme les changements de couleur CTA) n’étaient pas enregistrées ou reflétées sur le site actif pour les sites basés sur Salesforce utilisant les composants web Lightning (LWC). Le CMS n’acceptait pas les mises à jour des activités Target et ce problème survenait de manière cohérente dans les tests A/B et les autres types d’activités. | TGT-54059 |

### [!DNL Target Standard/Premium] 26.3.1 (3 Mars 2026)

| Zone | Changement | Problème |
|---|---|---|
| Activités | **Code personnalisé perdu lors de l’application à des vues supplémentaires**<br> Ce correctif résout un problème où le code personnalisé appliqué à une vue était perdu lors de l’ajout et de l’application de code personnalisé à une vue supplémentaire. Auparavant, lorsque les utilisateurs appliquaient du code personnalisé à plusieurs vues dans une activité, le code personnalisé précédemment appliqué disparaissait. Le correctif garantit que le code personnalisé est correctement conservé dans toutes les vues lors de l’application de modifications à des vues supplémentaires. | TGT-54230 |
| Critères | **La règle du paramètre de profil &#39;Entre&#39; n’enregistre pas dans les critères**<br> Ce correctif résout un problème où les règles de critères utilisant l’opérateur **Entre** pour les paramètres de profil n’étaient pas enregistrées correctement. Auparavant, lorsque les utilisateurs configuraient une règle avec l’opérateur **Entre** et saisissaient des valeurs de plage, les critères semblaient s’enregistrer correctement, mais la règle disparaissait lors de la réouverture ou de la modification des critères. Le correctif garantit que les règles **Entre** sont correctement enregistrées et persistent lorsque les critères sont rouverts. | TGT-54498 |
| Statistiques | **Modifier la position de la page des Insights après toutes les activités**<br> La position de la page des **Insights** a été mise à jour pour apparaître après la page **Toutes les activités** dans la navigation. La page Toutes les activités est désormais la page par défaut de l’application cible. | TGT-54672 |
| Navigation | **Rendre le volet de navigation de gauche réductible**<br> Le volet de navigation de gauche est désormais réductible et extensible pour tous les onglets. Lorsque réduit, les icônes s’affichent avec des info-bulles. Lorsqu’ils sont développés, les icônes et le texte s’affichent. Cette amélioration offre aux utilisateurs et utilisatrices plus d’espace d’écran lorsque cela est nécessaire, tout en conservant un accès rapide aux options de navigation. | TGT-54608 |
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **Le type d’éditeur d’expérience par défaut est « visuel » lorsque le serveur principal renvoie la valeur null**<br> Ce correctif résout un problème où la valeur `experienceEditorType` était renvoyée comme null dans certains scénarios, ce qui provoquait un comportement inattendu dans l’interface utilisateur, entraînant une initialisation incorrecte du type d’éditeur. | TGT-54690 |

### [!DNL Target Standard/Premium] 26.2.2 (16 Février 2026)

| Zone | Changement | Problème |
|---|---|---|
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **Impossible d’ajouter des images aux activités - Erreur inconnue**<br> Ce correctif résout un problème où les utilisateurs et utilisatrices rencontraient une « erreur inconnue » lors de la tentative d’ajout ou de remplacement d’images dans les activités. Le problème était lié aux échecs de synchronisation et d’authentification des URL Scene7. Le correctif garantit que les images peuvent être ajoutées et remplacées correctement dans le compositeur d’expérience visuelle. | TGT-54137 |

### [!DNL Target Standard/Premium] 26.2.1 (8 Février 2026)

| Zone | Changement | Problème |
|---|---|---|
| Propriétés | **Le jeton de propriété n’est pas automatiquement rajouté après la suppression**<br> Ce correctif résout un problème où les jetons de propriété que les utilisateurs avaient désélectionnés étaient automatiquement rajoutés lors de la modification d’une activité. Auparavant, lorsque les utilisateurs supprimaient une propriété détectée automatiquement et naviguaient entre les étapes, le système réintroduisait la propriété supprimée sans alerte ni invite, ce qui entraînait l’activation des activités sur des propriétés inattendues. La mise à jour garantit qu’une fois supprimé, un jeton de propriété reste supprimé lors de toutes les modifications et navigation suivantes. | TGT-54040 |

### [!DNL Target Standard/Premium] 26.1.2 (30 Janvier 2026)

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>Tableau de bord Adobe Target Insights</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Adobe Target comprend désormais un nouveau tableau de bord d’informations qui fournit une vue d’ensemble de la manière dont votre organisation utilise Target pour l’expérimentation et la personnalisation. Le tableau de bord affiche les mesures clés telles que les activités actives, les activités actives et modifiées, les activités terminées, les activités publiées et les activités de test A/B. Utilisez le sélecteur de période pour explorer les tendances sur différentes périodes, y compris une vue récapitulative pour 2025. Ce tableau de bord reste disponible en tant que moyen continu de suivre l’adoption et l’activité au fil du temps.</p>
<p>Voir <a href="/help/main/c-activities/insights-dashboard.md">Tableau De Bord Adobe Target Insights</a></p>
</td>
</tr>
</tbody>
</table>

| Zone | Changement | Problème |
|---|---|---|
| Administration | **Fonctionnalité de gestion des URL Placées sur la liste autorisée**<br> Une nouvelle fonctionnalité de gestion des URL « » a été ajoutée à la section [!UICONTROL Administration] pour gérer les modèles d’URL d’offres distantes autorisés. Cette fonctionnalité permet d’afficher les URL placées sur la liste autorisée dans un tableau, de rechercher et de filtrer des URL, d’ajouter de nouvelles URL par le biais d’une boîte de dialogue modale et de supprimer des URL avec confirmation. Cette fonctionnalité permet aux clients de contrôler les URL qui peuvent être utilisées pour les offres à distance, ce qui améliore la sécurité et la conformité. | TGT-54486 |
| Statistiques | **Prise en charge du filtrage par createdAt et modifiedAt dans GraphQL**<br> La prise en charge du filtrage des activités par les champs de date `createdAt` et `modifiedAt` a été ajoutée à l’API GraphQL. Cette amélioration permet un filtrage précis dans l’interface utilisateur de Target, réduit le traitement des données côté client et élimine la nécessité de plusieurs appels API pour récupérer les données d’activité filtrées. | TGT-54499 |


### [!DNL Target Standard/Premium] 26.1.1 (lundi 18 janvier 2026)

| Zone | Changement | Problème |
|---|---|---|
| Activités | **Impossible de copier l’activité - entrée utilisateur non valide**<br> Le problème en raison duquel les utilisateurs voient une erreur « entrée utilisateur non valide » inutile lors de la copie d’une activité a été corrigé. Auparavant, lorsqu’une activité était dupliquée, les affectations de propriétés spécifiques à l’espace de travail n’étaient pas conservées, ce qui entraînait le rejet par le serveur principal de la demande d’enregistrement, car l’activité ABctivity requiert au moins une propriété appartenant à un espace de travail autre que la propriété par défaut. Cette incohérence a déclenché une erreur générique dans l’interface utilisateur, laissant les utilisateurs sans assistance. Le correctif garantit que les affectations d’espace de travail sont correctement conservées pendant les opérations de copie, ce qui permet aux utilisateurs d’enregistrer l’activité copiée sans modification et d’éviter les erreurs de validation trompeuses. | TGT-54282 |
| Activités | **Activer la colonne de l’espace de travail pour l’offre de l’éditeur web**<br> Cette mise à jour résout la confusion des clients causée par les offres du [!UICONTROL Workspace par défaut] apparaissant dans d’autres espaces de travail de l’éditeur web. Bien que ce comportement fonctionne comme prévu, les offres [!UICONTROL Workspace par défaut] sont intentionnellement visibles dans tous les espaces de travail, les clients ont signalé que l’interface utilisateur n’a pas indiqué clairement l’origine de l’espace de travail, en particulier lors de la création d’activités dans un espace de travail autre que celui par défaut, tel que « Approbateurs ». Pour plus de clarté, la colonne [!UICONTROL Workspace] a maintenant été activée dans la liste des offres de l’éditeur web, ce qui permet aux utilisateurs et aux utilisatrices de distinguer facilement à quel espace de travail chaque offre appartient et d’éviter toute mauvaise interprétation des offres supplémentaires affichées. | TGT-54138 |
| Activités | **Liens avec target=« _blank » ouverts dans un nouvel onglet**<br> Ce correctif résout un problème où les sites web créés contenant des liens avec ~target=« _blank »~ s’ouvraient dans un nouvel onglet du navigateur lorsque l’utilisateur cliquait sur le mode [!UICONTROL Parcourir], ce qui interrompait l’expérience d’aperçu dans l’éditeur. Ce comportement s’est produit, car les attributs de lien natifs de la page créée n’étaient pas interceptés par le JavaScript injecté par l’extension, contrairement à l’interface utilisateur héritée où les éléments d’ancrage étaient transformés et leurs cibles remplacées pour conserver la navigation dans l’éditeur. La mise à jour garantit que les liens utilisant ~target=« _blank »~ sont désormais correctement gérés dans l’éditeur web afin qu’ils n’ouvrent plus d’onglets externes lors de la création. | TGT-54134 |
| Activités | **Avertissement de désélection de propriété**<br> Cette mise à jour introduit un avertissement visuel pour informer clairement les utilisateurs lorsqu’ils désélectionnent une propriété détectée automatiquement dans l’éditeur d’activité. Auparavant, la suppression d’une propriété détectée automatiquement n’indiquait pas que la propriété serait supprimée définitivement, ce qui pouvait entraîner une perte accidentelle de la configuration de ciblage. Le correctif ajoute une icône d’avertissement, cohérente avec le comportement dans l’interface utilisateur héritée, pour informer les utilisateurs que la désélection de la propriété la supprime de l’activité. | TGT-54121 |
| Activités | La liste déroulante **[!UICONTROL Espaces de travail] est limitée à 20 dans la section [!UICONTROL Utilisateurs]**<br> Ce correctif résout un problème en raison duquel la liste déroulante [!UICONTROL Espaces de travail] de la section [!UICONTROL Administration] > [!UICONTROL Utilisateurs] n’affichait que 20 espaces de travail, même lorsqu’un utilisateur avait accès à de nombreux autres espaces de travail. L’appel GraphQL sous-jacent pour `licenseGroups` était également limité à 20 résultats, ce qui entraînait l’affichage d’une liste incomplète dans l’interface utilisateur malgré l’accès de l’utilisateur à davantage d’espaces de travail dans l’organisation. La mise à jour supprime cette limite stricte. L’ensemble complet des espaces de travail disponibles est donc maintenant renvoyé et affiché correctement. | TGT-53820 |
| Activités | **Correction d’un problème où la boîte de dialogue modale des offres n’affichait pas la colonne de l’espace de travail**<br> Correction d’un problème où la boîte de dialogue modale des offres n’affichait pas la colonne de l’espace de travail dans l’interface utilisateur mise à jour. Cela a semé la confusion chez les clients, car les offres provenant du [!UICONTROL Workspace par défaut] sont apparues avec les offres de l’espace de travail sélectionné sans aucune indication de leur origine. La colonne Workspace est désormais activée afin que les clients puissent identifier clairement à quel espace de travail chaque offre appartient. | TGT-52320 |
| Propriétés | **La modification de l’activité ne doit pas ajouter de propriété détectée automatiquement si elle a déjà été supprimée**<br> Ce correctif résout un problème en raison duquel la modification d’une activité réintroduirait automatiquement une propriété détectée automatiquement que l’utilisateur a précédemment supprimée. Lors de la réouverture d’une activité pour modification, le système a restauré incorrectement la propriété supprimée, ce qui a entraîné un comportement incohérent et une confusion dans la [!UICONTROL Liste de propriétés]. La mise à jour garantit qu’une fois qu’une propriété détectée automatiquement est supprimée, elle reste supprimée lors de toutes les modifications ultérieures et ne réapparaît pas, sauf si l’utilisateur la rajoute explicitement. | TGT-54182 |
| Propriétés | **N’ajoutez pas de propriétés détectées automatiquement si elles ont déjà été supprimées.**<br> Ce correctif garantit qu’une fois qu’un utilisateur supprime manuellement une propriété détectée automatiquement d’une activité, le système ne la réintroduit plus lors de la navigation ultérieure dans l’éditeur d’activités. Auparavant, si l’utilisateur désélectionnait une propriété détectée automatiquement, passait à l’étape [!UICONTROL Ciblage], puis revenait à [!UICONTROL Expériences], l’éditeur renseignait à nouveau la propriété supprimée en fonction de la liste détectée automatiquement stockée dans la tranche d’état de l’éditeur d’activités. La logique mise à jour compare désormais les propriétés détectées automatiquement aux propriétés actuelles dans la tranche ~ActivityState~ et empêche de rajouter toute propriété détectée automatiquement que l’utilisateur a déjà supprimée. Cela se traduit par un comportement cohérent entre les étapes et respecte l’intention de l’utilisateur. | TGT-54181 |
| Propriétés | **Ajoutez du texte détecté automatiquement dans la liste des propriétés**<br> Cette amélioration met à jour la [!UICONTROL liste des propriétés] afin d’étiqueter clairement toute propriété automatiquement détectée par le système. Lorsqu’une propriété détectée automatiquement est également présente dans la [!UICONTROL liste des propriétés] visible par l’utilisateur, elle affiche désormais le texte « (Détectée automatiquement) » en regard de son nom, à l’aide de la valeur stockée dans l’état ~ActivityEditorSlice~. Cela reflète le comportement de l’interface utilisateur héritée et permet aux utilisateurs de faire facilement la distinction entre les propriétés sélectionnées manuellement et les propriétés identifiées automatiquement. | TGT-54120 |
| Propriétés | **Ajouter des [!UICONTROL propriétés] détectées automatiquement à l’état**<br> Cette mise à jour garantit que l’état ~ActivityEditorSlice.ExperienceEditor~ conserve de manière cohérente une liste à jour de tous les identifiants de propriété détectés automatiquement transmis de l’éditeur web vers l’onglet Activité [!UICONTROL Expériences]. Chaque fois que l’utilisateur accède à l’onglet [!UICONTROL Expériences], l’état est actualisé avec les nouvelles propriétés détectées, tout en empêchant les doublons, ce qui garantit un suivi précis et un comportement fiable en aval. | TGT-54119 |
| Recommandations | La liste déroulante **[!UICONTROL Environnement] n’affiche que 100 résultats**<br> Ce correctif corrige une limitation en raison de laquelle les clients disposant de plus de 100 environnements ne pouvaient afficher que les 100 premières entrées de la liste déroulante [!UICONTROL Environnement] dans [!UICONTROL Recommandations]. La requête GraphQL sous-jacente (~getEnvironmentsV2~) a été paginée avec une taille de page codée en dur de 100, ce qui fait que l’interface utilisateur n’affiche qu’une liste partielle même si d’autres pages étaient disponibles. Pour les clients qui disposent de plus de 100 environnements, ce problème entraînait des options manquantes et une expérience de sélection incomplète. La mise à jour augmente la limite afin que tous les environnements soient renvoyés et affichés, assurant ainsi une visibilité complète quel que soit le nombre d’environnements. | TGT-53903 |
| Rapports | **Correction d’un problème en raison duquel la flèche [!UICONTROL Rapports] n’indiquait pas clairement les colonnes extensibles**<br> Correction d’un problème en raison duquel le tableau de reporting n’indiquait pas clairement que les colonnes supplémentaires pouvaient être développées dans l’interface utilisateur mise à jour. Une info-bulle disparaissant a été ajoutée à la flèche [!UICONTROL Rapports] près des en-têtes de colonne pour aider les clients à comprendre que d’autres colonnes sont disponibles. | TGT-53479 |
| Vues | **Impossible de supprimer les modifications appliquées aux vues**<br> Ce correctif résout un problème où les utilisateurs ne pouvaient pas supprimer les modifications dans une activité à moins que la modification n&#39;ait d&#39;abord été réappliquée à des vues supplémentaires. Lors de la modification d’une activité (par exemple, l’ID d’activité 302467), les tentatives de suppression des modifications n’ont eu aucun effet, empêchant les utilisateurs et utilisatrices de supprimer les modifications indésirables. Cependant, une fois qu’une modification a été réappliquée à l’aide de « Appliquer à d’autres vues » et affectée à un événement `Page Load`, la suppression a soudainement fonctionné comme prévu. | TGT-54088 |
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **[!UICONTROL Le nom du fragment d’expérience] a été tronqué dans la nouvelle interface utilisateur du compositeur d’expérience visuelle**<br> | TGT-54312 |
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **Impossible d’utiliser les [!UICONTROL paramètres avancés] pour la mesure [!UICONTROL Chiffre d’affaires]**<br> Ce correctif résout un problème où les utilisateurs rencontraient une erreur 403 « Accès refusé » lors de la configuration des [!UICONTROL paramètres avancés] pour la mesure [!UICONTROL Chiffre d’affaires] dans les [!UICONTROL objectifs et paramètres]. Le problème s’est produit lors de l’ajout d’une condition de dépendance liée à l’objectif principal ; le serveur principal nécessitait incorrectement le privilège d’éditeur même pour les utilisateurs qui disposaient déjà des autorisations suffisantes pour créer et modifier des activités. Par conséquent, l’enregistrement de l’activité a échoué malgré une configuration valide. La mise à jour corrige la vérification des autorisations afin que les utilisateurs disposant d’un accès approprié puissent ajouter avec succès des dépendances de mesures de chiffre d’affaires sans déclencher d’erreur de ressource interdite. | TGT-54092 |
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **Correction d’un problème en raison duquel le bouton Ajouter ne s’appliquait pas aux images sélectionnées**<br> Correction d’un problème qui empêchait les clients d’ajouter certaines images lors de la sélection ou de la mise à jour d’une image dans le processus de création d’activités. Lorsque les clients recherchaient des ressources spécifiques, par exemple des images renvoyées lors de la recherche d’« ipp », le fait de cliquer sur le bouton [!UICONTROL Ajouter] n’appliquait pas l’image sélectionnée et aucune modification n’était créée. La sélection d’autres images, telles que `Homepage-banner-1-moz.jpg`, a continué à fonctionner comme prévu. Cette mise à jour garantit que toutes les images valides peuvent être appliquées de manière cohérente dans l’interface utilisateur mise à jour. | TGT-53610 |
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **Correction d’un problème en raison duquel la suppression d’une condition d’URL réinitialisait la configuration de la mesure d’objectif**<br> Correction d’un problème en raison duquel la suppression d’une condition d’URL unique dans la mesure d’objectif [!UICONTROL 3&rbrace; entraînait la réinitialisation de l’ensemble de la configuration dans l’interface utilisateur mise à jour. &#x200B;]Lorsque les clients et clientes tentent de supprimer une condition d’URL enregistrée sous [!UICONTROL Conversion] > [!UICONTROL A affiché une page], le type d’objectif passe inopinément à [!UICONTROL A affiché une mbox] et tous les paramètres précédemment configurés sont supprimés. Cette mise à jour garantit que seule la condition d’URL sélectionnée est supprimée et que tous les paramètres d’objectif restants restent intacts. | TGT-53271 |
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **Correction d’un problème en raison duquel la recherche ne parcourait pas les sous-dossiers**<br> Correction d’un problème en raison duquel la recherche d’offres ne renvoyait pas de résultats de sous-dossiers dans l’interface utilisateur mise à jour. Les clients ne pouvaient trouver une offre que s’ils accédaient manuellement au dossier dans lequel elle était stockée, ce qui rendait le comportement de recherche incompatible avec les fonctionnalités de l’API. La recherche prend désormais en charge la recherche récursive à travers les dossiers afin que les clients puissent localiser les offres sans avoir à ouvrir chaque dossier individuellement. | TGT-51954 |
