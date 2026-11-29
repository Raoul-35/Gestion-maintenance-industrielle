# MODULE 9 — GESTION DES RESSOURCES ET DES STOCKS

# LEÇON 5 — VALORISATION DES STOCKS

## 1. Objectifs pédagogiques

À la fin de cette leçon, l'apprenant doit être capable de :

- expliquer la notion de valorisation des stocks ;
- distinguer quantité physique et valeur financière du stock ;
- comprendre les méthodes FIFO et CUMP ;
- calculer la valeur d'un stock après plusieurs approvisionnements et sorties ;
- comparer les méthodes de valorisation ;
- identifier la méthode adaptée au futur GMI.

## 2. Définition de la valorisation des stocks

La valorisation des stocks consiste à déterminer la valeur financière des articles détenus par l'entreprise.

Il faut distinguer deux notions :

- Stock physique : quantité réellement disponible.
- Stock valorisé : valeur financière correspondant à cette quantité.

Exemple :

Le magasin possède 100 roulements à 15 000 FCFA l'unité.

Valeur du stock :

100 × 15 000 = 1 500 000 FCFA.

La quantité et la valeur sont deux informations différentes, mais complémentaires.

## 3. Pourquoi valoriser les stocks ?

La valorisation permet notamment de :

- connaître la valeur financière du magasin ;
- mesurer les consommations de pièces ;
- calculer les coûts des interventions ;
- suivre l'évolution des dépenses de maintenance ;
- comparer les coûts des pièces achetées ;
- préparer les analyses financières.

Dans notre GMI, les mouvements physiques seront gérés au Module 9, tandis que leur exploitation financière sera approfondie au Module 10.

## 4. Première méthode : FIFO

FIFO signifie First In, First Out, soit « premier entré, premier sorti ».

Cette méthode considère que les premiers articles entrés en stock sont les premiers sortis.

Chaque entrée conserve son propre coût d'acquisition.

### 4.1 Exemple

Le magasin reçoit successivement :

| Réception | Quantité | Prix unitaire | Valeur |
|---|---:|---:|---:|
| Réception 1 | 10 | 10 000 FCFA | 100 000 FCFA |
| Réception 2 | 10 | 12 000 FCFA | 120 000 FCFA |
| Total | 20 | | 220 000 FCFA |

Le magasin possède 20 roulements pour une valeur totale de 220 000 FCFA.

Le technicien demande 12 roulements.

Avec FIFO :

- les 10 premiers roulements proviennent de la réception 1 ;
- les 2 suivants proviennent de la réception 2.

Calcul de la sortie :

10 × 10 000 = 100 000 FCFA

2 × 12 000 = 24 000 FCFA

Coût total de la sortie :

124 000 FCFA.

Il reste :

| Origine | Quantité restante | Prix unitaire | Valeur |
|---|---:|---:|---:|
| Réception 1 | 0 | 10 000 FCFA | 0 FCFA |
| Réception 2 | 8 | 12 000 FCFA | 96 000 FCFA |
| Total | 8 | | 96 000 FCFA |

## 5. Deuxième méthode : CUMP

CUMP signifie Coût Unitaire Moyen Pondéré.

Cette méthode consiste à calculer un coût moyen en tenant compte des quantités et des valeurs des articles disponibles.

Formule :

CUMP = Valeur totale du stock disponible / Quantité totale disponible.

Reprenons le même exemple :

| Réception | Quantité | Prix unitaire | Valeur |
|---|---:|---:|---:|
| Réception 1 | 10 | 10 000 FCFA | 100 000 FCFA |
| Réception 2 | 10 | 12 000 FCFA | 120 000 FCFA |
| Total | 20 | | 220 000 FCFA |

Calcul :

CUMP = 220 000 / 20

CUMP = 11 000 FCFA par roulement.

Le technicien demande 12 roulements.

Coût de la sortie :

12 × 11 000 = 132 000 FCFA.

Stock restant :

- Quantité : 8 roulements.
- Valeur : 8 × 11 000 = 88 000 FCFA.

## 6. Comparaison FIFO et CUMP

Pour la même opération :

| Indicateur | FIFO | CUMP |
|---|---:|---:|
| Quantité initiale | 20 | 20 |
| Valeur initiale | 220 000 FCFA | 220 000 FCFA |
| Quantité sortie | 12 | 12 |
| Coût de la sortie | 124 000 FCFA | 132 000 FCFA |
| Quantité restante | 8 | 8 |
| Valeur restante | 96 000 FCFA | 88 000 FCFA |

