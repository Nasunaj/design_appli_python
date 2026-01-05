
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



---

<div style="font-family: Arial, sans-serif; font-size: 11pt; text-align: justify;">

# I.  Spécifications fonctionnelles
Dans le cadre du projet HomeSkolar, la demande est de développer une plateforme de mise en relation et de suivi pédagogique. 
Cette plateforme doit permettre aux élèves et aux tuteurs bénévoles de gérer leur parcours de soutien de manière autonome.

## I.1 Authentification 
*<u>Objectif</u> : personnaliser l'expérience utilisateur et sécuriser les comptes de connexion*
<br><br>

- **Inscription et connexion** 
  - Création de deux types de compte : un type pour les élèves et un type pour les tuteurs. 
  - Chaque compte est spécifique et rattaché à une adresse e-mail. <br><br>
- **Gestion du profil**
  - modification des informations personnelles  nom, prénom, niveau scolaire pour l'élève 
  - *option : spécialités (matières d'enseignement) pour le tuteur, les besoins (matières) pour l'élèves* <br><br>
- **Sécurité**
  - En cas d'oubli du mot de passe, possibilité de le modifier pour se connecter. 
  - *option : double authentification (e-mail, téléphone)*
  
## I.2 Communication entre l'élève et le tuteur
*<u>Objectif</u> : faciliter les échanges entre l'élève et le tuteur assigné*<br><br>
- **Messagerie** (espace de discussion)
  - Envoi et reception de messages textuels
  - Mettre en favoris certains messages importants :  possibilité pour l'élève d’épingler certains messages afin qu’ils puissent facilement les retrouver par la suite.
  - Notification de lecture : système d'alerte visuelle pour informer l'utilisateur de la présence de messages non lus.
  - *option : pièces jointes (combien de mo), nombre de caractères par message (exemple : 200), modification d'un message (temps maximum pour le faire), classer les discussion par thème (par défaut en fil continu)*


## I.3 planifications des rencontres
*<u>Objectif</u> : permettre d'organiser les sessions de soutien à distance*<br><br>
- **Vue calendrier** 
  - interface affichant les disponibilités et les rendez-vous confirmés
  - Prise de rendez-vous : séléction d'un créneau par l'élève parmi les disponibilités affichées du tuteur.
  - Historique / suivi des rencontres : affichage de l'historique des rencontres passées et du décompte (en jour, en heure) des rencontres futures 
  - *option : affichage dans le calendrier et / ou l'historique des informations nécessaires aux rendez-vous (ex: lien de visioconférence). Rappel programmé (par exemple 1 jour avant) du rendez-vous par mail.*

## I.4 Gestion des objectifs (tâches et notes)
*Objectif* : assurer la continuité pédagogique .<br><br>
- **Post rendez-vous ("devoirs")** : possibilité pour le tuteur d'assigner une liste de tâches à faire par l'élève pour la ou les prochaine(s) réunion.
- **notes personnelles** : possibilité pour l'élève et le tuteur de créer leurs propres notes personnelles (mémos)
- **Notifications de suivi**: Envoi de rappels automatiques pour informer l'élève des tâches restant à réaliser avant la prochaine réunion.
  - 

```mermaid
graph LR
    subgraph "Compte"
    A[Inscription/Connexion]
    end

    subgraph "Echanges"
    A --> B[Calendrier/RDV]
    A --> C[Messagerie + Epinglage]
    end

    subgraph "Suivi"
    B --> D[Assignation de Tâches]
    D --> E[Notifications de Rappel]
    C --> E
    end
```

