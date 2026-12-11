---
keywords: notes de mise à jour;nouvelles fonctionnalités;versions;mises à jour;mise à jour;version;amélioration;améliorations;correctifs;correctifs de bugs;mises à jour;mises à jour actuelles
description: Découvrez les nouvelles fonctionnalités, améliorations et correctifs de la version actuelle dʼ[!DNL Adobe Target], notamment les SDK, les API et les bibliothèques JavaScript.
landing-page-description: Découvrez les nouvelles fonctionnalités, améliorations et correctifs de la version actuelle d’[!DNL Adobe Target].
short-description: Découvrez les nouvelles fonctionnalités, améliorations et correctifs de la version actuelle d’[!DNL Target].
title: Que contient la version actuelle ?
feature: Release Notes
exl-id: 3ffead4f-113c-4153-b0b1-fc2aff710063
TQID: 'https://experienceleague.adobe.com/-Unx6cVsw3wch2LJgPtvBYPe-10rdpiJ4v9F7tMSP08'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: c5abb976-5170-45d6-bcac-66d15d10a4d4
    internal-label: Release notes
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 7e6fdc08939caf6dfa19d5d414bfa555ac56749c
workflow-type: tm+mt
source-wordcount: '1165'
ht-degree: 14%
---
# Notes de mise à jour [!DNL Target] (actuelles)

Découvrez les dernières fonctionnalités, améliorations et correctifs de [!DNL Adobe Target]. Ces notes de mise à jour couvrent également les mises à jour des API [!DNL Target], des SDK, de [!DNL Adobe Experience Platform Web SDK], d’at.js et d’autres composants de plateforme, le cas échéant.

Les numéros de problème, tels que TGT-12345, sont destinés à une utilisation interne à [!DNL Adobe].

## [!DNL Target Standard/Premium] 26.12.2 (11 Décembre 2026)

<table>
<thead>
<tr>
<th><strong>Priorités d’action ajoutées au menu Activités</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>La nouvelle page <strong>Priorités exploitables</strong> centralise les situations de votre compte [!DNL Target] qui nécessitent une décision ou une action, ce qui supprime la nécessité de passer en revue chaque activité individuellement. [!DNL Target] analyse quotidiennement les données de votre compte et affiche chaque situation détectée sous la forme d'une carte qui le décrit et vous recommande l'étape suivante.</p>
<ul>
<li>L’onglet <strong>Nécessite une attention</strong> identifie les tests en direct qui sont prêts pour une décision, qui ont tendance à donner un résultat probant ou qui ne produiront probablement pas de résultat concluant.</li>
<li>L’onglet <strong>Tester les candidats</strong> identifie les emplacements à trafic élevé qu’aucune activité n’utilise et les fonctionnalités de personnalisation que votre compte n’utilise pas encore.</li>
<li>L’onglet <strong>Nettoyage</strong> répertorie les audiences enregistrées qui ne sont plus modifiées ni utilisées, afin que vous puissiez les réutiliser ou les supprimer.</li>
<li>À partir des cartes, vous pouvez diagnostiquer un test, concevoir un test ou examiner les audiences inutilisées avec [!DNL Coworker].</li>
</ul>
<p>Pour accéder à cette page, sélectionnez <strong>Activités</strong> &gt; <strong>Priorités d’action</strong>.</p>
<p>Pour plus d'informations, consultez la page <a href="../c-activities/actionable-priorities.md">Priorités d'action</a>.</p>
<p>Référence de l’événement : TGT-56868</p>
</td>
</tr>
</tbody>
</table>

<!--
<table>
<thead>
<tr>
<th><strong>Recommendations added to the Experiment Status Banner</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>The Experiment Status Banner on the <strong>AI Insights</strong> tab of eligible manual A/B activities now shows the status of the activity, recommendations, and warnings to help you decide what to do next. It replaces the previous conclusiveness and estimated time banner.</p>
<ul>
<li>The status shows the statistical significance, the leading experience, and the estimated time to significance.</li>
<li>Recommendations suggest, for example, deploying the winning experience or stopping an activity that is unlikely to reach significance.</li>
<li>Warnings flag issues such as missing views or outcomes, slowed traffic, or high negative lift.</li>
</ul>
<p>The advice is informational only. [!DNL Target] does not stop an activity or deploy an experience automatically.</p>
<p>Issue reference: TOP-6063</p>
</td>
</tr>
</tbody>
</table>
-->

