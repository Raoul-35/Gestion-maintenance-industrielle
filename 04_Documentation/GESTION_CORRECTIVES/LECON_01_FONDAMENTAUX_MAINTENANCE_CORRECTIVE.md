# MODULE 8 — GESTION DE LA MAINTENANCE CORRECTIVE
## LEÇON 1 — FONDAMENTAUX DE LA MAINTENANCE CORRECTIVE

**Projet :** GMI — Gestion de Maintenance Industrielle  
**Statut :** Leçon validée  
**Environnement :** Microsoft Excel et VBA

---

## 1. Objectifs pédagogiques

À la fin de cette leçon, l'apprenant doit être capable de :

- Définir la maintenance corrective.
- Distinguer défaillance, panne, défaut, dysfonctionnement et symptôme.
- Différencier maintenance corrective palliative et curative.
- Décrire le processus de traitement d'une panne.
- Identifier les informations nécessaires à la gestion des pannes dans le GMI.

## 2. Définition de la maintenance corrective

La maintenance corrective est une maintenance réalisée après la détection d'une panne, dans le but de rétablir la fonction requise d'un équipement.

### Exemple industriel

Une pompe centrifuge utilisée pour alimenter un circuit d'eau s'arrête brusquement.

L'équipe de maintenance doit :

1. Constater et déclarer l'événement.
2. Sécuriser l'installation.
3. Examiner les symptômes et les alarmes.
4. Rechercher et confirmer la cause.
5. Préparer et réaliser l'intervention.
6. Vérifier le fonctionnement après réparation.
7. Enregistrer le compte rendu et clôturer l'intervention.

Cette intervention relève de la maintenance corrective.

## 3. Terminologie fondamentale

| Terme | Définition | Exemple |
|---|---|---|
| Défaillance | Perte de l'aptitude d'un bien à accomplir une fonction requise. | Un moteur ne peut plus entraîner la machine. |
| Panne | État d'un bien inapte à accomplir la fonction requise. | La pompe est arrêtée et ne fournit plus de débit. |
| Défaut | État caractérisé par une anomalie qui peut ou non empêcher immédiatement le fonctionnement. | Température anormalement élevée d'un moteur. |
| Dysfonctionnement | Fonctionnement qui ne correspond pas au fonctionnement attendu. | Une pompe fonctionne avec un débit insuffisant. |
| Symptôme | Manifestation observable ou mesurable qui signale une anomalie. | Bruit, vibration, échauffement ou alarme. |
| Cause | Origine de la défaillance ou du défaut. | Roulement détérioré ou manque de lubrification. |

### Relation entre les notions

Un défaut peut être détecté avant qu'une panne survienne. S'il évolue et entraîne la perte de la fonction requise, il peut conduire à une défaillance et placer l'équipement en état de panne.

**Attention :** un symptôme n'est pas automatiquement la cause du problème.

## 4. Les deux formes de maintenance corrective

### 4.1 Maintenance corrective palliative

Elle consiste à effectuer une action provisoire permettant de rétablir temporairement la fonction de l'équipement, sans supprimer définitivement la cause de la défaillance.

**Exemple :** mise en place d'une solution temporaire autorisée en attendant le remplacement définitif d'un composant.

**Objectif :** rétablir provisoirement le service dans des conditions maîtrisées.

### 4.2 Maintenance corrective curative

Elle consiste à effectuer une réparation destinée à supprimer la défaillance et à rétablir durablement la fonction requise.

**Exemple :** remplacement du roulement détérioré d'une pompe, suivi des contrôles nécessaires.

**Objectif :** éliminer la défaillance et vérifier le retour au fonctionnement attendu.

### 4.3 Comparaison

| Critère | Corrective palliative | Corrective curative |
|---|---|---|
| Nature | Provisoire | Réparation durable |
| Objectif | Rétablir temporairement le service | Supprimer la défaillance |
| Traitement de la cause | La cause peut subsister | La cause est traitée |
| Suite à prévoir | Réparation définitive | Contrôle et suivi |
| Exemple | Solution temporaire autorisée | Remplacement du composant défectueux |

Une action palliative ne doit pas être considérée comme une réparation définitive. Les risques et le délai de traitement définitif doivent être maîtrisés.

## 5. Processus de traitement d'une panne

