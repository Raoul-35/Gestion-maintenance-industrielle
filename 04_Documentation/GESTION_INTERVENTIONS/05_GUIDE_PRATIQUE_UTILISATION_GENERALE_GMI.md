# Guide pratique d'utilisation générale du système GMI

## 1. Avant de commencer

1.  Ouvrir le classeur GMI avec macros activées.
2.  Vérifier que le fichier est bien enregistré au format prenant en
    charge les macros (`.xlsm`).
3.  Ouvrir la feuille `MENU_GMI`.
4.  Ne pas renommer les feuilles utilisées par les macros.
5.  Ne pas modifier manuellement les numéros DI, OT ou CRI générés
    automatiquement.

Ce guide décrit les procédures visibles dans les macros fournies.
L'emplacement exact des boutons peut dépendre de la mise en page du
classeur.

## 2. Préparer une demande d'intervention

Ouvrir `DEMANDES_INTERVENTION` et compléter une nouvelle ligne.

Champs obligatoires contrôlés : - B : date de demande ; - D : demandeur
; - E : service demandeur ; - F : code équipement ; - J : description du
problème.

Vérifier que le code équipement existe dans `EQUIPEMENTS`, colonne A.

## 3. Contrôler et créer la DI

1.  Cliquer sur une cellule de la ligne de la demande.
2.  Lancer `Verifier_Champs_Obligatoires` pour contrôler les champs.
3.  Corriger toute information manquante.
4.  Vérifier que la date est une vraie date Excel.
5.  Lancer `Creer_DI`.
6.  Vérifier qu'un numéro DI a été inscrit en colonne A.

Si la macro refuse la création, lire le message affiché et corriger la
cause. Ne pas attribuer manuellement un numéro.

## 4. Analyser la demande

1.  Sélectionner la ligne de la DI.
2.  Utiliser `Changer_Statut_DI` pour la faire passer de Nouvelle à En
    analyse, si nécessaire.
3.  Examiner la priorité, l'équipement et la description.
4.  Si la DI doit être validée, lancer `Valider_DI`.
5.  Si elle est rejetée, lancer `Rejeter_DI` et saisir le motif.
6.  Si elle est temporairement bloquée, lancer `Mettre_DI_En_Attente` et
    saisir le motif.

Important : utiliser `Valider_DI` plutôt que de choisir simplement
`Validée` dans `Changer_Statut_DI`, afin d'enregistrer aussi la date de
validation en colonne O.

## 5. Créer un ordre de travail

1.  Vérifier que la DI porte le statut `Validée`.
2.  Lancer `Creer_OT`.
3.  Saisir le numéro DI demandé.
4.  Vérifier le message de confirmation et le numéro OT créé.
5.  Ouvrir `ORDRES_TRAVAIL` et vérifier la nouvelle ligne.

La macro refuse de créer un OT si la DI n'est pas validée ou si un OT
existe déjà pour cette DI.

## 6. Planifier l'OT

1.  Lancer `Planifier_OT`.
2.  Saisir le numéro OT.
3.  Saisir le nom du responsable.
4.  Saisir la date prévisionnelle de début au format demandé.
5.  Saisir la date prévisionnelle de fin.
6.  Vérifier que la fin n'est pas antérieure au début.
7.  Contrôler dans `ORDRES_TRAVAIL` le responsable, les dates et le
    statut `Planifié`.

## 7. Suivre l'exécution

-   Pour démarrer : `Demarrer_OT` ; saisir le numéro OT. La date réelle
    de début est inscrite en N.
-   Pour suspendre : `Suspendre_OT` ; saisir le numéro et le motif.
-   Pour reprendre : `Reprendre_OT` ; saisir le numéro et confirmer.
-   Pour reporter : `Reporter_OT` ; saisir le numéro et le motif.
-   Pour annuler : `Annuler_OT` ; saisir le numéro, le motif et
    confirmer.

Respecter les statuts acceptés par chaque macro. Une transition non
autorisée est refusée.

## 8. Terminer un OT correctif

1.  Vérifier que l'OT est `En cours`.
2.  Lancer `Terminer_OT`.
3.  Saisir le numéro OT.
4.  Compléter les informations du CRI demandées.
5.  Compléter tous les champs obligatoires ; les observations sont
    facultatives.
6.  Confirmer la clôture.
7.  Vérifier le statut `Terminé`, la date de fin et le CRI créé.

Ne pas lancer une deuxième fois la clôture d'un OT déjà terminé.

## 9. Consulter une intervention

1.  Ouvrir `CONSULTATION_INTERVENTIONS`.
2.  Saisir le numéro DI ou OT dans B3.
3.  Lancer `Rechercher_Intervention`.
4.  Lire les informations affichées dans les zones B5:B24.

## 10. Historique et tableau de bord

-   `HISTORIQUE_OT` conserve les changements de statut et les motifs.
-   `Ouvrir_Tableau_De_Bord` affiche `TABLEAU_DE_BORD_INTERVENTIONS`.
-   `Retour_Menu_GMI` ramène à `MENU_GMI`.

L'historique est une trace des événements ; il ne remplace pas le CRI
qui décrit les travaux réellement réalisés.

## 11. Bonnes pratiques

-   Toujours sélectionner la bonne ligne avant de lancer une macro qui
    utilise la ligne active.
-   Vérifier le numéro DI ou OT avant de confirmer.
-   Renseigner des motifs précis pour les rejets, reports, suspensions
    et annulations.
-   Ne pas effacer les lignes d'historique.
-   Vérifier le résultat dans la feuille concernée après chaque
    traitement.
-   En cas de message d'erreur, ne pas relancer immédiatement une
    opération de clôture ; vérifier d'abord les données déjà écrites.
