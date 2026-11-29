# LEÇON 7 — AUTOMATISATION VBA DE LA GESTION DES RESSOURCES ET DES STOCKS

## 1. Objectifs pédagogiques

À la fin de cette leçon, l'apprenant doit être capable de :

- Identifier les opérations à automatiser dans le module 9 du GMI.
- Définir les événements déclencheurs des macros.
- Organiser les procédures VBA selon leurs responsabilités.
- Sécuriser les mouvements de stock contre les erreurs et les doublons.
- Préserver la traçabilité des opérations.
- Distinguer les opérations automatisées des décisions nécessitant une validation humaine.

## 2. Principe général de l'automatisation

L'automatisation VBA vise à réduire les saisies répétitives, limiter les erreurs et garantir la cohérence des données.

Elle ne doit pas supprimer les contrôles humains nécessaires aux opérations sensibles.

Trois catégories d'opérations sont distinguées :

| Catégorie | Responsabilité | Exemple |
|---|---|---|
| Automatisation | Exécuter les tâches répétitives | Générer un code article |
| Contrôle | Vérifier la cohérence des données | Vérifier le stock disponible |
| Validation humaine | Autoriser les opérations sensibles | Valider une commande d'achat |

## 3. Opérations à automatiser

| N° | Opération | Automatisation attendue |
|---|---|---|
| 1 | Création d'un article | Génération du code ART-0001 |
| 2 | Création d'un fournisseur | Génération du code FOUR-0001 |
| 3 | Demande d'achat | Enregistrement et suivi de la validation |
| 4 | Commande d'achat | Création après validation humaine |
| 5 | Réception | Enregistrement des quantités reçues et acceptées |
| 6 | Entrée en stock | Génération du mouvement après validation de la réception |
| 7 | Sortie de stock | Enregistrement depuis un formulaire |
| 8 | Retour en stock | Enregistrement après contrôle |
| 9 | Ajustement | Génération d'un mouvement correctif autorisé |
| 10 | Calcul du stock | Calcul à partir des mouvements validés |
| 11 | Valorisation | Calcul de la valeur du stock selon la méthode retenue |
| 12 | Surveillance | Détection des stocks critiques et des besoins de réapprovisionnement |

Le stock disponible ne doit jamais être modifié directement par une saisie arbitraire dans le référentiel des articles. Il doit être calculé à partir des mouvements validés.

## 4. Organisation des modules VBA

| Module VBA | Responsabilité |
|---|---|
| Module_Articles | Création et contrôle des articles |
| Module_Fournisseurs | Création et gestion des fournisseurs |
| Module_Achats | Demandes et commandes d'achat |
| Module_Receptions | Enregistrement et validation des réceptions |
| Module_Mouvements | Entrées, sorties, retours et ajustements |
| Module_Stocks | Calcul des quantités disponibles |
| Module_Valorisation | Calcul de la valeur des stocks |
| Module_Alertes | Surveillance et alertes |
| Module_Journal | Historisation des opérations |
| Module_Utilitaires | Fonctions communes et contrôles |

Cette organisation facilite la maintenance et les évolutions du programme.

## 5. Événements déclencheurs

Une macro peut être exécutée à différents moments :

| Événement | Exemple |
|---|---|
| Clic sur un bouton | Enregistrer une sortie de stock |
| Validation d'un formulaire | Créer un article |
| Changement de statut | Traiter une réception validée |
| Ouverture du classeur | Actualiser les indicateurs et les alertes |
| Modification d'une donnée | Vérifier sa cohérence |

Un simple changement de cellule ne doit pas déclencher automatiquement une entrée ou une sortie de stock. Les opérations sensibles doivent passer par une procédure contrôlée.

## 6. Contrôles de sécurité

| Contrôle | Règle |
|---|---|
| Code unique | Interdire les doublons |
| Quantité | Refuser une quantité nulle ou négative |
| Article | Vérifier que l'article existe et est actif |
| Stock | Vérifier la disponibilité avant une sortie |
| Document | Vérifier la présence d'une référence justificative |
| Réception | Empêcher la double réception d'une même quantité |
| Validation | Empêcher la modification ordinaire d'un mouvement validé |
| Traçabilité | Enregistrer l'utilisateur, la date et l'opération |

