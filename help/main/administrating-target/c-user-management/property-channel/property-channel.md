---
keywords: espaces de travail;gérer la propriété;autorisations;configuration de produit;profil de produit;rôles;projet;observateur;éditeur;approbateur;éditeur
description: Découvrez comment créer des espaces de travail distincts (profils de produit), puis attribuer aux utilisateurs différents rôles et autorisations pour des pages, propriétés ou sites web individuels.
title: Que sont les autorisations des utilisateurs d’Enterprise et comment les utiliser ?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=fr#premium newtab=true" tooltip="Voir ce qui est inclus dans Target Premium."
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 838abe87-dba7-4274-97b4-31a7905846dc
TQID: https://experienceleague.adobe.com/-BGfedOu33CmhLMoKT543SebVtnp-H3DiWhmwO9OkCw
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: cf6b8469-14d0-4c0e-90ee-fb54066a035e
    internal-label: Roles and permissions
  - id: e22d67ea-317b-44f8-abd1-52e07f636ca8
    internal-label: Reporting
  - id: faed1c89-faf7-4df1-910d-a88263e03b15
    internal-label: Target UI
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 3c19f1871b617d86c6ba2ce7842db3aa6e03edab
workflow-type: tm+mt
source-wordcount: '3255'
ht-degree: 48%
---
# Autorisations des utilisateurs d’Enterprise

Les autorisations des utilisateurs d&#39;entreprise permettent d&#39;administrer officiellement l&#39;accès des utilisateurs d&#39;entreprise à [!DNL Adobe Target]. Ajoutez des utilisateurs à [!DNL Target], attribuez des autorisations en fonction de leur rôle et créez des espaces de travail pour les équipes en fonction de différents services, lieux globaux, canaux et autres regroupements logiques. Vous pouvez affecter aux utilisateurs les rôles d’[!UICONTROL Observateur], [!UICONTROL Éditeur], [!UICONTROL Approbateur] ou [!UICONTROL Éditeur].

{{permissions-update}}

## Déterminer si vous avez accès aux autorisations des utilisateurs d’Enterprise

>[!NOTE]
>
>La fonctionnalité [!UICONTROL Propriétés et autorisations] est disponible dans le cadre de la solution Premium [!DNL Target]. Elle n’est pas disponible dans [!DNL Target] Standard sans une licence [!DNL Target] Premium.
>
>Votre implémentation [!DNL Target] peut utiliser n’importe quelle version d’at.js ou [!DNL Adobe Experience Platform Web SDK].

Vous pouvez déterminer si votre entreprise dispose d’une licence Standard ou Premium en cliquant sur le lien [!UICONTROL Administration] en haut de l’interface utilisateur de [!DNL Target].

* **[!DNL Target Standard]Clients** : si vous voyez l’onglet [!UICONTROL Utilisateurs] ([!UICONTROL Administration > Utilisateurs]) (et non l’onglet [!UICONTROL Propriétés]), votre entreprise dispose d’une licence [!DNL Target Standard]. Les clients [!DNL Target Standard] doivent suivre les instructions fournies dans [Utilisateurs](/help/main/administrating-target/c-user-management/c-user-management/user-management.md) pour ajouter des utilisateurs et attribuer des autorisations dans [!DNL Adobe Admin Console].

* **[!DNL Target Premium]Clients** : si vous voyez l’onglet [!UICONTROL Propriétés] ([!UICONTROL Administration > Propriétés]) et l’onglet [!UICONTROL Utilisateurs], votre entreprise dispose d’une licence [!DNL Target Premium]. Les clients [!DNL Target Premium] doivent suivre les instructions de cet article et de [Configurer les autorisations d’entreprise](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md).

## Avant de commencer à utiliser les autorisations d’Enterprise

