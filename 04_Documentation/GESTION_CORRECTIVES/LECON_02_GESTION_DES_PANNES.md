# MODULE 8 — GESTION DE LA MAINTENANCE CORRECTIVE
## LEÇON 2 — GESTION DES PANNES

**Projet :** GMI — Gestion de Maintenance Industrielle  
**Statut :** Leçon validée  
**Environnement :** Microsoft Excel et VBA

---

## 1. Objectifs pédagogiques

À la fin de cette leçon, l'apprenant doit être capable de :

- Déclarer une panne dans un système de maintenance.
- Identifier précisément l'équipement concerné.
- Attribuer un identifiant unique à chaque panne.
- Classifier les pannes selon leur nature et leur gravité.
- Définir les informations nécessaires à leur enregistrement.
- Comprendre le lien entre une panne, une DI, un OT et un CRI.

## 2. Définition de la gestion des pannes

La gestion des pannes consiste à enregistrer, identifier, classer et suivre les événements qui perturbent le fonctionnement des équipements industriels.

Elle permet notamment de :

- connaître les équipements les plus défaillants ;
- conserver l'historique des pannes ;
- suivre les interventions correctives ;
- identifier les pannes récurrentes ;
- mesurer les temps d'indisponibilité ;
- préparer les analyses de fiabilité.

**Exemple :** si une pompe tombe en panne trois fois en deux mois, le système doit permettre de retrouver ces trois événements et de comparer leurs causes.

## 3. Déclaration d'une panne

La déclaration constitue la première étape administrative du traitement d'une panne.

Elle peut être effectuée par :

- un opérateur de production ;
- un technicien de maintenance ;
- un responsable de service ;
- un système automatisé de surveillance.

### 3.1 Informations à enregistrer

| Champ | Description | Exemple |
|---|---|---|
| CODE_PANNE | Identifiant unique | PAN-2026-0001 |
| DATE_DETECTION | Date de détection | 28/11/2026 |
| HEURE_DETECTION | Heure de détection | 08:35 |
| CODE_EQUIPEMENT | Identifiant équipement | P-001 |
| DESIGNATION | Désignation de l'équipement | Pompe centrifuge |
| SERVICE | Service concerné | Production |
| DECLARANT | Personne ayant signalé la panne | Opérateur 01 |
| DESCRIPTION_PANNE | Description de l'événement | Arrêt intempestif |
| SYMPTOMES | Manifestations observées | Vibration et bruit anormal |
| PRIORITE | Niveau de priorité | Haute |
| STATUT_PANNE | État de traitement | Nouvelle |

Ces informations constituent la base de notre future feuille de gestion des pannes.

## 4. Identification et codification des pannes

Chaque panne doit posséder un identifiant unique.

Nous proposons la codification suivante :

`PAN-AAAA-NNNN`

Avec :

- `PAN` : préfixe désignant une panne ;
- `AAAA` : année de déclaration ;
- `NNNN` : numéro séquentiel.

### Exemple

| Code panne | Année | Numéro |
|---|---|---|
| PAN-2026-0001 | 2026 | 0001 |
| PAN-2026-0002 | 2026 | 0002 |
| PAN-2026-0003 | 2026 | 0003 |
| PAN-2026-0004 | 2026 | 0004 |
| PAN-2026-0005 | 2026 | 0005 |

Le code sera généré automatiquement par VBA afin d'éviter les doublons et les erreurs de saisie.

## 5. Classification des pannes

Pour exploiter correctement les données, il faut classifier les pannes selon plusieurs critères.

### 5.1 Classification selon la nature de la défaillance

| Code | Nature de la panne | Exemple |
|---|---|---|
| MEC | Mécanique | Roulement détérioré |
| ELE | Électrique | Court-circuit moteur |
| AUT | Automatisme | Défaut automate |
| INS | Instrumentation | Transmetteur défectueux |
| HYD | Hydraulique | Fuite sur circuit hydraulique |
| PNE | Pneumatique | Fuite d'air comprimé |
| THM | Thermique | Surchauffe anormale |
| AUTR | Autre | Nature non classée |

### 5.2 Classification selon la priorité

| Priorité | Signification | Exemple |
|---|---|---|
| Critique | Risque majeur ou arrêt d'une installation essentielle | Arrêt d'une pompe indispensable au procédé |
| Haute | Perturbation importante | Débit fortement réduit |
| Moyenne | Fonctionnement dégradé sans arrêt immédiat | Vibration anormale |
| Basse | Anomalie mineure | Défaut sans conséquence immédiate sur la production |

La priorité doit tenir compte des conséquences sur :

- la sécurité ;
- l'environnement ;
- la production ;
- la disponibilité des équipements ;
- la qualité du produit ou du service.

**Important :** une anomalie présentant un danger doit entraîner les mesures de sécurité nécessaires, indépendamment de sa classification administrative.

### 5.3 Classification selon le mode de défaillance

| Mode de défaillance | Exemple |
|---|---|
| Ne démarre pas | Moteur incapable de démarrer |
| Arrêt intempestif | Pompe qui s'arrête sans commande |
| Fuite | Fuite d'huile ou d'eau |
| Surchauffe | Température excessive |
| Vibration excessive | Niveau vibratoire anormal |
| Perte de performance | Débit ou pression insuffisant |
| Défaut électrique | Déclenchement d'une protection |
| Défaut de mesure | Mesure incohérente ou absente |

Il faut distinguer :

- **Nature :** domaine technique concerné.
- **Mode de défaillance :** manière dont le problème se manifeste.
- **Cause :** origine du problème.

