# MODULE 9 — GESTION DES RESSOURCES ET DES STOCKS

# LEÇON 2 — CONCEPTION ET STRUCTURATION DU RÉFÉRENTIEL DES ARTICLES

## 1. Objectifs pédagogiques

À la fin de cette leçon, l'apprenant doit être capable de :

- Expliquer le rôle du référentiel des articles.
- Concevoir une codification unique des articles.
- Classer les articles par familles et sous-familles.
- Identifier les caractéristiques techniques nécessaires.
- Définir les unités de gestion.
- Distinguer un article stockable d'un article non stockable.
- Concevoir une structure de données adaptée à Excel et VBA.

## 2. Définition du référentiel des articles

Le référentiel des articles est une base de données centralisée contenant les informations relatives à tous les articles que l'entreprise peut acheter, stocker et utiliser.

Il constitue le point de départ de la gestion des stocks.

Chaque article doit posséder une identification unique.

Exemple : une entreprise possède trois types de roulements :

- Roulement 6205.
- Roulement 6206.
- Roulement 6306.

Même s'ils appartiennent à la même famille, ils doivent être enregistrés comme trois articles différents.

Le référentiel permet notamment de :

- Éviter les doublons.
- Identifier rapidement les pièces.
- Suivre les mouvements.
- Connaître les caractéristiques techniques.
- Faciliter les approvisionnements.
- Relier les pièces aux équipements et aux ordres de travail.

## 3. Codification des articles

La codification consiste à attribuer un identifiant unique à chaque article.

Pour le système GMI, une codification séquentielle est retenue :

- ART-0001
- ART-0002
- ART-0003
- ART-0004

Cette méthode présente plusieurs avantages :

- Simplicité.
- Unicité.
- Facilité de génération automatique par VBA.
- Possibilité d'ajouter de nouvelles familles sans modifier les anciens codes.

Le code article doit rester indépendant du prix, de la quantité en stock et du fournisseur.

Ces informations peuvent changer sans que l'identité de l'article soit modifiée.

## 4. Classification des articles

Les articles sont organisés en familles et sous-familles.

| Code famille | Famille | Sous-familles |
|---|---|---|
| MEC | Mécanique | Roulements, paliers, engrenages, accouplements |
| ELE | Électricité | Contacteurs, relais, fusibles, disjoncteurs |
| AUT | Automatisme | API, modules E/S, alimentations, interfaces |
| INS | Instrumentation | Capteurs, transmetteurs, indicateurs |
| HYD | Hydraulique | Pompes, distributeurs, flexibles |
| PNE | Pneumatique | Vérins, électrovannes, raccords |
| TRA | Transmission | Courroies, chaînes, poulies |
| ETA | Étanchéité | Joints, garnitures mécaniques |
| LUB | Lubrification | Graisses, huiles, lubrifiants |
| CON | Consommables | Électrodes, solvants, chiffons |

Cette classification pourra être adaptée aux besoins réels de l'entreprise.

## 5. Les unités de gestion

Chaque article doit posséder une unité de gestion cohérente.

| Unité | Symbole | Exemple |
|---|---|---|
| Pièce | U | Roulement |
| Kilogramme | kg | Graisse en vrac |
| Litre | L | Huile |
| Mètre | m | Câble électrique |
| Mètre carré | m² | Joint en feuille |
| Paquet | Pqt | Électrodes |
| Bidon | Bidon | Huile conditionnée |
| Boîte | Boîte | Fusibles |

Pour un même article, l'unité de stock doit rester identique dans toutes les opérations.

Si l'achat est effectué dans une unité différente, une règle de conversion devra être définie.

## 6. Caractéristiques techniques des articles

La désignation seule ne suffit pas toujours pour identifier correctement une pièce.

Il faut prévoir des caractéristiques techniques.

### Exemple : roulement

| Caractéristique | Valeur |
|---|---|
| Désignation | Roulement rigide à billes |
| Référence fabricant | 6205 |
| Diamètre intérieur | 25 mm |
| Diamètre extérieur | 52 mm |
| Largeur | 15 mm |
| Type | Roulement à billes |
| Marque | SKF |

### Exemple : contacteur

| Caractéristique | Valeur |
|---|---|
| Désignation | Contacteur triphasé |
| Référence fabricant | LC1D25 |
| Courant nominal | 25 A |
| Tension bobine | 230 V AC |
| Nombre de pôles | 3 |
| Marque | Schneider Electric |

Ces informations facilitent l'identification des pièces compatibles avec les équipements.

## 7. Structure proposée pour la feuille ARTICLES

Nom de la feuille : `ARTICLES`.

