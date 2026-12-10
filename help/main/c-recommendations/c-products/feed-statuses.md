---
keywords: flux de recommandations;statut du flux;erreur de chargement;test de la connexion;dépannage
description: Découvrez comment lire le statut d’un flux, comprendre les erreurs de chargement et corriger les échecs de flux courants dans [!DNL Adobe Target] [!DNL Recommendations].
title: Statuts des flux et erreurs de chargement dans [!DNL Target Recommendations]
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=fr#premium newtab=true" tooltip="Voir ce qui est inclus dans Target Premium."
feature: Recommendations
role: User, Developer
level: Intermediate, Experienced
hide: true
hidefromtoc: true
exl-id: 2068cbdb-da07-4013-94fe-e28d8c1b4d68
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: ca9a0f01ffff5c8a32c2a9d8d36c18042587c3fa
workflow-type: tm+mt
source-wordcount: '1039'
ht-degree: 4%
---
# États des flux et erreurs de chargement {#feed-statuses}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment lire le statut d’un flux, comprendre les erreurs de chargement et corriger les échecs de flux courants.

>[!ENDSHADEBOX]

Utilisez les statuts et indicateurs des flux de la liste **[!UICONTROL Flux]** pour suivre la progression d’un flux. Pour plus d’informations sur la création d’un flux, voir [Flux](/help/main/c-recommendations/c-products/feeds.md).

## Statuts des flux {#status}

Un flux peut avoir les états suivants :

