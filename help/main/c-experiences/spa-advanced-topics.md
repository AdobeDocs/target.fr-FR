---
keywords: spa vec;getOffers;applyOffers;A4T;diffusion de page;vues
description: Découvrez comment récupérer des vues avec des données de profil à jour, utiliser A4T et configurer les paramètres de diffusion de page pour le VEC SPA [!DNL Target] d’Adobe.
title: Rubriques avancées du VEC SPA
feature: Visual Experience Composer (VEC)
role: User, Developer
level: Experienced
exl-id: df418dc5-f41a-4094-b463-18e1a050c898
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
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 1379069678c1705b3268c68de6c1999878eebd78
workflow-type: tm+mt
source-wordcount: '1327'
ht-degree: 2%
---
# Rubriques avancées du VEC SPA {#spa-advanced-topics}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment récupérer des vues avec des données de profil à jour, utiliser Analytics for Target (A4T) et configurer les paramètres de diffusion de page pour le VEC SPA.

>[!ENDSHADEBOX]

## Récupérer des vues avec des données de profil à jour {#getoffers-applyoffers}

Avec at.js 2.x, toutes les vues et actions sont mises en cache au chargement du site, de sorte que les actions suivantes de l’utilisateur ne déclenchent pas d’appels au serveur pour récupérer les offres. Pour récupérer les vues qui dépendent des données de profil les plus récentes, que les actions ultérieures de l&#39;utilisateur pourraient avoir modifiées, appelez `getOffers()` et `applyOffers()` avec les dernières données d&#39;audience ou de profil.

+++ Exemple : une SPA de télécommunications

Par exemple, une société de télécommunications possède une SPA qui utilise at.js 2.x et qui a les objectifs suivants :

* Pour un utilisateur déconnecté ou anonyme, affichez la dernière promotion de l’entreprise, telle qu’une offre principale « Premier mois gratuit » sur `http://www.telecom.com/home`.
* Pour un utilisateur connecté, affichez une offre promotionnelle de mise à niveau aux utilisateurs dont les contrats arrivent, par exemple « Vous êtes éligible pour un téléphone gratuit ! ». on `http://www.telecom.com/loggedIn/home`.

Les développeurs nomment les vues et appellent `triggerView()` comme suit :

* Pour `http://www.telecom.com/home`, le nom de la vue est « Déconnecté(e) de l’accueil » et `triggerView("Logged Out Home")` est appelé.
* Pour `http://www.telecom.com/loggedIn/home`, le nom de la vue est « Connecté à l’accueil » et `triggerView("Logged In Home")` est appelé lors du changement d’itinéraire.

Les spécialistes marketing exécutent les activités A/B suivantes dans le compositeur d’expérience visuelle :

* Une activité A/B avec l’offre « Premier mois gratuit » pour les audiences avec le paramètre « `loggedIn= false` », affichée sur `http://www.telecom.com/home`, où le nom de la vue est Déconnecté de l’accueil.
* Une activité A/B avec le statut « Vous êtes éligible pour recevoir un téléphone gratuit ! » offre, pour les audiences avec le paramètre « `loggedIn=true` », affichée sur `http://www.telecom.com/loggedIn/home`, où le nom de la vue est Connecté à l&#39;accueil.

Tenez compte du flux d’utilisateurs suivant :

1. Un utilisateur déconnecté anonyme accède à la page.
1. Avec at.js 2.x, le paramètre « `loggedIn = false` » est transmis au chargement de la page pour récupérer toutes les vues des activités actives qui remplissent les critères pour ce paramètre.
1. at.js 2.x récupère la vue d’accueil déconnectée et l’action qui affiche l’offre « Premier mois libre », et les stocke dans le cache.
1. Lorsque `triggerView("Logged Out Home")` est appelée, l&#39;offre « Premier mois libre » est récupérée à partir du cache et affichée sans appel au serveur.
1. L’utilisateur clique sur **Connexion** et fournit des informations d’identification.
1. Le site web est une SPA, donc aucune page ne se charge complètement. L&#39;utilisateur est acheminé vers `http://www.telecom.com/loggedIn/home`.

