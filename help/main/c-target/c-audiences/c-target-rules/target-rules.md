---
keywords: ciblage;catégories target;conditions target;gestionnaire d’audience;paramètres de profil personnalisés;profil du visiteur;paramètres utilisateur personnalisés;règles target
description: Découvrez comment utiliser des catégories (par exemple, navigateur, zone géographique, réseau, système d’exploitation, profil du visiteur) pour cibler le contenu.
title: Quelles sont les catégories pour les audiences ?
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
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '388'
ht-degree: 49%
---
# Prise en main des catégories pour les audiences

Vous pouvez cibler plusieurs attributs de catégorie à l’aide de [!DNL Adobe Target]. Pour créer des règles de ciblage (ou des groupes) pour chaque attribut, faites glisser et déposez les attributs de votre choix dans le volet du Créateur d’audience.

![Attributs pour les audiences](/help/main/c-target/c-audiences/assets/attributes.png)

Lorsqu’une catégorie spécifique est sélectionnée, vous pouvez appliquer une ou plusieurs conditions de ciblage. Par exemple, dans la catégorie Géo, définissez une règle comme Ville=San Francisco. L’ajout de plusieurs valeurs crée une condition OU. Le visiteur doit correspondre uniquement à l’une des valeurs pour satisfaire à la condition de ciblage. Pour les conditions ET sur le même paramètre, créez une cible d’expression personnalisée.

Une fois une règle créée, cliquez sur **[!UICONTROL Terminé]**. Une synthèse de la règle s’affiche en regard du lien de ciblage pour le niveau ciblé.

Vous pouvez affiner davantage une règle en ajoutant d’autres conditions ou en créant des règles supplémentaires dans d’autres catégories. Par exemple, vous ne pouvez cibler que les utilisateurs Firefox de San Francisco qui accèdent à votre site à partir de Google. Définissez la catégorie **[!UICONTROL Geo]** pour cibler les utilisateurs de San Francisco, la catégorie **[!UICONTROL Browser]** pour cibler les utilisateurs à l’aide de Firefox et la catégorie **[!UICONTROL Sources de trafic]** pour cibler les utilisateurs provenant de **[!UICONTROL De Google]**. Les règles créées dans les catégories sont combinées avec l’opérateur AND.

Pour créer des règles de ciblage complexes qui incluent des opérations OU dans plusieurs catégories, créez une cible d’expression.

Vous pouvez également cibler des paramètres de profil personnalisés et des paramètres `user.`. Lors de l’ajout d’une audience, faites glisser et déposez **[!UICONTROL Profil du visiteur]**, puis choisissez le paramètre que vous souhaitez utiliser pour cibler votre activité. Si le paramètre souhaité ne s’affiche pas, il n’a pas été déclenché par une mbox.

Utilisez la zone de recherche pour effectuer des recherches dans votre liste d’**[!UICONTROL audiences]**. Vous pouvez effectuer une recherche sur une partie du nom de l’audience ou placer une chaîne spécifique entre guillemets.

Vous pouvez trier la liste **[!UICONTROL Audience]** par nom d’audience ou par date de sa dernière modification. Pour trier par nom ou date, cliquez sur l’en-tête de la colonne, puis choisissez d’afficher les audiences par ordre croissant ou décroissant.

## Vidéo de formation : création d’audiences ![Badge de tutoriel](/help/main/assets/tutorial.png)

Cette vidéo fournit des informations sur l’utilisation des catégories d’audiences.

* Créer des audiences
* Définir des catégories d’audiences

>[!VIDEO](https://video.tv.adobe.com/v/3507772?captions=fre_fr)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-target-rules.md}}
