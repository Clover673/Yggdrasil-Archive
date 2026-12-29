# Yggdrasil Archive — Proposition de projet

**Statut du document :** concept préliminaire soumis à discussion  
**Public concerné :** lecteurs et auteurs de fanfictions, développeurs, spécialistes de l'accessibilité, modérateurs et personnes susceptibles de contribuer au projet  
**Précision :** ce document décrit des objectifs et des résultats souhaités. Il ne constitue ni un cahier des charges définitif ni une spécification logicielle validée.

## 1. Résumé en une phrase

Yggdrasil Archive est une proposition de plateforme de fanfiction dotée d'une identité éditoriale centrée sur les histoires, et accordant une place importante à l'accessibilité, à la confidentialité des lecteurs, à la découverte des œuvres et à une modération responsable.

## 2. Les problèmes à examiner

Cette proposition repose sur plusieurs hypothèses. Elles doivent être confrontées à l'expérience des utilisateurs et ne doivent pas être considérées comme des faits établis.

1. Certains lecteurs souhaiteraient des outils de découverte qui prennent mieux en compte les liens entre les fandoms, leurs sous-catégories, leurs adaptations et les crossovers.
2. Certains auteurs et lecteurs aimeraient disposer d'un espace dont l'identité éditoriale mette davantage l'accent sur les intrigues, la construction d'univers, le développement des personnages et les récits spéculatifs.
3. L'accessibilité est parfois considérée comme un ensemble d'améliorations facultatives. Ce projet propose au contraire d'en faire une exigence fondamentale dès la conception.
4. Les lecteurs pourraient préférer des fonctions d'historique de lecture et de recommandation qui limitent autant que possible la collecte de données personnelles sur les serveurs.
5. Une plateforme a besoin de procédures de modération et de traitement des atteintes aux droits d'auteur qui soient compréhensibles, assurées par des personnes en nombre suffisant et assorties de possibilités de recours.

## 3. Public concerné

Les utilisateurs potentiels pourraient notamment être :

- Les auteurs et lecteurs de fanfictions intéressés par les récits axés sur l'intrigue, la construction d'univers, les univers alternatifs, les crossovers et les cadres imaginaires complexes.
- Les lecteurs qui utilisent la navigation au clavier, des lecteurs d'écran, des outils de grossissement ou d'autres technologies d'assistance.
- Les personnes qui souhaitent mieux contrôler leur progression de lecture, leur bibliothèque personnelle et leurs données.
- Les personnes intéressées par la bêta-lecture et les retours constructifs.

Cette orientation n'a pas pour objectif de définir qui serait un « vrai » auteur de fanfiction, ni de laisser entendre que les autres genres seraient moins légitimes.

## 4. Identité éditoriale : une piste à débattre, pas une décision imposée

Le concept initial donne la priorité aux histoires dont la romance n'est pas le sujet central. La romance pourrait y apparaître comme intrigue secondaire, et les relations seraient traitées selon les mêmes principes, quelle que soit l'orientation des personnages concernés.

Il s'agit d'un choix éditorial sensible qui doit être discuté avec les utilisateurs potentiels avant toute adoption. La plateforme ne devrait pas déduire le genre d'une histoire à partir du genre ou de l'orientation des personnages, ni rejeter automatiquement une œuvre sur la seule base de mots-clés.

Avant l'adoption d'une quelconque politique, le projet devrait publier :

- Des exemples clairs d'œuvres qui entreraient ou non dans le périmètre éditorial envisagé.
- Une procédure transparente d'examen et de recours.
- Des règles appliquées de manière cohérente, indépendamment de l'identité ou de l'orientation des personnages représentés.
- Une procédure permettant de réexaminer cette politique à la lumière des retours de la communauté.

## 5. Principes du projet

### 5.1. L'accessibilité comme exigence de base

Les principaux parcours de lecture, de publication, de gestion de compte et de découverte devraient être utilisables au clavier seul et testés avec des lecteurs d'écran. Les utilisateurs devraient pouvoir agrandir le texte et le contenu. La couleur ne devrait jamais être le seul moyen de transmettre une information. Les animations et les mouvements devraient pouvoir être réduits ou désactivés.

L'accessibilité devrait être évaluée avec des personnes en situation de handicap, et pas uniquement déduite des résultats d'outils de vérification automatisés.

### 5.2. La confidentialité dès la conception

