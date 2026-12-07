---
keywords: gestion de la relation client;service d’enregistrement client;crm;mbox3rdpartyid;attributs du client;ciblage;csv;crm;personnes adobe experience cloud
description: Découvrez comment utiliser les données client d'entreprise d'une base de données de gestion de la relation client (CRM) pour le ciblage de contenu dans [!DNL Adobe Target].
title: Que sont les attributs du client et comment les utiliser ?
feature: Audiences
role: User, Admin, Developer
level: Intermediate, Experienced
exl-id: 4a36230a-ae86-42a2-b6fe-60e7ab45e1a8
TQID: https://experienceleague.adobe.com/Ahg5FSw4ugzcnpccVs6s5r5JMe37Oet4lEbC8CS21u4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1531'
ht-degree: 14%
---
# Attributs du client {#customer-attributes}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment utiliser les données client d&#39;entreprise d&#39;une base de données de gestion de la relation client (CRM) pour le ciblage de contenu dans [!DNL Adobe Target] et comment résoudre les problèmes les plus fréquents.

>[!ENDSHADEBOX]

Les données client d&#39;entreprise des bases de données de gestion de la relation client (CRM) peuvent être utilisées pour le ciblage du contenu dans [!DNL Adobe Target] à l&#39;aide du service Attributs du client.

Les données client d&#39;entreprise collectées par le biais de plusieurs sources et stockées dans des bases de données CRM peuvent être utilisées dans [!DNL Target] pour fournir stratégiquement le contenu le plus pertinent aux clients, en se concentrant spécifiquement sur les clients récurrents. Les audiences et les attributs du client associent la collecte et l’analyse des données aux tests et à l’optimisation, rendant les données et les informations exploitables.

## Fonctionnement des attributs du client {#overview}

Le service [Attributs du client](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/attributes.html?lang=fr) fait partie de [!DNL Adobe Experience Cloud] et fournit aux entreprises un outil pour transmettre leurs données client à la plateforme [!DNL Experience Cloud].

Les données intégrées à [!DNL Experience Cloud] sont accessibles par tous les workflows [!DNL Experience Cloud]. [!DNL Target] utilise ces données pour cibler les clients récurrents en fonction d’attributs. [!DNL Adobe Analytics] utilise ces attributs, qui peuvent être utilisés à des fins d&#39;analyse et de segmentation.

![exemple crs](/help/main/c-target/c-visitor-profile/assets/crs.png)

## Avant de commencer {#before-you-begin}

Tenez compte des informations suivantes lorsque vous utilisez les attributs du client et [!DNL Target].

### Conditions préalables et chargements {#prerequisites-uploads}