| État | Description |
|--- |--- |
| **[!UICONTROL Synchronisation]** | Les détails de la configuration du flux sont en cours d’enregistrement dans [!DNL Target]. |
| **[!UICONTROL Échec De La Synchronisation]** | Impossible d&#39;enregistrer les détails de configuration du flux dans [!DNL Target]. Essayez à nouveau. |
| **[!UICONTROL Aucune Exécution De Flux]** | Vous avez créé un flux mais il n’a pas été planifié (la fréquence est définie sur Jamais). |
| Planifié à *date et heure* | Le flux n’a pas été exécuté, mais il doit s’exécuter à la date et à l’heure spécifiées. |
| **[!UICONTROL En attente de téléchargement]** | [!DNL Target] se prépare à télécharger le fichier de flux. |
| **[!UICONTROL Téléchargement Du Fichier De Flux]** | [!DNL Target] télécharge le fichier de flux. |
| **[!UICONTROL Importation D&#39;Éléments]** | [!DNL Target] importe des éléments à partir du fichier de flux. |
| Flux importé avec succès à l’*heure* | [!DNL Target] a importé le fichier de flux dans son système de diffusion de contenu. Des modifications ont été apportées aux attributs d’élément dans le système de diffusion de contenu et seront bientôt répercutées dans les recommandations diffusées. Si vous ne voyez pas les modifications attendues, réessayez et actualisez la page contenant les recommandations.<br>Remarques :<ul><li>Si les modifications apportées aux attributs d’un élément entraînent l’exclusion d’un élément des recommandations, l’exclusion est immédiatement répercutée. Si un élément vient d’être ajouté ou si des modifications sont apportées aux attributs, un élément n’est *plus exclu* des recommandations, il n’est pas reflété avant la prochaine mise à jour de l’algorithme, qui se produit dans les 24 heures.</li><li>Lorsque ce statut s’affiche, les mises à jour peuvent ne pas encore être reflétées dans l’interface utilisateur de la **[!UICONTROL recherche catalogue]**. Un statut distinct est répertorié dans **[!UICONTROL Recherche catalogue]** indiquant la dernière fois que le catalogue consultable a été mis à jour.</li></ul> |
| **[!UICONTROL Partiellement importé]** | Certaines lignes du fichier de flux n’ont pas été chargées. Voir [Découvrez pourquoi un flux a échoué](#upload-errors). |
| **[!UICONTROL Échec de l&#39;indexation]** | L’opération d’index a échoué. Essayez à nouveau. |
| Serveur **[!UICONTROL Introuvable]** | Les emplacements FTP, SFTP ou URL ne sont pas valides ou sont inaccessibles. |

## Découvrez pourquoi un flux a échoué. {#upload-errors}

Lorsqu’un flux ne parvient pas à charger ou n’importe que certains de ses éléments, la colonne **[!UICONTROL Statut]** de la liste **[!UICONTROL Flux]** affiche **[!UICONTROL Échec du chargement]**, **[!UICONTROL Échec de l’analyse des fichiers]** ou **[!UICONTROL Partiellement importé]**. Pour déterminer l’erreur, utilisez l’une des options suivantes.

**Option 1 : ouvrir les détails du flux**

1. Dans la liste **[!UICONTROL Flux]**, sélectionnez le flux avec le statut **[!UICONTROL Le chargement a échoué]**, **[!UICONTROL L’analyse du fichier a échoué]** ou **[!UICONTROL Partiellement importé]**.

   La boîte de dialogue des détails affiche la date et l’heure de la dernière tentative, le type de source, l’emplacement du fichier de flux et le nombre d’éléments importés par rapport au nombre d’éléments dans le fichier.

1. Dans le cas d’un flux partiellement importé, cliquez sur **[!UICONTROL Examiner les éléments ayant échoué]** pour afficher les éléments dont l’importation a échoué et la raison de chaque échec, avec la ligne et l’ID d’entité.

   ![Créer une page de flux](../assets/feeds_7.png)

1. Cliquez sur **[!UICONTROL Afficher l’historique de chargement]** pour afficher les chargements précédents du flux.

1. Si votre entreprise a accès à Coworker, vous pouvez également cliquer sur **[!UICONTROL Demander de l&#39;aide à un collègue]** pour obtenir de l&#39;aide afin de corriger l&#39;erreur.

   ![Créer une page de flux](../assets/feeds_8.png)

**Option 2 : ouvrir l&#39;historique de chargement**

1. Dans la liste **[!UICONTROL Flux]**, cliquez sur l’icône **[!UICONTROL Autres actions]** ( ![Icône Autres actions](/help/main/assets/icons/MoreSmallList.svg) ) du flux, puis sélectionnez **[!UICONTROL Afficher l’historique de chargement]**.

   ![Créer une page de flux](../assets/feeds_5.png)

1. Select **[!UICONTROL Afficher l&#39;erreur]** sur l&#39;exécution qui n&#39;a pas pu en voir la raison.

   ![Créer une page de flux](../assets/feeds_6.png)

1. Si votre entreprise a accès à Coworker, vous pouvez également cliquer sur **[!UICONTROL Demander de l&#39;aide à un collègue]** pour obtenir de l&#39;aide afin de corriger l&#39;erreur.

Une fois la raison trouvée, cliquez sur **[!UICONTROL Modifier le flux]**, modifiez la configuration du flux ou le fichier de flux, puis cliquez sur **[!UICONTROL Enregistrer]**.

Pour connaître les causes des erreurs courantes, consultez [Dépannage des erreurs de chargement de flux](#troubleshoot-upload-errors).


## Résolution des problèmes de chargement des flux {#troubleshoot-upload-errors}

Le tableau suivant répertorie les erreurs qui peuvent se produire lorsqu’un flux ne parvient pas à charger ou à importer uniquement certains de ses éléments, et comment les corriger.

| Erreur | Solution |
|---|---|
| **Fichier introuvable (404)** | Aucun fichier n’a été trouvé dans l’URL du flux. Vérifiez que le chemin d’accès au fichier est correct et que le fichier existe toujours. |
| **Accès refusé (403)** | Le serveur qui héberge le fichier a refusé l’accès. Assurez-vous que le fichier est accessible au public ou que [!DNL Target] est autorisé à le télécharger. |
| **Échec de l&#39;authentification (401 ou informations d&#39;identification)** | [!DNL Target] n&#39;a pas pu se connecter au serveur hébergeant le fichier. Mettez à jour le nom d’utilisateur et le mot de passe du flux. |
| **Serveur introuvable (DNS)** | Adresse du serveur introuvable. Vérifiez le nom d’hôte dans l’URL du flux. |
| **Connexion refusée ou expirée** | [!DNL Target] n&#39;a pas pu se connecter au serveur hébergeant le fichier. Assurez-vous que le serveur est en ligne et qu’il accepte les connexions. |
| **Erreur de serveur client** | Le serveur qui héberge le fichier a renvoyé une erreur. Vérifiez que votre serveur fonctionne correctement. |
| Échec du téléchargement de **FTP ou FTPS** | [!DNL Target] n&#39;a pas pu télécharger le fichier depuis votre serveur FTP. Vérifiez l’hôte FTP, le chemin d’accès au fichier et les informations d’identification. |
| **Le fichier n&#39;a pas pu être récupéré** | [!DNL Target] n&#39;a pas pu récupérer le fichier. Vérifiez que l’URL du flux est correcte et accessible. |
| **Format de fichier non pris en charge** | Le format du fichier n&#39;est pas pris en charge. Les flux doivent être au format CSV ou [!DNL Google Product Feed] fichiers. |
| **En-tête manquant ou non valide** | La ligne d’en-tête est manquante ou incomplète. Assurez-vous que la première ligne contient tous les noms de colonne requis. Afficher le [format CSV](/help/main/c-recommendations/c-products/feeds.md#section_65CC1148C7DD448FB213FDF499D35FCA). |
| **Dossier FTP introuvable** | Le dossier FTP dans les paramètres de flux est introuvable. Vérifiez le chemin du dossier. |
| **Classification Analytics introuvable** | [!DNL Target] n’a pas pu trouver la classification [!DNL Analytics] que le flux utilise. Vérifiez la classification dans les paramètres de flux. |
| **Partiellement importé** | Certaines lignes ont été ignorées car elles n&#39;étaient pas valides. Par conséquent, [!DNL Recommendations] peut manquer certains éléments. Vérifiez les éléments ayant échoué, puis corrigez le fichier source. Afficher le [format CSV](/help/main/c-recommendations/c-products/feeds.md#section_65CC1148C7DD448FB213FDF499D35FCA). |
| **Échec du vidage** | Un problème s’est produit du côté [!DNL Adobe] lors de l’enregistrement du flux. Créez un ticket d’assistance clientèle. |
| **Autre erreur** | Si votre organisation a accès à Coworker, cliquez sur **[!UICONTROL Demander de l&#39;aide à un collègue]** pour résoudre l&#39;erreur. |

Après avoir corrigé le problème, modifiez le flux et utilisez **[!UICONTROL Tester la connexion]** pour confirmer que [!DNL Target] peut atteindre le flux, puis enregistrez-le.
