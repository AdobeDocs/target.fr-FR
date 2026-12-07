---
keywords: pages du site;pages du site cible;ciblage;page actuelle;page actuelle cible;page précédente;page précédente cible;page de destination;page de destination cible;en-tête http
description: Découvrez comment cibler les visiteurs et visiteuses qui utilisent [!DNL Adobe Target] et qui se trouvent sur une page spécifique de votre site.
title: Puis-je cibler les visiteurs en fonction des pages du site ?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 4c770b7b-775f-4483-aced-43f18a9a68c1
TQID: https://experienceleague.adobe.com/ROMKabnbH3yE-W61IQk9CtNpKMg7zA6-qdxu272EVOI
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
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '967'
ht-degree: 9%
---
# Pages du site {#site-pages}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment cibler les visiteurs d’une audience en fonction de la page qu’ils consultent, de la page d’où ils viennent, de la page sur laquelle ils ont accédé ou de l’en-tête HTTP de la requête.

>[!ENDSHADEBOX]

La catégorie [!UICONTROL Pages du site] du créateur d’audiences cible les visiteurs qui utilisent [!DNL Adobe Target] et qui accèdent à une page spécifique d’un site.

## Créer une audience qui cible les pages du site {#create}

Créez l’audience pour cibler les visiteurs en fonction des pages qu’ils visitent ou des informations figurant dans l’en-tête HTTP de leur requête.

1. Dans l’interface [!DNL Target], cliquez sur **[!UICONTROL Audiences]** > **[!UICONTROL Créer une audience]**.

1. Nommez l’audience et ajoutez une description facultative.

1. Glissez-déposez **[!UICONTROL Pages du site]** dans le volet du créateur d’audiences.

   ![Audience par pages du site](assets/target_site_pages.png)

