# LEÇON 8 — VALIDATION ET DOCUMENTATION DU SYSTÈME DE GESTION DES RESSOURCES ET DES STOCKS

## 1. Objectifs pédagogiques

À la fin de cette leçon, l'apprenant doit être capable de :

- Définir une stratégie de validation du module 9 du GMI.
- Préparer des scénarios de tests fonctionnels.
- Identifier les anomalies et les non-conformités.
- Vérifier la cohérence entre les réceptions, les mouvements et les stocks.
- Définir les documents techniques et les guides utilisateurs nécessaires.
- Déterminer les conditions de mise en exploitation.

## 2. Pourquoi valider le système ?

Un système peut fonctionner techniquement sans être fiable.

Par exemple, une macro peut enregistrer une sortie de stock sans afficher d'erreur, mais déduire deux fois la même quantité.

La validation permet de vérifier :

- La conformité aux besoins fonctionnels.
- La cohérence des calculs.
- La fiabilité des automatismes VBA.
- La traçabilité des opérations.
- La protection des données.
- La facilité d'utilisation.

## 3. Les différents niveaux de tests

| Niveau | Objectif | Exemple |
|---|---|---|
| Test unitaire | Vérifier une procédure isolément | Génération d'un code article |
| Test d'intégration | Vérifier les échanges entre plusieurs fonctions | Réception → mouvement d'entrée |
| Test fonctionnel | Vérifier un processus complet | Demande d'achat → commande → réception |
| Test de validation utilisateur | Vérifier que le système répond aux besoins réels | Réalisation d'une sortie par un magasinier |

### 3.1 Test unitaire

On vérifie une seule fonctionnalité.

Exemple : génération automatique d'un code article.

Résultat attendu : ART-0001, puis ART-0002, sans doublon.

### 3.2 Test d'intégration

On vérifie que plusieurs feuilles et procédures fonctionnent ensemble.

Exemple :

- Une réception est validée.
- Le programme génère un mouvement d'entrée.
- Le stock disponible est recalculé.

### 3.3 Test fonctionnel

On exécute un processus complet.

Exemple :

Demande d'achat → validation → commande → réception → entrée en stock.

### 3.4 Validation utilisateur

Le futur utilisateur vérifie que le système est compréhensible, pratique et conforme à ses activités.

## 4. Scénarios de tests du module 9

| Référence | Fonctionnalité | Scénario | Résultat attendu |
|---|---|---|---|
| TEST-001 | Articles | Créer un nouvel article | Code unique généré |
| TEST-002 | Articles | Créer deux articles avec le même code | Doublon refusé |
| TEST-003 | Fournisseurs | Enregistrer un fournisseur | Code fournisseur généré |
| TEST-004 | Achats | Créer une demande d'achat | Demande enregistrée |
| TEST-005 | Achats | Valider une commande | Statut mis à jour |
| TEST-006 | Réceptions | Réceptionner une quantité partielle | Quantité reçue enregistrée |
| TEST-007 | Entrées | Valider une réception | Mouvement d'entrée généré |
| TEST-008 | Sorties | Sortir une quantité disponible | Stock diminué |
| TEST-009 | Sorties | Sortir plus que le stock disponible | Opération bloquée |
| TEST-010 | Retours | Enregistrer un retour contrôlé | Mouvement de retour généré |
| TEST-011 | Ajustements | Effectuer un ajustement autorisé | Mouvement correctif généré |
| TEST-012 | Stock | Recalculer le stock | Solde cohérent |
| TEST-013 | Doublons | Valider deux fois une réception | Deuxième traitement refusé |
| TEST-014 | Alertes | Passer sous le seuil de réapprovisionnement | Alerte affichée |
| TEST-015 | Journal | Enregistrer une opération | Trace conservée |

## 5. Vérification des calculs de stock

Exemple :

Stock initial : 20 unités.

| Opération | Type | Quantité |
|---|---|---:|
| Réception d'achat | Entrée | 15 |
| Sortie pour OT | Sortie | 8 |
| Retour après intervention | Entrée | 2 |
| Sortie pour consommation | Sortie | 4 |
| Ajustement positif autorisé | Entrée | 1 |

Calcul :

Stock final = 20 + 15 - 8 + 2 - 4 + 1

Stock final = 26 unités.

