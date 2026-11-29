# MODULE 9 — GESTION DES RESSOURCES ET DES STOCKS

# LEÇON 1 — FONDAMENTAUX DE LA GESTION DES STOCKS INDUSTRIELS

## 1. Objectifs pédagogiques

À la fin de cette leçon, l'apprenant doit être capable de :

- Expliquer le rôle de la gestion des stocks dans une entreprise industrielle.
- Distinguer les différents types de stocks.
- Identifier les coûts liés à la gestion des stocks.
- Comprendre les notions de stock minimum, maximum et de sécurité.
- Expliquer les conséquences d'une rupture ou d'un surstock.
- Comprendre le fonctionnement général d'un système de gestion des stocks.
- Identifier les informations nécessaires à la conception du Module 9 de GMI.

## 2. Définition de la gestion des stocks

La gestion des stocks est l'ensemble des activités permettant de contrôler les quantités de matières, de pièces et de consommables disponibles dans une entreprise.

Elle consiste notamment à :

1. Identifier les articles.
2. Enregistrer les approvisionnements.
3. Suivre les entrées et les sorties.
4. Connaître les quantités disponibles.
5. Déterminer les besoins de réapprovisionnement.
6. Éviter les ruptures et les surstocks.
7. Assurer la traçabilité des mouvements.

Dans une entreprise industrielle, elle contribue à assurer la disponibilité des pièces nécessaires à la maintenance des équipements.

## 3. Les différents types de stocks industriels

| Type de stock | Définition | Exemples |
|---|---|---|
| Matières premières | Éléments destinés à la fabrication | Acier, aluminium |
| Pièces de rechange | Éléments destinés au remplacement des composants défectueux | Roulements, courroies |
| Consommables | Produits utilisés pendant les opérations | Graisse, huile, solvants |
| Fournitures industrielles | Articles nécessaires au fonctionnement des installations | Vis, écrous, colliers |
| Produits semi-finis | Produits ayant subi une partie du processus de fabrication | Pièces usinées |
| Produits finis | Produits prêts à être livrés | Produits conditionnés |

Dans le système GMI, le périmètre principal concerne les pièces de rechange, les consommables et les fournitures nécessaires aux opérations de maintenance.

## 4. Les mouvements de stock

### 4.1. Entrée de stock

Une entrée augmente la quantité disponible.

Exemple : réception de 20 roulements.

| Code article | Désignation | Quantité entrée |
|---|---|---:|
| ART-0001 | Roulement 6205 | 20 |

### 4.2. Sortie de stock

Une sortie diminue la quantité disponible.

Exemple : utilisation de 3 roulements pour réparer une pompe.

| Code article | Désignation | Quantité sortie | OT associé |
|---|---|---:|---|
| ART-0001 | Roulement 6205 | 3 | OT-2026-0005 |

### 4.3. Ajustement de stock

Un ajustement permet de corriger un écart entre le stock informatique et le stock physique, après vérification et justification.

Exemple :

- Stock informatique : 17 roulements.
- Stock physique : 16 roulements.
- Écart : -1 roulement.

Un ajustement négatif de 1 doit être enregistré avec un motif.

Toute correction doit être traçable.

### 4.4. Transfert de stock

Un transfert correspond au déplacement d'un article d'un magasin ou emplacement vers un autre.

Exemple :

| Emplacement | Quantité avant | Transfert | Quantité après |
|---|---:|---:|---:|
| Magasin central | 10 | -4 | 6 |
| Atelier mécanique | 0 | +4 | 4 |

Le transfert ne modifie pas le stock global de l'entreprise.

## 5. Les principaux risques liés aux stocks

### 5.1. Rupture de stock

Une rupture se produit lorsque la quantité disponible devient insuffisante pour répondre à un besoin.

Conséquences :

- Retard des interventions.
- Immobilisation prolongée des équipements.
- Augmentation des temps d'arrêt.
- Achats urgents parfois plus coûteux.

### 5.2. Surstock

Le surstock correspond à une quantité excessive d'articles conservée dans le magasin.

Conséquences :

- Immobilisation financière.
- Occupation inutile de l'espace.
- Risque de détérioration.
- Risque d'obsolescence.
- Augmentation des coûts de stockage.

L'objectif est de disposer de quantités adaptées aux besoins de maintenance.

## 6. Les niveaux de stock

