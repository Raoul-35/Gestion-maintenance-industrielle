# MODULE 9 — GESTION DES RESSOURCES ET DES STOCKS

# LEÇON 4 — GESTION DES ENTRÉES ET SORTIES DE STOCK

## 1. Objectifs pédagogiques

À la fin de cette leçon, l'apprenant doit être capable de :

- identifier les différents types de mouvements de stock ;
- distinguer une entrée d'une sortie ;
- comprendre le fonctionnement d'un registre des mouvements ;
- calculer le stock disponible à partir des mouvements ;
- gérer les retours, transferts et ajustements ;
- définir les règles de gestion des mouvements dans Excel/VBA.

## 2. Définition d'un mouvement de stock

Un mouvement de stock est une opération qui modifie la quantité physique d'un article enregistrée dans le magasin.

Il existe deux grandes catégories :

- Entrée : augmente la quantité en stock.
- Sortie : diminue la quantité en stock.

Exemple :

Le magasin possède initialement 50 roulements 6205.

- Réception de 20 roulements : stock = 70.
- Sortie de 8 roulements : stock = 62.
- Retour de 2 roulements non utilisés : stock = 64.

Le stock évolue en fonction des mouvements enregistrés.

## 3. Les différents types de mouvements

### 3.1 Les entrées de stock

| Code mouvement | Désignation | Origine |
|---|---|---|
| ENT_ACHAT | Entrée après achat | Réception fournisseur validée |
| ENT_RETOUR | Retour d'article | Retour après intervention |
| ENT_INIT | Stock initial | Inventaire de départ |
| ENT_AJUST | Ajustement positif | Correction d'inventaire |
| ENT_TRANSFERT | Réception d'un transfert | Autre magasin |

### 3.2 Les sorties de stock

| Code mouvement | Désignation | Origine |
|---|---|---|
| SOR_INTER | Sortie pour intervention | Ordre de travail |
| SOR_CONSO | Sortie pour consommation interne | Service demandeur |
| SOR_DETRUIT | Sortie pour destruction | Article détérioré |
| SOR_AJUST | Ajustement négatif | Correction d'inventaire |
| SOR_TRANSFERT | Sortie pour transfert | Autre magasin |

Un transfert entre deux magasins ne doit pas modifier le stock global de l'entreprise. Il diminue le stock du magasin d'origine et augmente celui du magasin destinataire.

## 4. Le registre des mouvements de stock

Le registre des mouvements est la base historique de toutes les entrées et sorties.

Chaque opération doit être enregistrée dans ce registre.

### 4.1 Structure proposée

| Champ | Description |
|---|---|
| CODE_MOUVEMENT | Identifiant unique |
| DATE_MOUVEMENT | Date de l'opération |
| HEURE_MOUVEMENT | Heure de l'opération |
| TYPE_MOUVEMENT | Entrée ou sortie |
| NATURE_MOUVEMENT | Achat, intervention, retour, etc. |
| CODE_ARTICLE | Article concerné |
| DESIGNATION | Désignation de l'article |
| QUANTITE | Quantité déplacée |
| UNITE | Unité de gestion |
| MAGASIN | Magasin concerné |
| EMPLACEMENT | Emplacement physique |
| DOCUMENT_SOURCE | Référence du document justificatif |
| CODE_OT | Ordre de travail concerné, si applicable |
| RESPONSABLE | Personne ayant effectué l'opération |
| OBSERVATIONS | Informations complémentaires |

Le registre doit être conservé comme historique. Un mouvement validé ne doit pas être supprimé ou modifié arbitrairement.

En cas d'erreur, un mouvement correctif doit être enregistré afin de préserver la traçabilité.

## 5. Calcul du stock disponible

Le stock disponible ne doit pas être saisi manuellement dans le référentiel des articles.

Il doit être calculé à partir des mouvements enregistrés.

Formule générale :

**Stock final = Stock initial + Total des entrées − Total des sorties**

Exemple :

| Mouvement | Entrée | Sortie | Stock après mouvement |
|---|---:|---:|---:|
| Stock initial | 50 | 0 | 50 |
| Réception fournisseur | 20 | 0 | 70 |
| Sortie intervention OT-001 | 0 | 8 | 62 |
| Retour intervention | 2 | 0 | 64 |
| Sortie intervention OT-002 | 0 | 5 | 59 |

Le stock disponible final est de 59 roulements.

## 6. Sortie de stock pour une intervention

Dans le système GMI, les sorties de stock seront liées aux ordres de travail lorsque cela est pertinent.

Exemple :

Un technicien réalise une intervention sur une pompe industrielle.

| Article | Quantité demandée | Quantité sortie |
|---|---:|---:|
| Roulement 6205 | 2 | 2 |
| Joint mécanique | 1 | 1 |
| Graisse industrielle | 1 | 1 |

Chaque sortie doit être associée à un document justificatif et, si applicable, au code OT.

Cette organisation permettra ultérieurement de calculer les coûts des pièces consommées par intervention dans le Module 10.

## 7. Gestion des retours

Tous les articles sortis pour une intervention ne sont pas nécessairement consommés.

Exemple :

- Quantité sortie : 5 roulements.
- Quantité réellement utilisée : 3.
- Quantité retournée : 2.

Le système doit enregistrer :

1. La sortie initiale de 5 roulements.
2. Le retour de 2 roulements.
3. La quantité nette consommée : 3 roulements.

Un article retourné doit être contrôlé avant de redevenir disponible. Un article détérioré ou douteux ne doit pas réintégrer automatiquement le stock disponible.

## 8. Contrôle de cohérence des mouvements

Le système GMI devra appliquer les règles suivantes :

- La quantité d'un mouvement doit être strictement positive.
- Chaque mouvement doit concerner un article existant.
- Une sortie ne doit pas dépasser le stock disponible.
- Une entrée provenant d'un achat doit être liée à une réception validée.
- Une sortie pour intervention doit être associée à un OT lorsque nécessaire.
- Un retour doit faire référence à une sortie antérieure.
- Chaque mouvement doit posséder un identifiant unique.
- Les mouvements validés doivent conserver leur historique.
- Le stock doit être recalculé à partir des mouvements et non modifié directement par saisie.

## 9. Architecture envisagée dans Excel

Pour cette fonctionnalité, plusieurs feuilles sont envisagées :

| Feuille | Fonction |
|---|---|
| MOUVEMENTS_STOCK | Historique de toutes les entrées et sorties |
| SAISIE_ENTREE | Interface de saisie des entrées |
| SAISIE_SORTIE | Interface de saisie des sorties |
| STOCK_ACTUEL | Situation calculée des stocks |

Les mouvements provenant des réceptions, des sorties pour OT et des retours devront être enregistrés par des procédures automatisées lorsque leur origine est un processus déjà géré dans le GMI.

## 10. Principe fondamental à retenir

Le registre des mouvements constitue la source de vérité du stock.

Le stock actuel est une situation calculée à partir de l'historique des mouvements.

Cette architecture garantit :

- la traçabilité ;
- la cohérence des quantités ;
- la justification des entrées et sorties ;
- la possibilité de reconstituer l'historique ;
- la préparation des analyses de consommation et des coûts.

## 11. Conclusion

La gestion des entrées et sorties constitue le cœur du fonctionnement physique du stock.

Elle permet de suivre les quantités réellement disponibles, de justifier chaque mouvement et de conserver un historique fiable.

Ces données serviront de base à la surveillance des stocks et à l'analyse des coûts de maintenance.

## 12. Évaluation de la leçon

Résultat obtenu : 6/6 — 100 %.

Leçon validée.
