---
keywords: espaces de travail;gérer la propriété;autorisations;configuration de produit;profil de produit;rôles;projet;observateur;éditeur;approbateur;éditeur
description: Découvrez comment créer des espaces de travail distincts (profils de produit), puis attribuer aux utilisateurs différents rôles et autorisations pour des pages, propriétés ou sites web individuels.
title: Autorisations des utilisateurs d’Enterprise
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
source-git-commit: fc950ec2e0a310083200c85bfbfa5a8c977b094a
workflow-type: tm+mt
source-wordcount: '2994'
ht-degree: 21%
---
# Autorisations des utilisateurs d’Enterprise {#enterprise-permissions}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez le fonctionnement des autorisations des utilisateurs d’entreprise dans [!DNL Target Premium] : les termes, le modèle d’autorisations, des exemples de scénarios, des avertissements et des réponses aux questions courantes.

>[!ENDSHADEBOX]

>[!NOTE]
>
>La fonctionnalité **[!UICONTROL Propriétés et autorisations]** est disponible dans le cadre de la solution Premium [!DNL Target]. Elle n’est pas disponible dans [!DNL Target] Standard sans une licence [!DNL Target] Premium.
>
>L’implémentation [!DNL Target] peut utiliser n’importe quelle version d’at.js ou [!DNL Adobe Experience Platform Web SDK].

Les autorisations des utilisateurs d&#39;entreprise permettent d&#39;administrer officiellement l&#39;accès des utilisateurs d&#39;entreprise à [!DNL Adobe Target]. Ajoutez des utilisateurs à [!DNL Target], attribuez des autorisations en fonction de leur rôle et créez des espaces de travail pour les équipes en fonction de différents services, lieux globaux, canaux et autres regroupements logiques. Les utilisateurs peuvent se voir attribuer les rôles d’**[!UICONTROL Observateur]**, d’**[!UICONTROL Éditeur]**, d’**[!UICONTROL Approbateur]** ou de **[!UICONTROL Éditeur]**.

{{permissions-update}}

Les clients [!DNL Target Premium] suivent les instructions de cet article et de la section [Configurer les autorisations d’entreprise](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md). Pour déterminer la licence qui s’applique à l’organisation, consultez [Gérer les utilisateurs](/help/main/administrating-target/c-user-management/c-user-management/user-management.md).

