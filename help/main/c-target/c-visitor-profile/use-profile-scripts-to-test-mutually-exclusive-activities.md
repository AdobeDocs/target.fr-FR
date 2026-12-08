---
keywords: Script de profil;attributs de script de profil;activités s’excluant mutuellement
description: Découvrez comment utiliser les attributs de profil pour configurer, dans Adobe [!DNL Target], des tests qui comparent plusieurs activités sans permettre aux mêmes visiteurs de participer à chacune d’elles.
title: Puis-je utiliser des scripts de profil pour tester des activités s’excluant mutuellement ?
feature: Audiences
role: User, Developer
level: Intermediate, Experienced
exl-id: b0b23887-3339-411e-9f5c-64f9d1ba778c
TQID: https://experienceleague.adobe.com/9BA1U7UXUyrBWjUohZpXj-v-O-DepEISMFgkaDnVuPU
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
source-wordcount: '750'
ht-degree: 22%
---
# Utilisation des scripts de profil pour le test des activités s’excluant mutuellement {#mutually-exclusive-activities}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment utiliser les attributs de profil dans [!DNL Adobe Target] pour configurer des tests comparant deux activités ou plus sans permettre aux mêmes visiteurs de participer à chaque activité.

>[!ENDSHADEBOX]

Grâce à ces tests, un visiteur d’une activité n’aura aucune influence sur les résultats des tests des autres activités. Lorsqu’un visiteur participe à plusieurs activités, il peut être difficile de déterminer si l’effet élévateur positif ou négatif résulte de l’expérience du visiteur avec une activité ou si les interactions entre plusieurs activités ont affecté les résultats d’une ou de plusieurs activités.

Par exemple, deux zones d’un système d’e-commerce peuvent être testées : le bouton « Ajouter au panier » devient rouge au lieu de bleu et un nouveau processus de passage en caisse réduit le nombre d’étapes de cinq à deux. Si les deux activités ont le même événement de succès (un achat terminé), il peut être difficile de déterminer si le bouton rouge améliore les conversions ou si ces mêmes conversions ont également été augmentées en raison de l’amélioration du processus de passage en caisse. En séparant les tests en activités s’excluant mutuellement, chaque modification peut être testée indépendamment.

## Avant de commencer {#before-you-begin}

Gardez à l’esprit les informations suivantes lors de l’utilisation de ces scripts de profil :

* Le script de profil doit s’exécuter avant le lancement de l’activité et doit rester inchangé pendant la durée de l’activité.
* Cette technique réduit le trafic dans l’activité, ce qui peut nécessiter une exécution plus longue de l’activité. Tenir compte de ce fait lors de l&#39;estimation de la durée de l&#39;activité.

## Configurer deux activités {#two-activities}

Configurez deux activités qui voient chacune un groupe de visiteurs différent, de sorte qu’aucun visiteur ne participe aux deux activités.

1. Pour trier les visiteurs en groupes qui voient chacun une activité différente, créez un attribut de profil. Un attribut de profil peut placer un visiteur dans un ou plusieurs groupes. Pour définir un attribut de profil appelé « twogroups », créez le script suivant :

   ```javascript
   if (!user.get('twogroups')) { 
       var ran_number = Math.floor(Math.random() * 100); 
       if (ran_number <= 49) { 
           return 'GroupA'; 
       } else { 
           return 'GroupB'; 
       } 
   }
   ```

   Les lignes suivantes du script déterminent le groupe du visiteur :

   | Ligne | Ce qu&#39;il fait |
   | --- | --- |
   | `if (!user.get('twogroups'))` | Détermine si l&#39;attribut de profil *twogroups* est défini pour le visiteur actuel. Si l’attribut est déjà défini, aucune autre action n’est requise. |
   | `var ran_number=Math.floor(Math.random() *100)` | Déclare une nouvelle variable appelée ran_number, définit sa valeur sur une décimale aléatoire comprise entre 0 et 1, puis la multiplie par 100 et l&#39;arrondit à la valeur inférieure pour créer une plage de 100 (0-100). Cette plage est utile pour spécifier un pourcentage de visiteurs qui voient l’activité. |
   | `if (ran_number <= 49)` | Démarre une routine qui détermine à quel groupe appartient le visiteur. Si le nombre renvoyé est compris entre 0 et 49, le visiteur est affecté au GroupeA. Si le nombre est compris entre 50 et 100, le visiteur est affecté au groupe B. Le groupe détermine l’activité que voit le visiteur. |

1. Après avoir créé l’attribut de profil, configurez la première activité pour cibler la population souhaitée en exigeant que le paramètre de profil utilisateur `user.twogroups` corresponde à la valeur spécifiée pour GroupA.

   >[!NOTE]
   >
   >Sélectionnez une mbox plus haut sur la page. Ce code détermine si un visiteur visite l’activité. Tant que le navigateur rencontre d’abord une mbox, celle-ci peut être utilisée pour définir cette valeur.

1. Configurez la deuxième activité de sorte que le paramètre de profil utilisateur `user.twogroups` corresponde à la valeur spécifiée pour GroupB.

## Configurer trois activités ou plus {#three-or-more}

La configuration de trois activités s’excluant mutuellement est similaire à la configuration de deux, mais l’attribut de profil JavaScript doit être modifié pour créer un groupe distinct pour chaque activité et déterminer qui peut les voir. La génération des nombres aléatoires est différente, selon qu’un nombre impair ou pair de groupes est créé.

Par exemple, pour créer quatre groupes, utilisez le code JavaScript suivant :

```javascript
if (!user.get('fourgroups')) { 
    var ran_number = Math.floor(Math.random() * 100); 
    if (ran_number <= 24) { 
        return 'GroupA'; 
    } else if (ran_number <= 49) { 
        return 'GroupB'; 
    } else if (ran_number <= 74) { 
        return 'GroupC'; 
    } else { 
        return 'GroupD'; 
    } 
}
```

Dans cet exemple, la formule mathématique utilisée pour générer le nombre aléatoire affectant un visiteur à un groupe est la même que celle utilisée avec deux groupes seulement. Une valeur décimale aléatoire est générée, puis arrondie pour créer un entier.

### Utiliser un nombre impair de groupes {#odd-groups}

Si un nombre impair de groupes, ou un nombre quelconque que 100 ne divise pas uniformément en, est créé, n’arrondissez pas la décimale à un nombre entier. Si vous n’arrondissez pas la décimale, vous pouvez spécifier des plages non entières. Pour ce faire, modifiez la ligne suivante :

| | Ligne |
| --- | --- |
| Remplacer | `var ran_number=Math.floor(Math.random()*100);` |
| Avec | `var ran_number=Math.random()*100;` |

Par exemple, pour répartir les visiteurs dans trois groupes égaux, utilisez le code suivant :

```javascript
if (!user.get('threegroups')) { 
    var ran_number = Math.random() * 100; 
    if (ran_number <= 32.33) { 
        return 'GroupA'; 
    } else if (ran_number <= 65.66) { 
        return 'GroupB'; 
    } else { 
        return 'GroupC'; 
    } 
}
```

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-use-profile-scripts-to-test-mutually-exclusive-activities.md}}
