---
keywords: ciblage;catégories target;conditions target;gestionnaire d’audience;paramètres de profil personnalisés;profil du visiteur;paramètres utilisateur personnalisés;règles target
description: Découvrez comment utiliser des catégories (par exemple, navigateur, zone géographique, réseau, système d’exploitation, profil du visiteur) pour cibler le contenu.
title: Prise en main des catégories pour les audiences
feature: Audiences
role: User
level: Beginner
exl-id: 37d6435d-4139-47c5-a871-6595e089d052
TQID: https://experienceleague.adobe.com/gdwPSImsbXfvaX2Z4bL9-hGyLwo0b0q-At0fokUfYN8
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '431'
ht-degree: 11%
---
# Prise en main des catégories pour les audiences {#get-started-categories}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment cibler les visiteurs avec les catégories du créateur d’audiences, comment les règles sont combinées et comment rechercher et trier la liste des audiences.

>[!ENDSHADEBOX]

[!DNL Adobe Target] peut cibler l&#39;un des attributs de catégorie. Pour créer des règles de ciblage (ou des groupes) pour chaque attribut, faites glisser et déposez les attributs de votre choix dans le volet du créateur d’audiences.

![Attributs pour les audiences](/help/main/c-target/c-audiences/assets/attributes.png)

Lorsqu&#39;une catégorie particulière est sélectionnée, une ou plusieurs conditions de ciblage peuvent être appliquées. Par exemple, dans la catégorie **[!UICONTROL Géolocalisation]**, définissez une règle telle que City=San Francisco. Une fois une règle créée, cliquez sur **[!UICONTROL Terminé]**. Un résumé de la règle s’affiche en regard du lien de ciblage pour le niveau ciblé.

## Combinaison de conditions et de règles {#combine-rules}

Une règle peut être affinée en ajoutant d’autres conditions ou en créant des règles supplémentaires dans d’autres catégories :

* **Valeurs multiples dans une catégorie :** L’ajout de plusieurs valeurs crée une condition OR. Le visiteur doit correspondre uniquement à l’une des valeurs pour satisfaire à la condition de ciblage. Pour les conditions ET sur le même paramètre, créez une cible d’expression personnalisée.
* **Règles entre les catégories :** Les règles créées entre les catégories sont combinées avec l&#39;opérateur AND. Par exemple, pour cibler uniquement les utilisateurs Firefox de San Francisco qui accèdent au site à partir de Google, définissez la catégorie **[!UICONTROL Geo]** pour cibler les utilisateurs de San Francisco, la catégorie **[!UICONTROL Navigateur]** pour cibler les utilisateurs qui utilisent Firefox et la catégorie **[!UICONTROL Sources de trafic]** pour cibler les utilisateurs qui proviennent de **[!UICONTROL De Google]**. Pour créer des règles de ciblage complexes qui incluent des opérations OU dans plusieurs catégories, créez une cible d’expression.

## Paramètres du profil cible {#profile-parameters}

Les paramètres de profil personnalisés et les paramètres `user.` peuvent également être ciblés. Lors de l’ajout d’une audience, effectuez un glisser-déposer du **[!UICONTROL profil du visiteur]**, puis choisissez le paramètre à utiliser pour cibler l’activité. Si le paramètre souhaité ne s’affiche pas, il n’a pas été déclenché par une mbox.

## Rechercher et trier la liste des audiences {#search-sort}

Utilisez la zone de recherche pour rechercher dans la liste **[!UICONTROL Audiences]**. Une recherche peut utiliser n’importe quelle partie d’un nom d’audience ou une chaîne spécifique placée entre guillemets.

La liste **[!UICONTROL Audience]** peut être triée par nom d&#39;audience ou par la date de sa dernière modification. Pour trier par nom ou date, cliquez sur l’en-tête de colonne, puis sélectionnez pour afficher les audiences par ordre croissant ou décroissant.

## Vidéo de formation {#training-video}

+++ Création d’audiences

Cette vidéo contient des informations sur l’utilisation des catégories d’audience :

* Créer des audiences
* Définir des catégories d’audiences

>[!VIDEO](https://video.tv.adobe.com/v/3507772?captions=fre_fr)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-target-rules.md}}
