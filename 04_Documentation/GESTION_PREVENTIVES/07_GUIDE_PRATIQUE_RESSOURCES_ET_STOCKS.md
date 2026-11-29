# Guide pratique -- Gestion des ressources et des stocks préventifs

## 1. Consulter le référentiel

Ouvrir `RESSOURCES_PREVENTIVES`. Chaque ressource doit posséder un code
unique et une désignation. Vérifier l'unité, la quantité disponible, le
stock minimum, le coût unitaire, le fournisseur et l'emplacement.

Les colonnes principales sont : - A : code ; - B : désignation ; - E :
unité ; - F : quantité disponible ; - G : stock minimum ; - H : coût
unitaire ; - K : statut.

## 2. Actualiser les statuts

Lancer `Actualiser_Stock_Preventif`.

Règles : - quantité = 0 : RUPTURE ; - quantité \> 0 et quantité \<=
stock minimum : STOCK BAS ; - quantité \> stock minimum : DISPONIBLE.

Corriger toute quantité ou tout stock minimum non numérique ou négatif
avant de relancer.

## 3. Enregistrer un approvisionnement

1.  Lancer `Approvisionner_Ressource`.
2.  Saisir le code ressource.
3.  Saisir la quantité reçue.
4.  Saisir le responsable et les informations demandées.
5.  Vérifier le stock avant et après.
6.  Vérifier le mouvement `ENTREE` dans `HISTORIQUE_STOCK_PREVENTIF`.
7.  Vérifier la quantité et le statut dans `RESSOURCES_PREVENTIVES`.

Le coût total de l'entrée est calculé à partir de la quantité reçue et
du coût unitaire déjà présent dans le référentiel. La macro ne met pas
automatiquement à jour le coût unitaire.

## 4. Enregistrer une sortie

1.  Lancer `Sortir_Ressource`.
2.  Saisir le code ressource.
3.  Saisir la quantité à sortir.
4.  Renseigner le responsable.
5.  Ajouter des observations si nécessaire.
6.  Vérifier le stock restant.
7.  Vérifier le mouvement `SORTIE` dans l'historique.

La quantité doit être positive et ne peut pas dépasser le stock
disponible.

## 5. Effectuer un ajustement d'inventaire

1.  Réaliser l'inventaire physique.
2.  Lancer `Ajuster_Stock_Preventif`.
3.  Saisir le code ressource.
4.  Vérifier le stock théorique présenté.
5.  Saisir le stock physique constaté.
6.  Lire l'écart calculé.
7.  Confirmer l'ajustement.
8.  Saisir le responsable et le motif.
9.  Vérifier le nouveau stock et la ligne `AJUSTEMENT` dans
    l'historique.

Écart = stock physique − stock théorique. Un écart nul ne génère pas de
mouvement.

## 6. Générer les alertes

Lancer `Generer_Alerte_Stock_Preventif`.

La macro actualise d'abord les statuts, puis affiche les ressources en
stock bas et en rupture. Un message d'actualisation peut apparaître
avant le bilan des alertes.

## 7. Consulter l'historique d'une ressource

1.  Lancer `Consulter_Historique_Stock_Preventif`.
2.  Saisir le code ressource.
3.  Lire la liste des mouvements et le bilan des entrées, sorties et
    ajustements.

Pour un grand nombre de mouvements, consulter directement la feuille
`HISTORIQUE_STOCK_PREVENTIF` peut être plus pratique que la boîte de
dialogue.

## 8. Actualiser le tableau de bord

Lancer `Actualiser_Tableau_De_Bord_Stock` ou utiliser le bouton associé
s'il existe.

Contrôler dans `TABLEAU_DE_BORD_STOCK` : - total des ressources ; -
ressources disponibles ; - ressources en stock bas ; - ressources en
rupture ; - quantité totale ; - valeur totale du stock ; - nombre
d'entrées, sorties et ajustements ; - valeur des entrées et sorties.

**Attention :** dans le code VBA transmis, les appels automatiques à
cette macro sont placés dans les blocs de gestion d'erreur des macros de
mouvement. Après une opération réussie, lancer manuellement
l'actualisation du tableau de bord jusqu'à correction de ce placement.

## 9. Règles de bonne gestion

-   Enregistrer chaque entrée et chaque sortie par macro.
-   Ne pas modifier directement le stock sans justification.
-   Utiliser l'ajustement uniquement après un inventaire physique.
-   Toujours renseigner le responsable et le motif lorsqu'ils sont
    demandés.
-   Ne pas supprimer les lignes d'historique.
-   Contrôler les alertes avant de planifier des opérations nécessitant
    des ressources.
