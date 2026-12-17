---
keywords: recommendations;marché;multi-marché;région;régional;environnement;collection;attribut d’élément;attribut de profil;sauvegarde
description: Découvrez comment afficher aux visiteurs les recommandations qui correspondent à leur marché dans les recommandations Adobe Target.
title: Fournir des recommandations spécifiques au marché
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="Voir ce qui est inclus dans Target Premium."
hide: hide-from-toc
feature: Recommendations
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 9278d86974eaa7ae441b4a2f8da62d22f93f1e39
workflow-type: tm+mt
source-wordcount: '2425'
ht-degree: 0%
---
# Fournir des recommandations spécifiques au marché

Les entreprises qui vendent dans plusieurs pays ou régions ont souvent besoin que chaque marché voie ses propres produits, classés par ce que les acheteurs de ce marché voient et achètent réellement. Sans configuration supplémentaire, [!DNL Adobe Target Recommendations] crée un pool de candidats pour l&#39;ensemble du catalogue, de sorte qu&#39;un visiteur puisse recevoir un produit qui n&#39;est pas vendu localement, ou un emplacement vide lorsque le catalogue local est petit.

Vous pouvez résoudre ce problème avec les fonctionnalités existantes de [!DNL Recommendations]. Cette page vous aide à décider quelle approche correspond à votre catalogue et à vos sites. Elle vous explique ensuite comment la configurer et comment gérer les marchés avec peu de données.

## Avant de commencer

* Votre compte inclut [!DNL Target Premium], qui fournit des activités **[!UICONTROL Recommendations]**.
* Votre implémentation peut déterminer le marché dans lequel un visiteur effectue des achats. Basez-le sur la vitrine ou la région d’expédition sélectionnée par le visiteur plutôt que sur l’emplacement physique.
* Le catalogue, les paramètres de requête, les attributs de profil et les paramètres d’activité utilisent les mêmes valeurs de marché. Les exemples de cette page utilisent `UK` et `FR`, et les noms d’attribut sont indicatifs.

Pour connaître les exigences générales d’implémentation, consultez [Planification et implémentation de Recommendations](/help/main/c-recommendations/plan-implement.md).

## Choix de l’approche à utiliser

Une expérience spécifique au marché répond à deux questions différentes :

* L’éligibilité détermine les produits qu’un visiteur peut recevoir.

* Le classement détermine lesquels de ces produits apparaissent en premier et quel comportement oriente cet ordre.

Chaque approche ci-dessous répond à l’une ou aux deux.

