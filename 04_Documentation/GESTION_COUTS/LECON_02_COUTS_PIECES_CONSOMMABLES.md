# MODULE 10 — GESTION DES COÛTS DE MAINTENANCE

## LEÇON 2 — COÛTS DES PIÈCES ET CONSOMMABLES

### 1. Objectifs pédagogiques

À la fin de cette leçon, l'apprenant doit être capable de :

- Distinguer les pièces de rechange des consommables.
- Calculer le coût unitaire d'achat.
- Déterminer le coût des pièces utilisées lors d'une intervention.
- Comprendre les méthodes de valorisation des stocks FIFO et CUMP.
- Relier les sorties de stock aux ordres de travail.
- Comprendre le lien entre gestion des stocks et analyse des coûts de maintenance.

### 2. Pièces de rechange et consommables

**Pièces de rechange :**

Éléments destinés à remplacer une pièce défectueuse ou usée d'un équipement.

Exemples :
- Roulements.
- Courroies.
- Joints mécaniques.
- Contacteurs.
- Fusibles.
- Capteurs.

**Consommables :**

Produits utilisés pendant les opérations de maintenance et généralement consommés au cours de l'intervention.

Exemples :
- Graisse.
- Huile.
- Chiffons.
- Électrodes.
- Solvants.
- Produits de nettoyage.

### 3. Calcul du coût unitaire

Le coût unitaire d'achat est déterminé par :

Coût unitaire = Montant total d'achat / Quantité achetée

**Exemple :**

Une entreprise achète 20 roulements pour 400 000 FCFA.

Coût unitaire = 400 000 / 20

Coût unitaire = 20 000 FCFA.

### 4. Calcul du coût des pièces utilisées

Le coût des pièces consommées pendant une intervention est calculé ainsi :

Coût des pièces = Quantité utilisée × Coût unitaire valorisé

**Exemple :**

Une intervention utilise 3 roulements valorisés à 18 000 FCFA chacun.

Coût des pièces = 3 × 18 000

Coût des pièces = 54 000 FCFA.

### 5. Méthodes de valorisation des stocks

#### 5.1. FIFO (First In, First Out)

En français : Premier entré, premier sorti (PEPS).

Les premières pièces entrées en stock sont considérées comme les premières sorties.

Exemple :

| Entrée | Quantité | Prix unitaire | Valeur |
|---|---:|---:|---:|
| Achat 1 | 10 | 20 000 | 200 000 |
| Achat 2 | 10 | 24 000 | 240 000 |

Pour une sortie de 12 pièces :

- 10 pièces à 20 000 FCFA.
- 2 pièces à 24 000 FCFA.

Coût de sortie = 248 000 FCFA.

#### 5.2. CUMP (Coût Unitaire Moyen Pondéré)

Le coût moyen est calculé à partir de la valeur totale du stock et de la quantité disponible.

CUMP = Valeur totale du stock / Quantité totale en stock

Exemple :

| Entrée | Quantité | Prix unitaire | Valeur |
|---|---:|---:|---:|
| Achat 1 | 10 | 20 000 | 200 000 |
| Achat 2 | 10 | 24 000 | 240 000 |
| Total | 20 |  | 440 000 |

CUMP = 440 000 / 20

CUMP = 22 000 FCFA.

Pour une sortie de 12 pièces :

Coût de sortie = 12 × 22 000

Coût de sortie = 264 000 FCFA.

### 6. Lien entre les sorties de stock et les OT

Chaque sortie de pièce ou de consommable destinée à une intervention doit être associée à un ordre de travail lorsque cela est applicable.

Cette association permet de :

- Calculer le coût matériel de chaque OT.
- Connaître les pièces utilisées sur chaque équipement.
- Analyser les dépenses par équipement.
- Comparer les coûts des interventions.
- Identifier les équipements nécessitant des dépenses importantes.

### 7. Intégration dans le système GMI

Le système GMI doit assurer une séparation claire des responsabilités :

- **Module 9 — Gestion des ressources et des stocks :** enregistre les entrées et sorties de stock et assure leur valorisation.
- **Module 10 — Gestion des coûts :** exploite les mouvements et leurs valeurs pour calculer les coûts des interventions.

Il ne faut pas créer une deuxième sortie de stock dans le Module 10. Le coût doit être récupéré à partir du mouvement déjà enregistré dans le Module 9.

Avant l'implémentation, la méthode de valorisation effectivement utilisée dans le Module 9 devra être vérifiée afin de garantir la cohérence des calculs.

### 8. Formules essentielles

Coût unitaire = Montant total d'achat / Quantité achetée

Coût des pièces utilisées = Quantité utilisée × Coût unitaire valorisé

CUMP = Valeur totale du stock / Quantité totale en stock

Coût matériel d'un OT = Somme des coûts des pièces et consommables imputés à cet OT

### 9. Évaluation des acquis

Les notions suivantes ont été évaluées :

- Calcul du coût unitaire.
- Calcul du coût des pièces utilisées.
- Compréhension de la méthode FIFO.
- Association des sorties de stock aux ordres de travail.

Résultat final : 4/4 après vérification des notions initialement mal maîtrisées.

### 10. Conclusion

La maîtrise des coûts des pièces et consommables est indispensable pour déterminer le coût réel des interventions de maintenance.

Le système GMI doit exploiter les mouvements de stock existants afin d'éviter les doubles enregistrements et de garantir la fiabilité des coûts calculés.