Le résultat calculé par le GMI doit correspondre à ce résultat.

## 6. Vérification des réceptions partielles

Exemple : commande de 50 roulements.

| Réception | Quantité reçue et acceptée |
|---|---:|
| REC-001 | 20 |
| REC-002 | 15 |
| REC-003 | 15 |
| Total | 50 |

Le système doit :

- Enregistrer chaque réception séparément.
- Générer un mouvement pour chaque réception validée.
- Actualiser les quantités réceptionnées.
- Passer la commande au statut « Réceptionnée » lorsque la quantité totale acceptée est atteinte.

Il ne doit pas générer une entrée globale de 50 unités à chaque réception.

## 7. Gestion des anomalies

Une anomalie est un comportement différent du résultat attendu.

| Anomalie | Conséquence | Action corrective |
|---|---|---|
| Code article dupliqué | Mauvaise identification | Corriger la génération des codes |
| Double entrée de stock | Stock surévalué | Renforcer le contrôle anti-doublon |
| Sortie excessive | Stock négatif | Corriger le contrôle de disponibilité |
| Stock mal calculé | Données non fiables | Vérifier les mouvements pris en compte |
| Réception sans mouvement | Stock incorrect | Sécuriser le traitement transactionnel |
| Journal incomplet | Perte de traçabilité | Corriger la journalisation |

Chaque anomalie devra être documentée et faire l'objet d'un nouveau test après correction.

## 8. Documentation du système

La documentation sera organisée en plusieurs catégories.

| Document | Contenu |
|---|---|
| Architecture fonctionnelle | Organisation générale du module 9 |
| Cahier des charges | Besoins et fonctionnalités attendues |
| Dictionnaire des données | Description des champs des feuilles |
| Documentation VBA | Rôle des modules, procédures et fonctions |
| Plan de tests | Liste des tests à réaliser |
| Rapport de validation | Résultats et anomalies constatées |
| Guide utilisateur | Procédures d'utilisation du système |
| Procédure de sauvegarde | Protection et restauration des données |

### 8.1 Organisation documentaire prévue

```text
04_Documentation/
└── GESTION_RESSOURCES_STOCKS/
    ├── LECON_01_FONDAMENTAUX_GESTION_STOCKS.md
    ├── LECON_02_CONCEPTION_REFERENTIEL_ARTICLES.md
    ├── LECON_03_GESTION_FOURNISSEURS_APPROVISIONNEMENTS.md
    ├── LECON_04_GESTION_ENTREES_SORTIES_STOCK.md
    ├── LECON_05_VALORISATION_STOCKS.md
    ├── LECON_06_SURVEILLANCE_REAPPROVISIONNEMENT.md
    ├── LECON_07_AUTOMATISATION_VBA.md
    ├── LECON_08_VALIDATION_DOCUMENTATION.md
    ├── ARCHITECTURE_FONCTIONNELLE.md
    ├── CAHIER_DES_CHARGES.md
    ├── DICTIONNAIRE_DES_DONNEES.md
    ├── PLAN_DE_TESTS.md
    ├── RAPPORT_DE_VALIDATION.md
    └── GUIDE_UTILISATEUR_STOCKS.md
```

Les documents techniques et le guide utilisateur seront distincts du support de formation.

## 9. Conditions de mise en exploitation

Le module 9 ne sera considéré comme opérationnel que lorsque :

- Toutes les feuilles nécessaires sont créées.
- Les formulaires sont fonctionnels.
- Les macros ont été testées.
- Les calculs de stock sont corrects.
- Les mouvements sont traçables.
- Les doublons sont empêchés.
- Les alertes fonctionnent.
- Les tests d'intégration sont réussis.
- Le guide utilisateur est disponible.
- Une procédure de sauvegarde est définie.

Un test réussi ne constitue pas automatiquement une validation en environnement industriel réel. La mise en exploitation nécessitera des essais avec des données représentatives et l'accord des responsables concernés.

## 10. Évaluation de la leçon

Résultat : 6/6.

La leçon est validée.

## 11. Conclusion du module 9

Les huit leçons théoriques du module 9 sont terminées.

Le passage à la réalisation pratique nécessitera la conception détaillée de l'architecture fonctionnelle, du cahier des charges, du dictionnaire des données et des différents formulaires et feuilles Excel.
