
<div style="text-align: center; border: 2px solid #1a237e; padding: 40px;">

<br>

<img src="logo.png" alt="Logo du Projet" width="200" style="margin-bottom: 5px;">

<br>

# CAHIER DES CHARGES
## PROJET HomeSkolar

<br>
<br>

**Version :** 1.0.0  
**Date :** 05 janvier 2026  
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
<!-- TOC -->
* [I.  Spécifications fonctionnelles](#i-spécifications-fonctionnelles)
  * [I.1 Authentification](#i1-authentification-)
  * [I.2 Communication entre l'élève et le tuteur](#i2-communication-entre-lélève-et-le-tuteur)
  * [I.3 planifications des rencontres](#i3-planifications-des-rencontres)
  * [I.4 Gestion des objectifs (tâches et notes)](#i4-gestion-des-objectifs-tâches-et-notes)
* [II Spécifications techniques](#ii-spécifications-techniques)
  * [II.1 Choix technologique et architecture](#ii1-choix-technologique-et-architecture)
  * [II.2 Fonctionnement technique et structure des données](#ii2-fonctionnement-technique-et-structure-des-données)
    * [II.2.1 modèle conceptuel de données](#ii21-modèle-conceptuel-de-données)
    * [II.2.2 flux de données](#ii22-flux-de-données)
    * [II.2.3 Les points forts et faibles de cette orientation technique](#ii23-les-points-forts-et-faibles-de-cette-orientation-technique)
* [III Diagramme de classes](#iii-diagramme-de-classes)
* [V Évolutions futures et perspectives de déploiement](#v-évolutions-futures-et-perspectives-de-déploiement)
  * [V.1 Evolutions fonctionnelles](#v1-evolutions-fonctionnelles)
  * [V.2 Évolutions techniques](#v2-évolutions-techniques)
* [VI Références](#vi-références)
<!-- TOC -->


---

<div style="font-family: Arial, sans-serif; font-size: 11pt; text-align: justify;">

# I.  Spécifications fonctionnelles
Dans le cadre du projet HomeSkolar, la demande est de développer une plateforme de mise en relation et de suivi pédagogique. 
Cette plateforme doit permettre aux élèves et aux tuteurs bénévoles de gérer leur parcours de soutien de manière autonome.

## I.1 Authentification 
*<u>Objectif</u> : personnaliser l'expérience utilisateur et sécuriser les comptes de connexion*
<br><br>

- **Inscription et connexion** 
  - Le système gère trois types de rôles : élève, tuteur (via inscription publique) et administrateur (accès gestionnaire). L'administrateur assure la validation des comptes et l'assignation des binômes (élève-tuteur).
  - Chaque compte est spécifique et rattaché à une adresse e-mail. Un compte associé à un unique e-mail et mot de passe.<br><br>
- **Gestion du profil**
  - modification des informations personnelles : nom, prénom, niveau scolaire pour l'élève 
 
- **Sécurité**
  - En cas d'oubli du mot de passe, possibilité de le modifier pour se connecter.


## I.2 Communication entre l'élève et le tuteur
*<u>Objectif</u> : faciliter les échanges entre l'élève et le tuteur assigné*<br><br>
- **Messagerie** (espace de discussion)
  - Envoi et reception de messages textuels
  - Système d'épinglage : possibilité pour l'élève (et le tuteur) de marquer certains messages importants. Ces messages "épinglés" sont mis en avant pour être retrouvés rapidement sans avoir à remonter tout le fil de discussion.
  - Notification de lecture : mise en place d'un indicateur visuel permettant à l'utilisateur de savoir si son message a été consulté par le destinataire ou s'il a lui-même des nouveaux messages en attente.

## I.3 planifications des rencontres
*<u>Objectif</u> : permettre d'organiser les sessions de soutien à distance*<br><br>
- **Vue calendrier** : interface permettant de visualiser les évènements temporels
  - Consultation : affichage des rendez-vous (séance) passés et futurs pour l'élève et le tuteur.
  - Informations de connexion : accès au lien de visioconférence pour permettre le tutorat à distance.
- **Organisation des séances** : le système permet de fixer les séances en fonction des disponibilités de chacun.
  - Planification (côté tuteur) : le tuteur propose des créneaux de séances (date, heure de début et l'heure de fin).
  - Sélection (côté élève) : l'élève choisit et confirme sa participation parmi les séances proposées par son tuteur. Une fois validée, la séance est considérée comme confirmée dans le calendrier des deux utilisateurs.

## I.4 Gestion des objectifs (tâches et notes)
*Objectif* : assurer la continuité pédagogique entre deux sessions.<br><br>
- **Attribution des devoirs** : le tuteur peut définir le travail à réaliser pour préparer les prochaines rencontres.
  - Création de tâches : le tuteur assigne des objectifs précis (avec titre, description, échéance).
  - Correction : le tuteur peut consulter le travail effectué par l'élève et apporter ses remarques/modifications.
- **Suivi de l'avancement** :
  - Mise à jour du statut de l'avancement : possibilité pour l'élève de modifier le statut d'avancement de chaque tâche (exemple : "à faire", "en cours", "terminé").
  - Visibilité : un tableau de bord permettant à l'élève et au tuteur de voir les tâches prioritaires selon leur date de création et leur échéance.



```mermaid
graph TD
    subgraph "Authentification"
    A[Inscription / Connexion] --> Admin[Admin : Validation et Assignation]
    end

    subgraph "Échanges et planification"
    Admin --> B[Calendrier : Planification et Choix]
    Admin --> C[Messagerie : Envoi et Epinglage]
    end

    subgraph "Suivi pédagogique"
    B --> D[Tâches : Création et Correction]
    D --> E[Mise à jour du Statut d'avancement]
    C -.-> D
    end
```

# II Spécifications techniques
## II.1 Choix technologique et architecture
L'application repose sur une architecture moderne séparant l'interface utilisateur de la logique serveur.

| Technologie                  | Rôle dans l'application                                                                         | Les raisons du choix                                                                                                                                                                                        |
|------------------------------|-------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| React (front-end)            | Gère l'interface visuelle, le tableaux de bord (des élèves et tuteurs) ainsi que le calendrier. | - Permet une navigation fluide. <br/>- React dispose d'une communauté importante, aidant à assurer une maintenance facile à long terme.                                                                     |
| Django (back-end)            | Gère la logique métier, la sécurité et la communication avec les bases de données.              | - Offre une sécurité native (notamment les vols de données). <br/> - Il respecte la pep 20 de python (simplicité), garantissant un code lisible pour les futurs maintenances (avec d'autres "mainteneurs"). |
| Postgresql (base de données) | Stocke de manière structurée les informations des utilisateurs et les suivis pédagogiques.      | - Système robuste, idéal pour garantir l'intégrité des relations entre tuteurs et élèves.                                                                                                                   |
| Django channels (temps réel) | Gère l'envoi instantané des messages / des notifications.                                       | - Permet l'aspect interactif : l'élève et tuteur reçoivent leurs alertes sans avoir à rafraîchir la page web.                                                                                               |

## II.2 Fonctionnement technique et structure des données
L'application repose sur un modèle conceptuel de données organisé autour de 4 points principaux dont l'objectif est de garantir que chaque information est à sa place et accessible rapidement.

### II.2.1 modèle conceptuel de données
La base de données PostgreSQL est organisée de manière relationnelle autour de cinq entités principales, garantissant l'intégrité et la sécurité des données :
- **Utilisateurs** : Cette table centrale gère l'authentification (email, mot de passe). Grâce à un système d'héritage, elle se décline en trois rôles spécifiques :
  - Administrateur (pour la validation des comptes et l'assignation des binômes)
  - Tuteur
  - Elève
- **Binômes de tutorat** : il s'agit de la relation entre tuteurs et élèves. Elle permet de cloisonner les données : un élève ne peut interagir qu'avec le tuteur qui lui est assigné par l'administrateur.
- **Séances (Calendrier)** : chaque entrée stocke les rendez-vous planifiés. Elle contient les champs datetime (début et fin) ainsi que l'URL du lien de visioconférence. Elle lie techniquement un tuteur (organisateur) et un élève (participant).
- **Tâches / devoirs** : cette entité répertorie les devoirs assignés. Elle contient le titre, la description, la date limite et le statut d'avancement.
- **Messages (Communication)** : Stocke l'historique des échanges (textuels). Chaque message possède un expéditeur, un destinataire, une date-heure d'envoi du message, ainsi que deux indicateurs booléens  : est_lu (pour le suivi de lecture) et est_épinglé (pour la mise en favori demandée par le client).


### II.2.2 flux de données
Dès lors qu'action est effectuée : 
1) le front-end react envoie l'information au back-end django. Django :
   2) vérifie la validité de la demande, 
   3) met à jour la base postgresql,
   4) utilise django channels pour prévenir instantanément l'élève et le tuteur.

### II.2.3 Les points forts et faibles de cette orientation technique
<u>**Les points forts :**</u>
- Rapidité du développement grâce aux outils intégrés Django/
- maintenance simplifiée : le respect de l'approche PEP 20 (Python) garantit un code lisible et structuré, facilitant l'arrivée de nouveaux développeurs sur le projet.
- sécurité robuste des données personnelles (sécurité native avec Django)<br>

<u>**Le(s) point(s) faible(s)**</u>
- Nécessite un serveur avec un peu plus de mémoire vive (car fait tourner deux frameworks react et django) que des solutions plus minimalistes.

# III Diagramme de classes

```mermaid
classDiagram
    %% définition de la classe parente : une classe mère contenant les données communes à tout le monde
    %% les types : int, string (limitée à 255 caractères), text (pas de limite de caractères), bool, enum (liste de choix fermée), date et datetime
    class Utilisateur {
        int id
        string nom
        string prenom
        string email
        string mot_de_passe
        date date_inscription
        se_connecter()
        se_deconnecter()
        modifier_profil()
    }
    
    %% définition des rôles spécifiques
    class Administrateur {
        bool est_admin
        gerer_comptes()
        associer_tuteur_eleve(tuteur, eleve)
    }
    
    class Tuteur {
        string matiere_principale
        string presentation
        creer_tache()
        corriger_tache()
        envoyer_notification()
        planifier_seance()
    }
    class Eleve {
        string niveau_scolaire
        consulter_taches()
        marquer_tache_terminee()
        choisir_seance()
    }
    %% définition des objets métiers : statut
    class Tache {
        int id
        string titre
        text description
        date date_limite
        enum statut_avancement 
        date date_creation
        changer_statut_avancement()
    }
    
    class Seance {
        int id
        datetime debut
        datetime fin
        string lien_visio
    }
    
    class Message {
        int id
        text contenu
        datetime date_envoi
        bool est_lu
        bool est_epingle
        envoyer()
        marquer_lu()
    } 
    %% relations d'héritage
    Utilisateur <|-- Administrateur 
    Utilisateur <|-- Tuteur 
    Utilisateur <|-- Eleve 
    
    %% relations d'association
    Tuteur "1" -- "0..*" Eleve : encadre
    
    Tuteur "1" --> "0..*" Tache : cree
    Eleve "1" --> "0..*" Tache : doit faire
    
    Tuteur "1" --> "0..*" Seance : anime
    Eleve "1..*" --> "0..*" Seance : assiste
    
    Utilisateur "1" --> "0..*" Message : envoie
    Message "0..*" --> "1" Utilisateur : est destiné à
    
```
# V Évolutions futures et perspectives de déploiement
L'architecture actuelle a été conçue pour répondre strictement à la demande client. Cependant, les choix technologiques (React/Django) permettent d'envisager des évolutions pour enrichir l'expérience utilisateur.

## V.1 Evolutions fonctionnelles
Certains éléments identifiés lors de la conception ont été mis de côté pour privilégier la simplicité de lancement, mais pourront être intégrés ultérieurement :
- Sécurité renforcée : mise en place de la double authentification par e-mail ou SMS pour sécuriser davantage l'accès aux comptes
- Enrichissement de la messagerie :
  - Gestion des pièces jointes (PDF, jpeg, csv,etc.) avec une limite de taille définie (ex: 5 Mo).
  - Possibilité de modifier un message envoyé dans un délai limité.
  - Organisation des discussions par thèmes ou matières (tags).
- Automatisation des suivis : 
  - Envoi de rappels automatiques (e-mail ou notification push) 24h avant une séance ou une date limite de tâche.
  - Génération d'un compte-rendu de séance automatique.
- Outils pédagogiques : Intégration d'un système de notes personnelles (mémos) privées pour l'élève et le tuteur.

## V.2 Évolutions techniques
- Déploiement : via des conteneurs (Docker) pour faciliter le déploiement sur différents types de serveurs et isoler les services (React, Django, PostgreSQL, Redis pour Channels).
- Stockage distant : Pour les futures pièces jointes, utilisation d'un service de stockage externe (type Amazon S3 ou équivalent open-source) afin de ne pas saturer le serveur d'application.

# VI Références
- Philosophie du développement simple (pep 20) : https://peps.python.org/pep-0020/
- documentation officielle de django : https://docs.djangoproject.com/fr/
- guide de référence pour le framework react : https://fr.react.dev/
- avantages des bases de données relationnelles postgresql : https://www.postgresql.org/about/
- comparatif des performances backend : https://blog.back4app.com/fr/frameworks-backend/
</div>
