---
keywords: ciblage;a4t;géo;géociblage;précision du géociblage;pays;état;ville;code postal;dma;opérateur de téléphonie mobile;codes ville;codes région;codes pays;codes métro;scripts de profil;scripts de profil de géociblage;géociblage mobile
description: Découvrez comment créer des audiences dans [!DNL Adobe Target] pour cibler les utilisateurs et utilisatrices en fonction de leur emplacement géographique.
title: Puis-je cibler les visiteurs en fonction de leur emplacement ?
feature: Audiences
role: User, Developer
level: Intermediate
solution: Target,Analytics
exl-id: e4a71a4d-e8f3-4f94-a1a7-fd250f4d5095
TQID: https://experienceleague.adobe.com/1ksd0-jtTMia-wqAfr6SxPqGVgd9t17dKSEyYrfYp1U
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: fd307ce7-56f5-4ee3-af68-a7833ff6e85e
    internal-label: API
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1106'
ht-degree: 21%
---
# Géo {#geo}

>[!BEGINSHADEBOX]

**Sur cette page :** découvrez comment cibler les utilisateurs et utilisatrices d’une audience en fonction de leur emplacement géographique, de la précision du ciblage géographique et de l’utilisation des informations géographiques dans les scripts et jetons de profil.

>[!ENDSHADEBOX]

Les paramètres de géolocalisation ciblent les activités et les expériences en fonction de la zone géographique des visiteurs. Les visiteurs peuvent être inclus ou exclus en fonction de leur pays, État/province, ville, code postal, latitude, longitude, DMA ou opérateur de téléphonie mobile. Ces données sont envoyées avec chaque requête [!DNL Target] et sont basées sur l’adresse IP du visiteur. Ces paramètres sont sélectionnés comme toute autre valeur de ciblage.

## Création d’une audience avec ciblage géographique {#create}

Créez l’audience pour inclure ou exclure des visiteurs en fonction de l’endroit d’où ils accèdent à une activité.

1. Dans l’interface [!DNL Target], cliquez sur **[!UICONTROL Audiences]** > **[!UICONTROL Créer une audience]**.

1. Nommez l’audience et ajoutez une description facultative.

1. Glissez-déposez **[!UICONTROL Géolocalisation]** dans le volet du créateur d’audiences.

1. Cliquez sur **[!UICONTROL Sélectionner]**, puis sélectionnez l’une des options suivantes :

   * **[!UICONTROL Pays/Région]**
   * **[!UICONTROL État]**
   * **[!UICONTROL Ville]**
   * **[!UICONTROL Code Postal]**
   * **[!UICONTROL Longitude]**
   * **[!UICONTROL Latitude]**
   * **[!UICONTROL DMA]**
   * **[!UICONTROL Opérateur Mobile]**

1. Spécifiez un opérateur et la valeur appropriée.

1. (Facultatif) Configurez des règles supplémentaires pour l’audience.

1. Cliquez sur **[!UICONTROL Done]** (Terminé).

L’illustration suivante présente une audience qui cible les utilisateurs et utilisatrices accédant à l’activité à partir d’une latitude supérieure à 44° et d’une longitude inférieure à 22°.

![image target_geo](assets/target_geo.png)

### Comment les informations géographiques sont déterminées {#geo-determined}

Les informations géographiques d’un visiteur sont déterminées à partir de l’adresse IP d’origine d’une requête d’emplacement [!DNL Target] (requête de mbox). La résolution IP/zone géographique est effectuée pour le premier appel d’une nouvelle session. Cela signifie que si l’adresse IP d’un visiteur ou d’une visiteuse change au cours d’une session, les informations géographiques sont toujours basées sur l’adresse IP du premier appel.

Pour **[!UICONTROL Opérateur mobile]**, [!DNL Target] utilise les données d&#39;enregistrement des adresses IP (qui détient le bloc d&#39;adresses IP) pour déterminer l&#39;opérateur mobile approprié à l&#39;aide de [Mobile Country Codes (MCC) et Mobile Network Codes (MNC)](https://www.mcc-mnc.com).

