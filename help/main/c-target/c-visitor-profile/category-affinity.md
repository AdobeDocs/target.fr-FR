---
keywords: affinité, affinité catégorielle
description: Découvrez l’affinité catégorielle dans [!DNL Adobe Target] qui capture automatiquement les catégories visitées par un utilisateur, puis calcule l’affinité de l’utilisateur pour la catégorie afin qu’elle puisse être ciblée et segmentée sur .
title: Qu’Est-Ce Que L’Affinité Catégorielle ?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 9478a7fb-e4b5-46d9-be73-b72cb99c3e5e
TQID: https://experienceleague.adobe.com/B5H-MhD005gmDbRErDOmfifwk-WIsOubWUYpQagRKgU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '961'
ht-degree: 16%
---
# Affinité catégorielle {#category-affinity}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment l’affinité de catégorie capture les catégories vues par un visiteur, comment le score d’affinité est calculé et comment cibler les visiteurs en fonction de ce score.

>[!ENDSHADEBOX]

La fonctionnalité d&#39;affinité de catégorie dans [!DNL Adobe Target] capture automatiquement les catégories d&#39;un site visité par un utilisateur, puis calcule l&#39;affinité de l&#39;utilisateur pour chaque catégorie, afin qu&#39;il puisse être ciblé et segmenté sur. L’affinité catégorielle permet de s’assurer que le contenu est ciblé sur les visiteurs les plus susceptibles d’agir sur ces informations.

## Quand utiliser l’affinité catégorielle {#when-to-use}

L’activité d’un visiteur ou d’une visiteuse au cours d’une session (par exemple, quelle catégorie est consultée le plus souvent) peut être utilisée à des fins de ciblage lors de visites ultérieures. Chaque page de catégorie qu’un visiteur ou une visiteuse consulte au cours d’une session est capturée et la catégorie « préférée » du visiteur ou de la visiteuse est calculée en fonction d’un modèle de récence et de fréquence. Ensuite, chaque fois que le visiteur revient sur la page d’accueil, la zone d’image principale peut être ciblée de manière à afficher le contenu associé à la catégorie préférée de cet utilisateur.

Par exemple, un vendeur en ligne d’instruments de musique souhaite cibler les promotions de ventes de guitares basse sur les visiteurs qui ont déjà exprimé leur intérêt pour les guitares par le passé. L’affinité catégorielle permet de créer des offres qui s’affichent uniquement pour les visiteurs présentant cette affinité catégorielle.

## Transmettre les informations d&#39;affinité de catégorie à [!DNL Target] {#pass-category-information}

Chaque fois qu&#39;un utilisateur visite le site, les paramètres de profil spécifiques au visiteur sont enregistrés dans la base de données [!DNL Target]. Ces données sont liées au cookie de l’utilisateur. Un paramètre utile est `user.categoryId`, un paramètre mbox affecté à une page de produit. Quand le visiteur continue sa navigation sur le site ou revient pour une nouvelle session, les catégories de produits qu’il consulte peuvent être enregistrées. Les informations de catégorie peuvent également être enregistrées en les transmettant de l’une des manières suivantes :

* Comme paramètre de mbox `user.categoryId` dans toute mbox (y compris une mbox imbriquée).
* En tant que paramètre d’URL `user.categoryId`.
* Dans [!DNL Target], les paramètres de page sont associés à une mbox globale.

Consultez le représentant de compte pour plus d’informations.

Séparez les catégories par une virgule pour inclure un élément dans plusieurs catégories. Par exemple :

* `user.categoryId=clothing,shoes,nike,running,nike clothing,nike shoes,nike running shoes`

En fonction de la fréquence et de la récence des visites dans les catégories de produits, l’affinité catégorielle (le cas échéant) d’un utilisateur est enregistrée. L’affinité catégorielle peut être utilisée pour cibler des populations pour des activités.

Utilisez `user.categoryAffinities[]` dans un script de profil pour renvoyer un tableau des affinités renseignées par un visiteur. Pour plus d&#39;informations, voir [user.categoryAffinities sous Objets et méthodes dans Attributs de profil](/help/main/c-target/c-visitor-profile/profile-parameters.md#objects).

>[!IMPORTANT]
>
>L’attribut `user.categoryId` utilisé pour l’algorithme d’affinité de catégorie est distinct de l’attribut `entity.categoryId` utilisé pour les recommandations de produit et de contenu [!DNL Adobe Target Recommendations]&#39;. `user.categoryId` est nécessaire pour effectuer le suivi de la catégorie préférée d&#39;un utilisateur. `entity.categoryId` est nécessaire pour baser les recommandations sur la catégorie de la page ou de l’élément actif. Transmettez les deux valeurs à [!DNL Target] pour utiliser les deux fonctionnalités.

## Algorithme d&#39;affinité catégorielle {#algorithm}

L’algorithme d’affinité catégorielle fonctionne comme suit :

