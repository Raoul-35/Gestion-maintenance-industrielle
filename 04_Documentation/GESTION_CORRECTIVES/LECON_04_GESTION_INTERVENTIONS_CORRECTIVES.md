# MODULE 8 — GESTION DE LA MAINTENANCE CORRECTIVE

# LEÇON 4 — GESTION DES INTERVENTIONS CORRECTIVES

## 1. Objectifs pédagogiques

À la fin de cette leçon, l'apprenant doit être capable de :

- Comprendre le déroulement d'une intervention corrective.
- Organiser une intervention à partir d'une panne diagnostiquée.
- Associer une panne à un ordre de travail (OT).
- Planifier les ressources nécessaires.
- Suivre l'exécution d'une intervention.
- Enregistrer les résultats dans GMI.
- Assurer la traçabilité des interventions correctives.

## 2. Définition

Une intervention corrective est une opération de maintenance
réalisée après la détection d'une défaillance afin de rétablir
le fonctionnement normal d'un équipement.

Elle peut comprendre :

- Le remplacement d'un composant défectueux.
- La réparation d'un organe mécanique.
- La correction d'un défaut électrique.
- Le réglage d'un instrument.
- La remise en état d'un système automatisé.

### Exemple industriel

Une pompe industrielle s'arrête à cause d'un roulement
endommagé.

Le service maintenance organise une intervention pour
remplacer le roulement et remettre la pompe en service.

## 3. Différence entre panne et intervention corrective

| Élément | Signification |
|---|---|
| Panne | Événement qui empêche ou perturbe le fonctionnement de l'équipement |
| Diagnostic | Recherche et identification de l'origine de la panne |
| Intervention corrective | Travail réalisé pour supprimer la défaillance |
| OT | Document qui organise et autorise le travail |
| CRI | Document qui enregistre les travaux réellement effectués |

La relation dans GMI est :

Équipement → Panne → Diagnostic → OT → Intervention → CRI → Historique

## 4. Cycle de gestion d'une intervention corrective

Une intervention corrective suit généralement les étapes suivantes :

| Étape | Opération | Responsable |
|---|---|---|
| 1 | Déclaration de la panne | Opérateur |
| 2 | Analyse de la panne | Responsable maintenance |
| 3 | Diagnostic | Technicien |
| 4 | Création de l'OT | Responsable maintenance |
| 5 | Planification | Responsable maintenance |
| 6 | Préparation des ressources | Magasinier / Responsable maintenance |
| 7 | Exécution | Technicien |
| 8 | Contrôle du fonctionnement | Technicien |
| 9 | Rédaction du CRI | Technicien |
| 10 | Clôture de l'intervention | Responsable maintenance |

## 5. Informations nécessaires à une intervention corrective

Un OT correctif doit contenir plusieurs catégories
d'informations.

### 5.1 Identification

- CODE_OT
- CODE_PANNE
- CODE_EQUIPEMENT
- DATE_CREATION
- TYPE_MAINTENANCE

### 5.2 Description des travaux

- DESCRIPTION_INTERVENTION
- TRAVAUX_A_REALISER
- CAUSE_DEFAILLANCE
- ACTION_CORRECTIVE

### 5.3 Organisation

- TECHNICIEN_AFFECTE
- DATE_PLANIFIEE
- HEURE_DEBUT_PREVUE
- HEURE_FIN_PREVUE
- PRIORITE

### 5.4 Exécution

- DATE_DEBUT_REELLE
- DATE_FIN_REELLE
- TRAVAUX_REALISES
- PIECES_UTILISEES
- RESULTAT_INTERVENTION

## 6. Gestion des statuts

Pour assurer le suivi, chaque intervention doit avoir
un statut.

| Statut | Signification |
|---|---|
| Créé | OT enregistré dans GMI |
| Planifié | Date et ressources définies |
| En cours | Intervention commencée |
| En attente | Intervention suspendue temporairement |
| Terminé | Travaux exécutés |
| Annulé | Intervention abandonnée |
| Clôturé | Intervention contrôlée et dossier finalisé |

### Différence entre terminé et clôturé

Un OT terminé indique que les travaux sont réalisés.

Un OT clôturé signifie que les vérifications et les formalités
de suivi sont également achevées.

## 7. Exemple industriel complet

Une pompe P-001 présente une vibration excessive et un
échauffement du roulement.

Le diagnostic révèle un roulement endommagé à cause
d'une lubrification insuffisante.

L'intervention corrective est organisée comme suit :

| Information | Valeur |
|---|---|
| Équipement | P-001 |
| Panne | PAN-2026-0001 |
| Nature | Mécanique |
| Diagnostic | Roulement endommagé |
| Cause | Lubrification insuffisante |
| OT | OT-2026-0008 |
| Travail prévu | Remplacement du roulement |
| Technicien | Technicien mécanique |
| Priorité | Haute |
| Statut initial | Créé |

Après l'intervention :

- Le roulement est remplacé.
- La lubrification est corrigée.
- Les vibrations sont contrôlées.
- Le fonctionnement de la pompe est vérifié.
- Le technicien rédige le CRI.

L'OT peut ensuite être clôturé après vérification.

## 8. Organisation dans notre application GMI

La gestion corrective devra permettre :

1. D'identifier automatiquement la panne concernée.
2. De créer un OT correctif associé à cette panne.
3. De récupérer les informations de l'équipement.
4. De planifier l'intervention.
5. De suivre son exécution.
6. De générer le CRI.
7. De mettre à jour l'historique de l'équipement.

### Principe d'automatisation

Les données qui résultent d'un traitement automatique
doivent être produites par les macros VBA prévues à cet
effet, et non saisies manuellement.

Les macros déjà développées dans les modules précédents
seront examinées avant tout nouveau développement afin
d'éviter les doublons.

## 9. Évaluation de la leçon

Résultat : 4/4 — 100 %.

Les quatre questions ont été correctement traitées.

Leçon 4 validée.

## 10. Travail prévu pour la suite

Leçon 5 — Analyse des défaillances.

Cette prochaine leçon portera sur l'exploitation des
informations relatives aux pannes afin d'identifier les
défaillances récurrentes, leurs causes et les équipements
les plus affectés.
