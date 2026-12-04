---
keywords: kit de bienvenue;kit de bienvenue target;présentation;introduction;prise en main
description: Lisez les conseils de notre panel d’experts sur l’utilisation d’Adobe [!DNL Target] dans le cadre de vos efforts de test et de personnalisation.
title: 'Chapitre 4 : Conseils d’utilisation de Target'
feature: Overview
role: User, Admin
level: Beginner, Intermediate
exl-id: 86437ad1-83ea-4670-b503-6c3c1fff0c16
TQID: 'https://experienceleague.adobe.com/c7wWYsy-0l8BCAlmPxtqthYjD1R6CiCsHEBrTYCjOR0'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: ff2b9b37-92e0-45fc-b853-379d44c08c89
    internal-label: Audience segmentation
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '2881'
ht-degree: 11%
---

# Chapitre 4 : Conseils d’utilisation de Target {#welcome-kit-4}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez 22 conseils pour tirer le meilleur parti de [!DNL Target], depuis l’utilisation des données et des audiences des visiteurs jusqu’à la conception de tests et l’optimisation pour les appareils mobiles.

>[!ENDSHADEBOX]

Basé sur le travail avec de nombreux utilisateurs [!DNL Target], ce chapitre résume les moyens d&#39;obtenir plus de valeur de [!DNL Target]. Toutes ces idées ne s&#39;appliquent pas immédiatement. Gardez donc cette liste à portée de main : à mesure que l&#39;expérience se développe et que le programme se développe, ces conseils permettent d&#39;obtenir plus avec [!DNL Target].

## Données et audiences

Les conseils suivants expliquent comment approfondir la personnalisation en enrichissant les données du visiteur et en créant de meilleures audiences.

+++ Approfondissez la personnalisation en enrichissant le profil du visiteur de données supplémentaires

Personalization avec [!DNL Target] données prêtes à l’emploi. Une personnalisation plus approfondie est possible en ajoutant d’autres données. Le profil peut être augmenté avec les données historiques de [!DNL Adobe Analytics] et les données en temps réel de [!DNL Adobe Audience Manager]. Les attributs du client, une fonctionnalité du service principal People dans [!DNL Adobe Experience Cloud], apporte également des données de gestion de la relation client, des données de partenaires secondaires et des données achetées par des tiers dans [!DNL Target].

Par exemple, les données d’achat d’un système de point de vente peuvent être associées à un profil du visiteur. Pour ce faire, créez un fichier CSV contenant jusqu’à 200 variables hors ligne et chargez-le directement dans [!DNL Adobe Experience Cloud] par le biais d’un chargement de fichier, ou utilisez un FTP pour héberger le fichier et planifier des mises à jour régulières. Une fois que les attributs du client se trouvent dans [!DNL Adobe Experience Cloud], ils peuvent être mappés à des solutions [!DNL Experience Cloud] telles que [!DNL Adobe Analytics] et [!DNL Target], où ils peuvent être analysés, testés et personnalisés.

