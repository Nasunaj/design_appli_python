
<div style="text-align: center; border: 2px solid #1a237e; padding: 40px;">

<br>

<img src="logo.png" alt="Logo du Projet" width="200" style="margin-bottom: 5px;">

<br>

# CAHIER DES CHARGES
## PROJET HomeSkolar

<br>
<br>

**Version :** 1.0.0  
**Date :** 30 décembre 2025  
**Statut :** Brouillon  

<br>
<br>
<br>

---

### Préparé par :
**J.christy** 

<br>

</div>

<div style="page-break-after: always;"></div>

# Sommaire



---

<div style="font-family: Arial, sans-serif; font-size: 11pt; text-align: justify;">

# I.  Spécifications fonctionnelles
Le site web qui sera développé, aura pour mission d’automatiser la mise en relation entre les élèves et les bénévoles. Le système reposera sur une gestion dynamique des disponibilités et une assignation automatisée pour garantir la fluidité de la prise en charge de l’élève.

## I.1 &Eacute;lèves
*Objectif* : faciliter l'accès au soutien scolaire
<br><br>
- **Gestion des profils**
<br>
  - Création de compte (identifiant, mot de passe)
  - Information sur l'élève (nom, prénom, sexe, âge, niveau scolaire,etc.)
  - Description des difficultés (matières, sujets, etc.)
  <br><br>
- **Réservation des créneaux**<br>
  - Visualisation d'un calendrier global des disponibilités des bénévoles
  - Sélection d'un créneau pour le rendez-vous (la fréquence et durée à définir, il faut aussi que le bénévole puisse aider dans la difficulté rencontrée... A réfléchir)<br><br>
  - **Tableau de bord des suivi du tutorat / de l'aide** <br>
    - Visualisation des informations du bénévole assigné (nom, prénom, contact : mail)
    - Suvi de l'historique des rendez-vous (créneau, le bénévole assigné) 
  
## I.2 Bénévoles
*Objectif* : faciliter la gestion du temps (calendrier)<br><br>
- **Gestion des profils** 
  - Création de compte (identifiant, mot de passe)
  - Information sur le bénévole (nom, prénom, sexe, âge, niveau(x) d'enseignement, les spécialisations,etc.)<br><br>
- **Gestion du calendrier** : 
  - Saisie/validation des créneaux 
  - Modification ou suppression des créneaux qui n'ont pas encore été attribués ? (niveau de flexibilité à définir)<br><br>
- **Tableau de bord des accompagnements**
  - réception information de l'élève assigné 
  - consultation de l'historique des accompaniments (liste des élèves, créneau de l'accompagnement)

## I.3 Fonctionnement du système / de l'application
- **Assignation automatique** 
  - Dès un créneau est choisi pour un enfant, le système identifie le premier bénévole disponible sur le créneau choisi (option : choix en fonction de la disponibilité et de la compétence). 
    *Remarque : sans intervention manuelle de l'administrateur(s). A voir s'il faut y rajouter.* <br><br>
- Gestion des prises de rendez-vous
  - dès qu'un créneau est validé, il est instantanément retiré de l'affichage global et le bénévole concerné est affiché occupé. <br><br>
- **Système de notification**
  - une confirmation de rendez-vous est envoyé à l'élève et au bénévole
   *Remarque* : est ce des rappels doivent être programmés ?

```mermaid
graph LR
    A[Élève : choix du créneau] --> C{Système : Validation du créneau}
    B[Saisie des créneaux]-->C
    C --> D[Identifier le 1er bénévole disponible]
    D --> E[Assignation automatique]
    E --> F[Mise à jour : Créneau indisponible]
    F --> G[Notification Élève et Bénévole]
```


# II. Veille technologique

Lien site : plus populaire
https://survey.stackoverflow.co/2025/technology#most-popular-technologies-language

| Catégorie | Technologie retenues | Alternatives Écartées | Justification                                                                                                                |
| :--- |:---------------------|:----------------------|:-----------------------------------------------------------------------------------------------------------------------------|
| **Frontend** | **React.js**         | Vue.js /              | Les plus populaires sur le marché mais je ne comprend pas bien le concept (je suis au niveau de compréhesion html et css...) |
| **Backend** | **Node.js**          | Django                | Facilité la collaboration entre le front-end et le back_end car utilisation du même langage Javascript ou typescipt          |
| **Langage** | **TypeScript**       | JavaScript            | Apparemment meilleure gestion des bugd                                                                                       |
| **Base de Données** | **PostgreSQL**       | MySQL / MongoDB       |                        |
| **Déploiement** | **Docker**           | Installation manuelle | Garantit un environnement de développement et de production strictement identique (conteneurisation).                        |

L'orientation vers une stack Full-Stack TypeScript (Javascript) a été privilégiée pour maximiser la collaboration dans l'équipe et faciliter la prise en compte des données de réservation (React.js: exemple changer les couleurs après la reservation d'un créneau):
- Unification du langage (Full stack)
- Robustesse des données (PostgreSQL? pourquoi plus que MySQL)
- Mise à jour des données / validation en temps réel : ça on peut le faire avec les différents langages?
- Robustesse du déploiement pour que ça fonctionne sur différentes machines (grâce à Docker).

A réfléchir : 
- Sécurité des comptes (exemple mots de passe)
- les e-mails de confirmations (directement dans code backend??? ou gestion du serveur???)
- Application sur téléphone portable ou site fonctionnel sur téléphone portable???

Pour l'instant qu'une source à compléter avec d'autres???

# III Spécifications techniques
Cette partie présente l'implémentation logicielle et explique comment notre architecture répond aux exigences de HomeSkolar.
Frontend : 
- gestion des calendriers

Backend : 
- Algorithme pour valider les créneaux: lorsqu'un élève valide un créneau, une fonction Backend va interroger la base de données pour identifier le premier bénévole libre sur ce créneau exact.
- Traitement des requêtes : avec Node.js  gestion des demandes de manière à ne pas être bloquée si demande simultanée de plusieurs élèves. Si 10 élèves cherchent un tuteur en même temps, le serveur traite toutes les demandes en parallèle sans ralentir mais doit aussi se mettre à jour assez rapidement pour ne pas créer un bug, par exemple que se passe t'il si 2 élèves valident le créneaux quasi-simultanément?

Bases de données :
- ici peut-être pour éviter que deux élèves valident le même créneau avec le même tuteur. Gestion : base de données traitée, le vréneau du tuteur à enlever.
- Relation entre plusieurs tables (élèves, tuteurs, créneaux)
- RGPD

Sécurité :
- protection des mots de passes
- Authentification : s'assurer que c'est la bonne personne qui se connecte

Déploiement : Docker.
</div>

