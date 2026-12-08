---
keywords: paramètres personnalisés;paramètres personnalisés target;targetpageparams;ciblage des paramètres mbox
description: Découvrez comment transmettre des paramètres personnalisés à [!DNL Adobe Target] pour une utilisation dans les audiences.
title: Puis-je cibler les visiteurs et visiteuses en fonction de paramètres personnalisés ?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: f0669888-6b9e-4738-9ed4-0418ea56fffa
TQID: https://experienceleague.adobe.com/IiMsTLXIYWfd8vXInIfyQtFZ4RDNTe28bPfvqFgi77U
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
source-wordcount: '572'
ht-degree: 11%
---
# Paramètres personnalisés {#custom-parameters}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer une audience basée sur des paramètres personnalisés transmis à [!DNL Adobe Target] et ce qu’il faut prendre en compte lors de leur ciblage.

>[!ENDSHADEBOX]

Les paramètres personnalisés sont des paramètres mbox dans [!DNL Adobe Target]. Tous les paramètres de mbox transmis aux mbox, ou transmis avec la fonction `targetPageParams`, apparaissent dans la catégorie **[!UICONTROL Personnalisé]** à utiliser dans les audiences. Pour plus d’informations, voir [Transmettre des paramètres à une mbox globale](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html?lang=fr){target=_blank}.

Lors de la création d’une audience personnalisée basée sur un paramètre mbox, `mboxParameter` n’invite plus `mboxName`. Le nom de la mbox est à présent facultatif. Cette modification permet d’utiliser des paramètres provenant de plusieurs mbox ou de référencer un paramètre qui n’a pas encore été enregistré sur le serveur Edge.

## Créer une audience basée sur un paramètre personnalisé {#create}

Créez l’audience pour cibler les visiteurs en fonction de la valeur d’un paramètre mbox, quelle que soit la mbox qui le transmet.

1. Dans l’interface [!DNL Target], cliquez sur **[!UICONTROL Audiences]** > **[!UICONTROL Créer une audience]**.

1. Nommez l’audience et ajoutez une description facultative.

1. Faites glisser **[!UICONTROL Personnalisé]** dans le volet du créateur d’audiences, puis sélectionnez le paramètre de votre choix de l’une des manières suivantes :

   * Select un nom de paramètre de la liste, commencez à saisir les premiers caractères du nom du paramètre ou saisissez le nom complet du paramètre.
   * Si le nom de la mbox est connu, mais pas le nom du paramètre, utilisez la liste déroulante **[!UICONTROL Filtrer par]** pour filtrer sur une mbox connue en transmettant le paramètre souhaité.

   Quelle que soit la méthode de sélection, il n’existe aucun lien entre la mbox et le paramètre . L’audience fonctionne en fonction du paramètre sur toutes les mbox qui transmettent ce paramètre. Si une audience existante est modifiée, le critère de filtrage s’affiche avec le nom de mbox fourni lors de la création.

   >[!NOTE]
   >
   >La mbox sélectionnée dans la liste déroulante **[!UICONTROL Filtrer par]** n’est pas enregistrée lors de la création de l’activité. Cette option filtre uniquement les paramètres en fonction de la mbox sélectionnée.

1. Sélectionnez un évaluateur :

   * Pour comparer des valeurs : contient (non-respect de la casse), ne contient pas (non-respect de la casse), est égal à, n’est pas égal à, est supérieur à, est supérieur ou égal à, est inférieur à, est inférieur ou égal à, commence par, se termine par.
   * Pour vérifier si un paramètre ou sa valeur existe : Paramètre présent, Paramètre absent, Valeur de paramètre présente, Valeur de paramètre absente, Paramètre ou valeur absent.

   ![Audience de paramètre personnalisé](assets/custom.png)

1. Saisissez chaque valeur sur une nouvelle ligne.

1. (Facultatif) Configurez des règles supplémentaires pour l’audience.

1. Cliquez sur **[!UICONTROL Done]** (Terminé).

## Carte de définition d’audience {#definition-card}

La carte pop-up des détails de la définition [&#128279;](/help/main/c-target/c-audiences/audiences.md#section_11B9C4A777E14D36BA1E925021945780) de l’audience affiche le nom du paramètre dans la section **[!UICONTROL Règles]**. Il n’y a aucune référence à la mbox utilisée pour le filtrage.

>[!NOTE]
>
>Pour les audiences personnalisées créées avant la version [!DNL Target] 18.5.1 (22 mai 2018), les noms de mbox ne s’affichent pas dans la carte pop-up de définition de l’audience. Enregistrez à nouveau l’audience personnalisée pour afficher le nom de la mbox dans la carte.

## Considérations {#considerations}

* Les audiences et les activités sont évaluées pour une mbox spécifique. Par exemple, si la mbox globale transmet un certain paramètre, mais pas la mbox régionale, l’activité ou le ciblage d’audience pour ce paramètre n’est pas qualifié pour sur la mbox régionale.
* Le ciblage n’est pas évalué sur les paramètres de mbox internes, tels que mboxPC, mboxSession, mbox3rdPartyId, mboxMCSDID, mboxMCAVID, mboxMCGVID, mboxCount, mboxId et mboxVersion.

## Vidéo de formation {#training-video}

+++ Création d’audiences

Cette vidéo contient des informations sur l’utilisation des catégories d’audience :

* Créer des audiences
* Définir des catégories d’audiences

>[!VIDEO](https://video.tv.adobe.com/v/3507772?captions=fre_fr)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-custom-parameters.md}}
