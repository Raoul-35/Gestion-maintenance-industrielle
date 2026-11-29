# Catalogue et explication des macros VBA du GMI

Ce document décrit les procédures et fonctions présentes dans les trois
sources VBA communiquées. Les macros de test sont identifiées comme
telles et ne doivent pas être confondues avec les fonctions
opérationnelles.

# Partie A -- Module VBA 1 : gestion des interventions

## A1. Tests et apprentissage VBA

  -----------------------------------------------------------------------
  Macro                               Rôle et comportement
  ----------------------------------- -----------------------------------
  `Test_GMI`                          Affiche un message de bienvenue.
                                      Macro de test d'affichage
                                      uniquement. Le texte actuel
                                      contient encore « GMAO ».

  `Test_Cellule`                      Écrit `TEST VBA` dans
                                      `COMPTEUR_DI!F1`. Sert à vérifier
                                      l'écriture dans une cellule.

  `Test_Lecture`                      Lit l'année en `COMPTEUR_DI!A2` et
                                      l'affiche.

  `Test_Condition`                    Teste une condition sur une
                                      priorité codée en dur (`Critique`).
                                      Ne lit pas le classeur.

  `Test_Validation_Date`              Demande une date et vérifie
                                      `IsDate`. Ne modifie aucune donnée.

  `Test_Derniere_Ligne`               Détermine la dernière ligne
                                      utilisée en colonne A de
                                      `DEMANDES_INTERVENTION`.

  `Tester_Prochaine_Ligne`            Détermine la prochaine ligne
                                      disponible à partir de la colonne B
                                      de `DEMANDES_INTERVENTION`.

  `Verifier_Champs_Obligatoires`      Contrôle sur la ligne active la
                                      présence des champs B, D, E, F et
                                      J. Affiche les champs manquants
                                      sans créer de DI.
  -----------------------------------------------------------------------

## A2. Contrôle et consultation des DI

  -----------------------------------------------------------------------
  Macro                               Rôle et comportement
  ----------------------------------- -----------------------------------
  `Controle_Priorite_DI`              Lit la priorité en L2 et affiche
                                      une alerte si elle vaut `Critique`.
                                      Il ne traite que la ligne 2.

  `Compter_DI_Critiques`              Compte les priorités `Critique` en
                                      L2:L21. Plage fixe.

  `Identifier_DI_Critiques`           Parcourt les lignes 2 à 21 et
                                      affiche le numéro DI (A) et
                                      l'équipement (F) des demandes
                                      critiques.

  `Rechercher_DI`                     Demande un numéro DI, recherche en
                                      A2:A21 et affiche numéro,
                                      équipement, description (J) et
                                      statut (M).

  `Creer_DI`                          Contrôle la feuille active et la
                                      ligne sélectionnée, les champs
                                      obligatoires, l'existence de
                                      l'équipement, l'absence de numéro
                                      DI et la cohérence d'année avec le
                                      compteur. Génère `DI-AAAA-NNNN`,
                                      écrit le numéro en A, écrit la
                                      valeur lue du compteur en B2 et la
                                      date du jour en E2. La logique
                                      exacte d'incrémentation dépend de
                                      la structure/formule de
                                      `COMPTEUR_DI!C2` à vérifier.

  `Changer_Statut_DI`                 Propose cinq statuts et contrôle
                                      les transitions autorisées. Ne
                                      renseigne pas la date de
                                      validation.

  `Valider_DI`                        Valide uniquement une DI
                                      `En analyse`, après confirmation.
                                      Écrit `Validée` en M et la date du
                                      jour en O.

  `Rejeter_DI`                        Rejette uniquement une DI
                                      `En analyse`, exige un motif et
                                      l'enregistre en P.

  `Mettre_DI_En_Attente`              Met uniquement une DI `En analyse`
                                      en attente, exige un motif et
                                      l'enregistre en P.
  -----------------------------------------------------------------------

## A3. Gestion des OT

  -----------------------------------------------------------------------
  Macro                               Rôle et comportement
  ----------------------------------- -----------------------------------
  `Creer_OT`                          Demande une DI validée, vérifie
                                      qu'elle existe et qu'aucun OT ne
                                      lui est déjà associé, génère un
                                      numéro OT annuel, copie les
                                      informations de la DI dans
                                      `ORDRES_TRAVAIL`, initialise le
                                      statut `À planifier`, met la DI à
                                      `OT créé`, incrémente le compteur
                                      et journalise la création.

  `Planifier_OT`                      Accepte un OT `À planifier` ou
                                      `Reporté`. Demande responsable,
                                      date de début et date de fin ;
                                      vérifie les dates et écrit J:L et
                                      le statut `Planifié`. Journalise le
                                      changement.

  `Demarrer_OT`                       Accepte uniquement un OT
                                      `Planifié`, passe son statut à
                                      `En cours`, inscrit `Now` en N et
                                      journalise le démarrage.

  `Suspendre_OT`                      Accepte uniquement un OT
                                      `En cours`, exige un motif, l'écrit
                                      en Q, passe à `Suspendu` et
                                      journalise.

  `Reprendre_OT`                      Accepte uniquement un OT
                                      `Suspendu`, demande confirmation,
                                      repasse à `En cours` et journalise.

  `Reporter_OT`                       Accepte uniquement un OT
                                      `Planifié`, exige un motif, l'écrit
                                      en Q, passe à `Reporté` et
                                      journalise.

  `Terminer_OT`                       Accepte uniquement un OT `En cours`
                                      avec date de démarrage valide. Pour
                                      un OT préventif, exige un CRI déjà
                                      créé, clôture l'OT et appelle le
                                      traitement de clôture préventive.
                                      Pour un OT correctif, recueille les
                                      données du CRI, calcule la durée,
                                      génère le CRI, met à jour le
                                      compteur, clôture l'OT et
                                      journalise.

  `Annuler_OT`                        Accepte les statuts `À planifier`,
                                      `Planifié`, `En cours`, `Suspendu`
                                      ou `Reporté`. Exige un motif et une
                                      confirmation, puis passe à `Annulé`
                                      et journalise.
  -----------------------------------------------------------------------