La plateforme ne devrait collecter que les données nécessaires à son fonctionnement. Elle devrait expliquer quelles données sont stockées, pour quelles raisons, pendant combien de temps et avec qui elles sont éventuellement partagées.

La conservation locale de la progression de lecture est envisagée comme comportement par défaut. Toutefois, certaines fonctions — comme les notifications, la synchronisation entre plusieurs appareils, la modération ou la prévention des abus — pourraient nécessiter la conservation limitée de certaines données sur les serveurs. Ces compromis devraient être expliqués honnêtement.

Le principe « local-first » (priorité au traitement et au stockage local) ne devrait pas être présenté comme du « zero knowledge » (absence de connaissance côté serveur) à moins qu'une expertise en sécurité ait confirmé que cette expression est exacte pour la fonction concernée.

### 5.3. Sécurité et modération

La plateforme devrait proposer des règles claires, un mécanisme de signalement accessible, un examen humain assuré par des personnes formées, des niveaux de sanction documentés et une procédure de recours.

Des systèmes automatisés pourraient aider à trier ou à prioriser les signalements, mais ne devraient pas constituer l'unique fondement de sanctions importantes.

Une politique de modération n'est crédible que si le projet peut expliquer qui effectuera ce travail, quels délais de réponse sont réalistes et comment les accès des modérateurs seront contrôlés.

### 5.4. Les auteurs conservent le contrôle de leurs œuvres

Les auteurs devraient conserver les droits sur leurs contributions originales, sous réserve des droits portant sur les œuvres sources qu'ils ne détiennent pas. Toute licence accordée à la plateforme pour héberger les contenus devrait être limitée, non exclusive et expliquée clairement.

Les utilisateurs devraient pouvoir comprendre comment modifier, exporter ou supprimer leurs contenus, sous réserve des obligations légales légitimes et des impératifs de sécurité.

### 5.5. Aucun avantage payant

La lecture, l'écriture, l'accessibilité, la sécurité et les fonctions essentielles de découverte ne devraient pas nécessiter de paiement.

Si une formule d'adhésion donnant accès à des éléments cosmétiques ou un système de dons était un jour envisagé, il ne devrait en aucun cas influencer le classement des résultats de recherche, les recommandations, la priorité accordée aux demandes de modération ou l'accès aux fonctions essentielles.

## 6. Une première version envisageable (MVP)

Le MVP (*Minimum Viable Product*, ou version minimale viable) devrait être suffisamment limité pour qu'une petite équipe puisse le développer, le tester, le sécuriser et l'exploiter dans de bonnes conditions.

Périmètre proposé :

- Inscription, connexion et récupération de compte.
- Profil d'auteur de base et réglages de confidentialité.
- Création, modification, publication et dépublication d'une histoire.
- Ajout, modification, organisation et publication de chapitres.
- Lecture des histoires sur ordinateur et appareil mobile.
- Métadonnées de base pour les fandoms et les tags.
- Recherche accompagnée d'un nombre limité de filtres utiles.
- Commentaires avec des réglages de contrôle pour les utilisateurs.
- Signalement des contenus et processus de modération documenté.
- Accessibilité des parcours essentiels.
- Sauvegardes automatiques et procédures de restauration testées.
- Surveillance opérationnelle de base et procédure de réponse aux incidents.

Le MVP ne devrait pas chercher à intégrer dès le départ toutes les fonctions avancées imaginées pour le concept initial. La bêta-lecture collaborative, les systèmes de recommandation complexes, les outils avancés de gestion des spoilers, la messagerie, les nombreux formats d'export et les abonnements cosmétiques pourraient être étudiés ultérieurement.

## 7. Fonctions à envisager après le MVP

Il s'agit de pistes possibles, et non d'engagements de développement :

- Une classification structurée des fandoms et une découverte avancée des crossovers.
- Des bibliothèques personnelles et des recherches sauvegardées.
- Le suivi de la progression de lecture et sa synchronisation facultative.
- Des commentaires et pages de référence tenant compte des spoilers.
- Un annuaire de bêta-lecteurs et un processus de proposition de corrections.
- Des améliorations des exports EPUB et des formats accessibles.
- Des parcours de lecture compatibles avec DAISY et le braille, à définir et à valider avec les personnes qui les utilisent.
- Des notifications facultatives.
- Des recommandations accompagnées de réglages de confidentialité compréhensibles.

## 8. Questions à résoudre avant toute ouverture au public

