# CampusConnect

## Présentation et objectifs

CampusConnect est une plateforme destinée aux étudiants pour découvrir les événements universitaires et s'y inscrire.

L'objectif du projet est de proposer une application Agile permettant aux étudiants de consulter les événements et aux administrateurs de les gérer.

## Sprint Goal

Créer la première version de l'application pour permettre un accès basique aux événements, pour les élèves comme pour les admins.

Suivi du Sprint : [projet Jira CampusConnect](https://virgile-b2dev.atlassian.net/jira/software/projects/CCG2/summary)

## État réel du projet

Le projet est actuellement en phase de **conception**.

Les espaces de documentation et le backlog Agile sont en cours de structuration. Trois maquettes de pages sont disponibles :

| Ticket | Page | État |
| --- | --- | --- |
| CCG2-15 | `create-event.html` | Maquette : l'événement n'est pas enregistré |
| CCG2-19 | `edit-event.html` | Maquette : les modifications ne sont pas enregistrées |
| CCG2-20 | `delete-event.html` | Maquette : événement d'exemple, mail d'annulation simulé |

Les autres fichiers (`index.html` et le dossier `js`) sont encore vides. Il n'y a pas encore de serveur ni de base de données : aucune fonctionnalité finale ne doit être considérée comme développée ou disponible.

## Fonctionnalités envisagées

Le périmètre fonctionnel prévu comprend :

- pour les étudiants : consulter les événements universitaires ;
- rechercher un événement ;
- s'inscrire à un événement ;
- pour les administrateurs : créer, modifier et gérer les événements ;
- gérer les informations nécessaires au suivi des inscriptions.

Ces fonctionnalités décrivent les objectifs du projet et ne constituent pas une liste de fonctionnalités déjà implémentées.

## Outils utilisés

- **Jira** : gestion du Product Backlog, des User Stories et du Sprint ;
- **Confluence** : documentation fonctionnelle, technique et Agile ;
- **GitHub** : stockage du code, suivi des changements et collaboration.

## Documentation et diagrammes UML

- [Documentation Confluence CampusConnect](https://virgile-b2dev.atlassian.net/wiki/spaces/~71202052cb0a7bfc2c42c69d2aebdf4087caa4/folder/14516225/CampusConnect) — lien à compléter lorsque l'espace Confluence est publié.
- [Diagrammes UML — cas d'utilisation, classes et séquence](https://virgile-b2dev.atlassian.net/wiki/spaces/~71202052cb0a7bfc2c42c69d2aebdf4087caa4/pages/14516239/Partie+3+Diagrammes+UML)

## Équipe projet

- Virgile Hamraoui : gestion Jira et documentation Confluence
- Marme Maxime : documentation GitHub et documentation Confluence
- Koladja Momo Vinny Brayan : diagrammes UML et documentation Confluence

## Contribution

Toute contribution doit rester cohérente avec l'état réel du projet :

1. Créer une branche dédiée à la modification.
2. Référencer l'identifiant Jira concerné dans le nom de la branche ou le message du commit.
3. Respecter les conventions Markdown et documenter les changements.
4. Ne pas annoncer comme terminée une fonctionnalité encore au stade de conception ou de prototype.
5. Ouvrir une Pull Request sur GitHub afin de permettre une relecture.
6. Vérifier la cohérence des liens et informations entre Jira, Confluence, GitHub et les diagrammes UML.