### Exemple de contrôle d'une sortie

Stock disponible : 12 unités.

Quantité demandée : 8 unités.

Stock restant après sortie : 4 unités.

La sortie peut être autorisée.

Si la quantité demandée est de 15 unités, la macro doit bloquer l'opération et afficher un message signalant que le stock est insuffisant.

## 7. Gestion des transactions

Une transaction représente un ensemble d'opérations qui doivent être exécutées correctement dans leur totalité.

Exemple d'une réception de 10 moteurs :

1. Vérifier la commande d'achat.
2. Vérifier l'article concerné.
3. Vérifier les quantités commandées et déjà réceptionnées.
4. Enregistrer la réception.
5. Générer le mouvement d'entrée correspondant.
6. Actualiser les données du stock.

Si une erreur survient pendant le traitement, le système ne doit pas conserver une réception enregistrée sans son mouvement de stock correspondant.

Il faut prévoir des mécanismes de contrôle, de validation et de retour arrière en cas d'échec.

## 8. Prévention des doublons

Chaque mouvement doit posséder :

- Un code de mouvement unique.
- Une référence au document d'origine.
- Un type de mouvement.
- Un statut.
- Une date de validation.

Le système doit vérifier qu'un document déjà traité ne génère pas une deuxième fois le même mouvement.

Exemple :

| Code réception | Code mouvement | Type | Quantité |
|---|---|---|---:|
| REC-2026-0001 | MVT-2026-0001 | ENT_ACHAT | 10 |

Si la réception REC-2026-0001 a déjà été traitée, une nouvelle tentative de génération du mouvement doit être refusée.

## 9. Journalisation et gestion des erreurs

Le GMI doit conserver une trace des opérations importantes.

| Champ | Exemple |
|---|---|
| CODE_JOURNAL | LOG-2026-0001 |
| DATE_HEURE | 29/11/2026 14:30 |
| UTILISATEUR | MAGASINIER01 |
| OPERATION | VALIDATION_RECEPTION |
| DOCUMENT | REC-2026-0001 |
| RESULTAT | SUCCES |
| OBSERVATION | Entrée de 10 unités générée |

En cas d'erreur, le système doit également enregistrer le type d'erreur et le document concerné.

## 10. Sauvegarde et protection des données

Les règles suivantes devront être intégrées :

- Sauvegarde régulière du classeur.
- Protection des feuilles de données contre les modifications directes non autorisées.
- Accès aux opérations sensibles par des formulaires et des boutons.
- Conservation de l'historique des mouvements validés.
- Correction des mouvements par une opération inverse ou corrective plutôt que par suppression arbitraire.

## 11. Architecture fonctionnelle générale

Le fonctionnement général est organisé comme suit :

1. L'utilisateur saisit une opération dans un formulaire.
2. Le programme effectue les contrôles VBA.
3. Si une erreur est détectée, le traitement est bloqué.
4. Si une validation humaine est nécessaire, le programme attend l'autorisation.
5. Le programme enregistre l'opération.
6. Il génère le mouvement de stock correspondant, lorsque cela est nécessaire.
7. Il actualise le calcul du stock.
8. Il enregistre l'opération dans le journal.

Cette architecture constitue la base de la future réalisation pratique.

## 12. Principes fondamentaux à respecter

- Le stock est calculé à partir des mouvements validés.
- Les mouvements validés ne sont pas supprimés arbitrairement.
- Une opération ne doit pas être exécutée deux fois.
- Les sorties doivent respecter les quantités disponibles.
- Les réceptions validées génèrent les mouvements d'entrée correspondants.
- Les commandes d'achat nécessitent une validation humaine.
- Les erreurs et opérations importantes doivent être historisées.
- Les opérations doivent être cohérentes même lorsqu'un traitement échoue.

## 13. Évaluation de la leçon

Résultat : 6/6.

La leçon est validée.