| Colonne | Champ | Description |
|---|---|---|
| A | CODE_ARTICLE | Identifiant unique |
| B | DESIGNATION | Nom de l'article |
| C | CODE_FAMILLE | Code de la famille |
| D | FAMILLE | Désignation de la famille |
| E | CODE_SOUS_FAMILLE | Code de la sous-famille |
| F | SOUS_FAMILLE | Désignation de la sous-famille |
| G | REFERENCE_FABRICANT | Référence constructeur |
| H | MARQUE | Fabricant |
| I | MODELE | Modèle |
| J | CARACTERISTIQUES | Informations techniques |
| K | UNITE_GESTION | Unité de stockage |
| L | TYPE_ARTICLE | Pièce, consommable, fourniture |
| M | STOCKABLE | Oui / Non |
| N | STOCK_MINIMUM | Seuil minimum |
| O | STOCK_MAXIMUM | Seuil maximum |
| P | STOCK_SECURITE | Quantité de sécurité |
| Q | DELAI_APPROVISIONNEMENT | Délai en jours |
| R | EMPLACEMENT | Localisation dans le magasin |
| S | FOURNISSEUR_PRINCIPAL | Fournisseur habituel |
| T | STATUT | Actif / Inactif |
| U | OBSERVATIONS | Informations complémentaires |

Le stock physique ne sera pas saisi ou modifié directement dans cette feuille. Il sera calculé à partir des mouvements de stock.

## 8. Exemple de référentiel

Les données suivantes sont illustratives.

| CODE_ARTICLE | DESIGNATION | FAMILLE | SOUS_FAMILLE | REFERENCE_FABRICANT | MARQUE | UNITE | TYPE_ARTICLE | STOCK_MIN |
|---|---|---|---|---|---|---|---|---:|
| ART-0001 | Roulement rigide 6205 | Mécanique | Roulements | 6205 | SKF | U | Pièce | 5 |
| ART-0002 | Roulement rigide 6306 | Mécanique | Roulements | 6306 | SKF | U | Pièce | 4 |
| ART-0003 | Courroie SPA 1250 | Transmission | Courroies | SPA 1250 | Optibelt | U | Pièce | 3 |
| ART-0004 | Joint mécanique 25 mm | Étanchéité | Garnitures | JM-25 | John Crane | U | Pièce | 2 |
| ART-0005 | Graisse industrielle EP2 | Lubrification | Graisses | EP2 | Shell | kg | Consommable | 5 |
| ART-0006 | Contacteur triphasé 25 A | Électricité | Contacteurs | LC1D25 | Schneider | U | Pièce | 3 |
| ART-0007 | Fusible 10 A | Électricité | Fusibles | F10A | Legrand | U | Pièce | 10 |
| ART-0008 | Capteur de pression 0-10 bar | Instrumentation | Capteurs | PT-010 | WIKA | U | Pièce | 2 |
| ART-0009 | Électrovanne 24 V DC | Pneumatique | Électrovannes | EV-24 | Festo | U | Pièce | 2 |
| ART-0010 | Huile hydraulique ISO VG 46 | Hydraulique | Lubrifiants | VG46 | TotalEnergies | L | Consommable | 20 |

## 9. Règles de gestion du référentiel

Les règles suivantes seront appliquées :

1. Un article possède un code unique.
2. Un code article ne peut pas être attribué à deux articles différents.
3. La désignation est obligatoire.
4. La famille et la sous-famille doivent être cohérentes.
5. L'unité de gestion est obligatoire.
6. Les seuils de stock doivent être positifs ou nuls.
7. Le stock maximum doit être supérieur ou égal au stock minimum.
8. Un article déjà utilisé dans les mouvements ne doit pas être supprimé définitivement.
9. Un article qui n'est plus utilisé doit pouvoir être désactivé.
10. Les modifications importantes doivent rester traçables.

## 10. Évaluation des acquis

Résultat obtenu : **5/5 — 100 %**

Notions évaluées :

- Rôle du référentiel des articles.
- Codification unique et stable.
- Unités de gestion.
- Désactivation des articles.
- Calcul du stock à partir des mouvements.

## 11. Conclusion

Le référentiel des articles constitue la base de la gestion des stocks.

Il permet d'identifier, de classer et de caractériser les pièces et consommables utilisés dans les activités de maintenance.

Sa conception doit garantir l'unicité des articles, la cohérence des données et la traçabilité des opérations.

La feuille `ARTICLES` sera construite dans Excel et exploitée par les futures procédures VBA du système GMI.

---

**Fin de la Leçon 2 — Conception et structuration du référentiel des articles.**
