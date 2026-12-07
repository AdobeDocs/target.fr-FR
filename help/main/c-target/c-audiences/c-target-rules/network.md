---
keywords: ciblage;réseau;réseau target;fournisseur de services internet;fsi;nom de domaine;vitesse de connexion;fournisseur de services internet target;nom de domaine target;vitesse de connexion target
description: Découvrez comment créer des audiences dans [!DNL Adobe Target] en fonction des détails du réseau.
title: Puis-je cibler les visiteurs en fonction des options réseau ?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 0a479d6d-ca17-43b8-9a42-8e68f31d4d54
TQID: https://experienceleague.adobe.com/x6w2aeBu4enUJGJOFRIMidl2RaXRf-ZEwUErbB95yrY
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
source-wordcount: '603'
ht-degree: 38%
---
# Réseau {#network}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer une audience dans [!DNL Adobe Target] en fonction des détails du réseau, tels que le FAI, le nom de domaine et la vitesse de connexion.

>[!ENDSHADEBOX]

La catégorie [!UICONTROL Réseau] du créateur d’audiences cible les visiteurs en fonction de détails réseau, tels que le FAI, le nom de domaine et la vitesse de connexion.

## Création d’une audience basée sur les détails du réseau {#create}

Créez l’audience afin d’inclure ou d’exclure les visiteurs en fonction du réseau qu’ils utilisent pour accéder au site.

1. Dans l’interface [!DNL Target], cliquez sur **[!UICONTROL Audiences]** > **[!UICONTROL Créer une audience]**.

1. Nommez l’audience et ajoutez une description facultative.

1. Effectuez un glisser-déposer de **[!UICONTROL Réseau]** dans le volet du créateur d’audiences.

1. Cliquez sur **[!UICONTROL Select]**, puis sélectionnez l&#39;une des options suivantes. Pour plus d&#39;informations, voir [Options réseau](#network-options).

   * **FAI :** organisation qui fournit un accès Internet au visiteur.
   * **Nom de domaine :** nom de domaine de l’adresse IP du visiteur.
   * **Vitesse de connexion :** Type de connexion Internet du visiteur.

1. (Facultatif) Configurez des règles supplémentaires pour l’audience.

1. Cliquez sur **[!UICONTROL Done]** (Terminé).

L’illustration suivante présente une audience qui cible les visiteurs utilisant AT&amp;T avec une vitesse de connexion de **[!UICONTROL Mobile]**.

![Ciblage de réseau](assets/target_network.png)

## Options réseau {#network-options}

### Fournisseur de services Internet {#isp}

Un fournisseur de services Internet est une organisation qui fournit un accès Internet à ses abonnés, souvent en échange d’un abonnement payant mensuel ou annuel. La plupart des fournisseurs de services Internet fournissent des services supplémentaires, tels que l’hébergement web ou la messagerie électronique. Le champ Fournisseur de services Internet est un fournisseur de services Internet commercial (par exemple, Comcast ou TimeWarner) ou une autre entité telle qu’une entreprise ou une université.

>[!NOTE]
>
>Lorsque vous effectuez un ciblage en fonction du fournisseur de services Internet, utilisez son nom et non le nom populaire. Assurez-vous que la règle est conçue pour ne pas être sensible à la casse ou utilisez toujours des minuscules.

Les valeurs du FAI et du nom de domaine peuvent être testées. [https://www.whoismyisp.org](https://www.whoismyisp.org) est une bonne ressource à des fins de ciblage. Utilisez les exemples d’adresses IP fournis dans le tableau suivant ou saisissez une autre adresse IP. Utilisez ensuite le paramètre d’URL `mboxOverride.browserIp=` pour imiter cette adresse IP.

Vous trouverez ci-dessous des exemples de fournisseurs de services Internet connus aux États-Unis :

| Nom populaire | Nom du fournisseur de services Internet | Nom de domaine | Exemple d’adresse IP |
|---|---|---|---|
| Cablevision | Cablevision Systems Corp. | &#42;.optonline.net | 68.196.130.239 |
| CenturyLink | Qwest Communications Company, LLC | &#42;.centurylink.net | 64.40.65.0 |
| Charter Communications | Charter Communications | &#42;.charter.com | 71.85.225.124 |
| Comcast | Comcast Cable Communications, Inc. | &#42;.comcast.net | 76.27.24.28 |
| Cox | Cox Communications Inc. | &#42;cox.net | 68.224.174.22 |
| Speakeasy | MegaPath Corporation | &#42;.speakeasy.net | 66.93.240.0 |
| Time Warner | Time Warner Cable Internet LLC | &#42;.res.rr.com | 72.229.28.185 |
| Verizon FiOS | MCI Communications Services, Inc. d/b/a Verizon Business | &#42;.fios.verizon.net | 173.68.112.34 |
| Vivint | Smartrove Inc. | &#42;.vivintwireless.net | 170.72.26.105 |
| AT&amp;T Wireless | AT | &#42;.mycingular.net |  |
| Sprint mobile | Sprint Personal Communications Systems | adresse ip |  |
| T-Mobile | T-Mobile USA, Inc. | adresse ip | 208.54.86.0 |
| Verizon Wireless | Cellco Partnership DBA Verizon Wireless | &#42;.myvzw.com | 70.195.74.199 |

### Nom de domaine {#domain-name}

Le nom de domaine est le nom de domaine de l’adresse IP du visiteur. Il ne s&#39;agit pas du nom de domaine du site Web utilisé avec [!DNL Target]. Ce nom de domaine est associé à l’adresse IP du visiteur et est parfois appelé nom d’hôte. Il est similaire au nom du FAI. Parfois, le nom d’hôte fait référence à des noms anciens de sociétés qui ont changé la marque de leur nom de fournisseur de services Internet mais pas le nom de domaine.

### Vitesse de connexion {#connection-speed}

La vitesse de connexion est la vitesse de la connexion du visiteur à Internet. Les options incluent : haut débit, câble, ligne commutée, mobile, oc3, oc12, satellite, t1, t2, sans fil et xdsl.

Ce champ est basé sur le type de connexion et non sur la vitesse réelle elle-même. [!DNL Target] ne peut pas déterminer la vitesse exacte des connexions. Le type de connexion Haut débit est utilisé lorsqu’aucun autre type de connexion n’est indiqué. Il n’est donc pas possible de choisir un type spécifique.

## Vidéo de formation {#training-video}

+++ Création d’audiences

Cette vidéo contient des informations sur l’utilisation des catégories d’audience :

* Créer des audiences
* Définir des catégories d’audiences

>[!VIDEO](https://video.tv.adobe.com/v/3507772?captions=fre_fr)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-network.md}}