Dans le système GMI, le processus général sera organisé comme suit :

**Détection → Déclaration → Analyse → Diagnostic → Création de l'OT → Intervention → Compte rendu → Clôture → Historisation → Analyse des défaillances**

| Étape | Opération | Informations à conserver |
|---|---|---|
| 1 | Détection | Date, heure, équipement et symptômes |
| 2 | Déclaration | Description de l'événement et déclarant |
| 3 | Analyse | Priorité, criticité et conséquences |
| 4 | Diagnostic | Contrôles effectués et cause identifiée |
| 5 | Création OT | Travaux, responsable et dates |
| 6 | Intervention | Actions réalisées, temps et pièces utilisées |
| 7 | Compte rendu | Diagnostic final et résultats |
| 8 | Clôture | Vérification du fonctionnement |
| 9 | Historisation | Conservation des événements |
| 10 | Analyse | Récurrence, temps d'arrêt et causes |

Les règles de sécurité et de consignation applicables doivent être respectées avant toute intervention.

## 6. Exemple industriel commenté

Une pompe identifiée P-001 s'arrête pendant son fonctionnement.

| Élément | Information |
|---|---|
| Équipement | Pompe P-001 |
| Symptôme initial | Arrêt intempestif |
| Date de détection | 28/11/2026 |
| Indication observée | Déclenchement du variateur sur surintensité |
| Diagnostic | Contrôles mécaniques et électriques |
| Cause confirmée dans l'exemple | Roulement mécanique détérioré |
| Intervention | Remplacement du roulement |
| Type de maintenance | Corrective curative |
| Résultat | Pompe remise en service après essais concluants |

**Point de vigilance :** le déclenchement du variateur sur surintensité est une indication de protection, pas une preuve suffisante d'une cause mécanique. Le diagnostic doit confirmer la cause par des contrôles adaptés.

## 7. Données à gérer dans le GMI

Le futur volet de gestion des pannes devra notamment conserver :

- Identifiant unique de la panne.
- Équipement concerné.
- Date et heure de détection.
- Déclarant ou source de détection.
- Description de l'événement.
- Symptômes observés.
- Mode de défaillance.
- Conséquences sur la production ou le service.
- Niveau de priorité ou de criticité.
- Diagnostic et contrôles effectués.
- Cause identifiée ou mention « cause non déterminée ».
- Action corrective réalisée.
- Type d'action : palliative ou curative.
- Ordre de travail associé.
- Compte rendu associé.
- Durée d'indisponibilité.
- Date et heure de remise en service.
- Recommandations et suivi nécessaire.

Ces données devront être reliées aux feuilles et référentiels déjà présents dans le classeur GMI : équipements, ordres de travail, comptes rendus et historiques.

La structure exacte des feuilles et des macros sera définie pendant les leçons pratiques, après vérification du classeur et des procédures VBA existantes.

## 8. Vérification des connaissances

**Question 1 :** Une pompe présente une vibration anormale, mais continue à fonctionner. Comment qualifies-tu cette situation ?

Réponse : **B — Un défaut.**

**Question 2 :** Un technicien effectue une réparation provisoire en attendant le remplacement définitif d'une pièce. De quel type de maintenance s'agit-il ?

Réponse : **B — Maintenance corrective palliative.**

**Question 3 :** Quel est l'objectif principal de la maintenance corrective curative ?

Réponse : **A — Supprimer durablement la cause de la défaillance.**

**Résultat : 3/3 — Leçon validée.**

## 9. À retenir

- La maintenance corrective intervient après la détection d'une panne.
- Un défaut peut exister sans provoquer immédiatement une panne.
- Un symptôme est une manifestation observable, pas nécessairement la cause.
- La maintenance corrective palliative apporte une solution provisoire.
- La maintenance corrective curative vise à supprimer la défaillance.
- Le diagnostic doit être fondé sur des contrôles vérifiables.
- La traçabilité des pannes, des OT et des CRI est indispensable.

## 10. Suite de la formation

**Leçon 2 — Gestion des pannes**

La prochaine leçon portera sur :

- La déclaration des pannes.
- L'identification et la codification.
- La classification des pannes.
- Les informations à enregistrer.
- La conception de la gestion des pannes dans le classeur Excel GMI.