<table>
<thead>
<tr>
<th><strong>Test des messages d’erreur de connexion et de chargement ajoutés aux flux de Recommendations</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<!-- Image placeholder: add a screenshot of the Test Connection button and the feed details panel here -->
<p>[!DNL Target] fournit désormais des commentaires plus détaillés sur les chargements de flux [!DNL Recommendations]. Lorsqu’un chargement échoue ou n’est que partiellement importé, l’interface utilisateur [!DNL Target] indique la cause du problème et l’étape suivante recommandée, qui vous aide à résoudre les problèmes de flux avant qu’ils n’affectent vos recommandations.</p>
<ul>
<li>Un bouton <strong>Tester la connexion</strong> vérifie que [!DNL Target] peut atteindre le flux avant son enregistrement.</li>
<li>Les détails du flux indiquent la dernière tentative de chargement, les éléments ayant échoué d’une importation partielle avec la raison de chaque échec et l’historique de chargement du flux.</li>
<li>Si votre organisation a accès à [!DNL Coworker], <strong>Demander de l'aide à un collègue</strong> vous aide à corriger l'erreur.</li>
</ul>
<p>Pour plus d'informations, voir <a href="../c-recommendations/c-products/feed-statuses.md#upload-errors">Découvrez pourquoi un flux a échoué</a>.</p>
<p>Référence du problème : TAPER-8762</p>
</td>
</tr>
</tbody>
</table>

| Zone | Changement | Problème |
|---|---|---|
| [!UICONTROL Rapports] | **Chevauchement des segments dans le panneau latéral des rapports de segments automatisés**<br> Correction d’un problème en raison duquel les détails du segment dans le panneau latéral du rapport de segments automatisés se chevauchaient, ce qui les rendait illisibles. | TGT-56780 |

## [!DNL Target Standard/Premium] 26.12.1 (3 Décembre 2026)

<table>
<thead>
<tr>
<th><strong>Menu Collègue ajouté aux bibliothèques Audiences et Offres</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Si votre organisation a accès à [!DNL Coworker], chaque audience de la bibliothèque <strong>Audiences</strong> et chaque offre de code de la bibliothèque <strong>Offres</strong> comporte désormais un menu <strong>Demander à votre collègue</strong>. Choisissez une question à ouvrir [!DNL Coworker] avec une invite sur l'audience ou l'offre sélectionnée, ou choisissez le dernier élément pour démarrer une conversation avec l'audience ou l'offre comme contexte.</p>
<ul>
<li>Pour les audiences créées dans [!DNL Target], le menu vous permet d’expliquer les règles d’une audience, de créer une copie améliorée, de trouver les audiences en double ou qui se chevauchent et de vérifier où une audience est utilisée. Pour plus d'informations, consultez la section <a href="../c-target/c-audiences/audiences.md#coworker">Utiliser un collègue de la liste des audiences</a>.</li>
<li>Pour les offres de code, le menu vous permet de vérifier si une offre contient des erreurs, d’écrire des variantes de test A/B, de personnaliser une offre pour vos audiences, de copier une offre dans un autre espace de travail et de vérifier où une offre est utilisée. Pour plus d'informations, consultez la section <a href="../c-experiences/c-manage-content/assets-working.md#coworker">Utiliser un collègue de la bibliothèque des offres de code</a>.</li>
</ul>
<img src="../r-release-notes/assets/offer-coworker.gif">
<p>Référence de l’événement : TGT-56798</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.11.1 (12 Novembre 2026)

<table>
<thead>
<tr>
<th><strong>Points d’entrée du collègue ajoutés à la liste des Activités</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<!-- Image placeholder: add a screenshot or GIF of the Coworker entry points in the Activities list here, for example <p><img src="assets/do-not-localize/coworker-entry-points.gif"></p> -->
<p>Si votre organisation a accès à [!DNL Coworker], la liste <strong>Activités</strong> comprend désormais un bouton <strong>Vérifier mes tests en direct</strong> et un menu <strong>Demander à un collègue</strong> pour chaque activité. Utilisez-les pour permettre à [!DNL Coworker] de passer en revue vos activités actives ou de répondre aux questions sur une activité spécifique.</p>
<p>Pour plus d'informations, consultez la liste des <a href="../c-activities/activities.md#coworker">activités</a>.</p>
<p>Référence de l’événement : TGT-56536</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.10.2 (15 Octobre 2026)

<table>
<thead>
<tr>
<th><strong>Ajout de la prise en charge de Safari dans Adobe Target</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<!-- Image placeholder: add a screenshot or GIF of the Safari overlay in the VEC here, for example <p><img src="assets/do-not-localize/safari-support.gif"></p> -->
<p>[!DNL Target] est désormais pris en charge dans le navigateur [!DNL Safari]. Notez que le compositeur d’expérience visuelle et [!DNL Enhanced Experience Composer] ne sont pas pris en charge dans [!DNL Safari]. Par conséquent, un recouvrement apparaît désormais dans [!DNL VEC] pour informer les utilisateurs qu’ils doivent passer à [!DNL Chrome] pour utiliser l’éditeur.</p>
<p>Pour plus d’informations, consultez la section <a href="../c-experiences/c-visual-experience-composer/visual-experience-composer.md#browser-requirements">configuration requise pour le navigateur</a>.</p>
<p>Référence de l’événement : TGT-55853</p>
</td>
</tr>
</tbody>
</table>