1. Cliquez sur la liste déroulante **[!UICONTROL Select]**, sélectionnez l’une des options décrites dans [Options de page du site](#site-page-options), puis configurez la règle selon vos besoins.

   Les options et les évaluateurs disponibles dans les listes déroulantes suivantes de la règle varient en fonction de l’option sélectionnée. L’illustration suivante présente les options disponibles si **[!UICONTROL Page actuelle]** est choisie :

   ![Page Actuelle](assets/current-page.png)

1. (Facultatif) Configurez des règles supplémentaires pour l’audience.

1. Cliquez sur **[!UICONTROL Done]** (Terminé).

## Options de page du site {#site-page-options}

Les options suivantes sont disponibles dans la liste déroulante initiale lorsque **[!UICONTROL Select]** est sélectionné.

| Option | Cibles | Options de la deuxième liste déroulante |
| --- | --- | --- |
| **[!UICONTROL Page Actuelle]** | Page consultée par l’utilisateur. | **[!UICONTROL URL]**, **[!UICONTROL Domaine]**, **[!UICONTROL Requête]**, **[!UICONTROL Sous-domaine]**, **[!UICONTROL Domaine De Niveau Supérieur]**, **[!UICONTROL Chemin]**, **[!UICONTROL Fragment de hachage (#)]** |
| **[!UICONTROL Page Précédente]** | Page que l’utilisateur affichait avant de cliquer sur la page active. | **[!UICONTROL URL]**, **[!UICONTROL Domaine]**, **[!UICONTROL Requête]**, **[!UICONTROL Sous-Domaine]**, **[!UICONTROL Domaine De Niveau Supérieur]**, **[!UICONTROL Chemin]** |
| **[!UICONTROL Page De Destination]** | Première page que le visiteur voit lorsqu’il accède au site. | **[!UICONTROL URL]**, **[!UICONTROL Domaine]**, **[!UICONTROL Requête]**, **[!UICONTROL Sous-domaine]**, **[!UICONTROL Domaine De Niveau Supérieur]**, **[!UICONTROL Chemin]**, **[!UICONTROL Fragment de hachage (#)]** |
| **[!UICONTROL En-tête HTTP]** | Informations contenues dans l’en-tête HTTP de la requête [!DNL Target]. | En-têtes HTTP répertoriés dans [En-tête HTTP](#http-header) |

Pour plus d&#39;informations sur la façon dont [!DNL Target] évalue les URL, consultez [FAQ sur les cibles et les audiences](/help/main/c-target/c-troubleshooting-targets-and-audiences/troubleshooting-targets-and-audiences.md).

### Page précédente {#previous-page}

L’utilisateur doit cliquer de la page précédente à la page actuelle pour que la page soit suivie. La page précédente n’est pas suivie si l’utilisateur saisit une nouvelle URL dans le navigateur. Le contenu réel de cette page dépend de la conception du site. Par exemple, si la page en cours affiche des informations sur un produit spécifique, la page précédente peut être une page de catégorie sur laquelle le visiteur sélectionne l’élément spécifique (par exemple, une page contenant plusieurs caméras d’un certain type) ou la page d’accueil qui mène à la dernière page.

### Page de destination {#landing-page}

La page de destination est la première page que le visiteur voit lorsqu’il accède au site. Par exemple, si le visiteur clique sur un lien Google menant à une page de catégorie, la page de catégorie devient la page d’entrée. Si le lien mène à la page d’accueil, alors la page d’accueil est la page de destination. La page de destination est mémorisée pour la session du visiteur, de sorte que le ciblage plus profond sur le site peut être basé sur la page de destination du visiteur au cours de cette session.

>[!NOTE]
>
>L’objet `landing.url` est réinitialisé au changement d’un sous-domaine ou au remplacement d’URL directe.

### En-tête HTTP {#http-header}

Cette option évalue les informations contenues dans l&#39;en-tête HTTP de la requête [!DNL Target]. Par exemple, si l’en-tête HTTP contient des informations de langue, une règle contenant la condition `Accept-Language: es` cible les visiteurs et visiteuses qui accèdent à la page en espagnol.

+++ En-têtes HTTP disponibles

**[!UICONTROL Accept]**, **[!UICONTROL Accept-Charset]**, **[!UICONTROL Accept-Encoding]**, **[!UICONTROL Accept-Language]**, **[!UICONTROL Authorization]**, **[!UICONTROL Cache-Control]**, **[!UICONTROL Connection]**, **[!UICONTROL Content-Length]**, **[!UICONTROL Content-MDS]**, **[!UICONTROL Content-Type]**, **[!UICONTROL Date]**, **[!UICONTROL Expect]**, **[!UICONTROL De]**, **[!UICONTROL Hôte]**, **[!UICONTROL If-Match]**, **[!UICONTROL If-Modified-Since]**, **[!UICONTROL If-None-Match]**, **[!UICONTROL If-Range]**, **[!UICONTROL If-Unmodified-Since]**, **[!UICONTROL Max-Forwards]**, **[!UICONTROL Pragma]**, **[!UICONTROL Proxy-Authorization]**, **[!UICONTROL Plage]**, **[!UICONTROL Référent]**, **[!UICONTROL TE]**, **[!UICONTROL Mise à niveau]**, **[!UICONTROL Agent-utilisateur]**, **[!UICONTROL Via]** et **[!UICONTROL Avertissement]**

+++

### Domaine et requête {#domain-query}

Si **[!UICONTROL Page actuelle]**, **[!UICONTROL Page précédente]** ou **[!UICONTROL Page de destination]** est choisie, les options **[!UICONTROL Domaine]** et **[!UICONTROL Requête]** sont disponibles. Tenez compte des points suivants lors du choix de ces options :

* **Domaine :** domaine complet de la page. Lors de la spécification d’un domaine, la bonne pratique consiste à utiliser « contains ». Par exemple, « Domaine égal à facebook.com » n’accepte ni `m.facebook.com` ni `www.facebook.com`. « Le domaine contient facebook.com » accepte toute variante de facebook.com.
* **Requête :** contenu de l’URL après le premier point d’interrogation (?).

  `foo.html?e0a72cb2a2c7`

### Paramètres de requête et en-têtes définis par l’utilisateur {#user-defined}

Les audiences de pages de site peuvent également être créées à l’aide d’un « paramètre de requête défini par l’utilisateur » ou d’un « en-tête défini par l’utilisateur ». Utilisez un :

* Paramètre de requête si la règle sélectionnée par l’utilisateur est **[!UICONTROL Page actuelle]**, **[!UICONTROL Page de destination]** ou **[!UICONTROL Page précédente]**
* En-tête si la règle sélectionnée par l’utilisateur est un en-tête HTTP

## Résolution des problèmes {#ts}

* Pour que les audiences de la page de destination fonctionnent correctement, le paramètre `mboxReferrer` doit être défini pour les requêtes (pour l’API de diffusion, le paramètre `context.address.referringUrl`) que la bibliothèque JavaScript at.js extrait de la page à l’aide de l’attribut `document.referrer`. Cet attribut `HTMLDocument` renvoie l’URI de la page à partir de laquelle l’utilisateur a navigué. La valeur de cet attribut est une chaîne vide lorsque l&#39;utilisateur accède directement à la page (non par un lien, mais par exemple via un signet).

  Si ce comportement ne correspond pas aux exigences, envisagez d’effectuer l’une des actions suivantes :

  * Transmettez [les paramètres de mbox](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html?lang=fr){target=_blank} à [!DNL Target] à utiliser à des fins de ciblage.
  * Utilisez une [activité de test A/B](/help/main/c-activities/t-test-ab/test-ab.md) au lieu d’une activité de page de destination. Les activités de test A/B ne changent pas d’expérience pour le même visiteur.
  * Utilisez plutôt un [profil de visiteur](/help/main/c-target/c-audiences/c-target-rules/visitor-profile.md).

* Lors de l’utilisation d’évaluateurs « commence/se termine par » sur des chaînes contenant des virgules, ces chaînes sont évaluées sous la forme d’un tableau de valeurs, dans lequel chaque valeur séparée par une virgule est évaluée. Par exemple, la valeur `Accept-Language: en,zh;q=0.9,en-IN;q=0.8,zh-CN;q=0.7` pour un en-tête est éligible pour des conditions telles que :

  * commence par zh,
  * commence par en,
  * se termine par 0,7,
  * se termine par 0,8.

## Vidéo de formation {#training-video}

+++ Création d’audiences

Cette vidéo contient des informations sur l’utilisation des catégories d’audience :

* Créer des audiences
* Définir des catégories d’audiences

>[!VIDEO](https://video.tv.adobe.com/v/3507772?captions=fre_fr)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-site-pages.md}}
