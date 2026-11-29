# MODULE 9 — GESTION DES RESSOURCES ET DES STOCKS

# LEÇON 6 — SURVEILLANCE ET RÉAPPROVISIONNEMENT DES STOCKS

## 1. Objectifs pédagogiques

À la fin de cette leçon, l'apprenant doit être capable de :

- expliquer le rôle de la surveillance des stocks ;
- distinguer stock minimum, stock maximum et stock de sécurité ;
- calculer un seuil de réapprovisionnement ;
- comprendre le délai d'approvisionnement ;
- déterminer une quantité de réapprovisionnement ;
- définir les alertes automatiques à intégrer dans le GMI.

## 2. Pourquoi surveiller les stocks ?

La surveillance des stocks consiste à suivre régulièrement les quantités disponibles afin d'éviter deux situations :

### 2.1 La rupture de stock

Elle se produit lorsqu'un article nécessaire n'est plus disponible.

Conséquences possibles :

- retard d'une intervention ;
- immobilisation prolongée d'un équipement ;
- arrêt de production ;
- achat urgent plus coûteux.

### 2.2 Le surstockage

Il se produit lorsque les quantités détenues sont excessives par rapport aux besoins.

Conséquences possibles :

- immobilisation financière ;
- occupation inutile de l'espace ;
- risque de détérioration ;
- vieillissement des articles ;
- accumulation de pièces inutilisées.

L'objectif est de trouver un équilibre entre disponibilité et coût de stockage.

## 3. Les notions fondamentales

### 3.1 Stock minimum

Le stock minimum représente le niveau de stock en dessous duquel l'entreprise souhaite éviter de descendre dans ses conditions normales de fonctionnement.

Il sert de référence pour surveiller les risques de rupture.

### 3.2 Stock de sécurité

Le stock de sécurité est une quantité supplémentaire destinée à couvrir les incertitudes :

- consommation supérieure aux prévisions ;
- retard fournisseur ;
- variation des besoins ;
- difficultés d'approvisionnement.

Exemple :

Un service de maintenance consomme normalement 4 roulements par mois.

L'entreprise décide de conserver 3 roulements supplémentaires comme sécurité.

Le stock de sécurité est donc de 3 roulements.

### 3.3 Stock maximum

Le stock maximum représente la quantité maximale que l'entreprise souhaite normalement détenir.

Il permet de limiter le surstockage.

Exemple :

- Stock minimum : 5 roulements.
- Stock de sécurité : 3 roulements.
- Stock maximum : 25 roulements.

Le stock maximum est ici une limite de gestion, pas nécessairement une interdiction absolue de dépassement.

## 4. Le délai d'approvisionnement

Le délai d'approvisionnement correspond au temps écoulé entre le déclenchement d'une commande et la disponibilité effective des articles.

Exemple :

- Demande d'achat : 1er novembre.
- Commande transmise : 3 novembre.
- Livraison : 12 novembre.
- Contrôle et validation : 13 novembre.

Le délai effectif entre la commande et la disponibilité est de 10 jours.

Ce délai doit être pris en compte dans la surveillance des stocks.

Un article qui possède encore 5 unités disponibles peut déjà nécessiter un réapprovisionnement si sa consommation est rapide et son délai fournisseur long.

## 5. Le seuil de réapprovisionnement

Le seuil de réapprovisionnement est le niveau de stock qui déclenche une action de réapprovisionnement.

Formule simplifiée :

Seuil de réapprovisionnement = Consommation moyenne pendant le délai d'approvisionnement + Stock de sécurité.

Exemple :

- Consommation moyenne : 2 roulements par jour.
- Délai d'approvisionnement : 5 jours.
- Stock de sécurité : 4 roulements.

Consommation pendant le délai :

2 × 5 = 10 roulements.

Seuil de réapprovisionnement :

10 + 4 = 14 roulements.

Lorsque le stock atteint 14 roulements ou moins, le GMI doit déclencher une alerte de réapprovisionnement.

Cette formule suppose que la consommation est relativement régulière. Les articles à consommation irrégulière nécessitent une analyse complémentaire.

## 6. Exemple complet de surveillance

Prenons un article :

| Paramètre | Valeur |
|---|---:|
| Code article | ART-0001 |
| Désignation | Roulement 6205 |
| Consommation moyenne journalière | 2 |
| Délai d'approvisionnement | 5 jours |
| Stock de sécurité | 4 |
| Seuil de réapprovisionnement | 14 |
| Stock maximum | 30 |
| Stock actuel | 12 |

