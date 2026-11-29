# GUIDE PRATIQUE — GESTION DE LA MAINTENANCE CORRECTIVE

## 1. Présentation générale

### 1.1. Objet du guide

Ce guide décrit la procédure d'utilisation du système de gestion de la maintenance corrective intégré au classeur Excel du GMI (Gestion de Maintenance Industrielle).

Il est destiné aux utilisateurs chargés de déclarer, enregistrer et suivre les pannes des équipements industriels.

### 1.2. Objectifs du système

Le système permet de :

- Enregistrer les pannes détectées sur les équipements.
- Identifier automatiquement les équipements concernés.
- Attribuer un identifiant unique à chaque panne.
- Caractériser la nature et le mode de défaillance.
- Définir le niveau de priorité.
- Suivre l'évolution des pannes.
- Conserver l'historique des déclarations.

### 1.3. Classeur de référence

Nom du classeur :

`GMI_Interventions_Version_0.3.xlsm`

Environnement : Microsoft Excel avec prise en charge des macros VBA.

---

## 2. Organisation du système

Le système de gestion corrective utilise principalement les feuilles suivantes :

| Feuille | Fonction |
|---|---|
| EQUIPEMENTS | Registre des équipements industriels. |
| SAISIE_PANNE | Interface de déclaration des pannes. |
| PANNES | Base de données des pannes enregistrées. |

### 2.1. Feuille EQUIPEMENTS

Cette feuille contient les informations de référence sur les équipements industriels.

Elle permet notamment de retrouver :

- Le code de l'équipement.
- Sa désignation.
- Son service d'appartenance.

Les informations doivent être correctement renseignées dans le registre avant toute déclaration de panne.

### 2.2. Feuille SAISIE_PANNE

Cette feuille constitue l'interface de saisie utilisée pour déclarer une nouvelle panne.

L'utilisateur y renseigne les informations relatives à la défaillance constatée.

### 2.3. Feuille PANNES

Cette feuille constitue la base de données des déclarations.

Chaque déclaration enregistrée y est conservée avec son identifiant et ses informations de suivi.

**Important :** l'utilisateur doit privilégier l'interface `SAISIE_PANNE` pour effectuer une nouvelle déclaration plutôt que de saisir directement les données dans la base `PANNES`.

---

## 3. Procédure de démarrage

Avant d'utiliser le système :

1. Ouvrir le classeur `GMI_Interventions_Version_0.3.xlsm`.
2. Vérifier que le fichier s'ouvre correctement dans Microsoft Excel.
3. Autoriser l'exécution des macros si Excel affiche un avertissement de sécurité.
4. Vérifier que les feuilles nécessaires sont accessibles.
5. S'assurer que le registre des équipements est à jour.

Les macros doivent être activées pour bénéficier des fonctions automatisées.

Ne jamais activer les macros d'un fichier provenant d'une source inconnue.

---

## 4. Procédure de déclaration d'une panne

### 4.1. Accéder au formulaire

1. Ouvrir la feuille `SAISIE_PANNE`.
2. Identifier les champs de saisie.
3. Préparer les informations nécessaires sur la panne détectée.

### 4.2. Sélectionner l'équipement concerné

Sélectionner le code de l'équipement dans la liste déroulante prévue à cet effet.

Après la sélection, le système récupère automatiquement les informations correspondantes :

- Désignation de l'équipement.
- Service d'appartenance.

Exemple :

| Information | Valeur |
|---|---|
| Code équipement | MOT-001 |
| Désignation | Moteur électrique 15 kW |
| Service | Production |

L'utilisateur doit vérifier que l'équipement sélectionné correspond bien à celui qui présente la défaillance.

Si l'équipement n'existe pas dans la liste, contacter le responsable chargé de la mise à jour du registre des équipements.

### 4.3. Décrire la panne

Renseigner les informations permettant de comprendre le problème observé.

Exemple :

| Information | Exemple |
|---|---|
| Description | Arrêt inattendu du moteur électrique. |
| Symptômes | Le moteur ne redémarre pas après une commande de démarrage. |
| Nature | Électrique |
| Mode de défaillance | Ne démarre pas |
| Priorité | Haute |

La description doit être précise et objective.

Il faut distinguer :

- **Le symptôme :** ce qui est observé.
- **La cause :** l'origine réelle de la défaillance, lorsqu'elle est identifiée.

Ne pas déclarer une cause comme certaine lorsqu'elle n'a pas encore été vérifiée.

### 4.4. Définir la nature de la panne

Le système propose les catégories suivantes :

| Nature | Exemple |
|---|---|
| Mécanique | Rupture d'un arbre. |
| Électrique | Court-circuit ou défaut d'alimentation. |
| Automatisme | Défaut de commande automate. |
| Instrumentation | Défaut de mesure d'un transmetteur. |
| Hydraulique | Fuite sur un circuit hydraulique. |
| Pneumatique | Perte de pression d'air. |
| Thermique | Surchauffe d'un équipement. |
| Autre | Défaillance non classée. |

Choisir la catégorie qui correspond le mieux à la défaillance observée.

### 4.5. Définir le mode de défaillance

Sélectionner le comportement constaté parmi les choix proposés :

- Ne démarre pas.
- Arrêt intempestif.
- Fuite.
- Surchauffe.
- Vibration excessive.
- Perte de performance.
- Défaut électrique.
- Défaut de mesure.
- Autre.

### 4.6. Définir la priorité

Le système propose quatre niveaux :

| Priorité | Signification |
|---|---|
| Critique | Défaillance nécessitant une prise en charge immédiate en raison de ses conséquences potentielles graves. |
| Haute | Défaillance importante nécessitant une intervention rapide. |
| Moyenne | Défaillance nécessitant une intervention planifiée dans un délai raisonnable. |
| Basse | Défaillance mineure pouvant être traitée selon les disponibilités. |