>[!IMPORTANT]
>
>Lisez la section [Avertissements](#caveats) avant de poursuivre avec les autorisations d’Enterprise.

## Termes et définitions {#terms}

Les termes suivants sont utilisés tout au long de cet article et peuvent être nouveaux pour les utilisateurs qui souhaitent utiliser la fonctionnalité Propriétés et Autorisations dans [!DNL Target] Premium.

| Terme | Définition |
|---|---|
| Propriété | Les propriétés sont similaires par nature aux propriétés dans [!DNL Adobe Experience Platform] , en ce sens qu’elles utilisent un fragment de code unique pour les différencier. Une propriété web est une bibliothèque de règles et d’un code incorporé. Il peut s’agir de n’importe quel regroupement d’un ou plusieurs domaines et sous-domaines.Les propriétés <br><br>sont activées en ajoutant une paire nom/valeur spécifique en tant que paramètre avec tout appel (appel de Target, appel d&#39;API, etc.) à [!DNL Target]. Les propriétés appartiennent à des canaux spécifiques (web, mobile, courrier électronique ou API/autre). |
| Espace de travail (Profil produit) | Avec un espace de travail, une organisation peut allouer un groupe d’utilisateurs spécifique à un groupe de propriétés spécifique. Un espace de travail peut être comparé à une suite de rapports dans [!DNL Adobe Analytics]. Les espaces de travail sont appelés **[!UICONTROL Profils de produit]** dans [!DNL Adobe Admin Console for Enterprise].<br><br>Les utilisateurs peuvent faire partie de plusieurs espaces de travail et peuvent même avoir des rôles différents dans chaque espace de travail. Les utilisateurs peuvent avoir différentes vues de [!DNL Adobe Target] en se déplaçant entre les espaces de travail, de la même manière que [!DNL Analytics] utilisateurs ont différentes vues de [!DNL Analytics] en se déplaçant entre les suites de rapports. Les espaces de travail peuvent inclure des audiences, des offres de code et des activités complètement différentes.<br><br>Toutes les audiences et activités créées avant la migration vers le nouveau modèle Autorisations d&#39;Enterprise sont regroupées dans le « Workspace par défaut ». Toutes les activités créées via [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] et [!DNL Adobe Target Classic] font également partie du « Workspace par défaut ». |
| Espace de travail par défaut | Tous les espaces de travail (profils de produit) existants dans [!DNL Admin Console] sont fusionnés en un espace de travail unique appelé « Workspace par défaut » lors de la migration d’une organisation vers le nouveau modèle d’autorisations d’Enterprise. Tous les rôles utilisateur et l&#39;accès à toutes les fonctionnalités [!DNL Target] restent inchangés avant la migration. |
| Groupes d’utilisateurs et d’utilisatrices | Des groupes d’utilisateurs, tels que les développeurs, les analystes, les spécialistes du marketing et les cadres, peuvent être créés, et des privilèges peuvent ensuite être attribués à plusieurs produits et espaces de travail Adobe. L’affectation d’un nouveau membre de l’équipe avec tous les privilèges appropriés sur différents produits Adobe peut être aussi simple que l’ajout du membre de l’équipe à un groupe d’utilisateurs spécifique. |
| Rôles et autorisations | Les rôles et les autorisations déterminent les niveaux d&#39;accès dont disposent les utilisateurs pour créer et gérer des activités dans l&#39;implémentation [!DNL Target]. Les rôles sont décrits dans le tableau qui suit. |
| Canal | Le canal fait référence au type de contenu de l’emplacement où les activités [!DNL Target] sont diffusées : pages web, applications mobiles, e-mails, etc. Une activité est créée dans l’espace de travail actuellement sélectionné et la première boîte de dialogue propose des options de sélection de canal pour choisir le canal souhaité pour l’activité : Web, Application mobile, E-mail ou Autre/API. |

>[!IMPORTANT]
>
>Ne supprimez pas l’espace de travail par défaut.

Dans [!DNL Target], les rôles incluent les éléments suivants :

| Rôle | Description |
|---|---|
| **[!UICONTROL Approbateur]** | Peut créer, modifier et activer ou arrêter les activités. |
| **[!UICONTROL Éditeur]** | Peut créer et modifier des activités avant qu’elles ne soient activées, mais ne peut pas approuver le lancement d’une activité. |
| **[!UICONTROL Observateur]** | Peut visualiser des activités mais ne peut pas les créer ni les modifier. |
| **[!UICONTROL Éditeur]** | Similaire au rôle **[!UICONTROL Observateur]** (peut afficher des activités, mais ne peut pas les créer ni les modifier). Cependant, le rôle **[!UICONTROL Éditeur]** dispose de l’autorisation supplémentaire d’activer les activités. |

## Présentation des autorisations {#permissions-overview}

Les informations suivantes expliquent comment les autorisations étaient précédemment appliquées dans [!DNL Target] et comment elles le sont avec les fonctionnalités **[!UICONTROL Propriétés]** et **[!UICONTROL Autorisations]**.

Le modèle [!DNL Target] **[!UICONTROL Autorisations]** dispose des rôles d&#39;autorisation suivants : Observateur, Éditeur et Approbateur. Le rôle d’observateur n’est pas affiché dans les illustrations de cet article.

![image permissions_1](assets/permissions_1.png)

Chaque rôle possède différents niveaux d&#39;autorisations, comme décrit dans [Termes et définitions](#terms).

### Précédemment {#permissions-previous}

Le rôle de chaque utilisateur appliqué à chaque page, propriété ou site dans le compte qui inclut [!DNL Target] balises, comme illustré ci-dessous :

![image permissions_2](assets/permissions_2.png)

### Maintenant {#permissions-now}

La nouvelle fonctionnalité **[!UICONTROL Autorisations]** permet de créer différents projets (appelés « Profils de produit » dans [!DNL Adobe Admin Console for Enterprise]). Les projets permettent d’attribuer des autorisations différentes à un seul utilisateur, ce qui détermine ses droits d’accès pour chaque projet. Ces projets distincts sont comparables au fonctionnement des suites de rapports dans [!DNL Adobe Analytics]. À chacun d’eux peuvent appartenir des utilisateurs désignés avec des rôles spécifiques s’appliquant à une série de propriétés. Les clients peuvent ainsi restreindre l’accès à l’affichage, à la modification et à l’approbation de leurs utilisateurs en fonction de la région, de l’environnement (développement/évaluation/production), du canal ou d’autres critères personnalisés, comme illustré ci-dessous :

![image des autorisations](assets/permissions.png)

Par exemple, un utilisateur donné peut avoir un accès « approbation » aux sites web américains, mais un accès « affichage » seulement à l’application mobile européenne. Ce même utilisateur peut aussi ne pas être autorisé à afficher les activités proposées sur les propriétés web et mobiles dans la région APAC.

Le nouveau modèle [!DNL Target] **[!UICONTROL Autorisations]** dispose des mêmes trois rôles d’autorisation (Observateur, Éditeur et Approbateur). Cependant, les rôles d’autorisation d’un utilisateur peuvent être attribués séparément pour des pages, des propriétés ou des sites individuels, comme illustré ci-dessous :

![image permissions_3](assets/permissions_3.png)

Dans cet exemple, Jeanne a les autorisations associées à son rôle d’approbatrice pour la page d’accueil et le site américains et les autorisations associées à son rôle d’observatrice pour le site français.

De plus, Jan ne peut pas voir les pages, les propriétés ou les sites de [!DNL Target] qu&#39;elle n&#39;est pas autorisée à voir, comme illustré ci-dessous :

![image permissions_4](assets/permissions_4.png)

Dans cet exemple, Jeanne ne peut pas afficher les pages produits, le site de Russie ni le site Carrières.

## Scénarios d’utilisation {#use-cases}

Les cas d’utilisation suivants peuvent être utiles pour comprendre comment les propriétés, les projets, les rôles et les autorisations peuvent aider à atteindre les objectifs marketing avec [!DNL Target] :

### Organisation multinationale

Une organisation multinationale peut disposer d’un espace de travail pour ses pages web, propriétés ou sites européens et d’un autre espace de travail pour ses pages web, propriétés ou sites américains. Après une réorganisation, en utilisant les personnages dans les illustrations ci-dessus, les espaces de travail et les autorisations peuvent être configurés comme suit :

* **Jan :** Jan est la responsable de l’optimisation au Centre d’excellence pour les pages web, les propriétés et les sites des États-Unis de son organisation. Elle dispose probablement des droits d’administrateur système dans [!DNL Adobe Experience Cloud].

  Elle a les autorisations associées à son rôle d’approbatrice pour la page d’accueil et le site des États-Unis. Avec l’autorisation Approbateur , elle peut créer, modifier et activer ou arrêter des activités.

  Jan consulte également l’équipe d’optimisation en France et dispose donc des autorisations d’observateur pour le site de France, qui lui donnent un accès en lecture seule aux activités. Elle peut visualiser les activités mais ne peut pas les créer ni les modifier.

  Puisqu’aucun de ses rôles ne justifie qu’elle consulte les pages produit, le site russe ou le site Carrières, Jeanne n’a pas accès aux activités de ces sites.

* **Ernest :** Ernest est directeur du marketing pour les États-Unis dans l’organisation.

  Comme Ernie est relativement nouveau dans l&#39;organisation et n&#39;a aucune expérience de [!DNL Target], il dispose d&#39;autorisations d&#39;éditeur pour la page d&#39;accueil des États-Unis, le site des États-Unis et les pages de produits. Avec les autorisations d’éditeur, Ernie peut créer et modifier des activités avant qu’elles ne soient en ligne. Il ne peut pas approuver le lancement d&#39;une activité. Une personne disposant d’une autorisation d’approbation, telle que Jan, doit approuver l’activité avant de pouvoir la mettre en production.

  Puisqu’aucun de ses rôles ne justifie qu’il consulte les sites Russie, France ou Carrières, Ernest n’a pas accès aux activités de ces sites.

* **Diana :** Diana est désormais analyste pour l&#39;organisation et a obtenu des autorisations d&#39;observateur pour la page d&#39;accueil des États-Unis, le site des États-Unis, les pages produit, le site de Russie et le site de France, ce qui lui donne un accès en lecture seule aux activités. Elle peut visualiser des activités, mais elle ne peut pas les créer ni les modifier.

  Comme Diana n’a aucun rôle qui l’oblige à consulter le site Carrières, elle ne peut pas voir les activités de ce site.

### Organisation multimarque

Une organisation multimarque peut disposer d’un espace de travail distinct pour les pages web, les propriétés ou les sites de chaque marque. Après une réorganisation, en utilisant les rôles présentés dans les illustrations ci-dessus, les projets et les autorisations peuvent être configurés comme suit :

* **Jan :** Jan est le responsable de l&#39;optimisation au Centre d&#39;excellence pour un organisme de soins de santé qui opère dans les espaces de produits hospitaliers et de produits de consommation. Elle dispose probablement des droits d’administrateur système dans [!DNL Adobe Experience Cloud].

  Elle a les autorisations associées à son rôle d’approbatrice pour le site de l’hôpital. Avec l’autorisation Approbateur , elle peut créer, modifier et activer ou arrêter des activités.

  Jan consulte également l’équipe d’optimisation dans l’espace des produits de consommation et dispose donc des autorisations d’observateur pour ce site, ce qui lui donne un accès en lecture seule aux activités. Elle peut visualiser les activités mais ne peut pas les créer ni les modifier.

* **Ernest :** Ernest est directeur marketing en charge du marketing de l’espace des produits de consommation.

  Comme Ernie est relativement nouveau dans l&#39;organisation et n&#39;a aucune expérience de [!DNL Target], il dispose de l&#39;autorisation Éditeur pour le site des consommateurs. Avec les autorisations d’éditeur, Ernie peut créer et modifier des activités avant qu’elles ne soient en ligne. Il ne peut pas approuver le lancement d&#39;une activité. Une personne disposant des autorisations d’approbation pour le site client, mais pas Jan dans ce scénario, doit approuver l’activité avant de pouvoir la mettre en production.

  Ernest n’ayant aucun rôle justifiant qu’il consulte le site de l’hôpital, il n’a pas accès aux activités de ce site.

* **Diana :** Diana est maintenant analyste pour l&#39;organisation et a obtenu des autorisations d&#39;observateur pour le site de l&#39;hôpital et le site du consommateur, ce qui lui donne un accès en lecture seule aux activités. Elle peut visualiser des activités, mais elle ne peut pas les créer ni les modifier.

## [!DNL Target] points de contact de l’interface utilisateur pour les propriétés et les autorisations {#touch-points}

La nouvelle fonctionnalité Autorisations est visible à différents endroits dans l’interface utilisateur de [!DNL Target] :

* **Liste déroulante Espace de travail (profil produit) :** La liste déroulante Espace de travail s’affiche en haut des pages **[!UICONTROL Activités]**, **[!UICONTROL Audiences]** et **[!UICONTROL Offres]**. Select de l’espace de travail souhaité pour filtrer la liste afin d’afficher uniquement les éléments de cet espace de travail.
* **Création de l’activité :** Une activité est créée dans l’espace de travail actuellement sélectionné. La première boîte de dialogue propose des options de sélection de canal pour choisir le canal souhaité pour l’activité : Web, Application mobile, E-mail ou Autre/API.
* **Création d’une audience :** une audience est créée dans l’espace de travail actuellement sélectionné.
* **Liste des audiences :** les audiences peuvent être déplacées entre les espaces de travail à l’aide de l’option **[!UICONTROL Plus d’actions]** > [!DNL Move] sur la page **[!UICONTROL Audiences]**.
* **Création de l’offre :** Une offre est créée dans l’espace de travail actuellement sélectionné.
* Page **Propriétés (Administration > Propriétés) :** Utilisez la zone **[!UICONTROL Rechercher]** pour rechercher dans la liste **[!UICONTROL Propriété]**.

## Avertissements {#caveats}

Tenez compte des points suivants lors de l&#39;utilisation ou de la configuration des propriétés et des autorisations dans [!DNL Target] Premium.

**Espaces de travail**

* **Important :** Ne supprimez pas les espaces de travail comportant des activités. Si un espace de travail contenant des activités est supprimé, contactez l’assistance clientèle pour récupérer ces activités.
* Les utilisateurs ne peuvent pas déplacer des ressources d’un espace de travail (profil produit) vers un autre. La copie, cependant, est prise en charge.
* Lors de l’utilisation de la vue Tous mes espaces de travail :

  * Les activités, audiences et offres sont visibles pour tous les espaces de travail auxquels l’utilisateur dispose des rôles et autorisations appropriés pour accéder.
  * Si vous sélectionnez la vue **[!UICONTROL Tous mes espaces de travail]**, une colonne est ajoutée aux pages Activités, Audiences et Offres. Cette colonne répertorie l’espace de travail de l’élément et l’autorisation utilisateur associée à cet élément (Observateur, Éditeur ou Approbateur).
  * Lors de la création d’une activité, d’une audience ou d’une offre dans la vue Tous mes espaces de travail , l’espace de travail où l’élément doit être créé doit être sélectionné. Seuls les espaces de travail pour lesquels l’utilisateur dispose de l’autorisation Éditeur ou Approbateur peuvent être sélectionnés.
  * Lors de la copie d’une activité, d’une audience ou d’une offre dans la vue Tous mes espaces de travail , l’espace de travail où l’élément doit être copié doit être sélectionné. Seuls les espaces de travail pour lesquels l’utilisateur dispose de l’autorisation Éditeur ou Approbateur peuvent être sélectionnés.

**Paramètres d’administration**

* Tout paramètre des pages **[!UICONTROL Administration]** suivantes peut être contrôlé par n’importe quel **[!UICONTROL approbateur]** dans n’importe quel espace de travail : **[!UICONTROL compositeur d’expérience visuelle]**, **[!UICONTROL reporting]**, **[!UICONTROL configuration de Scene7]**, **[!UICONTROL implémentation]**, **[!UICONTROL propriétés]**, **[!UICONTROL hôtes]**, **[!UICONTROL environnements]**, **[!UICONTROL jetons de réponse]** et **[!UICONTROL utilisateurs]**.

**Ressources dans le modèle Autorisations d’Enterprise**

* Les activités, audiences et offres de code créées dans [!DNL Target Standard] ou [!DNL Target Premium] peuvent être utilisées une fois que le client a activé les autorisations. Les clients doivent avoir droit à [!DNL Target Premium].
* Les propriétés peuvent être ajoutées aux activités existantes dans le Workspace par défaut. Cette approche est toutefois susceptible d’être modifiée.
* Seules les nouvelles ressources (telles que les activités, les offres de code et les audiences) créées dans [!DNL Target Premium] après l’activation des autorisations d’Enterprise peuvent être restreintes par des autorisations.
* Les ressources externes sont disponibles uniquement pour les utilisateurs de l’espace de travail par défaut. Le rôle d’un utilisateur dans le Workspace par défaut s’applique globalement (à toutes les [!DNL Target] requêtes et à toutes les [!DNL Target] ressources).

**Ressources en dehors du modèle Autorisations d’Enterprise**

* Offres d’image. Assets stocké sous `https://[tenantName].marketing.adobe.com/content/mac/[tenantName]/target/offers.html#image-library` ne peut actuellement pas être contrôlé par le modèle Autorisations d’Enterprise.
* Toutes les ressources Recommendations, notamment la bibliothèque de critères, la bibliothèque de conceptions, le catalogue et la configuration des recommandations.
* Les ressources existantes (telles que les activités, les offres de code et les audiences) créées dans [!DNL Target Premium] avant l&#39;activation des autorisations d&#39;Enterprise peuvent être copiées, mais ne peuvent pas être déplacées vers d&#39;autres espaces de travail.
* Les activités, audiences, offres de code, offres d’image ou toute autre ressource créée avec les solutions ou méthodes suivantes ne peuvent pas être contrôlées par le modèle Autorisations d’Enterprise , mais font partie du Workspace par défaut : [!DNL Target Classic], [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] et les ressources créées via l’API. Les ressources créées via l’API comprennent des activités, des audiences, des offres de code et des offres d’images.
* La fonctionnalité Autorisations des utilisateurs d’Enterprise n’est pas prise en charge dans les appels API Adobe Developer.

**Suivi des clics et redirections**

* Les redirections `clickTracking` et fonctionnent lorsque le lien de destination ou la page de destination fait partie d’une propriété incluse dans l’activité. En outre, `clickTracking` peut ne pas fonctionner lors de l’utilisation de la fonction `targetPageParams()`. La fonction `targetPageParamsAll()` est recommandée.
* [!DNL Target] nécessite actuellement la présence d’un jeton `at_property` sur toute page où le suivi se produit. Si le jeton (1) n’est pas présent, (2) n’est pas détecté au moment de la configuration de l’activité (dans le VEC) ou (3) n’est pas transmis à l’appel `clickTracking` [!DNL Target] via la fonction `targetPageParamsAll()`, la mesure n’est pas incrémentée et apparaît comme « 0 ».
* Il en va de même pour les activités qui utilisent les redirections. La page de destination doit comporter un jeton `at_property` et être reconnue au moment de la configuration dans le compositeur d’expérience visuelle.
* Dans une prochaine version, [!DNL Target] fonctionnera sur les pages où aucun jeton `at_property` n’est présent ou sur les pages où un autre jeton `at_property` est présent.

**Problème connu**

* Lorsque vous affichez les audiences de la page **[!UICONTROL Audiences]**, la page se charge plus lentement que prévu. Toute interaction avec la barre de recherche permet aux audiences de s’afficher plus rapidement. Ce problème est connu et sera corrigé dans une prochaine mise à jour. Cela n’affecte pas la sélection des audiences lors du workflow de création de l’activité.

## Questions fréquentes {#faqs}

+++ Que se passe-t-il si un utilisateur possède plusieurs rôles et autorisations ? {#multiple-roles}

Si un utilisateur possède plusieurs rôles et autorisations, le rôle avec l’autorisation la plus élevée est appliqué. Par exemple, si un utilisateur possède les rôles **[!UICONTROL Observateur]** et **[!UICONTROL Approbateur]**, le rôle **[!UICONTROL Approbateur]** est appliqué.

+++

+++ Puis-je déplacer une activité d’un espace de travail à un autre ?

Les activités ne peuvent pas être déplacées d’un espace de travail à un autre. Cependant, une activité peut être copiée dans n’importe quel espace de travail, mais les données des rapports ne sont pas transférées. Pour plus d’informations, voir [Copie/modification d’une activité lors de l’utilisation d’espaces de travail](/help/main/c-activities/edit-activity.md#section_45A92E1DD3934523B07E71EF90C4F8B6).

Les activités créées avant la migration continuent de fonctionner de la même façon dans l’espace de travail par défaut, sauf en cas de modification ou d’allocation de propriétés. Les activités sous un espace de travail spécifique respectent la propriété affectée à cet espace de travail. Par conséquent, le comportement peut ne pas rester le même qu’avant la migration.

+++

+++ Puis-je déplacer une audience d’un espace de travail à un autre ? {#move-audience}

Oui, les audiences peuvent être déplacées entre les espaces de travail à l’aide de l’option **[!UICONTROL Autres actions]** sur la page **[!UICONTROL Audiences]**.

1. Cliquez sur le bouton **[!UICONTROL Autres actions]** (les trois points de suspension), puis sur **[!UICONTROL Déplacer]**.

   ![Autres Actions > Déplacer](/help/main/administrating-target/c-user-management/property-channel/assets/move-audience.png)

1. Select l’espace de travail souhaité dans la liste déroulante **[!UICONTROL Workspace]**, puis cliquez sur **[!UICONTROL Déplacer]**.

   ![Sélectionnez l’audience souhaitée à déplacer vers le nouvel espace de travail](/help/main/administrating-target/c-user-management/property-channel/assets/workspace-move.png)

>[!NOTE]
>
>L’utilisateur doit disposer des droits appropriés pour modifier une audience. En outre, l’audience ne doit pas être utilisée dans d’autres activités. Si l’audience est utilisée dans d’autres activités et doit toujours être déplacée vers un autre espace de travail, supprimez l’audience des autres activités où elle est utilisée.

+++

+++ Pourquoi un message d’erreur indique qu’aucune propriété n’est associée à cette activité, même si une propriété est assignée ?

Si [!DNL Target] a été implémenté avec des balises dans [!DNL Adobe Experience Platform] et qu’un message d’erreur indique qu’aucune propriété n’est associée à l’activité, transmettez le paramètre `at_property` avec la fonction `targetPageParams`.

+++

+++ Les conversions de suivi des clics sont-elles enregistrées si une page redirigée et l’URL de l’activité appartiennent à des propriétés différentes ?

Le suivi des clics n’est pas enregistré sur les pages où la page et l’URL de l’activité appartiennent à des propriétés différentes.

Prenons l’exemple suivant :

* La page 1 appartient à la Propriété 1.
* La page 2 appartient à la Propriété 2.
* Dans l’activité, la page 1 redirige vers la page 2, qui contient des traqueurs de clics.

Lorsqu’un visiteur ouvre la Page1 dans un navigateur, il est redirigé vers la Page2. Étant donné que Page2 ne remplit pas les critères pour diffuser l’activité, son appel [!DNL Target] ne contient pas de pistes de clic dans sa réponse.

Si la page de redirection et l’URL d’activité appartiennent à la même propriété, les traqueurs de clics fonctionnent comme prévu. Pour plus d’informations, voir [Suivi des clics](/help/main/c-activities/r-success-metrics/click-tracking.md).

+++

## Vidéos de formation {#training-videos}

Les vidéos suivantes contiennent davantage d’informations sur les concepts abordés dans cet article.

+++ Vidéo de formation sur les autorisations d’Enterprise

Objectifs de la formation :

* Les trois niveaux de rôle que [!DNL Adobe Target] utilisateurs peuvent détenir
* Concepts relatifs aux propriétés et aux espaces de travail, ainsi qu’au fonctionnement de ces limites et regroupements pour permettre le contrôle des niveaux d’accès des utilisateurs
* Différents exemples de propriétés à prendre en compte par une organisation

>[!VIDEO](https://video.tv.adobe.com/v/3421737?captions=fre_fr)

+++

+++ Heures d’ouverture : espaces de travail Target Premium

Cette vidéo est un enregistrement de « Office Hours », une initiative lancée par l’équipe d’assistance clientèle d’Adobe. Il aborde les sujets suivants :

* Création d’un espace de travail (profil produit)
* Création de propriétés
* Ajout d’utilisateurs
* Mise à jour de l’implémentation

L’interface utilisateur du menu [!DNL Target] **[!UICONTROL Administration]** (anciennement **[!UICONTROL Configuration]**) a été repensée afin d’améliorer les performances, de réduire le temps de maintenance requis lors de la publication de nouvelles fonctionnalités et d’améliorer l’expérience utilisateur sur l’ensemble du produit. Les informations de la vidéo suivante sont correctes, mais les options peuvent se trouver à des emplacements légèrement différents.

>[!VIDEO](https://video.tv.adobe.com/v/23643/)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-property-channel.md}}