| Si votre situation est... | Utilisation | Il contrôle |
|---|---|---|
| Les produits comportent un attribut qui nomme leur marché et vous voulez des produits populaires de ce marché | [Popularité par attribut d’élément](#item-attribute) | Classement dans un groupe de produits |
| Chaque marché possède ses propres domaines, tels que `example.co.uk` et `example.fr` | [Environnements distincts](#environments) | Éligibilité et classement, car chaque environnement calcule ses propres résultats |
| Seuls certains produits sont vendus sur un marché donné, et vous pouvez cibler les visiteurs de ce marché | [Collections avec audiences](#collections) | Éligibilité uniquement |
| Vous voulez des produits qui sont populaires auprès des acheteurs d&#39;un marché, d&#39;où qu&#39;ils viennent | [Popularité par attribut de profil](#profile-attribute) | Classement par marché d’acheteurs |

Les deux approches de la popularité diffèrent en fonction de leur groupe. Supposons qu&#39;un produit se vende à la fois au Royaume-Uni et en France et que les acheteurs français l&#39;achètent beaucoup plus souvent. **[!UICONTROL Popularité par attribut d&#39;article]** demande quels produits du groupe de produits britannique sont populaires dans l&#39;ensemble, et le comportement français compte toujours. **[!UICONTROL Popularité par attribut de profil]** demande quels produits sont populaires auprès des acheteurs britanniques, donc seul le comportement britannique compte. Une collection ne modifie jamais le classement. Il supprime uniquement les produits que le marché ne doit pas voir.

Vous pouvez combiner des approches. Par exemple, utilisez l’attribut de profil **[!UICONTROL Popularité par]** pour le classement et une collection pour l’éligibilité, de sorte que les acheteurs voient les produits qui sont à la fois populaires sur leur marché et disponibles sur ce marché.

Les approches basées sur les attributs s’appliquent uniquement aux critères **[!UICONTROL Les plus consultés]** et **[!UICONTROL Meilleurs vendeurs]**. Ils ne rendent pas d&#39;autres algorithmes conscients du marché.

## Option 1 : utiliser la popularité par attribut d’élément {#item-attribute}

Choisissez cette approche lorsque chaque produit possède un attribut qui nomme son marché ou sa région et que vous souhaitez obtenir les produits les plus consultés ou les plus vendus du marché du visiteur.

Cette approche utilise :

Attribut d&#39;article de catalogue représentant le marché de l&#39;article.
Attribut de profil du visiteur représentant le marché sélectionné du visiteur.

1. Renseignez l’attribut de marché sur les éléments du catalogue.

1. Renseignez un attribut de profil du visiteur avec le marché, en utilisant les mêmes valeurs que le catalogue.

1. Accédez au menu **[!UICONTROL Recommendations]** > **[!UICONTROL Critères]** et sélectionnez **[!UICONTROL Créer des critères]**.

   ![](assets/uc-reco-3.png)

1. Choisissez **[!UICONTROL Basé sur la popularité]** comme **[!UICONTROL Type d’algorithme]**.

1. Dans la liste déroulante **[!UICONTROL Algorithme]**, sélectionnez **[!UICONTROL Les plus consultés par attribut d&#39;article]** ou **[!UICONTROL Meilleurs vendeurs par attribut d&#39;article]**.

   ![](assets/uc-reco-4.png)

1. Select de l&#39;attribut **[!UICONTROL Item]** du marché et de l&#39;attribut **[!UICONTROL Profile à faire correspondre]**, puis terminez les paramètres restants.

   Voir [Créer des critères](/help/main/c-recommendations/c-algorithms/create-new-algorithm.md).

1. Utilisez les critères dans une activité et testez les visiteurs avec différentes valeurs de marché.

Par exemple, un élément dont l’attribut de marché est `UK` est évalué par rapport à la valeur du profil du visiteur `UK`. Validez les recommandations obtenues plutôt que de vous fier uniquement aux noms d’attribut.

Gardez ces points à l’esprit :

* Le paramètre s’applique uniquement aux critères de popularité répertoriés ci-dessus. D&#39;autres algorithmes restent globaux.

* Les deux attributs jouent des rôles différents : l&#39;attribut d&#39;article étiquette le produit et l&#39;attribut de profil fournit la valeur à laquelle le libellé doit correspondre.

* Le regroupement suit le marché du produit, et non le marché de l’acheteur qui l’a consulté ou acheté. Pour établir un classement en fonction du comportement des acheteurs sur un marché, utilisez plutôt [la popularité par attribut de profil](#profile-attribute).

* Vérifiez auprès de votre équipe d’implémentation comment les produits appartenant à plusieurs marchés sont stockés et associés.

* Testez les visiteurs et les articles dont la valeur marchande est manquante ou inattendue et décidez ce qu’ils doivent recevoir.

* Le classement couvre l’intervalle de recherche en amont que vous avez défini et la source de données détermine la fréquence d’actualisation. Un nouveau comportement prend donc un certain temps pour modifier la liste.

Pour plus d&#39;informations sur ce type de critère, voir [Baser la recommandation sur une clé de recommandation](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md).

## Option 2 : utiliser des environnements distincts {#environments}

Un [environnement](/help/main/administrating-target/environments.md) est un groupe d’hôtes nommé dans votre compte [!DNL Target]. Il ne s’agit pas d’un compte distinct, et il ne copie pas vos activités ni vos audiences. Chaque algorithme calcule ses recommandations séparément pour chaque environnement, ce qui en fait la forme de séparation la plus efficace. Il offre également un niveau de maintenance optimal, car chaque marché a besoin de son propre mappage d’hôte, de mises à jour de catalogue et de validation.

Cette approche est peu adaptée lorsque les marchés partagent un hôte et ne diffèrent qu’en fonction du chemin d’URL ou du choix du visiteur.

Pour le configurer :

1. Mappez chaque hôte du marché à un environnement, y compris les hôtes de développement et d’évaluation.

1. Accédez au menu **[!UICONTROL Administration]** > **[!UICONTROL Environnements]** et sélectionnez **[!UICONTROL Ajouter un environnement]**.

   Pour les hôtes orientés clients, sélectionnez **[!UICONTROL Activités actives]** en tant que **[!UICONTROL Mode d’activité]**.

   ![](assets/uc-reco-1.png)

1. Attribuez ensuite les hôtes sous **[!UICONTROL Administration]** > **[!UICONTROL Hôtes]**. Voir [Hôtes](/help/main/administrating-target/hosts.md).

1. Déterminez comment les éléments atteignent chaque environnement. De nouveaux éléments sont disponibles dans tous les groupes d’hôtes, sauf si vous spécifiez un identifiant d’environnement lors de leur création ou de leur mise à jour. Par conséquent, collaborez avec votre équipe d’implémentation pour configurer une ingestion spécifique au marché.

1. Accédez à **[!UICONTROL Recommendations]** > **[!UICONTROL Recherche catalogue]**, sélectionnez un environnement et confirmez qu’il contient les éléments attendus. Voir [Recherche catalogue](/help/main/c-recommendations/c-products/catalog-search.md).

   ![](assets/uc-reco-2.png)

1. Configurez les critères, les collections et le ciblage des activités pour chaque marché. L’appartenance à un environnement ne remplace pas les règles de qualification des activités.

1. Demandez des recommandations à l’hôte réel de chaque marché et confirmez que la demande correspond à l’environnement prévu.

Gardez ces points à l’esprit :

* L&#39;affectation d&#39;hôte n&#39;est pas une affectation d&#39;élément. Les éléments existants restent où ils sont, et aucun élément ne devient exclusif à un environnement en raison des hôtes que vous attribuez.

* Le groupe d’hôtes par défaut définit uniquement l’environnement que **[!UICONTROL la recherche catalogue]** prévisualise. Une demande de diffusion utilise toujours l’environnement de l’hôte qui l’a envoyée. Par conséquent, la prévisualisation ne confirme pas ce que les visiteurs reçoivent.

* Le déplacement d’un hôte existant vers un autre groupe d’hôtes force une reconstruction des bases de données de recommandations et de produits. Planifiez cette modification avec votre équipe d’implémentation avant de l’effectuer.

* Si votre site sélectionne l’environnement avec un ID dans l’appel API de diffusion au lieu de l’hôte, validez ce routage seul.

Pour connaître le comportement du catalogue et de la prévisualisation, voir [Configurer les paramètres de Recommendations](https://experienceleague.adobe.com/en/docs/target-dev/developer/recommendations#configure-recommendations-settings).

## Option 3 : utilisation des collections avec les audiences {#collections}

Choisissez cette approche lorsque le catalogue identifie déjà le marché de chaque produit et que vous pouvez reconnaître les visiteurs de chaque marché. L’audience sélectionne la personne qui reçoit l’expérience. La [collection](/help/main/c-recommendations/c-products/collections.md) sélectionne les produits éligibles.

1. Identifiez l’attribut de catalogue qui marque un produit comme disponible sur un marché et COMPAREZ la règle aux articles de catalogue réels.

1. Accédez au menu **[!UICONTROL Recommendations]** > **[!UICONTROL Collections]** et cliquez sur **[!UICONTROL Créer une collection]**.

1. Créez ensuite une collection dont les conditions sélectionnent les produits du marché.

1. Prévisualisez-le dans le bon environnement et confirmez que les produits d’autres marchés sont absents.

1. Dans l’activité **[!UICONTROL Recommandations]**, définissez l’audience sur les visiteurs du marché et sélectionnez la collection dans les options de l’activité. Voir [Créer une activité Recommendations](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md).

1. Ajoutez les règles d’inclusion et les paramètres de sauvegarde requis par vos règles de disponibilité.

1. Testez avec un visiteur qui appartient à l’audience et un autre qui n’en appartient pas.

Gardez ces points à l’esprit :

* Une collection agit sur les éléments renvoyés par les critères. Le classement lui-même reste global, de sorte qu’une collection peut masquer des produits d’autres marchés, mais ne peut pas faire en sorte que le classement reflète uniquement le comportement local.

* Le filtrage peut laisser moins d’éléments que nécessaire pour la conception. Planifiez la sauvegarde et le comportement de contenu par défaut pour ce cas.

* La clé **[!UICONTROL Éléments récemment consultés]** honore également la collection que vous sélectionnez, de sorte que la même collection de marché s&#39;applique à elle. Incluez cette clé dans vos tests.

* Une collection est actualisée chaque fois que ses critères s’exécutent, de sorte qu’un produit qui modifie la disponibilité reste visible ou masqué jusqu’à la prochaine exécution. Comparez ce délai à la fréquence à laquelle votre disponibilité sur le marché change.

* Consultez les règles de collecte chaque fois que le catalogue ou la couverture du marché change. Pour les produits vendus sur plusieurs marchés, vérifiez comment l’attribut stocke plusieurs valeurs avant de dépendre d’une règle qui attend une seule valeur.

## Option 4 : Utiliser la popularité par attribut de profil {#profile-attribute}

Choisissez cette approche lorsque vous souhaitez des listes de popularité regroupées par une caractéristique de visiteur, telle que le marché dans lequel le visiteur effectue ses achats.

Il repose sur les critères **[!UICONTROL Les plus consultés par attribut de profil]** et **[!UICONTROL Meilleurs vendeurs par attribut de profil]**. [!DNL Target] classe les produits séparément pour chaque valeur de l&#39;attribut de profil. Au moment de l’envoi, il renvoie la liste correspondant à la valeur stockée pour le visiteur.

1. Créez et activez un script de profil qui capture le marché. Le nom du script doit commencer par `recsAttribute`, par exemple `recsAttributeRegion`, et [!DNL Target] stocke le résultat comme `user.recsAttributeRegion`. La valeur peut provenir d’un paramètre de requête, d’un cookie ou de toute autre source que le script peut lire. Renvoyer des valeurs cohérentes.

1. Si la valeur provient d’un paramètre de requête, adaptez l’exemple de script dans [Algorithmes d’attribut de profil](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md#profile-attribute-algorithms).

1. Accédez au menu **[!UICONTROL Recommendations]** > **[!UICONTROL Critères]** et sélectionnez **[!UICONTROL Créer des critères]**.

   ![](assets/uc-reco-3.png)

1. Choisissez **[!UICONTROL Basé sur la popularité]** comme **[!UICONTROL Type d’algorithme]**.

1. Dans la liste déroulante **[!UICONTROL Algorithme]**, sélectionnez **[!UICONTROL Les plus consultés par attribut de profil]** ou **[!UICONTROL Meilleurs vendeurs par attribut de profil]**.

   ![](assets/uc-reco-4.png)

1. Select l’attribut de la liste. Son libellé n’affiche pas le préfixe `recsAttribute`.

1. Définissez la source de données et l’intervalle de recherche en amont, ajoutez une collection ou des règles d’inclusion pour l’éligibilité du produit et configurez le comportement de sauvegarde.

1. Testez chaque valeur marchande prise en charge, les visiteurs qui changent de marché et les visiteurs sans valeur marchande.

Gardez ces points à l’esprit :

* Une liste qui reflète les acheteurs d’un marché ne prouve pas que chaque produit y est vendu, alors associez-la à des règles d’éligibilité telles qu’une collection.

* Les critères acceptent uniquement les attributs fournis par un script de profil sous la règle de nommage `recsAttribute`. Un attribut de profil existant, y compris celui de Adobe Experience Platform, n’est pas disponible tant que vous n’avez pas créé ce script.

* Avant de renommer ou de copier un script de profil de production, vérifiez quelles activités et données de profil stockées en dépendent.

* Un marché avec peu de trafic ou un comportement peu pertinent peut renvoyer moins d’éléments que nécessaire pour la conception. Configurez le comportement de secours et testez-le, au lieu d’attendre une liste complète dès le début.

## Gérer les valeurs de marché manquantes dans les règles d’éligibilité

Si vous utilisez des règles d’inclusion dynamique pour appliquer la disponibilité du marché, configurez explicitement le comportement pour les valeurs vides. **[!UICONTROL Correspondance des attributs de profil]** et **[!UICONTROL Correspondance des paramètres]** par défaut sur **[!UICONTROL Ignorez cette règle de filtrage]** lorsque la valeur correspondante est vide.

Pour une restriction de marché requise, choisissez une alternative intentionnelle, telle que **[!UICONTROL Ne pas afficher de résultats pour ce critère]** ou **[!UICONTROL Utiliser une valeur statique]** qui représente un marché de secours approuvé. Testez également la sauvegarde et le comportement de contenu par défaut. Une valeur marchande manquante ne doit pas supprimer silencieusement une restriction d’éligibilité.

Voir [Utilisation de règles d’inclusion dynamiques et statiques](/help/main/c-recommendations/c-algorithms/use-dynamic-and-static-inclusion-rules.md).

## Configurer le comportement de secours pour les marchés fragmentés

Un marché peut avoir trop peu de contenu éligible ou de données comportementales pour remplir la conception. Déterminez ce que les visiteurs doivent voir dans cette situation.

### Recommandations de sauvegarde

La fonctionnalité de sauvegarde intégrée utilise les produits les plus consultés sur l’ensemble du site. Les recommandations de sauvegarde ne sont donc pas regroupées par marché de la même manière que l’algorithme principal.

Pour que les sauvegardes restent appropriées à un marché donné, suivez les pratiques suivantes :

* Utilisez la collection de marchés lorsqu’elle est prise en charge. Les recommandations de sauvegarde utilisent la collection sélectionnée pour l’activité.
* Select **[!UICONTROL Appliquez des règles d’inclusion aux recommandations de sauvegarde]** lorsque ces règles appliquent l’éligibilité de marché.
* Conservez les exclusions globales pertinentes.
* Testez les produits qui apparaissent réellement comme des sauvegardes pour chaque marché. Les sauvegardes ne doivent pas assouplir une restriction de marché requise simplement pour remplir plus de créneaux.

Si les règles d’éligibilité laissent trop peu d’éléments de sauvegarde, la conception peut toujours être insuffisamment remplie ou revenir au contenu par défaut. Le contenu de la sauvegarde ne garantit pas un jeu de résultats complet.

### Rendu partiel et contenu par défaut

Le tableau suivant montre le résultat de chaque combinaison des options **[!UICONTROL Rendu de conception partiel]** et **[!UICONTROL Afficher le contenu de sauvegarde]**.

| [!UICONTROL Rendu de conception partiel] | [!UICONTROL Afficher le contenu de sauvegarde] | Résultats |
|---|---|---|
| Désactivé | Désactivé | Si les recommandations principales ne peuvent pas remplir la conception, le contenu par défaut s’affiche à la place. |
| Activé | Désactivé | La conception s’affiche avec les recommandations disponibles et peut contenir un espace vide. |
| Activé | Activé | Dans la mesure du possible, les sauvegardes remplissent les emplacements restants. Si les règles d’inclusion laissent trop peu de sauvegardes, le rendu de la conception est partiel. S’il n’existe aucune recommandation principale et que les règles d’inclusion ne laissent aucune sauvegarde, le contenu par défaut s’affiche. |
| Désactivé | Activé | Dans la mesure du possible, les sauvegardes remplissent les emplacements restants. Si les règles d’inclusion laissent trop peu de sauvegardes pour remplir la conception, le contenu par défaut s’affiche à la place. |

Choisissez une conception qui tolère des résultats partiels ou fournissez du contenu par défaut pour le marché. Voir [Créer des critères](/help/main/c-recommendations/c-algorithms/create-new-algorithm.md#content) et [Utiliser une recommandation de sauvegarde](/help/main/c-recommendations/c-algorithms/backup-recs.md).

## Test avant le lancement

Testez l’expérience complète plutôt que seulement l’audience ou la règle de catalogue.

Pour chaque marché, vérifiez les points suivants :

* Un visiteur reçoit l’expérience attendue et uniquement les produits éligibles.
* Un visiteur qui change de marché reçoit les résultats du nouveau marché.
* Un visiteur avec un marché manquant ou non reconnu reçoit une offre de secours prévue et aucun produit du mauvais marché.
* Un produit appartenant à plusieurs marchés correspond comme prévu.
* Un marché contenant peu de données ou un petit catalogue se comporte comme configuré pour les sauvegardes, le rendu partiel et le contenu par défaut.
* Les sauvegardes restent éligibles au marché lorsque les critères principaux renvoient trop peu d’éléments.
* Une modification de la disponibilité du produit atteint les recommandations du planning dont vous avez besoin.
* Pour les environnements, le groupe d’hôtes de la requête et l’environnement sélectionné pour la prévisualisation sont tous deux corrects.

Si un jeu de résultats est vide ou plus petit que prévu, vérifiez la valeur marchande dans la requête ou le profil, les attributs de catalogue, l’environnement sélectionné, l’appartenance à la collection, les règles d’inclusion, les données comportementales et les paramètres de sauvegarde. Si aucune de ces approches ne correspond à votre situation, contactez votre équipe de compte Adobe ou votre équipe d’implémentation.
