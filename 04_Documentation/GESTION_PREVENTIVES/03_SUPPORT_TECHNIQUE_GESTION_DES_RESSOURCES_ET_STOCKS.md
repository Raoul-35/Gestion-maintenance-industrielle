# Support technique de formation -- Gestion des ressources et des stocks préventifs

## 1. Objectif

La gestion des ressources préventives vise à rendre disponibles les
pièces, consommables, outils ou autres ressources nécessaires à
l'exécution des opérations préventives. Le GMI suit les quantités
disponibles, les seuils minimums, les mouvements et la valeur du stock.

## 2. Référentiel des ressources

La feuille `RESSOURCES_PREVENTIVES` comporte les champs suivants :

  Colonne   Champ
  --------- -----------------------
  A         CODE_RESSOURCE
  B         DESIGNATION_RESSOURCE
  C         TYPE_RESSOURCE
  D         CATEGORIE
  E         UNITE
  F         QUANTITE_DISPONIBLE
  G         STOCK_MINIMUM
  H         COUT_UNITAIRE
  I         FOURNISSEUR
  J         EMPLACEMENT
  K         STATUT_RESSOURCE
  L         OBSERVATIONS

Le code utilise le code ressource en colonne A pour retrouver l'article
et actualiser son stock.

## 3. Statuts de stock

`Actualiser_Stock_Preventif` applique les règles suivantes : - quantité
égale à zéro : `RUPTURE` ; - quantité strictement positive et inférieure
ou égale au stock minimum : `STOCK BAS` ; - quantité supérieure au stock
minimum : `DISPONIBLE`.

La procédure vérifie que les quantités et les stocks minimums sont
numériques et non négatifs. Elle s'arrête si elle rencontre une valeur
invalide.

## 4. Historique des mouvements

La feuille `HISTORIQUE_STOCK_PREVENTIF` conserve chaque mouvement. Les
colonnes utilisées par les macros sont :

  Colonne   Information
  --------- -----------------------
  A         ID_MOUVEMENT
  B         DATE_MOUVEMENT
  C         CODE_RESSOURCE
  D         DESIGNATION_RESSOURCE
  E         TYPE_MOUVEMENT
  F         QUANTITE
  G         STOCK_AVANT
  H         STOCK_APRES
  I         COUT_UNITAIRE
  J         COUT_TOTAL
  K         RESPONSABLE
  L         OBSERVATIONS

Les types de mouvement enregistrés sont `ENTREE`, `SORTIE` et
`AJUSTEMENT`.

## 5. Approvisionnement

`Approvisionner_Ressource` : 1. demande le code de ressource ; 2.
recherche la ressource ; 3. vérifie les données de stock et de coût ; 4.
demande la quantité reçue et les informations de responsable ; 5.
calcule le stock après entrée ; 6. calcule le coût total avec le coût
unitaire existant ; 7. crée une ligne d'historique de type `ENTREE` ; 8.
met à jour la quantité disponible et le statut.

Le coût unitaire existant est utilisé ; le code fourni ne met pas à jour
automatiquement le coût unitaire du référentiel à partir de
l'approvisionnement.

## 6. Sortie de stock

`Sortir_Ressource` : - retrouve la ressource ; - demande la quantité à
sortir ; - vérifie que la quantité est positive et ne dépasse pas le
stock disponible ; - calcule le stock restant ; - demande le responsable
; - enregistre un mouvement `SORTIE` ; - actualise la quantité et le
statut.

La sortie est refusée si elle conduit à un stock négatif.

## 7. Ajustement après inventaire

`Ajuster_Stock_Preventif` compare le stock théorique au stock physique
constaté.

Écart = stock physique − stock théorique.

-   Écart positif : le stock réel est supérieur au stock théorique.
-   Écart négatif : le stock réel est inférieur au stock théorique.
-   Écart nul : aucun mouvement n'est enregistré.

La procédure demande une confirmation, un responsable et un motif. Elle
enregistre la quantité signée de l'écart en colonne F de l'historique.
Le coût total est calculé sur la valeur absolue de l'écart multipliée
par le coût unitaire.

## 8. Identifiant des mouvements

`ProchainIDMouvementStock` analyse les identifiants existants commençant
par `MVT-STK-` et génère le numéro suivant au format `MVT-STK-NNNN`.

## 9. Alertes de stock

`Generer_Alerte_Stock_Preventif` actualise d'abord les statuts, puis
parcourt le référentiel et construit un bilan des ressources en
`STOCK BAS` et en `RUPTURE`.

Le code appelle `Actualiser_Stock_Preventif`, qui affiche elle-même un
message de confirmation. L'utilisateur peut donc voir un premier message
d'actualisation avant le bilan des alertes.

## 10. Historique consultable

`Consulter_Historique_Stock_Preventif` demande un code ressource et
affiche les mouvements correspondants, avec : - identifiant et date ; -
type de mouvement ; - quantité ; - stock avant et après ; - coût total
; - responsable et observations ; - synthèse des entrées, sorties et
ajustements.

L'affichage est construit dans une seule boîte de dialogue. Pour un
historique volumineux, la lecture peut devenir difficile ; une
consultation sous forme de tableau filtré serait plus adaptée à long
terme.

## 11. Tableau de bord des stocks

`Actualiser_Tableau_Bord_Stock` alimente `TABLEAU_DE_BORD_STOCK` :

  Cellule   Indicateur
  --------- ----------------------------
  B3        Nombre total de ressources
  B4        Ressources disponibles
  B5        Ressources en stock bas
  B6        Ressources en rupture
  B7        Quantité totale
  B8        Valeur totale du stock
  B10       Nombre total de mouvements
  B11       Nombre d'entrées
  B12       Nombre de sorties
  B13       Nombre d'ajustements
  B14       Valeur totale des entrées
  B15       Valeur totale des sorties

La valeur du stock est calculée à partir de quantité disponible × coût
unitaire. Les valeurs des entrées et sorties sont additionnées à partir
du coût total enregistré dans l'historique.

## 12. Anomalie de placement à corriger ou à confirmer

Dans le code Module 3 transmis, les appels à
`Actualiser_Tableau_Bord_Stock` apparaissent dans les blocs
`GestionErreur` de `Sortir_Ressource`, `Approvisionner_Ressource` et
`Ajuster_Stock_Preventif`, après le traitement de retour arrière. Ils ne
se trouvent pas sur le chemin normal de réussite.

Conséquence : une opération réussie ne déclenche pas automatiquement
l'actualisation du tableau de bord par ces trois procédures.
L'actualisation semble être appelée lorsqu'une erreur survient. Ce
comportement doit être corrigé ou confirmé dans le code avant de
considérer le tableau de bord comme automatiquement actualisé après
chaque mouvement.

## 13. Contrôles opérationnels

-   Ne pas enregistrer de quantité négative.
-   Ne pas sortir une quantité supérieure au stock disponible.
-   Enregistrer le responsable de chaque mouvement.
-   Exiger un motif pour un ajustement d'inventaire.
-   Contrôler les statuts après chaque mouvement.
-   Actualiser le tableau de bord après les mouvements.
-   Conserver l'historique pour assurer la traçabilité.
