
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
  * [I.1 Authentification et rôles](#i1-authentification-et-rôles)
  * [I.2 Communication entre l'élève et le tuteur](#i2-communication-entre-lélève-et-le-tuteur)
  * [I.3 planifications des rencontres](#i3-planifications-des-rencontres)
  * [I.4 Gestion des objectifs (tâches et notes)](#i4-gestion-des-objectifs-tâches-et-notes)
* [II Spécifications techniques](#ii-spécifications-techniques)
  * [II.1 Choix technologique et architecture](#ii1-choix-technologique-et-architecture)
  * [II.2 Fonctionnement technique et structure des données](#ii2-fonctionnement-technique-et-structure-des-données)
    * [II.2.1 modèle conceptuel de données](#ii21-modèle-conceptuel-de-données)
    * [II.2.2 flux de données (trajet de l'information)](#ii22-flux-de-données-trajet-de-linformation)
    * [II.2.3 Les points forts et faibles de cette orientation technique](#ii23-les-points-forts-et-faibles-de-cette-orientation-technique)
* [III Diagramme de classes](#iii-diagramme-de-classes)
* [IV Organisation du projet (user stories et kanban)](#iv-organisation-du-projet-user-stories-et-kanban)
  * [IV.1 Besoins utilisateurs (User Stories)](#iv1-besoins-utilisateurs-user-stories)
  * [IV.2 Tableau de bord (Kanban)](#iv2-tableau-de-bord-kanban)
  * [IV.3 Planning de Réalisation (en jours de projet)](#iv3-planning-de-réalisation-en-jours-de-projet)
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

## I.1 Authentification et rôles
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
  - Mise à jour du statut de l'avancement : possibilité pour le tuteur de définir le niveau d'avancement de l'élève sur chaque tâche (exemple : "à faire", "en cours", "terminé").
  - Visibilité : un tableau de bord permettant à l'élève et au tuteur de voir les tâches prioritaires selon leur date de création et leur échéance.



```mermaid
graph TD
    subgraph "Authentification"
    A[Inscription / Connexion] --> Admin[Admin : Validation et assignation]
    end

    subgraph "Échanges et planification"
    Admin --> B[Calendrier : planification et choix]
    Admin --> C[Messagerie : envoi et épinglage]
    end

    subgraph "Suivi pédagogique"
    B --> D[Tâches : création et correction]
    D --> E[Mise à jour du statut d'avancement]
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
Pour garantir la rapidité et la sécurité du site, nous organisons les informations de manière sectorisée. Au lieu de stocker toutes les données au même endroit, le système les trie par catégories logiques (Utilisateurs, Séances, Tâches, etc.). Cette structure permet à l'application de retrouver immédiatement l'information demandée sans avoir à fouiller dans tout le système, tout en s'assurant que chaque utilisateur n'accède qu'aux données qui le concernent.

### II.2.1 modèle conceptuel de données
La base de données PostgreSQL traduit cette organisation en cinq tables principales, assurant ainsi la solidité et la cohérence de la plateforme :
- **Utilisateurs** : cette table centrale gère l'accès sécurisé (e-mail, mot de passe). Elle utilise un système de rôles pour différencier les droits de chacun :
  - Administrateur : valide les comptes et crée les liens entre les tuteurs et les élèves.
  - Tuteur : accède aux outils de planification et de suivi.
  - Elève : accède à son espace de travail personnel.
- **Binômes de tutorat** : c'est le lien exclusif créé par l'administrateur. Cette table sert de "barrière de sécurité" : elle garantit qu'un élève et un tuteur ne voient que les informations qui concernent leur binôme.
- **Séances (Calendrier)** : chaque entrée stocke les rendez-vous planifiés. Elle contient les champs datetime (début et fin) ainsi que l'URL du lien de visioconférence. Elle lie techniquement un tuteur (organisateur) et un élève (participant).
- **Tâches / devoirs** : cette entité répertorie les devoirs assignés. Elle contient le titre, la description, la date limite et le statut d'avancement.
- **Messages (Communication)** : elle archive l'historique des discussions. Pour chaque message, le système enregistre l'heure d'envoi et deux indicateurs visuels : si le message a été lu et s'il a été épinglé (mis en favori) par l'utilisateur.


### II.2.2 flux de données (trajet de l'information)
Pour qu'une action (comme l'envoi d'un message ou la validation d'un devoir) soit prise en compte, l'information suit un parcours sécurisé en quatre étapes :
1) L'Action (front-end) : l'utilisateur clique sur un bouton dans l'interface React. L'application prépare la demande et l'envoie au serveur.
2) La Vérification (back-end) : le serveur Django reçoit la demande. Il vérifie immédiatement deux choses : l'utilisateur est-il bien connecté ? A-t-il le droit de faire cette action (par exemple, un élève ne peut pas supprimer le tuteur) ?
3) L'Enregistrement (base de données) : une fois validée, l'information est stockée de manière permanente dans PostgreSQL. Elle est alors "à sa place" dans la structure décrite précédemment.
4) La Mise à jour (temps réel) : grâce à Django Channels, le système prévient instantanément l'autre personne du binôme. La page se met à jour automatiquement sans avoir besoin d'être rafraîchie.


### II.2.3 Les points forts et faibles de cette orientation technique
<u>**Les points forts :**</u>
- Rapidité du développement grâce aux outils intégrés Django/
- maintenance simplifiée : le respect de l'approche PEP 20 (Python) garantit un code lisible et structuré, facilitant l'arrivée de nouveaux développeurs sur le projet.
- sécurité robuste des données personnelles (sécurité native avec Django)<br>

<u>**Le(s) point(s) faible(s)**</u>
- Ressources serveur : cette technologie demande un serveur avec une mémoire vive (RAM) suffisante pour gérer les connexions en direct de tous les binômes simultanément.
- Maintenance spécialisée : l'utilisation de deux langages différents (JavaScript pour l'interface et Python pour le serveur) nécessite des compétences variées pour les futures mises à jour.

# III Diagramme de classes

```mermaid
classDiagram
    %% --- LÉGENDE EN HAUT ---
    note "LEGENDE DU DIAGRAMME :
    1. <<Table>> : désigne une table réelle créée dans la base de données (PostgreSQL).
    2. <<Enumeration>> : désigne une simple liste de choix imposée (ce n'est pas une table)."

    %% --- BLOC UTILISATEURS (Héritage) ---
    
    class Utilisateur {
        <<Table_Mère>>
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
    
    class Administrateur {
        <<Table_Fille>>
        bool est_admin
        gerer_comptes()
        associer_tuteur_eleve(tuteur, eleve)
    }
    
    class Tuteur {
        <<Table_Fille>>
        string matiere_principale
        string presentation
        creer_tache()
        valider_tache(tache)
        planifier_seance()
    }
    
    class Eleve {
        <<Table_Fille>>
        string niveau_scolaire
        consulter_taches()
        choisir_seance()
    }

    %% --- BLOC METIER ---
    
    class Statut_avancement {
        <<Enumeration>>
        A_FAIRE
        EN_COURS
        TERMINE
    }

    class Tache {
        <<Table>>
        int id
        string titre
        text description
        date date_limite
        StatutAvancement statut
        date date_creation
    }
    
    class Seance {
        <<Table>>
        int id
        datetime debut
        datetime fin
        string lien_visio
    }
    
    class Message {
        <<Table>>
        int id
        text contenu
        datetime date_envoi
        bool est_lu
        bool est_epingle
        envoyer()
        marquer_lu()
    } 

    %% --- RELATIONS ---

    %% Héritage 
    Utilisateur <|-- Administrateur 
    Utilisateur <|-- Tuteur 
    Utilisateur <|-- Eleve 
    
    %% Associations
    Tuteur "1" -- "0..*" Eleve : encadre
    
    %% Gestion des tâches
    Tuteur "1" --> "0..*" Tache : crée_et_valide
    Eleve "1" --> "0..*" Tache : consulte_et_réalise
    Tache ..> Statut_avancement : utilise >
    
    %% Gestion des séances
    Tuteur "1" --> "0..*" Seance : propose
    Eleve "0..*" --> "0..*" Seance : participe
    
    %% Communication
    Utilisateur "1" --> "0..*" Message : envoie
    Message "0..*" --> "1" Utilisateur : est_destiné_à
```


# IV Organisation du projet (user stories et kanban)

## IV.1 Besoins utilisateurs (User Stories)
**Thème 1 Accès et sécurité**
- **US 1.1 : connexion**  
  - **User story** : en tant qu'utilisateur, je souhaite m'authentifier avec mon mail et mon mot de passe afin d'accéder à mon espace (à mes données).
  - **Critères d'acceptation** : les erreurs d'identifications sont signalées et le mot de passe est crypté en base de données.
  - **Estimation** : 1,5 jour
  - **Priorité** : haute <br><br>
- **US 1.2 : administration du binôme**
  - **User story** : en tant qu'administrateur, je souhaite assigner un tuteur à un élève afin de créer leur espace de travail.
  - **Estimation** : 0,5 jour
  - **Priorité** : haute <br><br>

**Thème 2 Calendrier et séances**
- **US 2.1 : proposition de créneau par le tuteur**
  - **User story** : en tant que tuteur, je souhaite créer une séance (date, heure, lien de visioconférence) afin de proposer un cours à mon élève.
  - **Critères d'acceptation** : Le lien de visioconférence doit être cliquable (accessible) et la durée doit être cohérente.
  - **Estimation** : 2 jours
  - **Priorité** : haute <br><br>
  
- **US 2.2 : confirmation du créneau par l'élève**
  - **User story** : en tant qu'élève, je souhaite choisir une séance proposée afin de confirmer ma participation au cours (à la visioconférence).
  - **Estimation** : 0,5 jour
  - **Priorité** : haute<br><br>

**Thème 3 communication**
- **US 3.1 messagerie instantanée**
  - **User story** : en tant qu'utilisateur, je souhaite envoyer un message à mon binôme afin d'échanger sur les cours.
  - **Critères d'acceptation** : mise à jour en direct (asynchrone) et notification visuelle de nouveau(x) message(s)
  - **Estimation** : 3 jours (avec Django channels)
  - **Priorité** : haute<br><br>
- **US 3.2 épinglage d'un message**
  - **User story** : en tant qu'utilisateur, je souhaite marquer un message comme important afin de le retrouver facilement (en un clic).
  - **Estimation** : 0,5 jour
  - **Priorité** : moyenne<br><br>

**Theme 4 suvi des tâches**
- **US 4.1 assignation des devoirs**
  - **User story** : en tant que tuteur, je souhaite créer une tâche avec une date limite afin de guider le travail personnel de l'élève.
  - **Estimation** : 0,5 jour
  - **Priorité** : Moyenne<br><br>
- **US 4.2 validation par le tuteur**
  - **User story** : en tant que tuteur, je souhaite indiquer l'avancement du travail de l'élève.
  - **Estimation** : 0,5 jour
  - **Priorité** : moyenne<br><br>

***Note sur les estimations** : les durées indiquées pour chaque user Story correspondent au cycle complet de réalisation (phase de développement et tests).*

## IV.2 Tableau de bord (Kanban)

| A faire              | En cours | A tester | Terminé |
|----------------------|----------|----------|---------|
| US 1.1 connexion     |           |          |         |
| US 1.2 admin binôme  |           |          |         |
| US 2.1 : Proposition séance|          |          |         |
| US 2.2 : Confirmation séance |          |          |         |
| US 3.1 : Messagerie |          |          |         |
| US 3.2 : Épinglage |          |          |         |
| US 4.1 : Création tâche |          |          |         |
| US 4.2 : Validation tâche |          |          |         |

## IV.3 Planning de Réalisation (en jours de projet)
```mermaid
gantt
    title Planning
    dateFormat  YYYY-MM-DD
    axisFormat J%j

    %% --- PHASE 1 : Mise en place des structures de base (installation de l'environnement,création du système de connexion et des droits(sécurité), création des bases de données) ---
    section Fondations
    Mise en place & Sécurité (US 1.1, 1.2) :a1, 2026-01-01, 2d
    
    %% --- PHASE 2 : Développement des outils de tutorat (valeurs ajoutées) ---
    section Cœur de Métier
    Calendrier & Séances (US 2.1, 2.2)     :a2, after a1, 3d
    Suivi des Tâches (US 4.1, 4.2)         :a3, after a2, 2d
    
    %% --- PHASE 3 : Outils de communication temps réel ---
    section Communication
    Messagerie Instantanée (US 3.1, 3.2)  :a4, after a3, 4d
    
    %% --- PHASE 4 : Vérification finale avant livraison ---
    section Finalisation
    Tests de bout en bout & Debugging     :a5, after a4, 3d
    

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
