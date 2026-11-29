# MODULE 9 — GESTION DES RESSOURCES ET DES STOCKS

# LEÇON 3 — GESTION DES FOURNISSEURS ET DES APPROVISIONNEMENTS

## 1. Objectifs pédagogiques

À la fin de cette leçon, l'apprenant doit être capable de :

- expliquer le rôle des fournisseurs dans la gestion des stocks ;
- concevoir un référentiel fournisseurs ;
- décrire le processus d'approvisionnement ;
- distinguer une demande d'achat d'un bon de commande ;
- comprendre le suivi des commandes ;
- expliquer les contrôles effectués lors d'une réception ;
- distinguer réception et entrée en stock.

## 2. Définition de l'approvisionnement

L'approvisionnement désigne l'ensemble des opérations permettant à une entreprise d'obtenir les biens et services nécessaires à son fonctionnement.

Dans un service de maintenance industrielle, il permet notamment d'obtenir :

- des pièces de rechange ;
- des roulements ;
- des courroies ;
- des contacteurs ;
- des capteurs ;
- des transmetteurs ;
- des fusibles ;
- des lubrifiants ;
- des consommables techniques.

L'objectif est de disposer des articles nécessaires au bon moment, en quantité suffisante et dans des conditions économiques acceptables.

## 3. Référentiel fournisseurs

Le référentiel fournisseurs est une base de données contenant les informations relatives aux fournisseurs de l'entreprise.

Il permet de centraliser les coordonnées, les spécialités et les conditions commerciales des fournisseurs.

### 3.1 Structure proposée

| Champ | Description |
|---|---|
| CODE_FOURNISSEUR | Identifiant unique |
| RAISON_SOCIALE | Nom de l'entreprise |
| TYPE_FOURNISSEUR | Fabricant, distributeur, prestataire |
| CONTACT | Nom du contact |
| TELEPHONE | Numéro de téléphone |
| EMAIL | Adresse électronique |
| ADRESSE | Adresse physique |
| VILLE | Ville |
| PAYS | Pays |
| SPECIALITE | Domaine d'activité |
| DELAI_MOYEN | Délai moyen d'approvisionnement |
| CONDITIONS_PAIEMENT | Conditions de paiement |
| STATUT | Actif ou Inactif |
| OBSERVATIONS | Informations complémentaires |

### 3.2 Codification

Chaque fournisseur possède un identifiant unique.

Exemples :

- FOUR-0001
- FOUR-0002
- FOUR-0003

La désactivation d'un fournisseur ne doit pas entraîner la suppression de son historique.

Un fournisseur inactif ne doit plus être proposé pour les nouvelles commandes, mais ses anciennes commandes doivent rester consultables.

### 3.3 Exemple de référentiel fournisseurs

Les données suivantes sont fictives et servent uniquement d'illustration.

| CODE_FOURNISSEUR | RAISON_SOCIALE | TYPE_FOURNISSEUR | SPECIALITE | VILLE | DELAI_MOYEN | STATUT |
|---|---|---|---|---|---:|---|
| FOUR-0001 | Electro Services SARL | Distributeur | Électricité industrielle | Douala | 5 jours | Actif |
| FOUR-0002 | Méca Industrie SARL | Distributeur | Mécanique industrielle | Douala | 7 jours | Actif |
| FOUR-0003 | Instrum Pro SARL | Distributeur | Instrumentation | Yaoundé | 10 jours | Actif |
| FOUR-0004 | PneumaTech SARL | Distributeur | Pneumatique | Douala | 6 jours | Actif |
| FOUR-0005 | Lubri Industrie SARL | Distributeur | Lubrifiants industriels | Douala | 4 jours | Actif |

## 4. Processus d'approvisionnement

Le processus d'approvisionnement suit généralement les étapes suivantes :

```text
IDENTIFICATION DU BESOIN
          |
          v
     DEMANDE D'ACHAT
          |
          v
   VALIDATION DU BESOIN
          |
          v
  CONSULTATION FOURNISSEURS
          |
          v
       COMPARAISON
       DES OFFRES
          |
          v
   SÉLECTION FOURNISSEUR
          |
          v
    BON DE COMMANDE
          |
          v
   SUIVI DE LA COMMANDE
          |
          v
 RÉCEPTION DES ARTICLES
          |
          v
 CONTRÔLE DE CONFORMITÉ
          |
          v
    ENTRÉE EN STOCK
```

Toutes les étapes ne nécessitent pas obligatoirement le même niveau de formalisation selon les procédures de l'entreprise.

## 5. Demande d'achat et bon de commande

Ces deux documents ont des fonctions différentes.

### 5.1 Demande d'achat (DA)

La demande d'achat est un document interne qui exprime un besoin d'acquisition.

Elle permet de demander l'autorisation d'acheter un article ou un service.

Exemple :

Le service maintenance constate qu'il doit remplacer 20 roulements de type 6205.

Il transmet une demande d'achat de 20 roulements.

Cette demande ne constitue pas encore un engagement envers un fournisseur.

### 5.2 Bon de commande (BC)

Le bon de commande est le document formalisant la commande adressée au fournisseur.

Il précise notamment :

- le fournisseur ;
- les articles commandés ;
- les quantités ;
- les prix unitaires ;
- les montants ;
- les délais de livraison ;
- les conditions commerciales.

Exemple :

| Désignation | Quantité | Prix unitaire | Montant |
|---|---:|---:|---:|
| Roulement 6205 | 20 | 20 000 FCFA | 400 000 FCFA |
| Roulement 6306 | 10 | 25 000 FCFA | 250 000 FCFA |
| **TOTAL** | | | **650 000 FCFA** |