Les deux méthodes donnent la même quantité restante, mais une valeur financière différente.

## 7. CUMP après chaque entrée ou CUMP périodique

Il existe deux façons courantes d'appliquer le CUMP.

### 7.1 CUMP après chaque entrée

Le coût moyen est recalculé à chaque nouvelle réception.

Exemple :

Stock initial :

- 10 roulements à 10 000 FCFA.
- Valeur : 100 000 FCFA.

Nouvelle réception :

- 10 roulements à 12 000 FCFA.
- Valeur : 120 000 FCFA.

Nouveau CUMP :

(100 000 + 120 000) / (10 + 10) = 11 000 FCFA.

Après une sortie, le coût moyen unitaire reste normalement inchangé jusqu'à la prochaine entrée valorisée.

### 7.2 CUMP périodique

Le coût moyen est calculé sur une période déterminée, par exemple à la fin du mois, en tenant compte des quantités et valeurs disponibles sur cette période.

Cette méthode nécessite de déterminer le coût des sorties selon les règles de la période retenue.

Pour notre système Excel/VBA, le CUMP après chaque entrée mérite une attention particulière, car il permet une valorisation actualisée au fil des réceptions.

## 8. Comparaison des avantages et limites

| Critère | FIFO | CUMP |
|---|---|---|
| Principe | Les premières entrées sortent en premier | Coût moyen pondéré |
| Suivi des lots | Nécessaire | Pas nécessaire pour le calcul moyen |
| Complexité informatique | Plus élevée | Plus simple |
| Variation des prix | Conserve les coûts des anciennes entrées | Lisse les variations |
| Calcul du coût des sorties | Selon les couches d'entrée | Selon le coût moyen |
| Traçabilité des réceptions | Très importante | Très importante |

Le FIFO est intéressant lorsque l'entreprise doit suivre précisément les lots ou appliquer une logique de rotation des articles.

Le CUMP est intéressant lorsque l'on souhaite simplifier la valorisation des articles identiques acquis à des prix différents.

## 9. Application au système GMI

La valorisation devra être reliée aux mouvements de stock.

Une réception validée devra fournir au minimum :

- le code article ;
- la quantité réceptionnée et acceptée ;
- le prix unitaire d'acquisition ;
- les éventuels frais à intégrer au coût d'acquisition, selon les règles comptables retenues ;
- la date de réception ;
- la référence de la commande.

Lors d'une sortie, le système devra déterminer automatiquement le coût des articles sortis selon la méthode retenue.

Le prix d'achat ne doit pas être confondu avec le coût de sortie valorisé. Avec le CUMP, le coût de sortie peut être différent du prix de la dernière réception.

## 10. Points de conception à prévoir

Avant de programmer la valorisation dans Excel/VBA, notre GMI devra prévoir :

1. La conservation du prix unitaire de chaque réception.
2. L'enregistrement des quantités acceptées.
3. Le calcul automatique du coût moyen.
4. La valorisation automatique des sorties.
5. La conservation de la valeur du stock après chaque mouvement.
6. La gestion des retours et des corrections.
7. La traçabilité des mouvements et des coûts associés.

La méthode de valorisation devra être appliquée de façon cohérente et constante, conformément aux règles comptables applicables à l'entreprise.

## 11. Orientation proposée pour notre GMI

Le CUMP après chaque entrée est retenu provisoirement comme méthode candidate.

Ses avantages pour notre projet sont :

- une programmation VBA relativement simple ;
- un coût unitaire actualisé après chaque réception ;
- une valorisation homogène des sorties ;
- une intégration plus facile avec le futur Module 10.

Ce choix sera confirmé lors de la conception pratique, en tenant compte des contraintes de traçabilité et des règles comptables applicables.

## 12. Conclusion

La valorisation des stocks permet de connaître la valeur financière des articles détenus par l'entreprise.

Les méthodes FIFO et CUMP répondent à des logiques différentes. Leur choix doit tenir compte des besoins de gestion, de la traçabilité et des règles comptables applicables.

La méthode candidate pour notre GMI est le CUMP après chaque entrée.

## 13. Évaluation de la leçon

Résultat obtenu : 6/6 — 100 %.

Leçon validée.
