---
keywords: Aperçu et référence
description: Découvrez quand un profil de visiteur expire dans Adobe Target et comment étendre la durée de vie du profil.
title: Durée de vie du profil du visiteur
feature: Audiences
role: Admin
level: Beginner
exl-id: 70cb5e3b-ed6d-450d-8c6e-f1bfe8d26e54
TQID: https://experienceleague.adobe.com/yMfacKgQthOmpfhFiuO-jGGPWZh5VrliOSi0TQ-uis0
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
source-wordcount: '150'
ht-degree: 35%
---
# Durée de vie du profil du visiteur {#visitor-profile-lifetime}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez quand un profil de visiteur expire dans [!DNL Adobe Target] et comment prolonger la durée de vie du profil.

>[!ENDSHADEBOX]

Par défaut, un profil de visiteur dans [!DNL Adobe Target] expire après 14 jours d’inactivité pour ce visiteur. La durée de vie de ce profil peut être étendue jusqu’à 90 jours sans coût supplémentaire. Pour l’étendre, [contactez l’Assistance clientèle ou le consultant Adobe](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

L’extension de la durée de vie du profil ne nécessite pas le téléchargement d’un nouveau fichier [!DNL Platform Web SDK] ou at.js.

La date d’expiration n’est pas réinitialisée pour les profils existants :

* Si un ancien visiteur ne revient pas pendant 15 jours, ce profil expire.
* Si un ancien visiteur revient avant que le profil initial de deux semaines n’expire, le profil est réinitialisé avec la durée de vie prolongée.
* Tous les nouveaux profils de visiteur sont définis avec la durée de vie de profil prolongée.