>[!IMPORTANT]
>
>Assurez-vous de lire la section [Avertissements](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#section_9714311B1CD9497A86F4910F8AE635E2) ci-dessous avant de poursuivre avec les autorisations d’Enterprise.

## Termes et définitions utilisés dans cette section {#section_F8D229544FEA41C3BC2EFD1F95AA0116}

Les termes suivants sont utilisés tout au long de cette section et peuvent être nouveaux pour les utilisateurs qui souhaitent utiliser la fonctionnalité Propriétés et Autorisations dans [!DNL Target] Premium.

### Propriété

Les propriétés sont similaires par nature aux propriétés dans [!DNL Adobe Experience Platform] , en ce sens qu’elles utilisent un fragment de code unique pour les différencier.

Une propriété web est une bibliothèque de règles et un code incorporé. Il peut s’agir de n’importe quel regroupement d’un ou de plusieurs domaines et de sous-domaines.

Les propriétés sont activées en ajoutant une paire nom/valeur spécifique en tant que paramètre avec tout appel (appel de Target, appel d&#39;api, etc.) à [!DNL Target].

Les propriétés appartiennent à des canaux spécifiques (web, mobile, courrier électronique ou API/autre).

### Espace de travail (Profil produit) {#workspace}

Avec un espace de travail, une organisation peut allouer un groupe d’utilisateurs spécifique à un groupe de propriétés spécifique. Un espace de travail peut être comparé à une suite de rapports dans [!DNL Adobe Analytics].

Remarque : les espaces de travail sont appelés [!UICONTROL Profils de produit] dans le [!DNL Adobe Admin Console for Enterprise].

Si vous êtes membre d’une organisation internationale, vous pouvez avoir un espace de travail dédié à vos pages web, propriétés ou sites européens et un autre espace de travail dédié à vos pages web, propriétés ou sites américains. Si vous faites partie d’une organisation multimarque, vous disposez peut-être d’un espace de travail distinct pour chacune de vos marques.

Les utilisateurs peuvent appartenir à plusieurs espaces de travail et différents rôles peuvent même leur être attribués dans chaque espace de travail.

Les utilisateurs peuvent avoir différentes vues de [!DNL Adobe Target] en se déplaçant entre les espaces de travail, de la même manière que [!DNL Analytics] utilisateurs ont différentes vues de [!DNL Analytics] en se déplaçant entre les suites de rapports.

Les espaces de travail peuvent inclure des audiences, des offres de code et des activités complètement différentes.

Toutes les audiences et activités créées avant la migration du nouveau modèle Autorisations d’Enterprise sont regroupées dans le « Workspace par défaut », abordé ci-dessous.

Toutes les activités créées via [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] et [!DNL Adobe Target Classic] font partie du « Workspace par défaut ».

### Espace de travail par défaut

Tous les espaces de travail (profils de produit) existants dans [!DNL Admin Console] sont fusionnés en un seul espace de travail appelé « Workspace par défaut » lors de la migration de votre organisation vers le nouveau modèle d’autorisations d’Enterprise.

>[!IMPORTANT]
>
>Ne supprimez pas l’espace de travail par défaut.

Tous les rôles utilisateur et l&#39;accès à toutes les fonctionnalités [!DNL Target] restent identiques à ce qu&#39;ils étaient avant la migration vers le nouveau modèle d&#39;autorisations d&#39;Enterprise.

### Groupes d’utilisateurs et d’utilisatrices

Vous pouvez créer des groupes d’utilisateurs, tels que les développeurs, les analystes, les spécialistes du marketing et les cadres. Vous pouvez ensuite attribuer des privilèges à plusieurs produits et espaces de travail Adobe. Il peut être aussi facile d’affecter à un nouveau membre d’équipe tous les droits d’accès appropriés à différents produits Adobe que de les affecter à un groupe de personnes spécifique.

### Rôles et autorisations {#roles-permissions}

Les rôles et les autorisations déterminent les niveaux d&#39;accès dont disposent les utilisateurs pour créer et gérer des activités dans votre implémentation [!DNL Target]. Dans [!DNL Target], les rôles incluent les éléments suivants :

| Rôle | Description |
|--- |--- |
| [!UICONTROL Approbateur] | Peut créer, modifier et activer ou arrêter les activités. |
| [!UICONTROL Éditeur] | Peut créer et modifier des activités avant qu’elles ne soient activées, mais ne peut pas approuver le lancement d’une activité. |
| [!UICONTROL Observateur] | Peut visualiser des activités mais ne peut pas les créer ni les modifier. |
| [!UICONTROL Éditeur] | Similaire au rôle [!UICONTROL Observateur] (peut afficher des activités, mais ne peut pas les créer ni les modifier). Cependant, le rôle [!UICONTROL Éditeur] dispose de l’autorisation supplémentaire d’activer les activités. |

### Canal

Le canal fait référence au type de contenu de l’endroit où vos activités [!DNL Target] sont diffusées : pages web, applications mobiles, e-mails, etc.

Lorsque vous créez une activité, elle est créée dans l’espace de travail actuellement sélectionné. Les options de sélection de canal s’affichent dans la première boîte de dialogue qui vous permet de choisir le canal souhaité pour l’activité : Web, Application mobile, E-mail ou Autre/API.

## Présentation des autorisations {#section_DC2172520DA84605B218A5E9FB6D187A}

Les informations suivantes expliquent comment les autorisations étaient précédemment appliquées dans [!DNL Target] et comment elles le sont à l’aide des fonctionnalités [!UICONTROL Propriétés] et [!UICONTROL Autorisations].

La nouvelle fonctionnalité [!UICONTROL Autorisations] vous permet de créer différents projets (appelés « Profils de produit » dans [!DNL Adobe Admin Console for Enterprise]). Les projets vous permettent d’attribuer des autorisations différentes à un seul utilisateur, ce qui détermine ses droits d’accès pour chaque projet. Ces projets distincts sont comparables au fonctionnement des suites de rapports dans [!DNL Adobe Analytics]. À chacun d’eux peuvent appartenir des utilisateurs désignés avec des rôles spécifiques s’appliquant à une série de propriétés. Les clients sont donc en mesure de restreindre l’accès à leurs utilisateurs pour l’affichage, la modification et l’approbation en fonction de la région, de l’environnement (développement/évaluation/production), du canal ou d’autres critères personnalisés, comme illustré ci-dessous :

![image des autorisations](assets/permissions.png)

Par exemple, un utilisateur donné peut avoir un accès « approbation » aux sites web américains, mais un accès « affichage » seulement à l’application mobile européenne. Ce même utilisateur peut aussi ne pas être autorisé à afficher les activités proposées sur les propriétés web et mobiles dans la région APAC.

Le modèle [!DNL Target] [!UICONTROL Autorisations] dispose des rôles d&#39;autorisation suivants (Observateur, Éditeur, Approbateur et Observateur). Le rôle d’observateur n’apparaît pas dans les illustrations de cet article.

![image permissions_1](assets/permissions_1.png)

À chaque rôle correspondent différents niveaux d’autorisations :

| Rôle | Description |
|--- |--- |
| Approbateur | Peut créer, modifier et activer ou arrêter les activités. |
| Éditeur | Peut créer et modifier des activités avant qu’elles ne soient activées, mais ne peut pas approuver le lancement d’une activité. |
| Observateur | Peut visualiser des activités mais ne peut pas les créer ni les modifier. |
| Éditeur | Similaire au rôle d’observateur (peut afficher les activités, mais ne peut pas les créer ni les modifier). Cependant, le rôle d’éditeur dispose de l’autorisation supplémentaire d’activer les activités. |

Important : Chaque rôle d’utilisateur s’applique à chaque page, propriété ou site de votre compte qui comprend des balises [!DNL Target], comme indiqué ci-après :

![image permissions_2](assets/permissions_2.png)

Le nouveau modèle [!DNL Target] [!UICONTROL Autorisations] dispose des mêmes trois rôles d’autorisation (Observateur, Éditeur et Approbateur). Vous pouvez toutefois attribuer les rôles d’autorisation d’un utilisateur séparément pour des pages, propriétés ou sites individuels, comme illustré ci-dessous :

![image permissions_3](assets/permissions_3.png)

Dans cet exemple, Jeanne a les autorisations associées à son rôle d’approbatrice pour la page d’accueil et le site américains et les autorisations associées à son rôle d’observatrice pour le site français.

De plus, Jan ne peut pas voir les pages, les propriétés ou les sites de [!DNL Target] qu&#39;elle n&#39;est pas autorisée à voir, comme illustré ci-dessous :

![image permissions_4](assets/permissions_4.png)

Dans cet exemple, Jeanne ne peut pas afficher les pages produits, le site de Russie ni le site Carrières.

## Scénarios d’utilisation {#section_F3CE8576959E4F4CB13BEEED38311DD8}

Les cas d’utilisation suivants peuvent s’avérer utiles pour comprendre de quelle façon les propriétés, les projets, les rôles et les autorisations peuvent vous aider à atteindre vos objectifs marketing avec [!DNL Target] :

### Organisation multinationale

Si vous êtes membre d’une organisation internationale, vous pouvez avoir un espace de travail dédié à vos pages web, propriétés ou sites européens et un autre espace de travail dédié à vos pages web, propriétés ou sites américains.
Après une réorganisation, en utilisant les personnages des illustrations ci-dessus, vous pouvez configurer des espaces de travail et des autorisations semblables à ce qui suit :

* **Jeanne** : Jeanne est responsable de l’optimisation du Centre d’excellence pour les pages Web, les propriétés et les sites de son organisation aux États-Unis. Elle détient probablement les droits d’administrateur système dans Adobe Experience Cloud.

  Elle a les autorisations associées à son rôle d’approbatrice pour la page d’accueil et le site des États-Unis. Avec l’autorisation Approbateur , elle peut créer, modifier et activer ou arrêter des activités.

  Jeanne collabore également avec l’équipe d’optimisation en France et a par conséquent les autorisations associées à son rôle d’observatrice pour le site français, ce qui lui permet d’accéder aux activités en lecture seule. Elle peut visualiser les activités mais ne peut pas les créer ni les modifier.

  Puisqu’aucun de ses rôles ne justifie qu’elle consulte les pages produit, le site russe ou le site Carrières, Jeanne n’a pas accès aux activités de ces sites.

* **Ernie** : Ernie est le directeur du marketing pour les États-Unis dans l’organisation.

  Comme Ernie est relativement nouveau dans l’organisation et n’a aucune expérience de Target, il dispose d’autorisations d’éditeur pour la page d’accueil, le site et les pages de produits des États-Unis. Avec les autorisations d’éditeur, Ernie peut créer et modifier des activités avant qu’elles ne soient en ligne. Il ne peut pas approuver le lancement d’une activité. Une personne disposant de l’autorisation Approbation, telle que Jan, doit approuver l’activité avant qu’elle ne puisse être mise en production.

  Puisqu’aucun de ses rôles ne justifie qu’il consulte les sites Russie, France ou Carrières, Ernest n’a pas accès aux activités de ces sites.

* **Diana** : Diana est analyste pour l’organisation. Elle détient les autorisations associées à son rôle d’observatrice pour la page d’accueil et le site des États-Unis, les pages produits et les sites français et russe, ce qui lui permet d’accéder aux activités en lecture seule. Elle peut visualiser des activités, mais elle ne peut pas les créer ni les modifier.

  Puisqu’aucun de ses rôles ne justifie qu’elle consulte le site Carrières, Diana n’a pas accès aux activités de ce site.

### Organisation multimarque

Si vous faites partie d’une organisation multimarque, il est possible qu’il existe un espace de travail distinct pour les pages web, propriétés ou sites de chaque marque.

Après une réorganisation, en utilisant les personnages des illustrations ci-dessus, vous pouvez configurer des projets et des autorisations semblables à ce qui suit :

* **Jeanne** : Jeanne est responsable de l’optimisation du Centre d’excellence pour une organisation de soins de santé, impliquée dans les espaces des produits hospitaliers et de consommation. Elle détient probablement les droits d’administrateur système dans Adobe Experience Cloud.

  Elle a les autorisations associées à son rôle d’approbatrice pour le site de l’hôpital. Avec l’autorisation Approbateur , elle peut créer, modifier et activer ou arrêter des activités.

  Jeanne collabore également avec l’équipe d’optimisation de l’espace des produits de consommation et a par conséquent les autorisations associées à son rôle d’observatrice pour ce site, ce lui permet d’accéder aux activités en lecture seule. Elle peut visualiser les activités mais ne peut pas les créer ni les modifier.

* **Ernest :** Ernest est directeur marketing en charge du marketing de l’espace des produits de consommation.

  Comme Ernie est relativement nouveau dans l’organisation et n’a aucune expérience de Target, il dispose de l’autorisation Éditeur pour le site des consommateurs. Avec les autorisations d’éditeur, Ernie peut créer et modifier des activités avant qu’elles ne soient en ligne. Il ne peut pas approuver le lancement d’une activité. En effet, une personne disposant des autorisations d’approbation pour le site client, mais pas Jan dans ce scénario, doit approuver l’activité avant qu’elle ne puisse être mise en production.

  Ernest n’ayant aucun rôle justifiant qu’il consulte le site de l’hôpital, il n’a pas accès aux activités de ce site.

* **Diana :** Diana est analyste pour l’organisation. Elle détient des autorisations associées à son rôle d’observatrice pour le site de l’hôpital et celui dédié aux consommateurs, ce qui lui permet d’accéder aux activités en lecture seule. Elle peut visualiser des activités, mais elle ne peut pas les créer ni les modifier.

## Points de contact Propriétés et autorisations de l’interface utilisateur de Target {#section_3414371393BB42999A268628B5456EC9}

La nouvelle fonctionnalité Autorisations est accessible depuis différents emplacements dans l’interface utilisateur de [!DNL Target].

* **Liste déroulante Espace de travail (profil produit) :** La liste déroulante Espace de travail s’affiche en haut des pages [!UICONTROL Activités], [!UICONTROL Audiences] et [!UICONTROL Offres]. Sélectionnez l’espace de travail désiré pour filtrer la liste afin de n’afficher que les éléments situés dans l’espace de travail sélectionné.

* **Création d’activité :** lorsque vous créez une activité, elle est créée dans l’espace de travail actuellement sélectionné. Les options de sélection de canal s’affichent dans la première boîte de dialogue qui vous permet de choisir le canal souhaité pour l’activité : Web, Application mobile, E-mail ou Autre/API.

* **Création d’une audience :** lorsque vous créez une audience, elle est créée dans l’espace de travail actuellement sélectionné.
* **Liste des audiences :** vous pouvez déplacer des audiences entre les espaces de travail à l’aide de l’option [!UICONTROL Plus d’actions] > [!DNL Move] sur la page [!UICONTROL Audiences].
* **Création d’offre :** lorsque vous créez une offre, elle est créée dans l’espace de travail actuellement sélectionné.
* Page **Propriétés (Administration > Propriétés) :** Vous pouvez utiliser la zone [!UICONTROL Rechercher] pour rechercher dans la liste [!UICONTROL Propriété].

## Avertissements {#section_9714311B1CD9497A86F4910F8AE635E2}

Tenez compte des points suivants lors de l&#39;utilisation ou de la configuration des propriétés et des autorisations dans [!DNL Target] Premium :

* **Important** : ne supprimez pas les espaces de travail comportant des activités. Si vous supprimez un espace de travail comportant des activités, contactez l’Assistance clientèle pour récupérer ces activités.
* Lors de l’utilisation de la vue Tous mes espaces de travail :

  * Vous pouvez voir les activités, les audiences et les offres pour tous les espaces de travail auxquels vous pouvez accéder, disposant des rôles et des autorisations appropriés.
  * Lorsque vous sélectionnez la vue [!UICONTROL Tous mes espaces de travail], une nouvelle colonne est ajoutée à la page Activités, audiences et offres. Cette colonne répertorie l’espace de travail de l’élément et votre autorisation utilisateur associée à cet élément (observateur, éditeur ou approbateur),
  * Lorsque vous créez une activité, une audience ou une offre dans la vue Tous mes espaces de travail, vous devez sélectionner l’espace de travail dans lequel l’élément doit être créé. Seuls les espaces de travail pour lesquels vous disposez de l’autorisation éditeur ou approbateur peuvent être sélectionnés.
  * Lors de la copie d’une activité, d’une audience ou d’une offre dans la vue Tous mes espaces de travail, vous devez sélectionner l’espace de travail où l’élément doit être copié. Seuls les espaces de travail pour lesquels vous disposez de l’autorisation éditeur ou approbateur peuvent être sélectionnés.

* Tout paramètre des pages [!UICONTROL Administration] suivantes peut être contrôlé par n’importe quel [!UICONTROL approbateur] dans n’importe quel espace de travail :

  * Compositeur d’expérience visuelle
  * Création de rapports
  * Configuration de Scene7
  * Mise en œuvre
  * Propriétés
  * Hôtes
  * Environnements
  * Jetons de réponse
  * Utilisateurs et utilisatrices

* Les utilisateurs ne peuvent pas déplacer des ressources d’un espace de travail (profil produit) vers un autre. La copie, cependant, est prise en charge.
* Lorsque vous affichez les de la page [!DNL Audiences]Audiences, la page se charge plus lentement que prévu. Les audiences s’affichent plus rapidement si vous utilisez la barre de recherche. Ce problème est connu et sera corrigé dans une prochaine mise à jour. Ce problème n’a toutefois aucune incidence sur la sélection des audiences durant la création de l’activité.
* Les ressources suivantes font partie du nouveau modèle d’autorisations d’Enterprise :

  * Les activités, audiences et offres de code créées dans [!DNL Target Standard/Premium] peuvent être utilisées une fois que le client a activé les autorisations. (Remarque : les clients doivent avoir le droit à [!DNL Target Premium].)
  * Les propriétés peuvent être ajoutées aux activités existantes dans le Workspace par défaut. Cette approche peut toutefois être modifiée.
  * Seules les nouvelles ressources (telles que les activités, les offres de code et les audiences) créées dans Target Premium (une fois les autorisations d’Enterprise activées) peuvent être restreintes par autorisations.
  * Les ressources externes sont disponibles uniquement pour les utilisateurs de l’espace de travail par défaut. Le rôle d’un utilisateur de l’espace de travail par défaut s’applique globalement (à toutes les demandes et ressources Target).

* Les ressources suivantes ne font *pas* partie du nouveau modèle d’autorisations d’Enterprise :

  * Offres d’image
  * Toutes les ressources de recommandations, y compris la bibliothèque de critères, la bibliothèque de conception, le catalogue et la configuration des recommandations.
  * Les ressources existantes (telles que les activités, les offres de code et les audiences) créées dans Target Premium avant l’activation des autorisations d’Enterprise peuvent être copiées, mais ne peuvent pas être déplacées vers d’autres espaces de travail.
  * Les activités, audiences, offres de code, offres d’image ou toute autre ressource créée à l’aide des solutions ou méthodes suivantes ne peuvent pas être contrôlées par le modèle Autorisations d’Enterprise , mais font partie du Workspace par défaut : Target Classic, Adobe Experience Manager (AEM), Adobe Mobile Services et les ressources créées via l’API . Ressources créées via une API (y compris les activités, les audiences, les offres de code et les offres d’images).
  * Les offres d’image (ressources stockées sous `https://[tenantName].marketing.adobe.com/content/mac/[tenantName]/target/offers.html#image-library`) ne peuvent actuellement pas être contrôlées par le modèle Autorisations d’Enterprise.
  * Le suivi des clics et des redirections fonctionne lorsque le lien de destination ou la page de destination font partie d’une propriété incluse dans l’activité. En outre, clickTracking peut ne pas fonctionner lors de l&#39;utilisation de la fonction `targetPageParams()`. `targetPageParamsAll()` est la fonction recommandée.

  [!DNL Target] nécessite actuellement la présence d’un jeton `at_property` sur toute page où le suivi se produit. Si le jeton (1) n’est pas présent, (2) n’est pas détecté au moment de la configuration de l’activité (dans le compositeur d’expérience visuelle) ou (3) n’est pas transmis à l’appel clickTracking Target via la fonction `targetPageParamsAll()`, la mesure n’est pas incrémentée et apparaît comme « 0 ».

  La même règle s’applique pour les activités utilisant les redirections. La page de destination doit comporter un jeton `at_property` et être reconnue au moment de la configuration dans le compositeur d’expérience visuelle.

  Dans une version ultérieure, Target fonctionnera sur les pages où aucun jeton `at_property` n’est présent ou sur les pages où un autre jeton `at_property` est présent.

* La fonctionnalité Autorisations des utilisateurs d’Enterprise n’est pas prise en charge dans les appels API Adobe Developer.

## Questions fréquentes {#faqs}

Les questions fréquentes concernant les autorisations d’entreprise sont les suivantes :

### Que se passe-t-il si un utilisateur ou une utilisatrice dispose de plusieurs rôles et autorisations ? {#multiple-roles}

Si un utilisateur possède plusieurs rôles et autorisations, le rôle avec les autorisations d’embauche est appliqué. Par exemple, si un utilisateur possède les rôles [!UICONTROL Observateur] et [!UICONTROL Approbateur], le rôle [!UICONTROL Approbateur] est appliqué.

### Puis-je déplacer une activité d’un espace de travail à un autre ?

Malheureusement, vous ne pouvez pas déplacer une activité d’un espace de travail à un autre. Cependant, vous pouvez copier une activité dans n’importe quel espace de travail en sachant que les données de rapport ne sont pas transférées. Pour plus d’informations, voir la rubrique [Copie ou édition d’une activité lors de l’utilisation des espaces de travail](/help/main/c-activities/edit-activity.md#section_45A92E1DD3934523B07E71EF90C4F8B6).

Les activités créées avant la migration continuent de fonctionner de la même façon dans l’espace de travail par défaut, sauf en cas de modification ou d’allocation de propriétés. Les activités sous un espace de travail spécifique respectent la propriété affectée à cet espace de travail et, par conséquent, le comportement peut ne pas rester le même qu&#39;avant la migration.

### Puis-je déplacer une audience d’un espace de travail à un autre ? {#move-audience}

Oui, vous pouvez déplacer des audiences entre les espaces de travail à l’aide de l’option [!UICONTROL Autres actions] sur la page [!UICONTROL Audiences].

1. Cliquez sur le bouton **[!UICONTROL Autres actions]** (les trois points de suspension), puis sur **[!UICONTROL Déplacer]**.

   ![Autres Actions > Déplacer](/help/main/administrating-target/c-user-management/property-channel/assets/move-audience.png)

1. Sélectionnez l’espace de travail souhaité dans la liste déroulante **[!UICONTROL Workspace]**, puis cliquez sur **[!UICONTROL Déplacer]**.

   ![Sélectionnez l’audience souhaitée à déplacer vers le nouvel espace de travail](/help/main/administrating-target/c-user-management/property-channel/assets/workspace-move.png)

>[!NOTE]
>
>Vous devez disposer des droits appropriés pour modifier une audience. En outre, l’audience ne doit pas être utilisée dans d’autres activités. Si l’audience est utilisée dans d’autres activités et que vous souhaitez toujours la déplacer vers un autre lieu de travail, supprimez l’audience des autres activités où elle est utilisée.

### Pourquoi un message d’erreur indique qu’aucune propriété n’est associée à cette activité, même si une propriété est assignée ?

Si vous avez implémenté [!DNL Target] avec des balises dans [!DNL Adobe Experience Platform] et que vous recevez un message d’erreur indiquant qu’aucune propriété n’est associée à l’activité, transmettez le paramètre `at_property` avec la fonction `targetPageParams`.

### Les conversions de suivi des clics sont-elles enregistrées si une page redirigée et l’URL de l’activité appartiennent à des propriétés différentes ?

Le suivi des clics n’est pas enregistré sur les pages où l’URL de page et d’activité appartient à des propriétés différentes.

Prenons l’exemple suivant :

* La page 1 appartient à la Propriété 1.
* La page 2 appartient à la Propriété 2.
* Dans l’activité, la page 1 redirige vers la page 2, qui contient des traqueurs de clics.

Lorsqu’un visiteur ouvre la Page1 dans un navigateur, il est redirigé vers la Page2. Comme la page 2 ne remplit pas les critères de diffusion de l’activité, son appel Target ne contient pas de traqueurs de clics dans sa réponse.

Si la page de redirection et l’URL d’activité appartiennent à la même propriété, les traqueurs de clics fonctionnent comme prévu. Pour plus d’informations, voir [Suivi des clics](/help/main/c-activities/r-success-metrics/click-tracking.md).

## Vidéos de formation

Les vidéos suivantes contiennent davantage d’informations sur les concepts abordés dans cet article.

### Vidéo de formation : vidéo de formation sur les autorisations d’Enterprise ![Badge d’aperçu](/help/main/assets/overview.png)

Objectifs de la formation :

* Les trois niveaux de rôle que les utilisateurs d’Adobe Target peuvent détenir
* Les concepts de propriétés et d’espaces de travail, et comment ces limites et regroupements fonctionnent pour permettre le contrôle des niveaux d’accès des utilisateurs
* Différents exemples de propriétés dont votre organisation doit tenir compte

>[!VIDEO](https://video.tv.adobe.com/v/3421737?captions=fre_fr)

### Heures d’ouverture : [!DNL Target] espaces de travail Premium

Cette vidéo est un enregistrement de « Office Hours », une initiative lancée par l’équipe d’assistance clientèle d’Adobe.

* Création d’un espace de travail (profil produit)
* Création de propriétés
* Ajout d’utilisateurs
* Mise à jour de l’implémentation

>[!NOTE]
>
>L’interface utilisateur du menu [!DNL Target] [!UICONTROL Administration] (anciennement [!UICONTROL Configuration]) a été repensée afin d’améliorer les performances, de réduire le temps de maintenance requis lors de la publication de nouvelles fonctionnalités et d’améliorer l’expérience utilisateur sur l’ensemble du produit. Les informations de la vidéo suivante sont correctes. Toutefois, les options peuvent se trouver à des emplacements légèrement différents.

>[!VIDEO](https://video.tv.adobe.com/v/23643/)

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-property-channel.md}}