* Certaines conditions préalables doivent être remplies avant d’utiliser le service **[!UICONTROL Attributs du client]**. Pour plus d’informations, voir [Attributs du client](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/attributes.html?lang=fr#section_BD38693AFBF34926BA28E964963B4EA0).
* Gardez à l’esprit les limites relatives aux chargements de fichiers, comme indiqué dans la section [Fichiers et sources de données des attributs du client](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/crs-data-file.html?lang=fr). Bonne pratique :

  * Chargez un seul fichier volumineux (dans les [limites spécifiées](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/crs-data-file.html?lang=fr)). Les fichiers volumineux uniques sont préférés à plusieurs fichiers plus petits.
  * Si le chargement doit être divisé en plusieurs fichiers, assurez-vous que chaque fichier d’un lot est entièrement traité avant d’envoyer le fichier suivant du lot.

### Disponibilité des données {#data-availability}

* [!DNL Adobe] ne garantit pas que 100 % des données d’attributs du client (profil du visiteur) provenant des bases de données CRM seront intégrées à [!DNL Experience Cloud] et pourront ainsi être utilisées pour le ciblage dans [!DNL Target]. Dans la conception actuelle, il est possible qu’un petit pourcentage de données (jusqu’à 0,1 % des grands lots de production) ne soient pas intégré.
* La durée de vie des données d’attributs du client importées de [!DNL Experience Cloud] vers [!DNL Target] dépend de la durée de vie du profil du visiteur, qui est de 14 jours par défaut. Pour plus d’informations, voir [Durée de vie du profil du visiteur](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md#visitor-profile-lifetime).

### Identification des visiteurs {#visitor-identification}

* Si les paramètres `vst.*` sont les seuls éléments identifiant le visiteur, le profil « authentifié » existant n’est pas récupéré tant que `authState` est NON AUTHENTIFIÉ (0). Le profil n&#39;entre en jeu que si `authState` est remplacé par AUTHENTIFIÉ (1).

  Par exemple, si le paramètre `vst.myDataSource.id` est utilisé pour identifier le visiteur (où `myDataSource` est l’alias de la source de données) et qu’il n’existe aucun MCID ou ID tiers, l’utilisation du paramètre `vst.myDataSource.authState=0` ne récupère pas le profil qui a pu être créé lors d’une importation d’attributs du client. Si le comportement souhaité est de récupérer le profil authentifié, la valeur de `vst.myDataSource.authState` doit être 1 (AUTHENTICATED).

* Impossible d&#39;envoyer les caractères suivants dans `mbox3rdPartyID` : signe plus (+) et barre oblique (/).

## Utiliser les données CRM dans [!DNL Target] {#use-crm-data}

Utilisez les données CRM dans [!DNL Target] en chargeant un fichier de données client dans le service [!DNL Customer Attributes] et en abonnant [!DNL Target] aux attributs.

Exécutez les étapes illustrées ci-dessous pour utiliser les données CRM dans [!DNL Target] :

![workflow crm](/help/main/c-target/c-visitor-profile/assets/crm_workflow.png)

Vous trouverez des instructions détaillées pour effectuer chacune des tâches suivantes dans [Créer une source d’attributs du client et charger le fichier de données](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/t-crs-usecase.html?lang=fr).

1. Dans [!DNL Experience Cloud], cliquez sur l’icône de menu ( ![icône de menu](/help/main/c-target/c-visitor-profile/assets/menu-icon.png) ), puis sur **[!UICONTROL Attributs du client]**.

   ![Personnes](/help/main/c-target/c-visitor-profile/assets/people.png)

1. Création d’un fichier de données.

   Exportez les données client du CRM au format CSV pour créer un fichier .csv. Vous pouvez également créer un fichier zip ou gzip pour le transfert. Assurez-vous que la première ligne du fichier CSV est l’en-tête et que toutes les lignes (données client) ont le même nombre d’entrées.

   L’illustration suivante présente un exemple de fichier de données client d’entreprise :

   ![exemple crs](/help/main/c-target/c-visitor-profile/assets/CRS_sample.png)

   L’illustration suivante présente un exemple de fichier .csv client d’entreprise :

   ![exemple csv](/help/main/c-target/c-visitor-profile/assets/CRS_CSV_sample.png)

1. Créez une source d’attributs et transférez le fichier de données.

   Spécifiez un Nom et une Description de la source de données ainsi que l’ID d’alias. L’ID d’alias est un ID unique à utiliser dans le code d’attribut du client dans `VisitorAPI.js`.

   >[!IMPORTANT]
   >
   >Les noms de la source de données et des attributs ne peuvent pas contenir de point.

   Le fichier de données doit être conforme aux exigences de chargement de fichier et ne doit pas dépasser 100 Mo. Si le fichier est trop volumineux ou si les données doivent être chargées de manière récurrente, les fichiers peuvent être chargés via FTP à la place.

   * **HTTPS:** Effectuez un glisser-déposer du fichier de données .csv ou cliquez sur **[!UICONTROL Parcourir]** pour effectuer un chargement à partir du système de fichiers.
   * **FTP :** Cliquez sur le lien FTP pour [télécharger le fichier par FTP](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/t-upload-attributes-ftp.html?lang=fr). Tout d’abord, indiquez un mot de passe pour le serveur FTP fourni par Adobe. Indiquez le mot de passe, puis cliquez sur **[!UICONTROL Terminé]**.

   Transférez ensuite le fichier CSV, ZIP ou GZIP au serveur FTP. Une fois ce transfert de fichier réussi, créez un fichier portant le même nom et une extension `.fin`. Transférez ce fichier vide vers le serveur. Cela indique la fin du transfert et le [!DNL Experience Cloud] commence à traiter le fichier de données.

1. Validez le schéma.

   Le processus de validation permet de mapper les noms d’affichage et les descriptions aux attributs chargés (chaînes, entiers, nombres, etc.). Mappez chaque attribut à son type de données, son nom d’affichage et sa description corrects.

   Cliquez sur **[!UICONTROL Enregistrer]** une fois la validation du schéma terminée. La durée de transfert du fichier varie en fonction de sa taille.

   ![Valider le schéma](/help/main/c-target/c-visitor-profile/assets/SchemaValidate.png)

1. Configurez les abonnements et activez la source d’attributs.

   Cliquez sur **[!UICONTROL Ajouter un abonnement]**, puis sélectionnez la solution pour abonner ces attributs. [Configurer les abonnements](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/subscription.html?lang=fr) configure le flux de données entre [!DNL Experience Cloud] et les solutions. Activez la source d’attributs pour que les données circulent vers les solutions abonnées. Les enregistrements de client qui ont été chargés sont mis en correspondance avec les signaux d’ID entrants provenant du site web ou de l’application. Pour connaître les limites qui s’appliquent à cette étape, voir [Limites](#limits).

### Limites {#limits}

Gardez à l’esprit les limites suivantes lorsque vous téléchargez des fichiers de données et que vous vous abonnez à des attributs :

| Limite | Valeur |
| --- | --- |
| Taille maximale du fichier pour chaque chargement à l’aide de la méthode HTTP | 100 MO |
| Taille maximale du fichier pour chaque chargement à l’aide de la méthode FTP | 4 Go |
| Nombre d’attributs autorisés à s’abonner | 5 pour [!DNL Target Standard] et 200 pour [!DNL Target Premium] |

## Utiliser les attributs du client dans [!DNL Target] {#use-in-target}

Les attributs du client peuvent être utilisés dans [!DNL Target] des manières suivantes.

### Créer des audiences de ciblage {#targeting-audiences}

Dans [!DNL Target], sélectionnez un attribut du client dans la section **[!UICONTROL Profil du visiteur]** lors de la création d’une audience. Tous les attributs client comportent le préfixe &lt; data_source_name > dans la liste. Combinez ces attributs suivant les besoins avec d’autres attributs de données afin de créer des audiences.

![audience cible](/help/main/c-target/c-visitor-profile/assets/TargetAudience.png)

### Création de scripts de profil à l’aide de jetons {#profile-scripts}

Les attributs du client peuvent être référencés dans les scripts de profil à l’aide du format `crs.get('<Datasource Name>.<Attribute name>')`.

Vous pouvez utiliser ce script de profil directement dans des offres pour fournir des attributs appartenant au visiteur actuel.

### Utilisation de mbox3rdPartyID dans le site web {#mbox3rdpartyid}

Pour une implémentation réussie, transmettez `mbox3rdPartyId` en tant que paramètre à la mbox globale dans la méthode `targetPageParams()`. La valeur de `mbox3rdPartyId` doit être définie sur l’ID client présent dans le fichier de données CSV.

```javascript
<script type="text/javascript">
            function targetPageParams() {
               return 'mbox3rdPartyId=2000578';
            }
</script>
```

### Utilisation du service Experience Cloud ID {#experience-cloud-id}

Si le service Experience Cloud ID est utilisé, un ID de client et un état d’authentification doivent être définis pour utiliser les attributs du client dans le ciblage. Pour plus d&#39;informations, voir [ID de client et état d&#39;authentification](https://experienceleague.adobe.com/docs/id-service/using/reference/authenticated-state.html?lang=fr).

Pour plus d’informations sur l’utilisation des attributs du client dans [!DNL Target], voir [Créer et charger des données d’attributs du client](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/t-crs-usecase.html?lang=fr).

## Problèmes fréquemment rencontrés {#issues}

Les problèmes suivants peuvent se produire lors de l’utilisation des attributs du client et de [!DNL Target].

| Problème | Détails |
| --- | --- |
| Attributs du client supprimés car le profil est trop volumineux | Il n’existe aucune limite de caractères sur un champ particulier du profil de l’utilisateur, mais si le profil dépasse 64 Ko, il est tronqué en supprimant les attributs les plus anciens jusqu’à ce que le profil soit à nouveau inférieur à 64 Ko. |
| Attributs ne figurant pas dans la bibliothèque d’audiences dans [!DNL Target], même après plusieurs jours | Il s’agit généralement d’un problème de connexion de canal. Pour résoudre ce problème, demandez à l’équipe Attributs du client de republier le flux. |
| La diffusion ne fonctionne pas en fonction de l’attribut | Le profil n’a pas encore été mis à jour dans Edge. Pour résoudre ce problème, demandez à l’équipe Attributs du client de republier le flux. |
| Problèmes de mise en œuvre | L’identifiant visiteur n’a pas été transmis correctement (l’identifiant a été transmis dans `mboxMCGVID` au lieu de `setCustomerId`), ou l’identifiant visiteur a été transmis correctement, mais l’état d’AUTHENTIFICATION n’a pas été défini sur Authentifié, ou `mbox3rdPartyId` n’a pas été transmis correctement. |
| `mboxUpdate` n&#39;a pas été effectué correctement | `mboxUpdate` n&#39;a pas été effectué correctement avec `mbox3rdPartyId`. |
| Les attributs du client ne sont pas importés dans [!DNL Target] | Si les données d’attributs du client sont introuvables dans [!DNL Target], assurez-vous que l’importation s’est produite au cours des *x* derniers jours, où *x* est la valeur [!DNL Target] [Durée de vie du profil du visiteur](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md) (14 jours par défaut). |

## Vidéo de formation {#training-video}

+++ Charger des données hors ligne à l’aide des attributs du client

Cette vidéo montre comment importer des données de gestion de la relation client (CRM) hors ligne, de bureau d&#39;aide, de point de vente et d&#39;autres données marketing dans le service [!DNL Customer Attributes] et les associer aux visiteurs à l&#39;aide de leurs identifiants connus.

>[!VIDEO](https://video.tv.adobe.com/v/17802t1/)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-working-with-customer-attributes.md}}
