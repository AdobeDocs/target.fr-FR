---
keywords: résolution des problèmes;questions fréquentes;FAQ;forum aux questions;cibles;audiences
description: Consultez les questions fréquentes sur le ciblage d’expérience et les audiences utilisées dans les activités Adobe [!DNL Target].
title: Où puis-je trouver des questions/réponses sur les cibles et les audiences ?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: f829bd4a-852a-4eb1-85d1-89e74c14b37e
TQID: https://experienceleague.adobe.com/WI8A9wqYpjiCCUABg5cBxJ92WwFLYN7qM-0DeYkrxOk
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1019'
ht-degree: 20%
---
# FAQ sur le ciblage et les audiences {#targets-audiences-faq}

>[!BEGINSHADEBOX]

**Sur cette page :** Trouvez des réponses aux questions fréquentes sur le ciblage d’expérience et les audiences dans [!DNL Adobe Target].

>[!ENDSHADEBOX]

Les questions suivantes sont fréquemment posées sur le ciblage d’expérience et les audiences, ainsi que sur la manière dont [!DNL Target] évalue les valeurs utilisées pour les cibler.

## Évaluation des URL et des valeurs {#evaluate}

+++ Comment [!DNL Target] évalue-t-il les URL dans le ciblage ?

[!DNL Target] évalue les URL différemment selon que le ciblage des URL d’audience est utilisé lors de la création d’une activité ou le ciblage des URL est utilisé lors de la création d’une audience.

Tenez compte de l’URL suivante :

`http://www.example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`

**Ciblage des URL d’audience**

Pour appliquer le ciblage des URL d’audience lors de la création d’une activité, sur la page **[!UICONTROL Expériences]** (première étape de l’un des trois workflows guidés en trois étapes), cliquez sur l’icône **[!UICONTROL Configurer]** ( ![Icône Configurer](/help/main/assets/icons/Setting.svg) ), cliquez sur **[!UICONTROL Diffusion de page]**, puis spécifiez l’URL souhaitée.

![URL de diffusion de la page](/help/main/c-target/c-troubleshooting-targets-and-audiences/assets/activity-url.png)

Le ciblage des URL d’audience recherche une correspondance d’URL exacte. Si l&#39;URL correspond, [!DNL Target] ne prend pas en compte une logique supplémentaire. Dans l’URL ci-dessus, si l’activité est définie pour se déclencher sur `www.example.com`, l’URL correspond aux URL suivantes, car le ciblage des URL d’audience est indépendant de la requête :

* `www.example.com?query=something`
* `www.example.com?query=anything`
* `www.example.com?query=nothing&qa=true&stuff=random&product=shoes&height=superTall`

Outre le ciblage de l’audience sur l’URL, des valeurs spécifiques pouvant figurer dans la requête peuvent également être spécifiées.

Le ciblage des URL d’audience et le ciblage des URL ajoutés via **[!UICONTROL Règles de modèle]** sont évalués en tant que ciblage d’URL (voir Ciblage d’URL ci-dessous).

**Ciblage des URL**

Pour appliquer le ciblage d’URL, lors de la création d’une audience, faites glisser **[!UICONTROL Pages du site]** et déposez-la dans le volet **[!UICONTROL Créer des audiences]**, cliquez sur **[!UICONTROL Pages du site]**, sélectionnez une option dans la première liste déroulante (**[!UICONTROL Page actuelle]**, **[!UICONTROL Page précédente]** ou **[!UICONTROL Page de destination]**), sélectionnez **[!UICONTROL URL]** dans la deuxième liste déroulante, spécifiez un évaluateur, puis spécifiez l’URL souhaitée.

![Pages du site > Page actuelle > URL](/help/main/c-target/c-troubleshooting-targets-and-audiences/assets/site-url.png)

Le ciblage des URL transforme l’URL en un ensemble de règles à évaluer :

* URL = `example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`
* Domaine = `example.com`
* Chemin = `path1/path2/path3`
* Requête = `queryStringParam1=test123&queryStringParam2=test7`

+++

+++ Lors de la création de chaînes d’URL complexes, [!DNL Target] évalue-t-il l’URL entière ?

Si le même nom de paramètre est utilisé plusieurs fois dans une chaîne d’URL, HTTP prend en compte le premier nom de paramètre et ignore les paramètres suivants portant le même nom.

Par exemple, dans la chaîne URL suivante :

`https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438&Category=C000047`

la première instance du paramètre `Category` est évaluée et le deuxième paramètre `Category` est ignoré.

Une bonne pratique consiste à associer plusieurs valeurs à une seule catégorie, comme illustré ci-dessous :

`https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438,C000047`

+++

+++ Comment [!DNL Target] compare-t-il des chaînes qui représentent des nombres ?

Les chaînes qui représentent des nombres (les nombres à virgule flottante sont également pris en charge) sont considérées comme des nombres. Si la partie gauche et la partie droite des expressions égales peuvent être analysées par un nombre, les deux parties sont considérées comme des nombres et non comme des chaînes.

Par exemple :