## Précision {#accuracy}

La précision du ciblage géographique dépend de plusieurs facteurs :

* Les connexions Wi-Fi sont plus précises que les réseaux cellulaires. Les connexions réseau basées sur des antennes-relais peuvent être moins précises que les connexions Wi-Fi ou câblées.
* Lorsqu’un visiteur utilise une connexion de données cellulaires, la précision de la recherche géographique peut être affectée par l’emplacement, la relation de données du fournisseur avec [DeviceAtlas](https://deviceatlas.com/device-data/user-agent-tester) et d’autres facteurs.
* L’adresse IP d’un visiteur peut être mappée à l’emplacement du FAI du visiteur, qui peut ne pas être identique à l’emplacement réel du visiteur.

Certains problèmes de géolocalisation mobile peuvent être résolus à l’aide de l’[API de géolocalisation](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API).

Le tableau ci-après indique la précision des informations géographiques basées sur les adresses IP de [DigitalEnvoy](https://www.digitalelement.com/solutions/) pour les connexions Internet sur un réseau WiFi ou câblé. La précision globale est de plus de 99,9 % au niveau des pays et jusqu’à 97 % au niveau des villes. Les informations sur la précision ne s’appliquent pas aux réseaux basés sur des antennes-relais.

| Pays | État | Ville | Région |
|--- |--- |--- |--- |
| US | 99,99 % | 96 % | 94 % |
| Canada | 99,99 % | 96 % | 94 % |
| Europe | 99,99 % |  |  |
| Royaume-Uni | 99,99 % |  | 87 % |
| Allemagne | 99,99 % | 95 % | 93 % |
| Scandinavie | 99 % | Faible 90 s | Moyenne 80 s |
| Espagne | 99,99 % | Autour de 90 % | Moyen à élevé 90 s |
| Asie | 99 % | Moyen 90 s | Faible 90 s |
| Japon | 99,99 % | Moyen 90 s | Faible 90 s |
| Australie | 99,99 % | 94 % | 91 % |

## Utilisation d’informations géographiques dans les scripts et les jetons de profil {#profile-scripts-tokens}

Les informations géographiques peuvent être utilisées dans les scripts de profil et les valeurs `profile.geolocation` peuvent être utilisées directement comme jetons dans les offres, les modules externes et d’autres emplacements.

| Valeur | Script de profil | Jeton |
| --- | --- | --- |
| Pays | `profile.geolocation.country` | `${profile.geolocation.country}` |
| État | `profile.geolocation.state` | `${profile.geolocation.state}` |
| Ville | `profile.geolocation.city` | `${profile.geolocation.city}` |
| Code postal | `profile.geolocation.zip` | `${profile.geolocation.zip}` |
| Zone desservie (DMA) | `profile.geolocation.dma` | `${profile.geolocation.dma}` |
| Nom de domaine | `profile.geolocation.domainName` | `${profile.geolocation.domainName}` |
| Nom du FAI | `profile.geolocation.ispName` | `${profile.geolocation.ispName}` |
| Vitesse de connexion | `profile.geolocation.connectionSpeed` | `${profile.geolocation.connectionSpeed}` |
| Opérateur de téléphonie mobile | `profile.geolocation.mobileCarrier` | `${profile.geolocation.mobileCarrier}` |
| Latitude | | `${profile.geolocation.latitude}` |
| Longitude | | `${profile.geolocation.longitude}` |

Par exemple, une expression cible appelée « From North America » peut être écrite avec le code suivant :

`return profile.geolocation.country == 'united states' || profile.geolocation.country == 'canada' || profile.geolocation.country == 'mexico';`

## FAQ sur le géociblage {#faq}

Les questions suivantes sont fréquemment posées à propos du géociblage.

+++ Comment spécifier la latitude et la longitude ?

* La valeur de la latitude et de la longitude doit être une valeur numérique en degrés.
* La valeur de latitude et de longitude peut avoir une précision maximale de cinq décimales.
* La valeur de la latitude doit se situer entre -90 et 90.
* La valeur de la longitude doit se situer entre -180 et 180.

+++

+++ Comment fonctionne le géociblage pour les appareils mobiles ?

La plupart des utilisateurs d&#39;appareils mobiles accèdent au contenu via WiFi, ce qui signifie que le ciblage géographique basé sur les adresses IP de [!DNL Target] est aussi précis que sur un ordinateur de bureau. Les connexions basées sur la tour de téléphonie mobile peuvent être moins précises, car l’adresse IP du visiteur est basée sur la tour où le signal est capté. Certains problèmes de géolocalisation mobile peuvent être résolus à l’aide de l’[API de géolocalisation](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API).

+++

+++ Comment les fonctionnalités géographiques gèrent-elles les visiteurs d’AOL ?

En raison de la manière dont AOL traite son trafic par proxy, [!DNL Target] ne peut le cibler qu&#39;au niveau du pays. Par exemple, une campagne ciblée sur la France cible avec succès tous les utilisateurs en France. Mais une campagne ciblée sur Paris ne cible pas correctement tous les utilisateurs de Paris. Pour cibler spécifiquement les utilisateurs AOL, définissez le champ Région sur « aol ». Par exemple, les utilisateurs AOL aux États-Unis peuvent être ciblés en spécifiant deux conditions de ciblage : le pays correspond exactement à « états-unis » et la région correspond exactement à « aol ».

+++

+++ Quelle granularité de localisation fournit le géociblage ?

* Pays : globale
* État/province/département : globale
* Ville : globale
* Code postal : États-Unis, Allemagne, Canada
* DMA/ITV (Royaume-Uni) : États-Unis, Royaume-Uni
* Opérateur de téléphonie mobile : globale

+++

+++ Comment les activités peuvent-elles être testées comme si le visiteur venait d’un autre emplacement ?

* **at.js 1.*x*** : remplacez l’adresse IP par une adresse IP provenant d’un autre emplacement à l’aide du paramètre d’URL `mboxOverride.browserIp`. Par exemple, si une société est au Royaume-Uni, mais que sa campagne mondiale cible les visiteurs d’Auckland, en Nouvelle-Zélande, utilisez ce style d’URL, en supposant que `60.234.0.39` soit une adresse IP d’Auckland :

  `https://www.mycompany.com?mboxOverride.browserIp=60.234.0.39`

  Effacez les cookies avant de tester l’activité.

  >[!NOTE]
  >
  >`mboxOverride.browserIp` est pris en charge dans at.js 1.*x* uniquement. Cette fonctionnalité n’est pas prise en charge dans at.js 2.*x*.

* **at.js 2.*x*** : pour remplacer l’adresse IP par at.js 2.*x*, installez une extension de navigateur/un module externe (tel que X-Forwarded-For-Header pour Chrome ou Firefox). Cette extension transmet l’en-tête x-forwarded-for dans les requêtes de page.

+++

+++ Comment les territoires, comme Porto Rico et Hong Kong, sont-ils cartographiés dans la structure de géociblage ?

Porto Rico, Hong Kong, ainsi que les autres territoires sont traités comme des valeurs « Pays » indépendantes.

+++

+++ [!DNL Target] capture-t-il (et stocke-t-il) des informations telles que le code postal lorsque l’activité est ciblée avec des fonctionnalités de ciblage de géolocalisation ?

Non, [!DNL Target] utilise des données géographiques pendant la session uniquement, puis les données sont ignorées.

+++

## Vidéo de formation {#training-video}

+++ Création d’audiences

Cette vidéo contient des informations sur l’utilisation des catégories d’audience :

* Créer des audiences
* Définir des catégories d’audiences

>[!VIDEO](https://video.tv.adobe.com/v/3507772?captions=fre_fr)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-geo.md}}
