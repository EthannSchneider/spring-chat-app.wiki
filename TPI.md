# Analyse préliminaire
## Introduction

Ce chapitre présente une introduction à une application développée avec Spring Boot en Java et Angular comme langage de frontend. L'objectif de ce projet est de créer une application de chat en ligne, offrant aux utilisateurs la possibilité de s'enregistrer, de se connecter, d'ajouter des amis, d'envoyer des messages et de créer des groupes de communication.

## Objectifs

Les objectifs de ce projet sont les suivants :
- Développer une application de chat en ligne avec un backend Spring Boot en Java et un frontend Angular en 90 heure.
    - Permettre aux utilisateurs de s’enregistrer et de se connecter.
    - Ajouter un utilisateur en ami.
    - Envoyer un message à un utilisateur (Texte, éventuellement plus…).
    - Créer des groupes de communication avec plusieurs utilisateurs.
- Garantir la sécurité de l'application nottament avec Spring Security.
- Peaufiner et optimiser l'application en fonction des retours des utilisateurs.
- Explorer de nouvelles fonctionnalités pour enrichir l'expérience globale.

## Planification initiale

> ⚠️ **tests** are counted in development time 

| Tâche | Temps |
|-|-|
| mise en place de l'environment | 3h |
| Planification des tâches | 8h |
| Implémentation des l'enregistrement/connexion des utilisateur | 10h |
| Implémentation des amis et de l'ajout en ami d'un utilisateur | 8h | 
| Implémentation des groupes d'utilisateurs | 8h | 
| Implémentation de l'envoie de message a des utilisateurs  et des groupes | 8h | 
| Implémentation d'un websocket pour l'échange des messages | 9h | 
| Implémentation d'une interface utilisateur | 15h | 
| Test manuelle de l'application / recherche de bug | 6h |
| création de la documentation pour le rendu du projet  | 15h |
|||
| Total | 90h |

# Analyse / Conception
## Concept
### Swagger API 
Swagger est un outil puissant et largement utilisé dans le développement d'API. Son utilisation au sein de notre projet de chat en ligne présente de nombreux avantages. Tout d'abord, Swagger nous permet de documenter facilement notre API, en fournissant une vue claire et structurée de toutes les routes, des paramètres d'entrée et de sortie, ainsi que des schémas de données associés. Cela facilite grandement la compréhension de notre API par les développeurs (frontend/backend) et les testeurs.

![User](img/UserSwagger.png)

![Group](img/GroupSwagger.png)

![Friends](img/FriendsSwagger.png)

![Authentication](img/AuthenticationSwagger.png)

Ci-dessous, vous trouverez un aperçu des détails de la documentation Swagger générée automatiquement. J'ai documenté les types de retour, les schémas pour tous les body de requête et les schémas de retour. Si vous avez besoin de la documentation Swagger complète, n'hésitez pas à me le demander.

![apiRegister](img/RegisterAPISwagger.png)

![apiSendMessageToGroup](img/SendMessageAPISwagger.png)

Les schémas sont également documentés ici.

![Schema](img/SchemaSwagger.png)

### Interface utilisateur de demo

Malheureusement je n'ai pas pu finir l'interface graphique de test par manque de temps.
Actuellement l'interface peut :
- Login
- Register 
- Envoyer un message a un utilisateur 
- Voir les messages
- Lister les amis 
- Ajouter en amis 
- Accepter/Rejeter une demande d'ami

Les interfaces ne sont pas spécialement esthétiques ou ergonomiques, ce sont des interfaces de démonstration / tests.

#### Conversation

![Conversation List](img/ConversationList.png)

![Conversation](img/Conversation.png)

#### Friends

![Friends](img/Friends.png)

#### Login & Register

![Login](img/Login.png)

![Register](img/Register.png)

## Stratégie de tests

**Améliorations possibles pour les tests :**
- Tester les contrôleurs de l'application, ce qui n'a pas pu être réalisé par manque de temps.

![Test Auto](img/TestAutomatique.png)

## Risques techniques