La priorité doit tenir compte des conséquences sur la sécurité, la disponibilité des installations, la production et l'environnement.

---

## 5. Enregistrer la déclaration

Après avoir renseigné les informations :

1. Vérifier les données saisies.
2. Contrôler la sélection de l'équipement.
3. Vérifier la description et les symptômes.
4. Vérifier la nature, le mode de défaillance et la priorité.
5. Cliquer sur le bouton d'enregistrement.

Le système effectue les traitements automatisés nécessaires.

Il doit notamment :

- Vérifier les champs obligatoires.
- Générer un code panne unique.
- Récupérer les informations de l'équipement.
- Enregistrer la déclaration dans la feuille `PANNES`.
- Afficher un message de confirmation.

### Exemple de déclaration enregistrée

| Information | Valeur |
|---|---|
| Code panne | PAN-2026-0001 |
| Code équipement | MOT-001 |
| Désignation | Moteur électrique 15 kW |
| Service | Production |
| Description | Arrêt inattendu du moteur. |
| Symptômes | Le moteur ne redémarre pas. |
| Nature | Électrique |
| Mode de défaillance | Ne démarre pas |
| Priorité | Haute |
| Statut | Nouvelle |

Les informations présentées sont un exemple illustratif.

---

## 6. Comprendre les statuts des pannes

Le système prévoit plusieurs statuts permettant de suivre l'évolution d'une déclaration.

| Statut | Signification |
|---|---|
| Nouvelle | La panne vient d'être enregistrée. |
| En analyse | La panne fait l'objet d'une analyse ou d'un diagnostic. |
| En attente | La prise en charge est suspendue dans l'attente d'une ressource, d'une pièce ou d'une décision. |
| OT créé | Un ordre de travail a été associé à la panne. |
| En intervention | Les travaux correctifs sont en cours. |
| Résolue | La défaillance a été traitée. |
| Clôturée | Le traitement administratif et technique de la panne est terminé. |

Le statut doit refléter la situation réelle de la panne.

**Important :** l'existence d'une déclaration de panne ne signifie pas automatiquement qu'un ordre de travail a été créé.

La création et le suivi des OT doivent respecter les procédures du module de gestion des interventions.

---

## 7. Consulter les déclarations enregistrées

Pour consulter les pannes :

1. Ouvrir la feuille `PANNES`.
2. Rechercher la déclaration à partir de son code panne.
3. Vérifier l'équipement concerné.
4. Consulter la description et les symptômes.
5. Examiner la priorité et le statut.

Il est recommandé d'utiliser les filtres Excel pour retrouver rapidement les déclarations selon :

- Le code panne.
- Le code équipement.
- Le service.
- La nature de la panne.
- La priorité.
- Le statut.

La feuille `PANNES` constitue la base de référence des déclarations enregistrées.

---

## 8. Gestion des messages et anomalies

### 8.1. Équipement inexistant

**Situation :** le code équipement sélectionné n'est pas reconnu.

**Action :**
- Vérifier le code.
- Consulter le registre des équipements.
- Demander la mise à jour du registre si nécessaire.

### 8.2. Champ obligatoire non renseigné

**Situation :** le système refuse l'enregistrement.

**Action :**
- Lire le message affiché.
- Compléter les informations demandées.
- Recommencer l'enregistrement.

### 8.3. Erreur lors de l'enregistrement

**Situation :** une erreur apparaît pendant l'exécution d'une macro.

**Action :**
- Noter le message d'erreur.
- Ne pas multiplier les tentatives d'enregistrement.
- Prévenir le responsable du système GMI.
- Éviter toute modification directe de la base sans autorisation.

### 8.4. Problème d'exécution des macros

**Situation :** les boutons ou automatismes ne fonctionnent pas.

**Action :**
- Vérifier que le fichier est bien ouvert dans Excel.
- Vérifier que les macros sont activées.
- Vérifier que le classeur conserve son format `.xlsm`.
- Contacter le responsable technique si le problème persiste.

---

## 9. Bonnes pratiques d'utilisation

Pour garantir la fiabilité des informations :

1. Déclarer les pannes dès leur détection.
2. Sélectionner systématiquement l'équipement concerné.
3. Décrire les symptômes avec précision.
4. Ne pas confondre symptôme et cause.
5. Choisir une priorité cohérente avec les conséquences de la panne.
6. Éviter les déclarations en double.
7. Ne pas modifier manuellement les identifiants générés.
8. Ne pas supprimer directement les déclarations enregistrées.
9. Respecter les règles de mise à jour des statuts.
10. Enregistrer régulièrement le classeur.

---

## 10. Limites du périmètre actuel

Le présent guide concerne la déclaration et le suivi des pannes dans le système GMI.

Il ne remplace pas :

- La procédure de création des ordres de travail.
- La procédure de planification des interventions.
- La procédure de réalisation des interventions.
- La procédure de rédaction des comptes rendus.
- La procédure de clôture des interventions.

Ces opérations sont traitées dans les modules correspondants du GMI.

L'intégration complète entre les déclarations de pannes, les OT et les CRI doit être vérifiée et documentée séparément.

---

## 11. Conclusion

Le système de gestion corrective permet de centraliser les déclarations de pannes, d'identifier les équipements concernés et de suivre les informations nécessaires à leur prise en charge.

Son utilisation rigoureuse contribue à améliorer la traçabilité des défaillances et la qualité des données de maintenance.

**Classeur de référence :** `GMI_Interventions_Version_0.3.xlsm`

**Module concerné :** Module 8 — Gestion de la maintenance corrective.