La plateforme ne devrait pas être ouverte au public avant que des personnes qualifiées aient examiné les sujets suivants et que les principaux risques aient été traités.

### Droits d'auteur et cadre juridique

- Dans quels pays ou territoires le service sera-t-il exploité ?
- Quelles conditions encadreront les œuvres publiées par les utilisateurs et la licence d'hébergement accordée à la plateforme ?
- Quelle procédure permettra de traiter les réclamations pour atteinte aux droits d'auteur, les éventuelles contestations ou demandes de réexamen, ainsi que les récidives ?
- Quelles règles s'appliqueront aux mineurs et au traitement des données personnelles dans chaque territoire visé ?
- Quelles obligations pourraient s'appliquer au service au titre des réglementations pertinentes, notamment le RGPD et, lorsque cela s'applique, le règlement européen sur les services numériques (DSA) ou le DMCA américain ?
- Qui assumera la responsabilité juridique de l'exploitation du service ?

Cette liste recense des questions nécessitant l'avis de professionnels compétents. Elle ne constitue pas un conseil juridique et ne prétend pas établir que le projet serait déjà conforme à une réglementation.

### Sécurité et confidentialité

- Quelles données personnelles seront collectées, et pour quelles raisons ?
- Pendant combien de temps les données de compte, les journaux techniques, les signalements et les sauvegardes seront-ils conservés ?
- Comment les secrets techniques, les clés de chiffrement et les comptes administrateurs seront-ils protégés et gérés ?
- Comment empêcher que les œuvres privées et les données propres à chaque utilisateur soient exposées dans des caches publics ou des index de recherche ?
- Comment les sauvegardes seront-elles restaurées et testées ?
- Comment les failles de sécurité pourront-elles être signalées et prises en charge ?

### Exploitation et pérennité

- Qui assurera l'hébergement et la maintenance du service ?
- Quels seraient les coûts mensuels prévisibles pour un faible, un moyen et un important niveau d'utilisation ?
- Qui prendra en charge la modération, l'assistance aux utilisateurs, les signalements d'abus et les incidents ?
- Que se passera-t-il si le projet perd ses responsables techniques ou ses financements ?
- Comment les utilisateurs pourront-ils récupérer leurs œuvres si le service ferme ?

## 9. Questions destinées aux développeurs

Le projet recherche notamment des avis critiques et des évaluations de faisabilité sur les points suivants :

1. Quelle serait l'architecture la plus simple et raisonnable pour le MVP ?
2. Quelles exigences sont inutilement complexes ou contradictoires ?
3. Quelles fonctions devraient être supprimées ou reportées ?
4. Quels sont les principaux risques en matière de sécurité et d'exploitation ?
5. À quoi pourrait ressembler un premier prototype raisonnable ?
6. Quelles décisions devraient rester ouvertes tant que les retours des utilisateurs n'ont pas été recueillis ?

Aucun framework, aucune base de données, aucun hébergeur et aucun moteur de recherche ne sont définitivement choisis dans cette proposition.

## 10. Questions destinées aux communautés de fanfiction

1. Une plateforme centrée sur les histoires, avec cette orientation éditoriale, pourrait-elle vous intéresser ?
2. Quelles fonctions des plateformes existantes vous paraissent indispensables ?
3. Quels aspects de cette proposition témoignent d'une mauvaise compréhension du fonctionnement des communautés de fanfiction ?
4. Qu'est-ce qui pourrait vous inspirer confiance — ou au contraire vous inciter à vous méfier — d'une nouvelle plateforme ?
5. Quelles améliorations en matière d'accessibilité ou de confidentialité seraient les plus importantes à vos yeux ?
6. Quelles règles vous sembleraient inacceptables ou nécessiteraient une formulation beaucoup plus précise ?

## 11. À quoi ressemblerait une réussite à ce stade ?

L'objectif immédiat n'est pas de recruter une équipe ni de promettre une date de lancement. Il est de déterminer si le problème identifié est réel, si l'orientation proposée répond à des attentes et si un prototype limité et responsable serait réalisable.

Un résultat utile pourrait être :

- Une liste d'hypothèses invalidées par les retours des utilisateurs.
- Un MVP plus limité et mieux défini.
- Une évaluation technique réalisée par des développeurs expérimentés.
- Une liste des risques juridiques et de modération à traiter.
- Une décision argumentée de poursuivre, de revoir le projet ou de l'arrêter.

Ces trois issues — poursuivre, revoir ou arrêter — sont toutes légitimes.