<table style="border: 1px solid white;">
    <tr>
        <th colspan="9"> Tableau Des Risques <th>
    </tr>
    <tr>
        <th> Majeur <th>
        <td> Technologie qui marche pas  <td>
        <td>  <td>
        <td>  <td>
        <td>  <td>
    </tr>
    <tr>
        <th> Trés grave <th>
        <td>  <td>
        <td> Envoie de message <td>
        <td>  <td>
        <td>  <td>
    </tr>
    <tr>
        <th> Significatif <th>
        <td> Authentification <td>
        <td> gestion des groupes et des amis <td>
        <td>  <td>
        <td>  <td>
    </tr>
    <tr>
        <th> Mineur <th>
        <td>  <td>
        <td>  <td>
        <td> Interface utilisateurs <td>
        <td> Websocket <td>
    </tr>
    <tr>
        <td>  <td>
        <th> Improbable <th>
        <th> Peu probable <th>
        <th> Probable <th>
        <th> Presque certain <th>
    </tr>
</table>

## Planification 

| Tâche | Temps |
|-|-|
| mise en place de l'environment | 3.25h |
| Planification des tâches | 2h |
| Implémentation des l'enregistrement/connexion des utilisateur | 15h |
| Implémentation des amis et de l'ajout en ami d'un utilisateur | 11h | 
| Implémentation des groupes d'utilisateurs | 3.5 | 
| Implémentation de l'envoie de message a des utilisateurs  et des groupes | 7.5 | 
| Implémentation d'un websocket pour l'échange des messages | 8.5 | 
| Implémentation d'une interface utilisateur | 17 | 
| Test manuelle de l'application / recherche de bug | 2h |
| création de la documentation pour le rendu du projet  | 8.25 |
|||
| Total | 90h |

## Dossier de conception

- Logiciels 
    - Visual Studio Code
    - Java 17.0.10 2024-01-16
    - Maven 3.9.6
    - Spring boot 3.2.2
    - Angular 17.3

# Réalisation
## Dossier de réalisation

Ce projet a été réalisé avec la methode Kanban.

Le projet a été réalisé sur la branche develop.

Librairie externe utilisé : 
- Spring boot 
- jsonwebtoken
- apache derby
- lombok
- springdoc
- frontend-maven-plugin
- Angular

Les librairies externe utilisé se trouve le `pom.xml`

## Description des tests effectués

J'ai fais des test unitaire car :

- Fiabilité du Code : Les tests unitaires assurent que chaque partie de votre code fonctionne comme prévu. Cela évite les bugs et garantit que votre application se comporte correctement.
- Facilité de Maintenance : Les tests unitaires servent de documentation vivante pour votre code. Ils aident les développeurs à comprendre rapidement comment utiliser chaque composant et à détecter les erreurs lors des modifications ultérieures.
- Détection Précoce des Erreurs : Les tests unitaires identifient les problèmes dès le début du développement, ce qui permet de les corriger rapidement avant qu'ils ne deviennent des problèmes plus graves.
- Bonne Conception : En écrivant des tests unitaires, vous encouragez une conception modulaire de votre code, ce qui le rend plus flexible et plus facile à étendre.
- Intégration Continue : Les tests unitaires sont essentiels pour l'intégration continue. Ils permettent de s'assurer automatiquement que les changements apportés au code ne provoquent pas de régressions et maintiennent la stabilité de l'application.

En résumé, les tests unitaires sont indispensables pour garantir la qualité et la fiabilité de mon application Java. Ils mon aidé à éviter les erreurs, à faciliter la maintenance et à maintenir la confiance dans votre code tout au long de son cycle de vie.

## Erreurs restantes  