| Zone | Changement | Problème |
|---|---|---|
| [!UICONTROL Activités] | **Paramètres d’objectif incorrects affichés dans l’aperçu de l’activité**<br> Correction d’un problème en raison duquel les paramètres d’objectif affichés sur la page d’aperçu **[!UICONTROL 3&rbrace; d’une activité étaient incorrects.]** Par exemple, `https://` a été ajouté à l’URL de la page et la condition **[!UICONTROL L’URL contient]** n’a pas été affichée, même si la configuration de l’objectif réel était correcte. | TGT-56326 |
| [!UICONTROL Recommandations] | **Recommandations de sauvegarde affichées après la mise à jour d’une promotion dans une activité active**<br> Correction d’un problème en raison duquel la modification d’une promotion dans une activité active [!DNL Recommendations] entraînait la création par [!DNL Target] de nouvelles promotions et unités de recommandation même si leur définition n’avait pas changé. | TGT-56369 |
| [!UICONTROL Rapports] | **Paramètres prédéfinis de création de rapports supprimés après deux semaines**<br> Correction d’un problème en raison duquel les paramètres prédéfinis de création de rapports enregistrés par les utilisateurs pour une activité étaient automatiquement supprimés après environ deux semaines. | TGT-56374 |

## [!DNL Target Standard/Premium] 26.10.1 (13 Octobre 2026)

| Zone | Changement | Problème |
|---|---|---|
| [!UICONTROL Analytics for Target] | **Échec des rapports A4T avec une erreur « Un problème s’est produit »**<br> Correction d’un problème en raison duquel les activités [!DNL A4T] utilisant une suite de rapports nouvellement ajoutée affichaient une erreur « Un problème s’est produit » dans le rapport [!DNL Target] au lieu des résultats. Cliquer sur **[!UICONTROL Afficher dans Analytics]** affichait également un message « Suite de rapports incompatible » avec des informations de classification [!DNL Analytics for Target] manquantes. | TGT-56389 |
| [!UICONTROL Compositeur d’expérience visuelle] (VEC) | **HTML brute affichée au lieu du nom de l’offre pour [!DNL Experience Fragments] diffusée par le biais d’une mbox**<br> Correction d’un problème en raison duquel le panneau **[!UICONTROL Modifications]** affichait l’HTML/le code brut au lieu du nom de l’offre lorsqu’une [!DNL Experience Fragment] était diffusée par le biais d’une mbox. | TGT-56241 |

## Mises à jour sensibles à l’heure que vous devez connaître {#time-sensitive}

>[!IMPORTANT]
>
>Pour les mises à jour urgentes liées à [!DNL Adobe Target] et à votre implémentation, [!DNL Adobe] fournit des notes de mise à jour et une documentation détaillées via [!UICONTROL Experience League]. Passez en revue les principaux points forts suivants, qui sont pertinents pour votre implémentation.

### Obsolescence du bouton (bascule) de la version de l’interface utilisateur [!DNL Target]

Pour plus d’informations, voir [[!DNL Target] FAQ sur la mise à jour de l’interface utilisateur](/help/main/c-intro/updated-ui-faq.md).

## Ressources supplémentaires

| Ressource | Détails |
|---|---|
| [Notes de mise à jour : SDK web Experience Platform Adobe Target](https://experienceleague.adobe.com/docs/experience-platform/edge/release-notes.html?lang=fr) | Informations détaillées sur les modifications apportées à chaque version du SDK web Platform. |
| [Informations détaillées sur les versions du fichier at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=fr){target=_blank} | Informations détaillées sur les modifications apportées à chaque version de la bibliothèque JavaScript at.js [!DNL Adobe Target]. |
| [Modifications de la documentation](/help/main/r-release-notes/doc-change.md) | Informations détaillées sur les mises à jour de ce guide qui ne sont pas incluses dans ces notes de mise à jour. |
| [Notes de mise à jour pour les versions précédentes](/help/main/r-release-notes/release-notes-for-previous-releases.md) | Informations sur les nouvelles fonctionnalités et améliorations des versions précédentes de Target Standard et Target Premium. |
| [Notes De Mise À Jour D’Adobe Experience Cloud](https://experienceleague.adobe.com/docs/release-notes/experience-cloud/current.html?lang=fr){target=_blank} | Dernières notes de mise à jour pour les solutions Adobe Experience Cloud. |

## Informations en version préliminaire {#section_5D588F0415A2435B851A4D0113ACA3A0}

Les ressources suivantes vous permettent de voir ce qui se passera dans la prochaine version de [!DNL Target].

| Ressource | Détails |
|---|---|
| [Mise à jour prioritaire des produits Adobe](https://www.adobe.com/fr/subscription/priority-product-update.html){target=_blank} | Recevez des notifications anticipées sur les améliorations à venir de [!DNL Target] et d’autres solutions [!DNL Adobe Experience Cloud]. |
| [Notes de mise à jour de Target (version préliminaire)](/help/main/r-release-notes/target-release-notes.md){target=_blank} | Informations sur les versions de [!DNL Target] pour le mois en cours, y compris des informations sur la version préliminaire. |
