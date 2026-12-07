---
keywords: script de profil;attributs de script de profil;bonnes pratiques de script de profil;déboguer;débogage;scripts;scripts de profil;attributs;attribut;paramètre
description: Découvrez les attributs spécifiques au visiteur, stockés dans le profil du visiteur, pour fournir des informations sur ce dernier, qui peuvent être utilisées dans vos activités Adobe [!DNL Target].
title: Que sont les attributs de profil ?
feature: Audiences
role: User, Developer
level: Intermediate, Experienced
exl-id: 6c689629-bbd3-461e-9a68-5b16d4eb4250
TQID: https://experienceleague.adobe.com/jW4BCxf12N2GRN4ZsxNR1xBd0upkEc-FjuTEQ4KvKis
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '2439'
ht-degree: 53%
---
# Attributs de profil {#profile-attributes}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez les attributs de profil spécifiques au visiteur dans [!DNL Adobe Target], comment créer et déboguer des scripts de profil, ainsi que les bonnes pratiques et la référence JavaScript pour les scripts.

>[!ENDSHADEBOX]

Les attributs de profil dans [!DNL Adobe Target] sont des paramètres spécifiques au visiteur. Ces attributs sont stockés dans le profil du visiteur pour fournir des informations sur le visiteur qui peuvent être utilisées dans les activités.

Un profil utilisateur contient des informations démographiques et comportementales sur le visiteur d’une page web. Ces informations peuvent inclure l’âge, le genre, les produits achetés, la dernière heure de la visite, etc. [!DNL Target] utilise ces informations pour personnaliser le contenu diffusé à ce visiteur. Lorsqu’un visiteur parcourt le site web ou revient pour une autre session, les attributs de profil enregistrés peuvent être utilisés pour cibler le contenu ou consigner des informations pour le filtrage de segments.

## Types d’attributs de profil {#attribute-types}

Les types suivants d’attributs de profil sont disponibles :