| Notion | Définition |
|---|---|
| Stock physique | Quantité réellement présente dans le magasin |
| Stock réservé | Quantité affectée à un besoin précis |
| Stock disponible | Quantité utilisable après déduction des réservations |
| Stock minimum | Niveau en dessous duquel une action de réapprovisionnement doit être envisagée |
| Stock maximum | Niveau de référence à ne pas dépasser lors du réapprovisionnement |
| Stock de sécurité | Quantité supplémentaire destinée à couvrir les incertitudes |
| Seuil d'alerte | Niveau déclenchant une alerte de réapprovisionnement |

Formule :

**Stock disponible = Stock physique - Stock réservé**

Exemple :

- Stock physique : 15 pièces.
- Stock réservé : 3 pièces.

Stock disponible = 15 - 3 = 12 pièces.

Le stock disponible est supérieur au stock minimum de 5 pièces.

Le seuil de réapprovisionnement doit également tenir compte de la consommation et du délai de livraison.

## 7. Les coûts liés à la gestion des stocks

| Catégorie | Définition | Exemple |
|---|---|---|
| Coût d'achat | Montant payé pour acquérir les articles | Achat de 10 roulements |
| Coût de commande | Dépenses liées au traitement d'une commande | Administration, transport |
| Coût de possession | Dépenses liées à la conservation du stock | Magasin, assurance |
| Coût de rupture | Conséquences financières de l'indisponibilité d'un article | Arrêt d'une pompe |
| Coût d'obsolescence | Perte liée à des articles devenus inutilisables | Ancien capteur non compatible |

Ces notions seront exploitées dans le Module 10 consacré aux coûts de maintenance.

## 8. Principe de fonctionnement du futur Module 9 dans GMI

Le système devra permettre de suivre chaque article depuis sa création jusqu'à sa consommation.

Schéma fonctionnel :

```text
             RÉFÉRENTIEL DES ARTICLES
                       |
                       v
              APPROVISIONNEMENTS
                       |
                       v
                ENTRÉES DE STOCK
                       |
                       v
               STOCK DISPONIBLE
                       |
             +---------+---------+
             |                   |
             v                   v
       SORTIES DE STOCK     AJUSTEMENTS
             |                   |
             v                   v
        ORDRES DE TRAVAIL    STOCK CORRIGÉ
             |                   |
             +---------+---------+
                       |
                       v
                HISTORIQUE
                DES MOUVEMENTS
                       |
                       v
              TABLEAU DE BORD
```

Le système devra garantir trois principes fondamentaux :

**Traçabilité :** chaque mouvement doit être enregistré avec sa date, son auteur, son motif et les références nécessaires.

**Cohérence :** le stock disponible doit être calculé à partir des mouvements enregistrés, et non modifié arbitrairement.

**Automatisation :** les opérations répétitives, comme la génération des références et la mise à jour des quantités, seront réalisées par des macros VBA.

## 9. Application dans un environnement industriel

Exemple d'un magasin de pièces de rechange :

| Code article | Désignation | Famille | Stock physique | Stock minimum |
|---|---|---|---:|---:|
| ART-0001 | Roulement 6205 | Roulement | 15 | 5 |
| ART-0002 | Roulement 6306 | Roulement | 8 | 4 |
| ART-0003 | Courroie SPA 1250 | Transmission | 12 | 3 |
| ART-0004 | Joint mécanique 25 mm | Étanchéité | 6 | 2 |
| ART-0005 | Graisse industrielle | Lubrifiant | 20 | 5 |
| ART-0006 | Contacteur 25 A | Électricité | 10 | 3 |
| ART-0007 | Fusible 10 A | Électricité | 30 | 10 |
| ART-0008 | Capteur de pression | Instrumentation | 4 | 2 |

Si une pompe nécessite deux roulements 6205, le système devra permettre :

1. D'identifier l'article.
2. De vérifier la quantité disponible.
3. D'enregistrer la sortie de deux roulements.
4. D'associer cette sortie à l'OT concerné.
5. De mettre à jour le stock.
6. De conserver le mouvement dans l'historique.

## 10. Évaluation des acquis

Résultat obtenu : **4/4 — 100 %**

Notions évaluées :

- Objectifs de la gestion des stocks.
- Calcul du stock disponible.
- Gestion des ajustements.
- Conséquences des transferts sur le stock global.

## 11. Conclusion

La gestion des stocks est indispensable à la disponibilité des ressources matérielles nécessaires à la maintenance industrielle.

Le futur Module 9 de GMI devra assurer une gestion rigoureuse des articles, des approvisionnements, des mouvements et des quantités disponibles.

La traçabilité et la cohérence des données constitueront les fondements de son architecture.

---

**Fin de la Leçon 1 — Fondamentaux de la gestion des stocks industriels.**
