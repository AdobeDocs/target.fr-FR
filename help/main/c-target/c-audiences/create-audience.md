---
keywords: audience;règles d’audience;créer une audience;création d’audience
description: Découvrez comment créer des audiences personnalisées et les enregistrer dans la bibliothèque [!DNL Adobe Target] [!UICONTROL Audiences] pour les utiliser dans les activités.
title: Comment Créer Des Audiences ?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 59057461-d958-4d38-9725-53aacbe1f7eb
TQID: https://experienceleague.adobe.com/-t5UqbGCl2EwCyScCq1B8X9bWxQQYWSd0e7RBoUoYQg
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
source-wordcount: '544'
ht-degree: 18%
---
# Créer des audiences dans [!DNL Target] {#create-audience}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez le fonctionnement des règles d’audience et comment créer une audience ou copier une audience existante et l’enregistrer dans la bibliothèque **[!UICONTROL Audiences]**.

>[!ENDSHADEBOX]

Les audiences personnalisées enregistrées dans la bibliothèque [!DNL Adobe Target] **[!UICONTROL Audiences]** peuvent être réutilisées dans n’importe quelle activité. Une audience existante peut également être copiée et modifiée pour créer une audience similaire, et plusieurs audiences peuvent être [combinées](/help/main/c-target/combining-multiple-audiences.md).

## Fonctionnement des règles d’audience {#audience-rules}

Les audiences sont définies par des règles qui déterminent qui est inclus ou exclu d’une activité [!DNL Target]. Une définition d’audience peut inclure de multiples règles, et chaque règle peut inclure des paramètres multiples. Les définitions d’audience complexes utilisent les opérateurs booléens ET et OU pour combiner des règles et des paramètres, ce qui permet de contrôler en détail quels visiteurs du site sont comptabilisés comme des entrants dans l’activité.

| Opérateur | Un membre potentiel de l’audience est inclus en tant que participant lorsque | Exemple |
| --- | --- | --- |
| ET | Le visiteur remplit les conditions définies *all*. | Avec une règle de système d’exploitation ET une règle de navigateur, seuls les visiteurs utilisant le système d’exploitation défini *et* le navigateur défini sont inclus dans l’activité. |
| OU | Le visiteur remplit *any* seule condition définie. | Avec plusieurs règles mobiles connectées par OU, les visiteurs répondant à *n’importe lequel* des critères définis sont inclus dans l’activité. |

Les deux opérateurs booléens peuvent être mélangés pour créer des règles complexes, mais les opérateurs du même niveau de règle doivent correspondre. L’interface utilisateur applique automatiquement l’opérateur correct.

Par exemple, la règle suivante cible les visiteurs qui utilisent [!DNL Chrome] *ou* [!DNL Firefox] sur un ordinateur [!DNL Windows] :

![Création d’une audience](assets/audience_create.png)

>[!NOTE]
>
>Veillez à ne pas créer de règles qui excluent tous les membres potentiels de l’audience. Par exemple, il n’est pas possible pour une personne de consulter une page à l’aide de [!DNL Chrome] *et* [!DNL Firefox] simultanément.

## Création d’une audience {#create}

Créez une audience pour définir une fois qui doit voir une expérience et pour réutiliser cette définition dans d’autres activités de la bibliothèque **[!UICONTROL Audiences]**.

1. Cliquez sur **[!UICONTROL Audiences]** dans la barre de menus supérieure.

   ![image de la liste des audiences](assets/audiences_list.png)

1. Dans la liste **[!UICONTROL Audiences]**, choisissez l’une des options suivantes :

   * **Créer une audience :** cliquez sur **[!UICONTROL Créer une audience]**.
   * **Copier une audience existante :** Cliquez sur l’icône **[!UICONTROL Plus d’actions]** ( ![Icône Plus d’actions](/help/main/assets/icons/MoreSmallListVert.svg) ) pour l’audience à copier, puis cliquez sur **[!UICONTROL Dupliquer]**. La copie peut ensuite être modifiée pour créer une audience similaire.

1. Saisissez un nom d’audience unique et descriptif, ainsi qu’une description facultative. Les noms des audiences doivent respecter les règles suivantes :

   | Règle | Caractères |
   | --- | --- |
   | Les noms ne peuvent pas commencer par | `=  +  -  !  @` |
   | Les noms ne peuvent pas contenir les séquences de caractères suivantes | `;=  ;+  ;-  ;@  ,=  ,+  ,-  ,@  ["  "]  ['  ]'` |

1. Faites glisser et déposez les attributs de votre choix depuis la liste **[!UICONTROL Attributs]** sur la gauche vers le volet du créateur d’audiences.

   ![Glisser-déposer les attributs](assets/drag-attribute.png)

   Chaque type de règle possède ses propres paramètres. Pour plus d&#39;informations, voir [Catégories d&#39;audiences](/help/main/c-target/c-audiences/c-target-rules/target-rules.md#get-started-categories).

1. Définissez les paramètres des règles.

   Par exemple, l’audience suivante cible les visiteurs de l’Utah à l’aide du système d’exploitation [!DNL Macintosh].

   ![Audience Utah/Macintosh](assets/adience-builder.png)

1. (Facultatif) Continuez à ajouter et à définir les attributs souhaités.

   Pour créer un autre conteneur, cliquez sur **[!UICONTROL Ajouter un conteneur]** ou faites glisser un autre attribut dans le volet du créateur d’audiences. Modifiez ensuite l’opérateur (AND ou OR) dans la liste déroulante.

1. Cliquez sur **[!UICONTROL Done]** (Terminé).

   Les audiences nouvellement créées s’affichent dans la liste après un délai de traitement de quelques secondes. Si l’audience ne s’affiche pas immédiatement, recherchez-la ou actualisez la liste.

## Vidéo de formation {#training-video}

+++ Création d’audiences

Cette vidéo contient des informations sur la création d’audiences :

* Créer des audiences
* Définir des catégories d’audiences

>[!VIDEO](https://video.tv.adobe.com/v/3507772?captions=fre_fr)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-create-audience.md}}