| Type de paramètre | Description |
|--- |--- |
| mbox | Transmis directement au moyen du code de page lors de la création de la mbox. Voir [Transmettre des paramètres à une mbox globale](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html?lang=fr){target=_blank}.<P>**Remarque** : [!DNL Target] est limité à 50 attributs de profil uniques par appel de mbox. Si plus de 50 attributs de profil doivent être transmis à [!DNL Target], transmettez-les à l’aide de la méthode **[!UICONTROL API de mise à jour du profil]**. Pour plus d&#39;informations, voir [Mettre à jour les profils](https://experienceleague.adobe.com/docs/target-dev/developer/api/profile-apis/profile-api-overview.html?lang=fr){target=_blank}. |
| Profil | Défini directement avec un extrait de code JavaScript. Ces extraits peuvent stocker les totaux en cours, tel que le total des dépenses d’un client ou d’une cliente. Ils sont exécutés pour chaque requête de mbox. Voir [Scripts de profil](#profile-scripts). |

## Scripts de profil {#profile-scripts}

Définissez un attribut de script de profil avec son extrait de code JavaScript associé. Les scripts de profil capturent les attributs du visiteur au cours de plusieurs visites. Il s’agit d’extraits de code définis dans [!DNL Target] à l’aide d’une forme de JavaScript côté serveur. Par exemple, un script de profil peut capturer la fréquence à laquelle un visiteur visite le site, et la date de sa dernière visite.

Les scripts de profil sont différents des paramètres de profil. Les paramètres de profil capturent des informations sur les visiteurs grâce à l’implémentation du code mbox de [!DNL Target].

### Création d’un script de profil {#create}

Créez un script de profil pour capturer un attribut de visiteur avec un fragment de code JavaScript. Les scripts de profil sont disponibles sous l’onglet **[!UICONTROL Audiences]** dans l’interface [!DNL Target].

1. Cliquez Sur **[!UICONTROL Audiences]** > **[!UICONTROL Scripts De Profil]**.

   ![Onglet Scripts de profil](/help/main/c-target/c-visitor-profile/assets/create-script.png)

1. Choisissez l’une des options suivantes :

   * **Créez un script de profil :** Cliquez sur **[!UICONTROL Créer un script]**, puis écrivez le script.

     ![Boîte de dialogue Créer un script de profil](/help/main/c-target/c-visitor-profile/assets/profile-script.png)

   * **Copiez un script de profil existant :** Dans la liste **[!UICONTROL Scripts de profil]**, cliquez sur le menu avancé du script souhaité, puis cliquez sur **[!UICONTROL Dupliquer]**. La copie peut ensuite être modifiée pour créer un script de profil similaire.

     ![Boîte de dialogue Créer un script de profil](/help/main/c-target/c-visitor-profile/assets/profile-script-2.png)

### Exécution des scripts de profil {#how-scripts-run}

Les scripts de profil exécutent des « catchers » d’attribut de profil pour chaque requête d’emplacement. Lorsqu’une requête d’emplacement est reçue, [!DNL Target] détermine quelle activité doit exécuter et afficher le contenu approprié à cette activité et à cette expérience. [!DNL Target] effectue également le suivi de la réussite de l’activité et exécute tous les scripts de profil pertinents. Ce processus permet de suivre les informations relatives à la visite, telles que le lieu, l’heure et le nombre de fois qu’un visiteur a accédé au site, s’il a déjà effectué des achats, etc. Ces informations sont ensuite ajoutées au profil du visiteur pour mieux suivre l’activité de ce visiteur sur le site.

Les attributs de script de profil contiennent les balises `user.` insérées avant le nom de l’attribut. Par exemple :

```
if (mbox.name == 'Track_Interest') { 
    if (profile.get('model') == "A5" &&; profile.get('subcat') == "KS6") { 
        return (user.get('A5KS6') || 0) + 1; 
    } 
}
```

Gardez à l’esprit les informations suivantes :

* Reportez-vous aux attributs de script de profil (y compris lui-même) dans le code avec `user.get('parameterName')`.
* Enregistrez les variables susceptibles d’être sélectionnées lors de la prochaine exécution du script (dans la requête de mbox suivante) avec `user.setLocal('variable_name', 'value')`. Référencez la variable avec `user.getLocal('variable_name')`. Ce processus est utile dans les situations qui nécessitent la date et l’heure de la dernière demande.

  Ces valeurs persistent comme un script de profil, mais elles ne sont accessibles que dans le script dans lequel elles ont été définies.

* Les paramètres et les valeurs respectent la casse. Respectez la casse des paramètres et valeurs reçus au cours de l’activité ou du test.
* Voir la référence [JavaScript pour les paramètres de profil de script](#javascript-reference) pour plus d’informations sur la syntaxe JavaScript.
* Le paramètre reste dans le profil après désactivation du script. Les utilisateurs dont les profils contiennent déjà un paramètre utilisé dans l’audience d’une activité sont inclus dans cette activité.
* Les scripts de profil ne peuvent pas être supprimés lorsqu’ils sont utilisés dans une activité.
* Ajout d’une remarque indiquant que la création de scripts de profil dépendants qui utilisent le résultat d’un script de profil dans un autre script n’est pas recommandée. L’ordre d’exécution du script de profil n’est pas garanti.

### Cartes d’informations de script de profil {#info-cards}

Les cartes pop-up d’informations sur le script de profil, similaires aux cartes d’informations d’offre, affichent les activités qui font référence au script de profil sélectionné, ainsi que d’autres métadonnées. Pour ouvrir une carte, cliquez sur l’icône **[!UICONTROL Info]** du script de profil souhaité dans la liste (**[!UICONTROL Audiences]** > **[!UICONTROL Scripts de profil]**).

L&#39;onglet **[!UICONTROL Informations du script]** contient le nom, la description et le code de script du script de profil.

![Carte d’informations du script de profil](assets/profile_script_info_card.png)

L’onglet **[!UICONTROL Utilisation du script]** affiche les audiences et les activités qui font référence au script de profil sélectionné. Cliquez sur **[!UICONTROL Afficher tous les détails]** pour l&#39;ouvrir.

![Carte d’informations du script de profil > Onglet Utilisation du script](assets/profile_script_info_card_usage_tab.png)

>[!NOTE]
>
>L’onglet **[!UICONTROL Utilisation du script]** n’affiche pas les activités qui font référence au script de profil sélectionné dans les situations suivantes :
>
> * L’activité est à l’état **[!UICONTROL Brouillon]**.
> * Le contenu ou l’offre utilisé dans l’activité utilise des variables de script (une offre insérée au sein de l’activité ou une offre dans la bibliothèque d’offres).

### Scripts de profil désactivés par Target {#disabled}

Désactivation automatique des scripts de profil par [!DNL Target], par exemple si leur exécution est trop longue ou s’ils contiennent trop d’instructions.

Lorsqu’un script de profil est désactivé, une icône d’alerte jaune ![image profile_script_invalid](assets/profile_script_invalid.png) s’affiche en regard du script de profil dans l’interface utilisateur de Target, comme illustré ci-dessous :

Passez la souris sur l’icône pour afficher les détails de l’erreur, comme illustré ci-dessous :

![image profile_script_hover](assets/profile_script_hover.png)

Voici quelques-unes des raisons qui poussent généralement le système à désactiver les scripts de profil :

* Une variable non définie est référencée.
* Une valeur incorrecte est référencée. Cette erreur survient généralement lors du référencement de valeurs d’URL et d’autres données saisies par l’utilisateur sans validation correcte.
* Trop d’instructions JavaScript sont utilisées. [!DNL Target] est limité à 2 000 instructions JavaScript par script, mais cette limite ne peut pas être calculée en lisant manuellement le JavaScript. Par exemple, Rhino traite tous les appels de fonction et les « nouveaux » appels comme 100 instructions. Tout appel à une fonction utilise 100 instructions. Par ailleurs, le nombre d’instructions peut aussi dépendre de la taille des données saisies, telles les valeurs d’URL.
* Les éléments mis en surbrillance dans la section [bonnes pratiques](#best) ne sont pas suivis.

## Bonnes pratiques {#best}

Les instructions suivantes permettent d’écrire des scripts de profil simplifiés qui échouent de manière satisfaisante, de sorte que les scripts soient traités sans forcer un arrêt du script système. Ces lignes directrices sont le fruit de bonnes pratiques qui se sont avérées efficaces et doivent être appliquées parallèlement aux principes et recommandations de la communauté de développement des rhinocéros.

### Écrire des scripts simples {#write-simple}

* Définissez la valeur actuelle du script sur une variable locale dans le script utilisateur, puis définissez un basculement sur une chaîne vide.
* Validez la variable locale en vérifiant qu’il ne s’agit pas d’une chaîne vide.
* Utilisez des fonctions de manipulation de type chaîne plutôt que des expressions régulières.
* Utilisez des boucles for limitées au lieu des boucles for ou while ouvertes.
* Veillez à ce que les scripts de profil restent petits et aussi simples que possible.
* Évitez les expressions régulières ou utilisez uniquement des expressions régulières simples. Même des expressions simples peuvent nécessiter de nombreuses instructions d’évaluation.
* Dans une expression regex, un point étoile n’est presque jamais nécessaire au début (par exemple : `/.*match/`, `/a|.*b/`). La recherche regex commence à partir de toutes les positions dans une chaîne (sauf si elle est liée à `^`). Par conséquent, le point-étoile est déjà sous-entendu. L’exécution d’un script peut être interrompue si une expression regex de ce type est mise en correspondance avec des données d’entrée suffisamment longues (qui peuvent ne pas dépasser quelques centaines de caractères).
* Évitez les approches récursives.
* Si les scripts de profil deviennent trop complexes, pensez à utiliser des [jetons de réponse](/help/main/administrating-target/response-tokens.md).

### Respecter les limites {#limits}

Les scripts de profil peuvent exécuter un nombre limité d’instructions. Compter le nombre d’instructions n’est pas évident, mais les scripts supérieurs à 2 000 instructions sont automatiquement désactivés.

| Limite | Valeur |
| --- | --- |
| Caractères dans un script | Ne pas dépasser 1 300 |
| Itérations de boucle dans un script | Ne pas dépasser 50 |
| Instructions JavaScript par script | Ne pas dépasser 2 000. Consultez [Scripts de profil désactivés par Target](#disabled) pour savoir comment les instructions sont comptabilisées. |
| Instructions JavaScript au total | [!DNL Adobe] recommande moins de 5 000 |
| Scripts de profil actifs | Ne doit pas dépasser 300 |

Gardez à l’esprit non seulement les performances d’un script, mais également les performances combinées de tous les scripts. Chaque script est exécuté à chaque appel de mbox. Par conséquent, exécutez uniquement le nombre de scripts nécessaire.

### Échecs de test et de gestion {#test-failures}

* Scripts de profil de test de performance avant de les ajouter à [!DNL Target]. Tous les scripts de profil s’exécutent dans chaque requête de mbox. Si les scripts de profil ne s’exécutent pas correctement, l’exécution des requêtes de mbox est plus longue, ce qui peut avoir un impact sur le trafic et la conversion.
* Si tout échoue, encapsulez le script dans un try/catch.

Pour plus d’informations, consultez la documentation sur le moteur JS Rhino.

## Déboguer les scripts de profil {#debug}

>[!NOTE]
>
>Utiliser [!DNL console.log] dans un script de profil ne permet pas de produire la valeur du profil, car les scripts de profil s’exécutent côté serveur.

Les méthodes suivantes permettent de déboguer les scripts de profil :

* **Ajoutez des scripts de profil en tant que jetons de réponse :** Dans [!DNL Target], cliquez sur **[!UICONTROL Administration]**, sur **[!UICONTROL Jetons de réponse]**, puis activez le script de profil pour le débogage.

  Chaque fois qu&#39;une page du site comportant [!DNL Target] est chargée, une partie de la réponse de [!DNL Target] contient la valeur du script de profil donné, comme illustré ci-dessous :

  ![image debug_profile_script_1](assets/debug_profile_script_1.png)

* **Utilisez l’outil de débogage mboxTrace :** Cette méthode nécessite un jeton d’autorisation qui peut être généré en cliquant sur **[!UICONTROL Target]** > **[!UICONTROL Administration]** > **[!UICONTROL Implémentation]** > **[!UICONTROL Générer un jeton d’autorisation]** dans la section **[!UICONTROL Outils de débogage]**.

  Ajoutez ensuite ces deux paramètres à l’URL de la page après le « ? » : `mboxTrace=window&authorization=YOURTOKEN`.

  L’ajout de ces paramètres fournit un peu plus d’informations que le jeton de réponse, car il affiche un instantané avant exécution et un instantané après exécution du profil. Elle affiche également tous les profils disponibles.

  ![image debug_profile_script_2](assets/debug_profile_script_2.png)

## Capturer des données à partir d’une couche de données {#data-layer}

Les scripts de profil ne peuvent pas lire directement une page, y compris une page qui réside dans une couche de données, car ils sont exécutés côté serveur. Les données doivent être transmises par le biais d’une requête de mbox ou d’autres [méthodes de transfert de données dans Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=fr){target=_blank}. Une fois que les données se trouvent dans [!DNL Target], les scripts de profil peuvent les lire, sous la forme de paramètre de mbox ou de profil.

## Référence JavaScript pour les paramètres de profil de script {#javascript-reference}

Des connaissances de base de JavaScript sont nécessaires pour utiliser efficacement les paramètres de profil de script. Cette section sert de référence rapide pour cette fonctionnalité.

Les paramètres de profil de script se trouvent sous l’onglet mbox/profiles. Vous pouvez écrire des programmes JavaScript qui renvoient n’importe quel type de JavaScript (chaîne, entier, tableau, etc.).

### Exemples de paramètres de profil de script {#examples}

**Name :** *user.recency*

```
var dayInMillis = 3600 * 24 * 1000;
if (mbox.name == 'orderThankyouPage') {
    user.setLocal('lastPurchaseTime', new Date().getTime());
}
var lastPurchaseTime = user.getLocal('lastPurchaseTime');
if (lastPurchaseTime) {
    return ((new Date()).getTime() - lastPurchaseTime) / dayInMillis;
}
```

Crée une variable pour la mesure du jour en millisecondes. Si le nom de la mbox est `orderThankyouPage`, définissez un attribut de profil utilisateur local (invisible) nommé `lastPurchaseTime` pour montrer la valeur de la date et de l’heure actuelles. La valeur de la dernière heure d’achat est lue et, si elle est définie, [!DNL Target] renvoie le temps écoulé depuis le dernier achat, divisé par le nombre de millisecondes par jour (ce qui donne le nombre de jours depuis le dernier achat).

**Name :** *user.frequency*

```
var frequency = user.get('frequency') || 0;
if (mbox.name == 'orderThankyouPage') {
    return frequency + 1;
}
```

Crée une variable appelée `frequency`, en l’initialisant à la valeur précédente ou à 0, en l’absence de valeur précédente. Si le nom de la mbox est `orderThankyouPage`, la valeur incrémentée est renvoyée.

**Name :** *user.monetaryValue*

```
var monetaryValue = user.get('monetaryValue') || 0;
if (mbox.name == 'orderThankyouPage') {
    return monetaryValue + parseInt(mbox.param('orderTotal'));
}
```

Crée une variable appelée `monetaryValue`, en recherchant la valeur actuelle d’un visiteur donné (ou la valeur 0 s’il n’y avait aucune valeur précédente). Si le nom de la mbox est `orderThankyouPage`, la nouvelle valeur monétaire est renvoyée en ajoutant la précédente et la valeur du `orderTotal` paramètre transmis à la mbox.

**Nom :** adobeQA

```
if (page.param("adobeQA"))
     return page.param("adobeQA");
else if (page.param("adobeqa"))
     return page.param("adobeqa");
else if (mbox.param("adobeQA"))
     return mbox.param("adobeQA");
```

Crée une variable appelée `adobeQA` pour effectuer le suivi d’un utilisateur pour [AQ d’activité](/help/main/c-activities/c-activity-qa/activity-qa.md).

### Objets et méthodes {#objects}

Les objets et méthodes suivantes peuvent être référencés par des paramètres de profil de script :

| Objet ou méthode | Détails |
| --- | --- |
| `page.url` | URL actuelle |
| `page.protocol` | Protocole utilisé pour la page (http, https). |
| `page.domain` | Domaine d’URL actuel (avant la première barre oblique). Par exemple `www.acme.com`, dans `http://www.acme.com/categories/men_jeans?color=blue&size=small`. |
| `page.query` | Chaîne de requête de la page active. Tout ce qui suit le « ? ». Par exemple `blue&size=small`, dans `http://www.acme.com/categories/mens_jeans?color=blue&size=small`. |
| `page.param('<par_name>')` | Valeur du paramètre indiqué par `<par_name>`. Par exemple, pour l’URL `http://www.google.com/search?hl=en& q=what+is+asdf&btnG=Google+Search`, `page.param('hl')` renvoie « en ». |
| `page.referrer` | Le même ensemble d’opérations que ci-dessus s’applique au référent et à la destination (par exemple, referrer.url est l’adresse URL du référent). |
| `landing.url`, `landing.protocol`, `landing.query`, et `landing.param` | Semblable à celle de la page, mais pour la page de destination.<P>Pour que l’URL de la page de destination fonctionne comme prévu, définissez : `context` > `browser` > `host`. |
| `mbox.name` | Nom de la mbox active. |
| `mbox.param('<par_name>')` | Un paramètre de mbox par le nom donné dans la mbox active. |
| `profile.get('<par_name>')` | Paramètre du profil utilisateur créé par le client par nom `<par_name>`. Par exemple, si l’utilisateur ou l’utilisatrice définit un paramètre de profil nommé « gender », la valeur peut être extraite à l’aide de « profile.gender ». Renvoie la valeur de « `profile.<par_name>` » définie pour le visiteur actuel ou la visiteuse actuelle ; renvoie la valeur null si aucune valeur n’a été définie. Notez que `profile.get(<par_name>)` a la qualité d’un appel de fonction. |
| `user.get('<par_name>')` | Renvoie la valeur de « `user.<par_name>` » définie pour le visiteur actuel ou la visiteuse actuelle ; renvoie la valeur null si aucune valeur n’a été définie. |
| `user.categoryAffinity` | Renvoie le nom de la meilleure catégorie. |
| `user.categoryAffinities` | Renvoie un tableau avec les catégories les plus appropriées. |
| `user.isFirstSession` | Renvoie « true » s’il s’agit de la première session du visiteur. |
| `user.browser` | Renvoie l’agent utilisateur dans l’en-tête HTTP. Par exemple, une cible d’expression ne peut cibler que les utilisateurs de Safari : `if (user.browser != null && user.browser.indexOf('Safari') != -1) { return true; }` |

### Opérateurs courants {#operators}

Tous les opérateurs JavaScript standard sont présents et utilisables. Les opérateurs JavaScript peuvent être utilisés sur des chaînes et des nombres (et sur d’autres types de données). Aperçu rapide :

| Opérateur | Description |
| --- | --- |
| `==` | Indique l’égalité. Est définie sur vrai lorsque les opérandes des deux côtés sont égaux. |
| `!=` | Indique l’inégalité. Est définie sur vrai lorsque les opérandes de part et d’autre ne sont pas égaux. |
| `<` | Indique que la variable à gauche est inférieure à la variable à droite. Est évalué sur false si les variables sont égales. |
| `>` | Indique que la variable à gauche est supérieure à la variable à droite. Est évalué sur false si les variables sont égales. |
| `<=` | Même que `<` sauf si les variables sont égales, elles seront évaluées sur vraies. |
| `>=` | Même que `>` sauf si les variables sont égales, elles seront évaluées sur vraies. |
| `&&` | Applique « ET » de manière logique aux expressions à gauche et à droite - est uniquement vrai lorsque les deux côtés sont vrais (faux dans le cas contraire). |
| `\|\|` | Applique « OU » de manière logique aux expressions à gauche et à droite - est uniquement vrai que si l’un des côtés est vrai (faux dans le cas contraire). |
| `//` | Vérifie si la source contient tous les éléments provenant de la cible booléenne (source Array, cible Array).<br>`//` extrait la sous-chaîne de la cible (correspondant à regexp) et la décode `Array/*String*/ decode(String encoding, String regexp, String target)`.<br>La fonctionnalité prend également en charge l&#39;utilisation de valeurs de chaîne constantes, de regroupement (`condition1 \|\| condition2) && condition3`) et d&#39;expressions régulières (`/[^a-z]$/.test(landing.referring.url)`). |

## Vidéo de formation {#training-video}

+++ Scripts de profil

Cette vidéo contient des informations sur l’utilisation et la création de scripts de profil :

* Explication du concept de script de profil
* Explication de la différence entre un script de profil et un paramètre de profil
* Création d’un script de profil simple
* Utilisation du menu Jeton disponible pour accéder aux options disponibles
* Activation et désactivation des scripts de profil

>[!VIDEO](https://video.tv.adobe.com/v/3507909?captions=fre_fr)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-profile-parameters.md}}