| Valeur | Critères de ciblage | Résultats |
| --- | --- | --- |
| 1.0 | est égal à 1 | true |
| 1 | equalsIgnoreCase 1.0 | true |
| 1,230 | est égal à 1 | true |
| 1,500 | est égal à 1,5 | true |
| 1,200 | est inférieur à 2 | true |
| 2 | est supérieur à 3.0 | false |
| 045 | est égal à 45 | true |

Les nombres écrits en notation scientifique sont toujours comparés sous forme de chaînes. Par exemple, « 4e-2 » est uniquement égal à « 4e-2 ». Il n&#39;est pas *pas* égal à « 0,04 ».

+++

## Audiences et profils {#audiences-profiles}

+++ Lors de la création d’audiences, pourquoi des audiences préconfigurées sous la bibliothèque [!DNL Target] se trouvent-elles sous d’autres catégories ?

Les audiences préconfigurées de la catégorie Bibliothèque Target sont des audiences héritées, également présentes dans d’autres catégories. À titre d’exemple, l’audience héritée Bibliothèque Target > Nouveaux visiteurs a un équivalent mis à jour : Profil du visiteur > Nouveau visiteur.

Il est recommandé d’utiliser les nouvelles audiences, car elles améliorent les performances. Certains clients peuvent utiliser des audiences préconfigurées héritées, elles n’ont donc pas été supprimées de l’interface [!DNL Target].

+++

+++ Pourquoi les noms pour la même audience dans [!DNL Target], Adobe Audience Manager (AAM) et la bibliothèque d’audiences dans les services principaux diffèrent-ils ?

Les noms d’audience dans [!DNL Target] sont uniques. Toutefois, dans [!DNL AAM] et [!DNL Audience Library], le même nom peut être utilisé pour plusieurs audiences (si elles se trouvent dans des dossiers différents). Lorsque [!DNL Target] rencontre un nom d’audience qui correspond à une audience [!DNL AAM] ou [!DNL Audience Library], [!DNL Target] ajoute « #&lt;number> » au nom.

Par exemple, les audiences suivantes peuvent s’afficher : « Utilisateurs de PC » (dans [!DNL AAM]) et « Utilisateurs de PC #1 » (dans [!DNL Target]).

+++

+++ Pourquoi ne puis-je pas renommer une audience ?

Certaines audiences [!DNL Target] sont prédéfinies, telles que « Nouveaux visiteurs » et « Visiteurs récurrents ». Les utilisateurs ne peuvent pas renommer ces audiences prédéfinies.

+++

+++ Pourquoi tous les paramètres de profil ne s’affichent-ils pas dans l’interface utilisateur [!DNL Target] ?

[!DNL Target] est limitée à 50 attributs de profil uniques par appel de mbox. Si plus de 50 attributs de profil doivent être transmis à [!DNL Target], transmettez-les à l’aide de la méthode API **[!UICONTROL Mise à jour du profil]**. Pour plus d&#39;informations, voir [Mise à jour du profil](https://developers.adobetarget.com/api/#authentication-tokens).

+++

+++ Pourquoi les modifications apportées aux audiences créées via l’API ne sont-elles pas répercutées dans l’interface utilisateur [!DNL Target] ?

Contrairement aux offres et aux scripts de profil, les modifications apportées par l’API aux audiences créées via [!DNL Target Standard] ne sont actuellement pas resynchronisées avec l’interface utilisateur [!DNL Target].

+++

## Expériences et trafic {#experiences-traffic}

+++ Comment savoir de quelle manière le trafic sera divisé entre les audiences ?

Par défaut, le trafic est divisé uniformément entre les expériences. Cependant, des cibles de pourcentage peuvent être spécifiées pour chaque expérience. Dans ce cas, un nombre aléatoire est généré et utilisé pour choisir l’expérience à afficher. Les pourcentages obtenus peuvent ne pas correspondre exactement aux cibles spécifiées, mais davantage de trafic signifie que les expériences sont fractionnées plus près des objectifs cibles.

+++

+++ Quelle expérience s’affiche si un utilisateur remplit les conditions requises pour une activité contenant plusieurs expériences avec plusieurs audiences admissibles ?

L’utilisateur est qualifié pour la première expérience/audience qui s’affiche sur la page **[!UICONTROL Target]** de l’activité.

Supposons, par exemple, que l’expérience/audience classe Windows comme expérience A, iOS comme expérience B et la Californie comme expérience C. Un utilisateur californien utilisant un appareil Windows est éligible à la fois à l’Experience A (audience Windows) et à l’Experience C (audience Californie). L’expérience A s’affiche pour cet utilisateur, car elle figure dans la liste au-dessus de l’expérience C sur la page **[!UICONTROL Target]**.

+++

+++ Pourquoi les visiteurs voient-ils des expériences pour une activité AP qu’ils ne devraient pas voir ?

Les activités Automated Personalization sont évaluées une seule fois par session. Si des sessions actives se sont qualifiées pour une expérience particulière et que de nouvelles offres y ont été ajoutées depuis, les utilisateurs voient le nouveau contenu ainsi que les offres précédemment affichées. Les utilisateurs et utilisatrices précédemment qualifiés pour ces expériences les voient toujours pendant la durée de la session. Pour évaluer cela à chaque visite de page, modifiez le type d’activité Ciblage d’expérience (XT) .

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-troubleshooting-targets-and-audiences-troubleshooting-targets-and-audiences.md}}
