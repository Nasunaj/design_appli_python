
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

</div>

