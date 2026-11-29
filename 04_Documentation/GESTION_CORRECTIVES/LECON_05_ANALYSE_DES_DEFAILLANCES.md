# MODULE 8 — GESTION DE LA MAINTENANCE CORRECTIVE

# LEÇON 5 — ANALYSE DES DÉFAILLANCES

## 1. Objectifs pédagogiques

À la fin de cette leçon, l'apprenant doit être capable de :

- Exploiter l'historique des pannes.
- Identifier les équipements les plus défaillants.
- Calculer la fréquence des pannes.
- Analyser les temps d'arrêt.
- Identifier les causes récurrentes.
- Utiliser les indicateurs pour orienter les décisions
  de maintenance.
- Comprendre l'intégration de ces analyses dans GMI.

## 2. Définition de l'analyse des défaillances

L'analyse des défaillances consiste à exploiter les données
relatives aux pannes afin de comprendre leur fréquence,
leurs conséquences et leurs causes.

Elle permet de répondre aux questions suivantes :

- Quels équipements tombent le plus souvent en panne ?
- Quelles sont les pannes les plus fréquentes ?
- Quelles sont les causes principales ?
- Quels équipements provoquent les arrêts les plus longs ?
- Quelles actions permettraient de réduire les défaillances ?

Objectif principal : ne pas se limiter à réparer les
équipements, mais exploiter les données pour éviter
la répétition des pannes.

## 3. Les principales analyses

### 3.1 Analyse par équipement

Elle permet d'identifier les équipements qui présentent
le plus de défaillances.

Exemple :

| Équipement | Désignation | Nombre de pannes |
|---|---|---:|
| PMP-001 | Pompe alimentation | 8 |
| MTR-001 | Moteur convoyeur | 3 |
| CMP-001 | Compresseur | 6 |
| VEN-001 | Ventilateur industriel | 2 |
| PMP-002 | Pompe refroidissement | 5 |

Dans cet exemple, la pompe PMP-001 est l'équipement
qui présente le plus grand nombre de pannes.

### 3.2 Analyse par nature de panne

Elle permet d'identifier les familles de défaillances
les plus fréquentes.

| Nature | Nombre de pannes |
|---|---:|
| Mécanique | 12 |
| Électrique | 7 |
| Instrumentation | 5 |
| Automatisme | 4 |
| Hydraulique | 3 |

Cette analyse permet de déterminer les domaines qui
nécessitent une attention particulière.

### 3.3 Analyse par cause

Elle permet de déterminer les causes qui reviennent
régulièrement.

| Cause | Nombre de pannes |
|---|---:|
| Mauvaise lubrification | 6 |
| Usure mécanique | 5 |
| Défaut électrique | 4 |
| Désalignement | 3 |
| Mauvais réglage | 2 |

Cette analyse peut orienter les actions d'amélioration.

### 3.4 Analyse des temps d'arrêt

Le temps d'arrêt représente la durée pendant laquelle
un équipement est indisponible à la suite d'une
défaillance.

Formule :

Temps d'arrêt = Date et heure de remise en service
                - Date et heure d'arrêt

Exemple :

Une pompe s'arrête à 08 h 00 et reprend son fonctionnement
à 11 h 30.

Temps d'arrêt = 3 h 30.

| Équipement | Nombre de pannes | Temps d'arrêt total |
|---|---:|---:|
| PMP-001 | 8 | 15 h |
| MTR-001 | 3 | 4 h |
| CMP-001 | 6 | 21 h |
| VEN-001 | 2 | 2 h |
| PMP-002 | 5 | 10 h |

Un équipement qui tombe rarement en panne peut provoquer
des arrêts très longs.

Il faut donc analyser à la fois la fréquence et la durée
des arrêts.

## 4. Les indicateurs de fiabilité et de maintenabilité

### 4.1 MTBF — Mean Time Between Failures

En français : temps moyen de bon fonctionnement entre
deux défaillances.

Il mesure la fiabilité d'un équipement réparable.

Formule simplifiée :

MTBF = Temps total de fonctionnement / Nombre de défaillances

Exemple :

Un moteur fonctionne pendant 720 heures et subit
3 défaillances.

MTBF = 720 / 3

MTBF = 240 heures.

Cela signifie qu'en moyenne, le moteur fonctionne
240 heures entre deux défaillances sur la période étudiée.

### 4.2 MTTR — Mean Time To Repair

En français : temps moyen de réparation.

Il mesure le temps moyen nécessaire pour réparer
un équipement.

Formule :

MTTR = Temps total de réparation / Nombre de réparations

Exemple :

Trois réparations ont nécessité :

- 2 heures ;
- 3 heures ;
- 4 heures.

MTTR = (2 + 3 + 4) / 3

MTTR = 3 heures.

Un MTTR faible indique généralement une meilleure
rapidité de réparation.

Attention : il faut définir précisément les heures
prises en compte. Le temps de réparation technique
et le temps total d'indisponibilité ne sont pas
nécessairement identiques.

## 5. Exemple d'analyse complète

Considérons un moteur industriel ayant fonctionné
pendant 600 heures.

Pendant cette période :

- Nombre de défaillances : 3.
- Durées de réparation : 2 h, 3 h et 4 h.
- Temps total de réparation : 9 h.

Calcul du MTBF :

MTBF = 600 / 3

MTBF = 200 heures.

Calcul du MTTR :

MTTR = 9 / 3

MTTR = 3 heures.

Interprétation :

- Le moteur connaît en moyenne une défaillance
  toutes les 200 heures de fonctionnement.
- Une réparation nécessite en moyenne 3 heures.
- Une analyse des causes est nécessaire pour déterminer
  les actions permettant d'améliorer sa fiabilité.

## 6. Intégration dans GMI

GMI devra exploiter les informations déjà enregistrées
dans les feuilles :

- PANNES ;
- ORDRES_TRAVAIL ;
- COMPTES_RENDUS ;
- EQUIPEMENTS.

Les noms exacts des feuilles seront vérifiés dans
le classeur avant la programmation.

Les analyses à automatiser seront notamment :

| Analyse | Résultat attendu |
|---|---|
| Pannes par équipement | Nombre de pannes par équipement |
| Pannes par nature | Répartition des natures |
| Pannes par cause | Identification des causes récurrentes |
| Temps d'arrêt | Durée totale d'indisponibilité |
| MTBF | Temps moyen entre défaillances |
| MTTR | Temps moyen de réparation |
| Équipements critiques | Classement des équipements à surveiller |

Nous utiliserons des tableaux croisés dynamiques,
des formules Excel et des macros VBA selon les besoins.

## 7. Évaluation de la leçon

Résultat : 4/4 — 100 %.

Les quatre questions ont été correctement traitées.

Leçon 5 validée.

## 8. Travail prévu pour la suite

Leçon 6 — Automatisation VBA.

Cette prochaine leçon sera consacrée à la pratique
dans Excel :

- Vérification de la structure des feuilles existantes.
- Exploitation des données de pannes.
- Automatisation des analyses.
- Calcul des indicateurs.
- Création des synthèses.
- Tests des macros.