## A4. Consultation, navigation et historique

  -----------------------------------------------------------------------
  Macro                               Rôle et comportement
  ----------------------------------- -----------------------------------
  `Rechercher_Intervention`           Lit un numéro DI ou OT saisi dans
                                      `CONSULTATION_INTERVENTIONS!B3`,
                                      recherche les données associées et
                                      remplit B5:B24 avec les
                                      informations de DI, OT et CRI.

  `Ouvrir_Tableau_De_Bord`            Active
                                      `TABLEAU_DE_BORD_INTERVENTIONS`.

  `Retour_Menu_GMI`                   Active `MENU_GMI`.

  `Enregistrer_Historique_OT`         Fonction appelée par les macros de
                                      cycle OT. Ajoute une ligne dans
                                      `HISTORIQUE_OT` avec identifiant,
                                      OT, ancien/nouveau statut, date,
                                      heure, motif et
                                      `Application.UserName`.
  -----------------------------------------------------------------------

# Partie B -- Module VBA 2 : maintenance préventive

  -------------------------------------------------------------------------
  Procédure / fonction                  Rôle et comportement
  ------------------------------------- -----------------------------------
  `Tester_Module_Releves`               Affiche un message de test du
                                        module de relevés.

  `EquipementExiste`                    Fonction interne qui recherche un
                                        code équipement dans
                                        `EQUIPEMENTS!A:A`.

  `UniteCompatible`                     Vérifie la correspondance entre
                                        type de compteur et unité : heures
                                        de fonctionnement/HEURE,
                                        cycle/CYCLE.

  `IndexValide`                         Vérifie que le nouvel index est
                                        supérieur ou égal à l'ancien index.

  `DernierIndex`                        Recherche dans `RELEVES_COMPTEURS`
                                        le relevé valide le plus récent
                                        pour un équipement et un type de
                                        compteur ; renvoie son index ou
                                        zéro.

  `Tester_Dernier_Index`                Lance un test de lecture du dernier
                                        index pour EQP-0001 et
                                        HEURE_FONCTIONNEMENT.

  `GenererIDReleve`                     Génère un identifiant
                                        `REL-AAAA-NNNN` à partir du
                                        compteur RELEVE de `COMPTEURS_GMI`.

  `IncrementerCompteurReleve`           Incrémente le compteur annuel
                                        RELEVE.

  `Enregistrer_Releve_Compteur`         Contrôle l'équipement, le type,
                                        l'unité, l'index, la date, l'heure
                                        et l'agent ; ajoute un relevé
                                        valide à `T_RelevesCompteurs` et
                                        incrémente le compteur.

  `CompteurPossedeReleveValide`         Vérifie l'existence d'au moins un
                                        relevé valide pour un équipement et
                                        un type de compteur.

  `Actualiser_Echeances_Preventives`    Parcourt les plans actifs et
                                        recalcule la prochaine date ou le
                                        prochain index d'échéance.

  `LigneCompteurPlan`                   Recherche la ligne du compteur PLAN
                                        pour l'année courante ; la crée si
                                        elle n'existe pas.

  `GenererIDPlan`                       Génère `PLAN-AAAA-NNNN` à partir du
                                        compteur PLAN.

  `IncrementerCompteurPlan`             Incrémente le compteur PLAN annuel.

  `Creer_Plan_Preventif`                Contrôle équipement, opération,
                                        doublon, mode, unité, relevé de
                                        compteur et périodicité ; génère et
                                        enregistre un plan préventif.

  `Actualiser_Planning_Preventif`       Met à jour les informations du
                                        planning préventif à partir des
                                        plans et des échéances.

  `LigneCompteurOT`                     Recherche ou prépare la ligne de
                                        compteur OT utilisée par la
                                        génération des OT préventifs.

  `GenererNumeroOT`                     Génère le prochain numéro OT
                                        préventif à partir du compteur OT.

  `OTPreventifExiste`                   Contrôle si un OT préventif existe
                                        déjà pour le plan et l'échéance
                                        concernés afin de limiter les
                                        doublons.

  `Generer_OT_Preventifs`               Repère les plans actifs arrivés à
                                        échéance et crée les OT préventifs
                                        associés.

  `Traiter_Cloture_OT_Preventif`        À la clôture d'un OT préventif,
                                        actualise la date ou l'index de
                                        dernière réalisation, calcule la
                                        prochaine échéance, actualise le
                                        planning et enregistre l'événement
                                        de réalisation.

  `Enregistrer_Historique_Preventif`    Ajoute un événement dans
                                        `HISTORIQUE_PREVENTIF` avec le
                                        plan, le type d'événement, la
                                        référence OT et le commentaire.

  `Actualiser_Tableau_Bord_Preventif`   Recalcule les indicateurs du
                                        tableau de bord préventif à partir
                                        des plans et des OT.

  `Suspendre_Plan_Preventif`            Change le statut d'un plan vers
                                        suspendu selon les contrôles de la
                                        procédure.

  `Reactiver_Plan_Preventif`            Réactive un plan suspendu selon les
                                        contrôles de la procédure.

  `Annuler_Plan_Preventif`              Applique le statut d'annulation
                                        prévu par le code au plan
                                        sélectionné/recherché.

  `Actualiser_Systeme_Preventif`        Regroupe les opérations
                                        d'actualisation du système
                                        préventif prévues par le module.

  `Creer_CRI_Preventif`                 Crée le CRI d'un OT préventif en
                                        cours, empêche les doublons,
                                        recueille les informations de
                                        réalisation et incrémente le
                                        compteur CRI.
  -------------------------------------------------------------------------