Exemple :

- Nature : mécanique.
- Mode de défaillance : vibration excessive.
- Cause : roulement détérioré.

## 6. Statuts de traitement d'une panne

Nous proposons les statuts suivants :

| Statut | Signification |
|---|---|
| Nouvelle | Panne enregistrée, pas encore analysée |
| En analyse | Panne en cours d'examen |
| En attente | Traitement suspendu ou en attente d'une ressource |
| OT créé | Un ordre de travail est associé |
| En intervention | Les travaux sont en cours |
| Résolue | La fonction de l'équipement est rétablie |
| Clôturée | Le dossier de panne est administrativement terminé |

Les statuts définitifs devront être harmonisés avec ceux déjà utilisés dans les feuilles `DEMANDES_INTERVENTION` et `ORDRES_TRAVAIL`.

## 7. Relation entre panne, DI, OT et CRI

Il est important de ne pas confondre ces quatre éléments.

| Élément | Rôle |
|---|---|
| Panne | Enregistre l'événement technique et ses caractéristiques |
| DI | Formalise une demande d'intervention |
| OT | Autorise et organise les travaux de maintenance |
| CRI | Documente les travaux réellement effectués |

### Exemple de processus

Une pompe P-001 tombe en panne.

1. Une panne est déclarée : `PAN-2026-0001`.
2. Une demande d'intervention est enregistrée.
3. La demande est analysée et validée.
4. Un ordre de travail est créé.
5. Le technicien réalise le diagnostic et la réparation.
6. Le compte rendu est enregistré.
7. La panne est déclarée résolue après vérification.
8. Le dossier est clôturé.

**Principe de conception :** le GMI devra éviter de saisir plusieurs fois les mêmes informations. La panne devra être reliée à la DI, à l'OT et au CRI par leurs identifiants respectifs.

## 8. Exemple de registre des pannes

Les données suivantes illustrent le contenu possible du registre.

| CODE_PANNE | DATE | EQUIPEMENT | NATURE | MODE_DEFAILLANCE | PRIORITE | STATUT |
|---|---|---|---|---|---|---|
| PAN-2026-0001 | 28/11/2026 | P-001 | MEC | Vibration excessive | Haute | Nouvelle |
| PAN-2026-0002 | 28/11/2026 | M-002 | ELE | Ne démarre pas | Critique | En analyse |
| PAN-2026-0003 | 27/11/2026 | CV-003 | AUT | Arrêt intempestif | Haute | OT créé |
| PAN-2026-0004 | 26/11/2026 | PT-004 | INS | Mesure incohérente | Moyenne | En intervention |
| PAN-2026-0005 | 25/11/2026 | P-005 | HYD | Fuite hydraulique | Haute | Résolue |
| PAN-2026-0006 | 24/11/2026 | V-006 | ELE | Déclenchement protection | Moyenne | Clôturée |
| PAN-2026-0007 | 23/11/2026 | M-007 | THM | Surchauffe | Haute | En analyse |
| PAN-2026-0008 | 22/11/2026 | P-008 | MEC | Arrêt intempestif | Moyenne | Résolue |
| PAN-2026-0009 | 21/11/2026 | CV-009 | MEC | Perte de performance | Basse | Clôturée |
| PAN-2026-0010 | 20/11/2026 | PT-010 | INS | Absence de mesure | Haute | En intervention |

Ces données sont des exemples pédagogiques et ne représentent pas des événements réels.

## 9. Application au système GMI

Nous allons concevoir progressivement les fonctionnalités suivantes :

1. Une feuille `PANNES` pour enregistrer les événements.
2. Un compteur de pannes.
3. Une macro de création automatique des identifiants.
4. Des contrôles sur les champs obligatoires.
5. Des listes de classification.
6. Une macro de recherche et de consultation.
7. Une liaison avec les DI, OT et CRI.
8. Un historique des changements de statut.

Avant toute modification, nous vérifierons la structure réelle du classeur et les macros existantes.

L'objectif est d'intégrer la gestion des pannes sans créer de doublons avec les données déjà présentes dans le GMI.

## 10. Vérification des connaissances

**Question 1 :** Quel est le rôle principal du code `PAN-2026-0001` ?

Réponse : **B — Identifier une panne de manière unique.**

**Question 2 :** Une pompe présente une vibration excessive due à un roulement détérioré. Quelle classification est correcte ?

Réponse : **A — Nature mécanique ; mode : vibration excessive ; cause : roulement détérioré.**

**Question 3 :** Quel document décrit les travaux réellement effectués par le technicien ?

Réponse : **C — CRI.**

**Question 4 :** Pourquoi faut-il relier une panne à une DI, un OT et un CRI ?

Réponse : **B — Pour assurer le suivi complet de l'événement et de son traitement.**

**Résultat : 4/4 — Leçon validée.**

## 11. À retenir

- Chaque panne doit posséder un identifiant unique.
- La déclaration doit contenir les informations nécessaires à son exploitation.
- La nature, le mode de défaillance et la cause sont trois notions différentes.
- La priorité dépend des conséquences de la panne.
- La panne doit être reliée aux documents d'intervention.
- La traçabilité permet d'analyser les défaillances et leur récurrence.
- L'automatisation VBA doit limiter les erreurs et les saisies répétitives.

## 12. Suite de la formation

**Leçon 3 — Diagnostic des défaillances**

La prochaine leçon portera sur :

- l'identification des symptômes ;
- les contrôles et mesures à effectuer ;
- la recherche des causes possibles ;
- les méthodes de diagnostic ;
- l'analyse des causes racines.