Le problème se produit à ce stade. Le code qui appelle `triggerView("Logged In Home")` est placé sur le changement d&#39;itinéraire. Il indique à at.js 2.x de récupérer la vue et les actions du cache, mais la seule vue du cache est Déconnecté(e) de l’accueil. La vue d’accueil connectée doit être récupérée pour afficher la mention « Vous êtes éligible pour un téléphone gratuit ! » offre. En outre, toutes les actions suivantes sont effectuées du point de vue de la connexion. Elles doivent donc également générer des offres personnalisées pour les utilisateurs connectés.

Les fonctions `getOffers()` et `applyOffers()` d’at.js 2.x résolvent ce problème :

```javascript
adobe.target.getOffers({
  request: {
  prefetch: {
    "views": [
      {
        "parameters": {
          "loggedIn": true
        },
      }
    ]
  },
});
```

Transmettez la réponse de `getOffers()` à `applyOffers()`. Toutes les vues et actions associées à « loggedIn = true », puis mettent à jour le cache at.js. En d’autres termes, at.js 2.x récupère les vues, actions et offres avec les données d’audience les plus récentes à la demande.

+++

## Analytics for Target (A4T) {#spa-a4t}

at.js 2.x prend en charge A4T pour les SPA via la fonction `triggerView()`, à condition qu’Adobe Analytics et le service d’identification des visiteurs d’Experience Cloud soient implémentés. Le diagramme suivant montre le flux et le tableau décrit chaque étape.

![Flux cible](/help/main/c-experiences/assets/atjs-spa-flow.png)

| Étape | Description |
| --- | --- |
| 1 | `triggerView()` est appelé dans la SPA pour effectuer le rendu d’une vue et appliquer les actions qui modifient les éléments visuels associés à la vue. |
| 2 | Le contenu ciblé pour la vue est lu à partir du cache. |
| 3 | Le contenu ciblé est révélé le plus rapidement possible, sans scintillement du contenu par défaut. |
| 4 | Une demande de notification est envoyée au magasin de profils cible pour comptabiliser le visiteur dans l’activité et incrémenter les mesures. |
| 5 | Les données Analytics sont envoyées aux serveurs de collecte de données. |
| 6 | Les données cibles sont associées aux données Analytics par le biais du SDID et traitées dans le stockage de rapports Analytics. Les données Analytics peuvent ensuite être affichées dans Analytics et Target par le biais de rapports A4T. |

>[!NOTE]
>
>Pour éviter d&#39;envoyer une notification à Adobe Analytics pour le comptage d&#39;impressions à chaque fois qu&#39;une vue est déclenchée, transmettez `{page: false}` à la fonction `triggerView()`. Cette option évite le décompte exagéré des impressions lorsqu’une vue est déclenchée plusieurs fois pour un composant dont le rendu est constamment renouvelé. Par exemple :
>
>`adobe.target.triggerView("PRODUCTS-PAGE-2", {page:false})`

## Paramètres de diffusion de page pour le VEC SPA {#page-delivery-settings}

Les paramètres de **[!UICONTROL Diffusion de page]** configurent les règles qui déterminent à quel moment une activité [!DNL Target] est qualifiée et exécutée pour une audience. Pour les ouvrir à partir du workflow de création d’activité guidée en trois étapes du compositeur d’expérience visuelle, accédez à l’étape **[!UICONTROL Expériences]**, puis cliquez sur **[!UICONTROL Configurer]** (icône d’engrenage) > **[!UICONTROL Diffusion de page]**.

![Boîte de dialogue Options de diffusion de page](/help/main/c-experiences/assets/page-delivery.png)

Avec les paramètres de **[!UICONTROL Diffusion de page]** affichés ci-dessus, une activité [!DNL Target] est qualifiée et exécutée lorsqu’un visiteur arrive directement sur `https://www.adobe.com/fr` *ou* sur toute URL contenant `https://www.adobe.com/fr/products`. Cette configuration fonctionne pour toute application multi-pages dans laquelle chaque interaction avec la page appelle un rechargement de page, car at.js récupère ensuite les activités qui remplissent les critères pour l’URL à laquelle l’utilisateur accède.