Calcul :

Seuil = (2 × 5) + 4

Seuil = 14 roulements.

Le stock actuel est de 12 roulements.

Puisque 12 < 14, le système doit déclencher une alerte.

## 7. Quantité de réapprovisionnement

La quantité à commander dépend de la politique de gestion de l'entreprise.

Une formule simple consiste à commander suffisamment pour atteindre le stock maximum.

Quantité à commander = Stock maximum − Stock disponible.

Exemple :

- Stock maximum : 30.
- Stock disponible : 12.

Quantité à commander :

30 − 12 = 18 roulements.

Cependant, cette formule doit être adaptée si des commandes sont déjà en cours de livraison.

Une approche plus complète est :

Position de stock = Stock disponible + Commandes en cours − Quantités réservées.

Puis :

Quantité à commander = Stock maximum − Position de stock.

Si le résultat est négatif ou nul, aucune commande supplémentaire n'est nécessaire au titre de cette règle.

## 8. La quantité économique de commande (QEC)

La quantité économique de commande, également appelée EOQ (Economic Order Quantity), cherche à déterminer une quantité de commande qui équilibre :

- le coût de passation des commandes ;
- le coût de possession du stock.

Formule classique :

QEC = √(2 × D × S / H)

Avec :

- D : demande annuelle en unités ;
- S : coût de passation d'une commande ;
- H : coût annuel de possession d'une unité.

Exemple :

- Demande annuelle : 1 200 roulements.
- Coût de passation d'une commande : 5 000 FCFA.
- Coût annuel de possession d'un roulement : 2 000 FCFA.

Calcul :

QEC = √((2 × 1 200 × 5 000) / 2 000)

QEC = √6 000

QEC ≈ 77,46, soit environ 77 ou 78 roulements.

Cette formule repose sur des hypothèses simplificatrices : demande relativement stable, coûts connus et absence de contraintes particulières de conditionnement ou de quantité minimale.

Elle constitue une aide à la décision et non une obligation de commande.

## 9. Les alertes à intégrer dans le GMI

| Situation | Condition | Alerte |
|---|---|---|
| Stock normal | Stock > seuil | Aucune alerte |
| Réapprovisionnement nécessaire | Stock ≤ seuil | À réapprovisionner |
| Stock critique | Stock ≤ stock de sécurité | Stock critique |
| Rupture | Stock = 0 | Rupture de stock |
| Surstock | Stock > stock maximum | Surstock |
| Commande en retard | Date prévue dépassée et commande non réceptionnée | Retard fournisseur |

Il faudra distinguer les alertes de quantité des alertes de commande en cours.

## 10. Application au système GMI

Le référentiel ARTICLES contient déjà plusieurs champs utiles :

- STOCK_MINIMUM ;
- STOCK_MAXIMUM ;
- STOCK_SECURITE ;
- DELAI_APPROVISIONNEMENT.

Nous devrons compléter la conception avec les données nécessaires au calcul de la consommation moyenne.

Le système devra notamment :

1. Calculer le stock disponible à partir des mouvements validés.
2. Identifier les articles dont le stock atteint le seuil de réapprovisionnement.
3. Tenir compte des commandes en cours.
4. Calculer la quantité à commander.
5. Afficher les alertes dans le tableau de bord.
6. Permettre la préparation automatisée des demandes d'achat, selon les règles de validation définies.

Une alerte de réapprovisionnement ne doit pas générer automatiquement un bon de commande sans validation humaine.

## 11. Principes de calcul à retenir pour le GMI

Trois informations doivent être distinguées :

**Stock disponible :** quantité physiquement disponible et utilisable.

**Commandes en cours :** quantités commandées mais pas encore réceptionnées.

**Quantités réservées :** quantités affectées à des besoins précis.

Position de stock = Stock disponible + Commandes en cours − Quantités réservées.

Cette distinction évite de proposer un réapprovisionnement inutile.

## 12. Conclusion

La surveillance et le réapprovisionnement permettent d'anticiper les besoins, de limiter les ruptures et d'éviter le surstockage.

Le système GMI devra calculer automatiquement les seuils, surveiller les quantités disponibles et afficher les alertes nécessaires.

Les demandes d'achat préparées par le système resteront soumises au circuit de validation de l'entreprise.

## 13. Évaluation de la leçon

Résultat obtenu : 6/6 — 100 %.

Leçon validée.
