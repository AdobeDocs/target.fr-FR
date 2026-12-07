---
keywords: période;date de début;date de fin;dates de début/fin;période;emploi du temps target;partage de la semaine;partage de la journée;partage
description: Découvrez comment utiliser les dates et heures de début et de fin pour cibler les utilisateurs et utilisatrices qui visitent votre site au cours d’une période spécifique.
title: Puis-Je Cibler Les Visiteurs Et Visiteuses Qui Visitent Mon Site À Des Heures Spécifiques ?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 814d545d-baee-4f8b-a2ed-ed68fceaeb7f
TQID: https://experienceleague.adobe.com/EilEXJtLuzmytW8OmhGbhOTfsVxx4WuTKfT6zgmFYdc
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
source-wordcount: '520'
ht-degree: 9%
---
# [!UICONTROL Période] {#time-frame}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment cibler les visiteurs qui accèdent à un site pendant une période spécifique et comment définir des schémas récurrents avec le Partage de semaine et de journée.

>[!ENDSHADEBOX]

La catégorie [!UICONTROL Période] du créateur d’audiences ajoute des dates et heures de début et de fin dans [!DNL Adobe Target] pour cibler les utilisateurs qui visitent un site au cours d’une période spécifique. Les options Partage de semaine et de journée créent des schémas récurrents pour le ciblage des audiences.

## Créer une audience pour une période {#create}

Créez l’audience pour afficher le contenu uniquement pendant une période spécifique ou à des jours et heures spécifiques de la semaine et de la journée.

1. Dans l’interface [!DNL Target], cliquez sur **[!UICONTROL Audiences]** > **[!UICONTROL Créer une audience]**.

1. Nommez l’audience et ajoutez une description facultative.

1. Glissez-déposez **[!UICONTROL Période]** dans le volet du créateur d’audiences.

   ![image target_timeframe_dialog](assets/target_timeframe_dialog.png)

1. Spécifiez les dates et heures de **[!UICONTROL début]** et de **[!UICONTROL fin]** pour l’audience.

   Laissez la date de début vide pour démarrer le ciblage en fonction du planning de l’activité. Laissez la date de fin vide pour poursuivre le ciblage jusqu&#39;à la date et l&#39;heure de fin de l&#39;activité.

   Les dates de début et de fin peuvent également être laissées vides. Cette fonctionnalité permet d’utiliser la même audience dans plusieurs activités (sans faire de copie de l’audience) tout en contrôlant les dates de début et de fin au niveau de l’activité.

   >[!NOTE]
   >
   >Tenez compte des points suivants :
   >
   >* Le fuseau horaire des dates de début et de fin s’affiche sous la forme GMT +/- NN:NN, où NN:NN est le décalage par rapport à GMT et reflète le fuseau horaire au niveau du compte plutôt que le fuseau horaire du visiteur. Par exemple, le fuseau horaire de la Californie s’affiche sous la forme GMT -08:00.
   >
   >* Les audiences de l&#39;heure [!DNL Target] ne prennent pas en compte les modifications de l&#39;heure d&#39;été (DST). Les audiences doivent être réenregistrées manuellement pour tenir compte des modifications de l’heure d’été.

1. (Conditionnel) Cliquez sur **[!UICONTROL Définir la fréquence]** pour définir des modèles récurrents, y compris les jours de la semaine et les heures.

   ![Partage de semaine et de journée](assets/week_and_day_parting.png)

   Les options **[!UICONTROL Fréquence]** peuvent être utilisées, par exemple, pour afficher une option « Chat Now » aux visiteurs uniquement pendant les jours et heures où un centre d’appels est doté en personnel.

   Sélectionnez un ou plusieurs jours de la semaine, puis définissez les heures de début et de fin. Cliquez sur **[!UICONTROL Ajouter une fréquence]** pour spécifier des modèles supplémentaires.

   >[!NOTE]
   >
   >Le fuseau horaire pour le **[!UICONTROL Partage de la semaine et de la journée]** s’affiche sous la forme GMT +/- NN:NN, où NN:NN est le décalage par rapport à GMT et reflète le fuseau horaire au niveau du compte plutôt que le fuseau horaire du visiteur. Par exemple, le fuseau horaire de la Californie pour l’heure d’été du Pacifique s’affiche sous la forme GMT -07:00.

1. (Facultatif) Configurez des règles supplémentaires pour l’audience.

   L’étape 5 peut être répétée pour chaque règle.

1. Cliquez sur **[!UICONTROL Done]** (Terminé).

## Exemple {#example}

Grâce à la fonctionnalité d&#39;audiences ad hoc [combinées](/help/main/c-target/combining-multiple-audiences.md#combine-audiences), les utilisateurs peu dépensiers peuvent être ciblés avec du contenu spécifique pendant les trois jours précédant le Black Friday et avec d&#39;autres contenus après le Black Friday.

## Vidéo de formation {#training-video}

+++ Création d’audiences

Cette vidéo contient des informations sur l’utilisation des catégories d’audience :

* Créer des audiences
* Définir des catégories d’audiences

>[!VIDEO](https://video.tv.adobe.com/v/3507772?captions=fre_fr)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-time-frame.md}}