Pour obtenir des instructions détaillées, voir [Attributs personnalisés](https://experienceleague.adobe.com/docs/target/using/audiences/visitor-profiles/working-with-customer-attributes.html?lang=fr).

**Important :** [!DNL Target] est une plateforme ouverte et indépendante qui fonctionne bien avec différentes technologies. Les données achetées ou de gestion de la relation client peuvent donc être ajoutées de différentes manières. Cela permet de choisir la méthode qui fonctionne le mieux pour l’organisation.

Pour plus d&#39;informations, voir [Méthodes de transfert de données dans Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=fr){target=_blank}.

+++

+++ Effectuez une personnalisation plus approfondie en mélangeant les audiences Target avec d’autres audiences Adobe Experience Cloud

La combinaison des audiences qui se trouvent dans différentes solutions [!DNL Adobe Experience Cloud] permet de mieux comprendre les clients et d’effectuer une personnalisation plus approfondie. Par exemple, si [!DNL Target] fournit des données d’audience en temps réel, [!DNL Adobe Analytics] fournit des données d’audience historiques. La combinaison des deux peut aider à identifier le moment où le comportement d’un client est cohérent et le moment où il peut être possible d’agir sur un nouveau comportement. Pour ce faire, cliquez sur le menu déroulant en regard de **[!UICONTROL Tous les visiteurs]** lors de la création d’une activité, cochez les cases d’un maximum de vingt audiences, cliquez sur **[!UICONTROL Combiner plusieurs audiences]**, puis cliquez sur **[!UICONTROL Enregistrer]**.

Pour obtenir des instructions détaillées, consultez [Combinaison de plusieurs audiences](/help/main/c-target/combining-multiple-audiences.md).

**Important :** [!DNL Adobe Audience Manager] audiences sont automatiquement disponibles dans [!DNL Target]. Le partage d&#39;audience [!DNL Adobe Analytics] nécessite une configuration manuelle : cochez la case **[!UICONTROL Créer une audience Experience Cloud]** pendant le processus de création d&#39;audience dans [!DNL Analytics]. Ensuite, dans [!DNL Target], cliquez sur **[!UICONTROL Importer des audiences Experience Cloud]**.

+++

+++ Exporter les données de Target pour les utiliser avec des outils tiers

Avec les jetons de réponse, les administrateurs et administratrices peuvent extraire des données de [!DNL Target] et les intégrer à des outils tiers. Cela peut s’avérer utile pour ajouter [!DNL Target] données aux données collectées dans un outil de sondage. Par exemple, si une enquête révèle qu’un échantillon de la population a attribué la note « 9 » à une expérience et qu’un autre a attribué la note « 4 » à une autre expérience, les données [!DNL Target] indiquent qui a vu l’expérience A et qui a vu l’expérience B. Les jetons de réponse peuvent également exporter les données [!DNL Target] vers un entrepôt de données interne. Pour ce faire, cliquez sur **[!UICONTROL Administration]**, puis activez le bouton en regard du jeton de réponse souhaité. Ensuite, créez une activité. Les données sont alors prêtes à être transférées au fournisseur tiers. Les outils de débogage vérifient que [!DNL Target] exporte les données.

Pour obtenir des instructions détaillées, voir [Jetons de réponse](/help/main/administrating-target/response-tokens.md).

**Conseil utile :** avant qu’un administrateur puisse activer un jeton de réponse associé à un tiers, un développeur doit établir un partenariat avec cette société tierce.

**Commencez par :** Assurez-vous que la version 1.1 ou ultérieure d’at.js est utilisée. Avec une version précédente, les jetons de réponse sont visibles, mais at.js ne peut pas les utiliser.

+++

+++ Créez des audiences à partir de ces variables clés pour augmenter la valeur d’une activité

Lors de la création d’audiences pour le ciblage ou le test de promotions et d’offres, tenez d’abord compte des variables suivantes :

* **Comportemental :** modèles de visites sur le site et modèles d’achat
* **Référent :** sites et campagnes référents
* **Temporel :** heures de la journée, jours de la semaine et facteurs saisonniers
* **Hors ligne :** modèles de visite et d’achat dans les magasins physiques
* **Environnement :** pays d’origine, système d’exploitation et type de navigateur

+++

## Administration et configuration des activités

Les conseils suivants concernent l’accès utilisateur, les options de configuration des activités et l’assurance qualité.

+++ Accorder aux utilisateurs le niveau d’accès nécessaire pour effectuer leur travail

[!DNL Target Premium] permet aux administrateurs de contrôler le niveau d&#39;accès donné aux différentes équipes internes et externes, ce qui permet de travailler avec les données de l&#39;organisation tout en assurant leur sécurité.

Pour plus d’informations, voir [Autorisations des utilisateurs d’Enterprise](/help/main/administrating-target/c-user-management/property-channel/property-channel.md).

**Conseil utile :** lors de l’ajout d’utilisateurs, si le nom d’un membre de l’équipe n’a pas été précédemment ajouté à l’organisation, comme cela pourrait être le cas pour un employé d’une agence tierce, la saisie de son adresse e-mail et de son mot de passe déclenche une invitation par e-mail à rejoindre l’espace de travail d’une équipe.

Dans [!DNL Target Standard], [trois niveaux d&#39;accès](/help/main/administrating-target/c-user-management/c-user-management/user-management.md) peuvent toujours être affectés, avec des rôles en lecture seule, d&#39;éditeur et d&#39;approbateur.

+++

+++ Découvrez les performances d’une offre sur un parcours client en la testant sur chaque page du parcours

Le test d’une offre, telle que la livraison gratuite, sur chaque page d’un parcours client montre les performances de l’offre lors d’un parcours qui se déroule sur plusieurs pages d’un site web.

Pour obtenir des instructions détaillées, voir [Activité multipage](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md).

**Conseil utile :** La modification de l’URL après la spécification d’une plage de pages réinitialise l’expérience, de sorte que les variations spécifiées n’apparaissent plus. Lorsque l’URL doit être modifiée, redéfinissez l’expérience.

+++

+++ Tester une offre avec différentes audiences pour déterminer si les audiences ont des préférences différentes

Avec les versions d’expérience , un test peut s’exécuter avec des variations pour autant d’audiences que nécessaire. Par exemple, une bannière publicitaire offrant la livraison gratuite peut utiliser des images et des variations de devise pour les clients situés aux États-Unis, au Royaume-Uni et aux Émirats arabes unis sans exécuter de tests pour trois audiences différentes.

Pour obtenir des instructions détaillées, consultez [Audiences d’expériences multiples dans un test A/B](/help/main/c-activities/t-test-ab/t-test-create-ab/target-experience-to-multiple-audiences.md).

+++

+++ Gagnez du temps en répliquant des expériences d’activité sur des pages similaires

Une variation créée sur une page web, telle qu’une nouvelle couleur de bouton, peut être appliquée automatiquement à toutes les pages qui partagent le même modèle. Les pages peuvent être spécifiées ou les variations peuvent être appliquées à toutes les pages similaires sur le site web.

Pour obtenir des instructions détaillées, consultez [Inclure la même expérience sur des pages similaires](/help/main/c-experiences/c-visual-experience-composer/temtest.md).

+++

+++ Réduire l’encombrement de la bibliothèque d’audiences en créant des audiences à usage unique

Lors du ciblage d’un segment qui n’est plus ciblé (par exemple, les clients affectés par un événement météorologique inattendu), une audience à usage unique permet d’accomplir le travail sans encombrer la bibliothèque d’audiences. Cela facilite la recherche des audiences qui sont utilisées à plusieurs reprises.

Pour obtenir des instructions détaillées, consultez [Création d’une audience d’activité unique](/help/main/c-target/creating-activity-only-audience.md).

**Fonctionnalité très demandée :** les clients ont demandé la possibilité d’empêcher l’enregistrement automatique des audiences à usage unique dans la bibliothèque d’audiences. Ils n’ont plus à supprimer manuellement les audiences pour que leurs bibliothèques soient organisées.

+++

+++ Exécutez plus rapidement des tests simples en évitant de les soumettre au processus d’assurance qualité standard.

Le fait d’attendre pendant des semaines qu’une activité soit prête à être lancée pour terminer le processus d’assurance qualité standard ralentit les tests. La plupart des activités peuvent être testées par contrôle qualité en transmettant quelques liens d’assurance qualité à vos collègues afin qu’ils les testent sur différents navigateurs. Les efforts qui changent radicalement la fonction du site nécessitent probablement davantage de tests d&#39;assurance qualité, mais il devrait y avoir moins de ces activités et beaucoup plus d&#39;activités de base. L’ajout de contrôles des droits plus efficaces, afin que moins de personnes puissent activer complètement des éléments, ajoute également des limites significatives et permet d’accomplir ce qui est nécessaire sans sacrifier la rapidité et l’efficacité. Une autre option consiste à désigner une ressource informatique chargée de superviser en temps voulu le processus d’assurance qualité.

Pour obtenir des instructions détaillées, voir [AQ d’activité](/help/main/c-activities/c-activity-qa/activity-qa.md).

+++

## Test de la conception et du trafic

Les conseils suivants expliquent où effectuer les tests, leur complexité et l’emplacement des tests dans le funnel.

+++ Exécutez des tests sur les pages à trafic élevé afin qu’elles atteignent plus rapidement la signification statistique

De nombreux professionnels du marketing lancent des programmes d’optimisation pour la segmentation et le ciblage d’audience sans vérifier si les niveaux de trafic et d’audience représentés fournissent des résultats significatifs au cours de la période de test pour leurs objectifs d’optimisation et de conversion. Pour éviter cette erreur courante, déterminez à l’avance les éléments suivants :

* Nombre de visiteurs et visiteuses uniques quotidiens de la page
* Taux de conversion de la page
* Durée prévue d’exécution du test avant qu’il puisse être déclaré terminé en toute confiance

**Conseil utile :** Utilisez le [!DNL Adobe Target] [Calculateur de taille d’échantillon](/help/main/c-activities/t-test-ab/sample-size-determination.md#section_6B8725BD704C4AFE939EF2A6B6E834E6) pour déterminer la taille d’échantillon nécessaire à la réussite du test.

+++

+++ Concevez des tests plus simples pour vous assurer qu’ils peuvent être créés et implémentés

Une fois tous les aspects de la conception de test pris en compte, un plan peut devenir très complexe. En fonction de l’état d’avancement de l’entreprise en matière de tests, et de la capacité du groupe à concevoir, coder, exécuter et analyser les résultats, déterminez si le test semble trop ambitieux. Si c’est le cas, réduisez sa portée et sa complexité. Il est préférable de commencer petit que de ne pas effectuer le test du tout, car l’effet élévateur à impact ne peut pas être généré si le test ne se lance jamais. Il est important d&#39;équilibrer les aspirations de l&#39;équipe avec les réalités des ressources et des capacités.

+++

+++ Diviser les tests complexes en activités de test plus petites afin de les rendre réalisables

Au lieu de développer un test volumineux avec plusieurs variables et un développement complexe, développez une série de tests plus petits et moins complexes avec un minimum de variables. Cela permet de mieux comprendre les performances des tests en fonction de variables spécifiques. Cela réduit également les problèmes techniques qui accompagnent le développement de projets plus importants.

![Illustration de la division des tests complexes](/help/main/c-intro/assets/break-complex-tasks.png)

+++

+++ Maximisez l’impact du test en effectuant des tests vers la fin du funnel de conversion.

Les tests effectués aussi près que possible de la page sur laquelle les visiteurs cliquent sur Effectuer l’achat, Envoyer la demande ou Effectuer une conversion donnent généralement les résultats les plus probants. Les visiteurs qui atteignent la fin du funnel sont plus qualifiés, ont investi plus de temps et sont prêts à effectuer des achats. Par conséquent, tester les informations sur leurs préférences et leurs actions peut vous aider à apporter des changements rentables. Les pages du parcours d’achat sont essentielles pour les taux de conversion. Par conséquent, les tests effectués sur ces pages doivent être communiqués aux principales parties prenantes avant d’être déployés.

![Illustration de l’entonnoir de conversion](/help/main/c-intro/assets/conversion-funnel.png)

+++

## Résultats, itération et communication

Les conseils suivants expliquent comment agir sur les résultats des tests et comment les partager.

+++ Mettez constamment à jour les tests pour apporter des améliorations itératives

Si l’hypothèse ne se vérifie pas, réfléchissez aux moyens d’améliorer le test. Même si aucune des expériences testées n’a donné de meilleurs résultats, l’expérience n’a pas été une perte de temps. Un test réussi ne signifie pas toujours une augmentation des recettes ou des conversions. Si le test a confirmé l&#39;hypothèse, le travail est en voie de développer une théorie générale. Même lorsqu&#39;il y a un résultat clairement gagnant, ne vous arrêtez pas là. Trop souvent, les professionnels du marketing réalisent un test une seule fois, puis misent sur ces résultats sans comprendre ce qui a conduit au succès. Au contraire, envisagez de reproduire ces résultats pour déterminer la clé de la réussite. Cela permet d’obtenir des informations plus précises pour les campagnes futures.

+++

+++ Comparer les activités de tests et de personnalisation pour obtenir des idées afin d’améliorer le ciblage

La comparaison des performances de conversion de différentes audiences dans le cadre de différents tests effectués à différents emplacements peut aider à cibler et à affiner la stratégie d’optimisation d’une entreprise. Les comparaisons de tests identifient les audiences les plus intéressantes à tester, celles qui devraient recevoir des expériences ciblées et les types d’expériences les plus susceptibles de susciter une réponse.

Par exemple, un client des services financiers a lancé une campagne promotionnelle pour une carte de crédit qui comportait des incentives pour des événements sportifs professionnels. Grâce à des tests multivariés factoriels partiels de ses pages de destination, le client a pu équilibrer de façon optimale les messages sur les avantages des cartes de crédit et les incentives sportifs pour cibler différentes audiences de sa clientèle. Cette approche a permis à la société de tirer parti de la conversion et de l’optimiser lors d’une période critique entourant un événement sportif majeur.

+++

+++ Rendez les tests utiles en les lançant uniquement si les données peuvent être utilisées

Un test est inutile sans clarté sur la manière d’agir sur les données. Cela inclut la connaissance des mesures de succès clés, ce qui doit se passer pour obtenir un résultat probant, comment assurer le suivi des résultats de test et ce qu’il faut faire des informations sur l’audience. Pour un test rapide et réussi, chaque groupe impliqué dans le test (développeurs, talents créatifs, spécialistes des tests, etc.) doit connaître son rôle avant le lancement du test.

+++

+++ Avant de lancer un test, assurez-vous que l’entreprise soutient le gagnant

Les organisations d’optimisation performantes adhèrent au concept des tests et comprennent que les opinions professionnelles, pour lesquelles un test est concluant, ne se vérifient pas toujours. Ils déterminent l’expérience gagnante sur la base de données solides et sont impatients et disposés à activer l’expérience gagnante une fois les résultats connus, même si elle n’est pas conforme aux attentes ou semble contre-intuitive.

Par exemple, un client des services de santé Adobe a récemment démontré l’intérêt des tests en démontrant qu’une bannière à forte identification, dont l’équipe avait estimé qu’elle allait réussir, avait en réalité un impact négatif sur la conversion. Si une organisation n’a pas encore entièrement adopté les tests, il est préférable de commencer par des tests plus simples et de moindre envergure, afin de pouvoir apporter des modifications progressives à partir des résultats des tests.

+++

+++ Annoncez le lancement d’un test pour éviter toute inquiétude lors de la modification du site

L’un des avantages de la configuration des activités pour l’utilisation des paramètres d’assurance qualité est que les liens peuvent être partagés avec tous les membres de l’équipe. Cela permet à davantage de personnes de prendre conscience de l’activité et de s’assurer qu’elles ne supposent pas que le site ne fonctionne pas correctement lorsqu’elles rencontrent une variante de test.

Une fois les tests terminés, la communication des lancements de campagne, des résultats des tests et, en particulier, des enseignements tirés permet de renforcer la sensibilisation et l’intérêt pour les résultats des tests. Le partage des résultats avec tous les membres de l’organisation permet également d’éviter de tester à nouveau une hypothèse, d’éduquer chaque personne sur les méthodes qui fonctionnent et de les aider à fondamentalement remettre en question leurs propres idées sur les méthodes qui fonctionnent, sur la base des résultats. Il est recommandé de préparer un modèle à utiliser à chaque fois pour partager les résultats et les enseignements clés. Envisagez ensuite la création d’un livre ou d’une présentation Microsoft PowerPoint à partager reprenant l’ensemble de ces enseignements.

+++

## Mobile

Les conseils suivants concernent les activités mobiles, la recherche et les campagnes.

+++ Exploitez les fonctionnalités mobiles pour créer des activités mobiles plus innovantes

Les expériences des utilisateurs de tablettes et de smartphones doivent être axées sur les commandes tactiles comme principale interaction avec les visiteurs, plutôt que sur les clics de souris et les commandes au clavier. Tirez parti des commandes de l’affichage mobile, notamment le glissement des doigts, le toucher, l’action faire glisser, le pincement et le zoom. Utilisez des boutons simples et volumineux pour indiquer les interactions et la navigation, comme un grand panier d’achats ou un bouton de lecture vidéo. Lors de la conception pour la vente au détail mobile, intégrez une visualisation riche des produits optimisée pour le type d’appareil. Cherchez toujours des occasions de déplacer l’expérience utilisateur vers des fonctionnalités interactives de zoom et panoramique intégrées, pour les grandes visionneuses ou en plein écran, de rotation à 360° degrés et de vidéo améliorée.

+++

+++ Aidez les visiteurs à trouver ce qu’ils veulent en optimisant la recherche mobile.

Les utilisateurs mobiles ont un haut niveau d’intention. La majorité d’entre eux utilisent la recherche avant toute autre action sur les sites de m-commerce, ce qui rend l’optimisation de la recherche sur les sites mobiles cruciale. Pour améliorer l’optimisation du moteur de recherche (SEO) pour les appareils mobiles, utilisez des repères de navigation explicites pour faciliter la navigation. Implémentez également des suggestions automatiques et des corrections automatiques dans les zones de saisie de recherche pour résoudre les problèmes de saisie mobile. Offrez des résultats de recherche pertinents et attractifs, optimisés pour la taille et l’emplacement de l’écran.

+++

+++ Atteignez mieux les audiences mobiles à l’aide du ciblage par tranche horaire pour les campagnes AEM mobiles

La répartition des campagnes mobiles en différents segments de la journée permet de comprendre comment et quand atteindre l’audience et comment mieux gérer les dépenses publicitaires quotidiennes.

De nombreux professionnels du marketing commettent l’erreur de ne pas allouer suffisamment de budget pour capturer cette part de voix aux heures où l’utilisation de certains appareils est la plus forte, ce qui fait perdre beaucoup de chiffre d’affaires et de prospects.

Par exemple, le pic d’utilisation des tablettes a généralement lieu le soir et de nombreux utilisateurs naviguent en regardant la télévision. En revanche, les utilisateurs de smartphones accèdent généralement au contenu en déplacement. Les temps de conversion de pointe varient également selon le secteur. Il est donc important de comprendre à quel moment les clients uniques d’une entreprise sont les plus susceptibles d’agir.

+++

## Remarque

Les idées suivantes méritent d’être examinées avant de passer au [chapitre 5 : Inspiration pour les activités de test et de personnalisation](/help/main/c-intro/target-welcome-kit-5.md).

### Être intentionnel lors de la création de tests

* Contrôlez le flux grâce à des parcours visuels intentionnels axés sur les points de conversion.
* Utilisez l&#39;immobilier à bon escient.
* Utilisez la mise au point de l’image afin que les images fonctionnent pour le test et ne soient pas décoratives.
* Réduisez l’encombrement, la friction et le flou grâce à une copie simplifiée.
* Incluez des appels à l’action efficaces lorsque l’utilisateur doit agir.
* Ajoutez de la crédibilité par le biais du contenu généré par l’utilisateur lorsque cela est possible.

### Simplifier le site web

* Ne « forcez » pas les clients à lire. Ils ne le feront pas.
* Faciliter l’analyse du contenu.
* Utilisez des blocs de texte à puces.
* Assurez-vous que la copie suit un processus de pensée clair et séquentiel.

### Utilisation d’appels à l’action efficaces

* Tenez compte du point de vue du client.
* Utilisez un langage orienté vers l’action.
* Tenez compte de la motivation de la conversion.
* Utilisez le résultat de la conversion.
* Assurez-vous que les appels à l’action sont visibles.

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-welcome-kit-4.md}}