* Dix points pour la première catégorie consultée
* Cinq points pour chaque catégorie sur laquelle l’utilisateur a cliqué après le premier
* Lorsqu’un utilisateur clique sur une nouvelle catégorie, 1 est soustrait de toutes les catégories ayant précédemment fait l’objet d’un clic
* Si une catégorie a déjà fait l’objet d’un clic (vue), cliquer de nouveau dessus ne soustrait pas 1 de toutes les autres catégories
* Si vous cliquez sur une sixième nouvelle catégorie, la catégorie notée la plus basse des cinq premières catégories est retirée du calcul.
* À la fin de la session, toutes les valeurs sont divisées par 2

>[!NOTE]
>
>Lorsque plusieurs catégories sont transmises au cours d’un seul appel de mbox, l’ordre des catégories dans `categoryAffinities` n’est pas garanti. Une catégorie arbitraire est enregistrée en premier et reçoit un score de 10.

### Exemple : algorithme d’affinité catégorielle {#algorithm-example}

Au cours de la première session, un utilisateur consulte la catégorie `mens-clothing`, puis `accessories`, puis `jewelry` et enfin `accessories`. Lorsque la session se termine et que l’utilisateur revient ultérieurement sur le site, les scores sont divisés par deux :

| Catégorie | Score à la fin de la session | Calcul | Score après réduction de moitié |
| --- | --- | --- | --- |
| `accessories` | 9 | +5 - 1 + 5 | 4.5 (9/2) |
| `mens-clothing` | 8 | +10 - 1 - 1 | 4 (8/2) |
| `jewelry` | 5 | +5 | 2.5 (5/2) |

Au cours de la session suivante, l’utilisateur consulte ensuite, dans l’ordre, `jewelry`, `accessories`, `beauty`, `shoes` et `womens-clothing`. Lorsque la session se termine et que l’utilisateur revient ultérieurement sur le site, les scores sont à nouveau divisés par deux :

| Catégorie | Score à la fin de la session | Calcul | Score après réduction de moitié |
| --- | --- | --- | --- |
| `accessories` | 6.5 | 4,5 + 5 - 1 - 1 - 1 | 3.3 (6.5/2) |
| `womens-clothing` | 5 | +5 | 2.5 (5/2) |
| `jewelry` | 4.5 | 2,5 + 5 - 1 - 1 - 1 | 2.3 (4.5/2) |
| `shoes` | 4 | +5 - 1 | 2 (4/2) |
| `beauty` | 3 | +5 - 1 - 1 | 1.5 (3/2) |

La catégorie `mens-clothing` est supprimée après le dernier clic de `womens-clothing`, en tant que catégorie ayant le score le plus bas avec un score de 1 (4 - 1 - 1 - 1).

## Utiliser l’affinité catégorielle pour le ciblage {#targeting}

Utilisez une audience d&#39;affinité catégorielle pour le ciblage dans une activité.

### Créer une audience pour utiliser l&#39;affinité catégorielle {#create-audience}

Créez l’audience pour cibler les visiteurs en fonction des catégories qu’ils consultent le plus souvent.

1. Choisissez l’une des options suivantes :

   * **Créer une audience :** Dans la liste **[!UICONTROL Audiences]**, cliquez sur **[!UICONTROL Créer une audience]**.
   * **Copiez une audience existante :** dans la liste **[!UICONTROL Audiences]**, placez le curseur sur l’audience souhaitée, puis cliquez sur l’icône **[!UICONTROL Copier]**. La copie peut ensuite être modifiée pour créer une audience similaire.

1. Saisissez un nom d’audience descriptif.

1. Cliquez sur **[!UICONTROL Ajouter une règle]** > **[!UICONTROL Profil du visiteur]**.

1. Dans la liste déroulante **[!UICONTROL Profil du visiteur]**, sélectionnez **[!UICONTROL Affinité catégorielle]**.

   ![Profil du visiteur > Affinité catégorielle](assets/affinity.png)

1. Select la catégorie souhaitée : Catégorie préférée, Première catégorie, Deuxième catégorie, Troisième catégorie, Quatrième catégorie ou Cinquième catégorie. Les options « Catégorie préférée » et « Première catégorie » sont équivalentes.

   ![Affinité catégorielle > Catégorie](assets/affinity-category.png)

1. Choisissez l’évaluateur : Contient (non-respect de la casse), Ne contient pas (non-respect de la casse) ou Est égal à.

1. Spécifiez chaque nouvelle valeur sur une ligne distincte (par exemple, « chaussures »).

1. Cliquez sur **[!UICONTROL Enregistrer]**.

### Utiliser l&#39;audience d&#39;affinité catégorielle dans une activité {#use-in-activity}

Les audiences d’affinité catégorielle peuvent être utilisées dans n’importe quelle activité. Au cours du workflow guidé en trois étapes, à l’étape **[!UICONTROL Cible]**, choisissez l’audience souhaitée.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-category-affinity.md}}