# Partie C -- Module VBA 3 : ressources et stocks

  ----------------------------------------------------------------------------
  Procédure / fonction                     Rôle et comportement
  ---------------------------------------- -----------------------------------
  `Actualiser_Stock_Preventif`             Vérifie quantité et stock minimum,
                                           puis affecte `RUPTURE`, `STOCK BAS`
                                           ou `DISPONIBLE`.

  `Sortir_Ressource`                       Enregistre une sortie, contrôle la
                                           quantité disponible, met à jour le
                                           stock et le statut, et conserve le
                                           mouvement dans l'historique.

  `ProchainIDMouvementStock`               Fonction interne qui génère le
                                           prochain identifiant
                                           `MVT-STK-NNNN`.

  `Approvisionner_Ressource`               Enregistre une entrée, met à jour
                                           le stock et le statut, et
                                           journalise le mouvement. Le coût
                                           unitaire existant est utilisé.

  `Ajuster_Stock_Preventif`                Compare le stock théorique au stock
                                           physique, calcule l'écart et
                                           enregistre un ajustement positif ou
                                           négatif.

  `Actualiser_Tableau_Bord_Stock`          Calcule les effectifs de
                                           ressources, statuts, quantités,
                                           valeur du stock et statistiques des
                                           mouvements, puis renseigne B3:B15
                                           du tableau de bord.

  `Generer_Alerte_Stock_Preventif`         Actualise les statuts et affiche
                                           les ressources en stock bas ou en
                                           rupture.

  `Consulter_Historique_Stock_Preventif`   Affiche les mouvements et une
                                           synthèse pour le code ressource
                                           saisi.
  ----------------------------------------------------------------------------

# Partie D -- Relations entre les modules

1.  `Creer_OT` est la création d'un OT à partir d'une DI validée.
2.  `Generer_OT_Preventifs` crée des OT sans DI corrective, mais avec
    une origine `PREVENTIF` et un code plan.
3.  `Terminer_OT` distingue le chemin correctif du chemin préventif
    grâce à la colonne R de `ORDRES_TRAVAIL`.
4.  Pour un OT préventif, le CRI est créé en amont par
    `Creer_CRI_Preventif`, puis la clôture appelle
    `Traiter_Cloture_OT_Preventif`.
5.  Les mouvements de stock sont gérés par les procédures du Module VBA
    3 et ne sont pas automatiquement déduits des pièces inscrites dans
    un CRI par le code transmis.

# Partie E -- Points de vigilance techniques

-   Les plages fixes 2:21 des macros de test DI doivent être remplacées
    par une dernière ligne dynamique si la liste doit grandir.
-   Le compteur DI doit être vérifié dans le classeur : le code lit C2
    et écrit B2, sans écrire explicitement une nouvelle valeur en C2.
-   Les messages de plusieurs macros du Module 1 utilisent encore « GMAO
    » au lieu de « GMI ».
-   Le chemin de clôture corrective doit être testé avec une copie du
    classeur avant exploitation réelle.
-   Dans le Module 3, les appels à `Actualiser_Tableau_Bord_Stock` sont
    placés dans les blocs de gestion d'erreur des trois macros de
    mouvement, et non dans leur chemin normal de réussite. Le tableau de
    bord n'est donc pas automatiquement actualisé après une opération
    réussie par ces procédures.
-   `Generer_Alerte_Stock_Preventif` appelle
    `Actualiser_Stock_Preventif`, qui affiche déjà un message, avant
    d'afficher les alertes.
-   L'historique de stock est présenté dans une seule MsgBox ; une liste
    filtrée dans une feuille serait plus adaptée à un historique long.