La demande d'achat exprime le besoin interne, tandis que le bon de commande formalise l'achat auprès du fournisseur.

## 6. Suivi des commandes fournisseurs

Une commande doit posséder un statut permettant de connaître son état d'avancement.

Statuts proposés :

| Statut | Signification |
|---|---|
| Brouillon | Commande en préparation |
| En attente de validation | Commande soumise à approbation |
| Validée | Commande autorisée |
| Transmise | Commande envoyée au fournisseur |
| Partiellement réceptionnée | Une partie des articles a été reçue |
| Réceptionnée | Tous les articles ont été réceptionnés |
| Annulée | Commande annulée |

Le suivi permet de détecter les retards, les commandes non livrées et les livraisons partielles.

## 7. Réception des articles

La réception est l'opération qui consiste à constater et contrôler les articles livrés par le fournisseur.

Elle ne doit pas être confondue avec la simple livraison physique.

### 7.1 Contrôle documentaire

Il consiste à vérifier les documents associés à la livraison :

- bon de commande ;
- bon de livraison ;
- documents techniques éventuels ;
- certificats ou documents de conformité si nécessaires.

### 7.2 Contrôle quantitatif

Il consiste à vérifier que la quantité livrée correspond à la quantité commandée ou à la quantité attendue pour cette livraison.

### 7.3 Contrôle qualitatif

Il consiste à vérifier :

- la référence ;
- la marque ;
- le modèle ;
- les dimensions ;
- les caractéristiques techniques ;
- l'état physique ;
- la conformité aux exigences de la commande.

Un article non conforme doit être identifié et mis en attente d'une décision. Il ne doit pas être considéré automatiquement comme disponible en stock.

## 8. Réception partielle et réception totale

Une commande peut être livrée en plusieurs fois.

Exemple : commande de 20 roulements.

| Livraison | Quantité reçue | Quantité cumulée | Reste à recevoir |
|---|---:|---:|---:|
| Livraison 1 | 12 | 12 | 8 |
| Livraison 2 | 5 | 17 | 3 |
| Livraison 3 | 3 | 20 | 0 |

Après la première livraison, la commande est partiellement réceptionnée.

Après la troisième livraison, la quantité totale commandée est réceptionnée.

Le système GMI doit conserver l'historique de chaque réception.

## 9. Organisation des données dans le système GMI

Pour assurer une gestion structurée, plusieurs feuilles Excel sont envisagées.

| Feuille | Fonction |
|---|---|
| FOURNISSEURS | Référentiel des fournisseurs |
| DEMANDES_ACHAT | Enregistrement des demandes internes |
| COMMANDES_ACHAT | Informations générales des commandes |
| LIGNES_COMMANDES | Articles et quantités commandés |
| RECEPTIONS | Informations générales des réceptions |
| LIGNES_RECEPTION | Articles et quantités réceptionnés |

### 9.1 Pourquoi séparer commandes et lignes de commandes ?

Une commande peut contenir plusieurs articles.

La feuille COMMANDES_ACHAT conserve les informations générales :

- numéro de commande ;
- fournisseur ;
- date ;
- statut ;
- délai prévu.

La feuille LIGNES_COMMANDES conserve les articles commandés :

- code article ;
- quantité ;
- prix unitaire ;
- montant.

Cette organisation permet d'associer plusieurs lignes à une même commande.

Le même principe s'applique aux réceptions et à leurs lignes.

## 10. Règles de gestion

Le système GMI devra respecter les règles suivantes :

1. Chaque fournisseur possède un code unique.
2. Un fournisseur inactif ne peut pas être sélectionné pour une nouvelle commande.
3. Une commande doit être associée à un fournisseur.
4. Une commande validée doit comporter au moins une ligne.
5. Chaque ligne de commande doit correspondre à un article existant dans le référentiel.
6. Les quantités commandées doivent être strictement positives.
7. Une réception doit être associée à une commande existante.
8. Le système doit gérer les réceptions partielles.
9. Les quantités réceptionnées doivent être contrôlées par rapport aux quantités commandées et déjà réceptionnées.
10. Les articles non conformes ne doivent pas être rendus disponibles automatiquement.
11. Une réception validée doit pouvoir générer les mouvements d'entrée en stock correspondants.
12. L'historique des commandes et des réceptions doit être conservé.

## 11. Distinction entre réception et entrée en stock

Ces deux opérations sont liées, mais elles ne sont pas identiques.

**Réception :**

Elle constate la livraison et permet de contrôler la conformité des articles.

**Entrée en stock :**

Elle actualise les quantités disponibles dans le stock après validation.

Le système GMI devra donc conserver une traçabilité entre :

- la commande ;
- la réception ;
- les lignes réceptionnées ;
- les mouvements d'entrée en stock.

Cette séparation évite qu'un article livré mais non contrôlé soit considéré comme immédiatement disponible.

## 12. Conclusion

La gestion des fournisseurs et des approvisionnements constitue une fonction essentielle du système GMI.

Elle permet de structurer les relations avec les fournisseurs, de suivre les commandes, de contrôler les livraisons et de garantir la traçabilité des acquisitions.

Les données produites par ce processus alimenteront ensuite la gestion physique des stocks et, dans le Module 10, l'analyse des coûts de maintenance.

## 13. Évaluation de la leçon

Résultat obtenu : 6/6 — 100 %.

Leçon validée.