- [Regression : Cannot delete group if there is message in it ](https://github.com/EthannSchneider/spring-chat-app/issues/13)
- [Finish and continue websocket](https://github.com/EthannSchneider/spring-chat-app/issues/7)
- [Secret Key should have a config to set where it need to be stored](https://github.com/EthannSchneider/spring-chat-app/issues/8)
- [Have a better ui and finish already done one](https://github.com/EthannSchneider/spring-chat-app/issues/9)

# Conclusions

Objectifs Atteints / Non-Atteints :

- Les objectifs atteints incluent le développement réussi d'une application de chat en ligne fonctionnelle avec un backend robuste et sécurisé, ainsi qu'un prototype frontend.
- Les objectifs non-atteints pourraient inclure des fonctionnalités supplémentaires ou des améliorations de l'interface utilisateur qui n'ont pas été implémentées dans le cadre du projet initial en raison de contraintes de temps ou de ressources.

Points positifs :

- L'utilisation de Spring Boot et Angular a permis de développer rapidement une application stable et performante.
- L'intégration de tests unitaires a amélioré la qualité du code et facilité la détection des erreurs.

Points négatifs :

- Certaines fonctionnalités pourraient être encore perfectibles ou manquantes en raison de contraintes de temps ou de ressources.
- Des difficultés techniques ou des problèmes de configuration ont pu retarder certains aspects du développement.

Suites Possibles pour le Projet (Évolutions & Améliorations) :

- L'amélioration des test unitaire pour avoir la possibilité de tester les controlleurs.
- La mise en place d'une stratégie de déploiement continue et d'une surveillance proactive pourrait aider à garantir la stabilité et la fiabilité de l'application à long terme.
- Des améliorations de l'interface utilisateur, de la sécurité et des performances pourraient également être envisagées pour répondre aux besoins changeants des utilisateurs et aux avancées technologiques.

# Annexes
## Résumé 
Ce rapport présente le développement d'une application de chat en ligne, mettant en avant le backend réalisé avec Spring Boot en Java, accompagné d'un prototype frontend créé avec Angular. Ce rapport met en évidence l'importance d'une architecture backend solide et d'une interface utilisateur bien pensée pour le développement d'une application de chat en ligne performante et sécurisée.

Le processus de développement s'est déroulé en plusieurs étapes. Après une analyse approfondie des exigences fonctionnelles, l'architecture backend a été conçue et implémentée avec Spring Boot. Cette décision a été motivée par la robustesse et la flexibilité de Spring Boot, ainsi que par sa compatibilité avec les meilleures pratiques de développement. En parallèle, le frontend a été prototypé avec Angular pour présenter les fonctionnalités principales de l'application.

Le résultat final est d'avoir une application de chat en ligne fonctionnelle et sécurisée. Le backend développé avec Spring Boot assure une gestion efficace des utilisateurs, des salons de discussion et des messages, tout en garantissant la sécurité des données. Le prototype frontend réalisé avec Angular démontre l'interface utilisateur de l'application, offrant une démonstration de qualité.

## Bibliographie
Spring Boot : Framework Java pour faire des applications web
Token Bearer : Un Bearer token est un type de token utilisé pour l'authentification et l'autorisation. Il est utilisé dans les applications web et les API pour stocker les informations d'identification de l'utilisateur et indiquer l'autorisation pour les requêtes et l'accès.

## Journal de travail

| Jours | Temps | Type | Description | Remarque/Problème |
|-|-|-|-|-|
| 28-Mar | 2.25 | Documentation | Finissions de la documentation sur les dernière partie + mise en page | |
| 26-Mar | 2.25 | Documentation | Documentation partie conception + mise en place d'une documentation openapi | |
| 26-Mar | 2.25 | Documentation | Documentation finissions de la partie sur l'analyse préliminaire | |
| 25-Mar | 1.50 | Documentation | Remise au propre de la partie Analyse préliminaire| |
| 23-Mar | 2.50 | Implémentation | Ajout de l'ui pour les disctutions entre utilisateurs | |
| 22-Mar | 1.50 | Implémentation | Ajout de l'ui pour les disctutions entre utilisateurs | |
| 22-Mar | 2.50 | Implémentation | Ajout de l'ui pour la liste de conversation  | |
| 21-Mar | 1.25 | Implémentation | Ajout UI pour la gestion des amis  |  |
| 21-Mar | 0.75 | Implémentation | Finis de faire la page de register |  |
| 19-Mar | 1.00 | Implémentation | Commencement de la page de register sur le front |  |
| 19-Mar | 1.00 | Implémentation | Finissions du link entre le backend et le frontend  |  |
| 18-Mar | 1.50 | Implémentation | link du backend avec spring jusqu'au front avec maven  |  |
| 15-Mar | 2.50 | Implémentation | je bosse fais en sorte que je puisse me loggé avec mon backend sur mon frontend angular  |  |
| 15-Mar | 2.50 | Implémentation | début de l'user interface et remise dans le bain de angular  |  |
| 14-Mar | 2.50 | Implémentation | Websocket je comprends comment ça marche  | Je rencontre des problème et faire un websocket risque de me prendre trop de temps et je décide de faire un l'user interface d'abord |
| 12-Mar | 2.00 | Implémentation | essaye de faire un websocket avec spring maintenant que j'ai trouvé comment faire  |  |
| 11-Mar | 1.50 | Implémentation | Investigation de comment je pourrais faire un websocket avec spring  |  |
| 8-Mar | 2.50 | Tests | Test des fonctionnalité + test unitaire + commit et push | Juste après avoir commit j'ai trouvé un bug j'ai fait un ticket ici https://github.com/EthannSchneider/spring-chat-app/issues/13
| 8-Mar | 2.50 | Implémentation | Finissions des message entre les utiilsateur et les groupes | 
| 7-Mar | 2.50 | Implémentation | Implementation des messages entre les utilisateur groupes coté de la base de données  | 
| 5-Mar | 0.50 | Implémentation | merge pull request pour la feature des groups | 
| 5-Mar | 1.00 | Tests | Test unitaire du service de gestion des groups | 
| 5-Mar | 2.00 | Implémentation | Travail sur la feature des groups d'utilisateur | 
| 1-Mar | 0.25 | Implémentation | Merge de la feature de gestion des amis backend | 
| 1-Mar | 2.5 | Analyse | Remise en question des tache planifier sur github | 
| 1-Mar | 2.25 | Tests | Ajout de test unitaire pour l'ajout des ami, la gestion des utiliseur (uniquement les test sur les service de l'application) | J'ai essayé d'utiliser https://site.mockito.org/ pour spring boot malheureusement je suis retourné en arrière par manque de temps pour comprendre comment ça marche plus en profondeur
| 1-Mar | 0.5 | Implémentation | Push/commit des modification pour ajouter en ami | 
| 29-Feb | 1.50 | Implémentation | Implentation des amis sur l'application (backend) | 
| 27-Feb | 0.50 | Analyse | Discution avec mon Chef projet a propos de gestion de projet et de la documentation a rendre |  |
| 27-Feb | 1.50 | Implémentation | Rajout de methode nécessaire pour la mise en place des ajouts en ami des utilisateur |  |
| 23-Feb | 2.50 | Implémentation | mise en place et commencement de l'implémentatio des amis |  |
| 23-Feb | 2.50 | Implémentation | Commencement a réfléchir de comment implémenté les amis  |  |
| 22-Feb | 1.00 | Implémentation | Split de mon travail en plusieur commit pour mieux gérer l'historique |  |
| 22-Feb | 2.00 | Implémentation | Implementation de spring security et un bearer token  | réussi a créer des token et les verifier |
| 20-Feb | 2.00 | Tests | Création de quelque test unitaire |  |
| 20-Feb | 2.00 | Implémentation | spring security implementation des token avec les sessions | Quelque peine a comprendre certain principe de jwt token
| 9-Feb | 2.50 | Implémentation | Spring security commencement implémentation des tokens |  |
| 9-Feb | 2.50 | Implémentation | Spring boot compréhension et apprentissage bearer token |  |
| 8-Feb | 1.00 | Implémentation | Sécurité Spring Boot Bearer Token |  |
| 6-Feb | 1.00 | Analyse | Analyse et discution avec Monsieur Tinner sur le lancement du projet |  |
| 6-Feb | 1.25 | Implémentation | Préparation de l'environement + mise en place du repo git + la base du projet | J'ai implémenté spring security et surtout essayer de faire marcher tel j'en ai besoin 
| 6-Feb | 2.00 | Documentation | Commencement de la documentation du projet. Analyse préliminaire   |  |
| 6-Feb | 1.00 | Implémentation | Création de la base de donnée et choix entre le logiciel de base de donnée |  |
| Total | 71.25 |

## Source
https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/bearer-tokens.html
https://swagger.io/docs/specification/authentication/bearer-authentication/
https://github.com/users/EthannSchneider/projects/2
https://en.wikipedia.org/wiki/Kanban