Les SPA fonctionnent différemment. Par conséquent, les paramètres de **[!UICONTROL Diffusion de page]** doivent être configurés de manière à permettre l’application de toutes les actions aux vues définies dans l’activité du VEC SPA.

### Exemple de cas d’utilisation

Dans cet exemple, les modifications suivantes ont été apportées :

![Panneau Modifications du SPA VEC](/help/main/c-experiences/assets/page-delivery-example.png)

* La couleur d&#39;arrière-plan a été modifiée dans la vue d&#39;accueil, située sous l&#39;URL `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/`.
* La couleur du bouton a été modifiée dans la vue Produits, située sous l’URL `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`.

Imaginez le cas où les paramètres **[!UICONTROL Diffusion de page]** incluent uniquement `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/` dans une SPA avec at.js 2.*x*.

![Boîte de dialogue Diffusion de page](/help/main/c-experiences/assets/spa-page-delivery.png)

L’illustration suivante présente le flux Target pour une requête de chargement de page dans at.js 2.*x*.

![Flux cible : demande de chargement de page at.js 2.0](/help/main/c-experiences/assets/page-load-request.png)

+++ Parcours utilisateur 1

* Un utilisateur accède directement à `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/`.
* at.js 2.*x* interroge Edge pour savoir si une activité doit s’exécuter pour cette URL.
* À l’étape 6, Edge [!DNL Target] renvoie les actions des vues Accueil et Produits afin qu’elles soient mises en cache dans le navigateur.

**Résultat** : l’utilisateur voit la couleur d’arrière-plan verte dans la vue d’accueil. Lorsque l’utilisateur accède ensuite à `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`, la couleur d’arrière-plan bleue du bouton s’affiche, car l’action est mise en cache dans le navigateur sous la vue Produits.

L’accès à la page Products n’a pas déclenché de chargement de page.

+++

+++ Parcours utilisateur 2

* Un utilisateur accède directement à `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`.
* at.js 2.*x* interroge Edge pour savoir si une activité doit s’exécuter pour cette URL.
* Aucune activité ne remplit les critères pour cette URL.
* Aucune activité n’est admissible. Aucune action ni aucune vue n’est donc mise en cache pour qu’at.js 2.*x* se déclenche.

**Résultat** : même lorsque `triggerView()` est défini pour la vue Produits et qu’une action a été effectuée sur la vue Produits dans le VEC SPA, l’action attendue ne s’affiche pas. Aucune règle dans les paramètres de **[!UICONTROL Diffusion de page]** ne comprend `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`.

+++

### Bonne pratique

Les utilisateurs et utilisatrices peuvent accéder à n’importe quelle URL d’une SPA et à n’importe quelle autre page, ce qui rend le parcours d’utilisateur difficile à gérer. Spécifiez une règle **[!UICONTROL Diffusion de page]** qui inclut l’URL de base, de sorte que la règle couvre l’intégralité de la SPA. Il n’est alors pas nécessaire de tenir compte de tous les parcours et chemins qu’un utilisateur peut emprunter pour accéder à une page sur laquelle s’exécute une activité de test A/B ou de ciblage d’expérience (XT).

Par exemple, pour résoudre le problème de l’exemple précédent, spécifiez l’URL de base dans les paramètres **[!UICONTROL Diffusion de page]**.

![Boîte de dialogue Diffusion de page](/help/main/c-experiences/assets/conclusion.png)

Avec cette règle, les actions sont appliquées à l’endroit où un visiteur accède à la SPA, puis accède à la vue Accueil ou Produits .

Chaque fois qu’une action est ajoutée à une Vue dans le VEC SPA, un message pop-up rappelle à l’utilisateur de tenir compte des règles de **[!UICONTROL Diffusion de page]**. Le message s’affiche lorsque la première action est ajoutée à une vue, pour chaque nouvelle activité, et permet de s’assurer que tous les membres de l’organisation apprennent à appliquer correctement ces règles.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-advanced-topics.md}}
