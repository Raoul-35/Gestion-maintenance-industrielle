# Guide pratique -- Utilisation du module de maintenance préventive

## 1. Préparer les référentiels

Avant de créer un plan : 1. vérifier que l'équipement est présent dans
`EQUIPEMENTS` ; 2. vérifier que l'opération existe dans
`OPERATIONS_PREVENTIVES` ; 3. vérifier que les codes sont correctement
renseignés ; 4. pour un plan compteur, enregistrer au moins un relevé
valide.

## 2. Enregistrer un relevé de compteur

1.  Lancer `Enregistrer_Releve_Compteur`.
2.  Saisir le code équipement.
3.  Choisir `HEURE_FONCTIONNEMENT` ou `CYCLE`.
4.  Saisir la valeur de l'index.
5.  Saisir la date et l'heure du relevé.
6.  Saisir le nom de l'agent.
7.  Ajouter des observations si nécessaire.
8.  Vérifier le message de confirmation et le nouvel identifiant REL.

Le nouvel index ne peut pas être inférieur au dernier index valide. Si
le relevé est refusé, vérifier l'équipement, le type de compteur, la
date, l'heure et la valeur saisie.

## 3. Créer un plan préventif

1.  Lancer `Creer_Plan_Preventif`.
2.  Saisir le code équipement existant.
3.  Saisir le code opération existant.
4.  Choisir `CALENDRIER` ou `COMPTEUR`.
5.  Pour CALENDRIER, choisir JOUR, SEMAINE, MOIS ou ANNEE.
6.  Pour COMPTEUR, choisir HEURE_FONCTIONNEMENT ou CYCLE ; un relevé
    valide doit exister.
7.  Saisir une périodicité entière strictement positive.
8.  Renseigner la date de début et les informations demandées.
9.  Vérifier le code PLAN généré et la ligne créée dans
    `PLANS_PREVENTIFS`.

Un plan actif ou suspendu déjà existant pour le même équipement et la
même opération bloque la création d'un doublon.

## 4. Actualiser les échéances et le planning

1.  Lancer `Actualiser_Echeances_Preventives`.
2.  Lire le bilan des plans actualisés et ignorés.
3.  Lancer `Actualiser_Planning_Preventif`.
4.  Ouvrir `PLANNING_PREVENTIF`.
5.  Vérifier les dates ou index d'échéance et les statuts.

Les plans suspendus ne sont pas recalculés comme les plans actifs.

## 5. Générer les OT préventifs

1.  Actualiser d'abord les échéances.
2.  Actualiser le planning.
3.  Lancer `Generer_OT_Preventifs`.
4.  Lire le bilan affiché.
5.  Ouvrir `ORDRES_TRAVAIL`.
6.  Vérifier les OT générés et leur origine `PREVENTIF` en colonne R.
7.  Vérifier le code plan en S et l'échéance en T ou U selon le mode.

La génération est conçue pour éviter les doublons d'OT préventifs pour
une même échéance.

## 6. Planifier et exécuter un OT préventif

1.  Utiliser `Planifier_OT` avec le numéro de l'OT préventif.
2.  Renseigner responsable et dates.
3.  Lancer `Demarrer_OT`.
4.  Effectuer l'opération sur l'équipement selon les consignes.
5.  Relever les résultats réels de l'intervention.

## 7. Créer le CRI préventif

1.  Vérifier que l'OT est `En cours`.
2.  Lancer `Creer_CRI_Preventif`.
3.  Saisir le numéro OT.
4.  Compléter les informations demandées : technicien, travaux,
    diagnostic, actions, pièces, durée, essais, recommandations et
    observations.
5.  Vérifier le numéro CRI créé dans `COMPTES_RENDU_INTERVENTION`.

La macro empêche la création d'un second CRI pour le même OT.

## 8. Clôturer l'OT préventif

1.  Vérifier que le CRI existe déjà pour l'OT.
2.  Lancer `Terminer_OT`.
3.  Saisir le numéro OT.
4.  La macro clôture l'OT et appelle le traitement de clôture
    préventive.
5.  Vérifier le statut `Terminé` dans `ORDRES_TRAVAIL`.
6.  Vérifier la date de dernière réalisation et la prochaine échéance
    dans `PLANS_PREVENTIFS`.
7.  Vérifier l'événement dans `HISTORIQUE_PREVENTIF`.

Ne pas essayer de créer un deuxième CRI pendant la clôture : le CRI
préventif est créé avant.

## 9. Suspendre, réactiver ou annuler un plan

-   `Suspendre_Plan_Preventif` : suspend un plan lorsque son exécution
    doit être temporairement arrêtée.
-   `Reactiver_Plan_Preventif` : réactive un plan suspendu.
-   `Annuler_Plan_Preventif` : annule un plan selon les contrôles du
    système.

Après un changement de statut, lancer `Actualiser_Systeme_Preventif` ou
les procédures d'actualisation prévues, puis vérifier planning et
tableau de bord.

## 10. Consulter le tableau de bord

Lancer `Actualiser_Tableau_Bord_Preventif`, puis ouvrir
`TABLEAU_DE_BORD_PREVENTIF`.

Lire notamment : - plans actifs et suspendus ; - échéances à venir et
échues ; - OT préventifs en cours et terminés ; - taux de réalisation
préventive.

Le taux affiché dépend de la formule programmée dans le classeur ; dans
l'état actuellement observé, il ne représente pas directement le respect
de toutes les échéances calendaires ou compteurs.

## 11. Erreurs fréquentes

  -----------------------------------------------------------------------
  Message ou situation                Vérification
  ----------------------------------- -----------------------------------
  Code équipement inexistant          Vérifier `EQUIPEMENTS`, colonne A

  Code opération inexistant           Vérifier `OPERATIONS_PREVENTIVES`,
                                      colonne A

  Doublon de plan                     Vérifier les plans ACTIF ou
                                      SUSPENDU pour le même couple
                                      équipement/opération

  Aucun relevé valide                 Enregistrer un relevé de compteur
                                      avant le plan

  Index inférieur au précédent        Contrôler le relevé précédent et la
                                      valeur saisie

  Pas d'OT généré                     Vérifier statut du plan, échéance
                                      et actualisation du planning

  Clôture préventive refusée          Vérifier que le CRI est déjà créé
                                      et que l'OT est En cours
  -----------------------------------------------------------------------
