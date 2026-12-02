INDEX GÉNÉRAL — THÉORÈMES DODECA Eg/T2g

1. Objet du dépôt

Ce dépôt rassemble les quatre théorèmes du projet DODECA relatifs aux secteurs (E_g) et (T_{2g}).

Il est distinct du dépôt d'archives de calcul :

"DODECA-T2G-Archives"

Les documents théoriques sont séparés des fichiers numériques, scripts et certificats de calcul.

2. Organisation des théorèmes

Théorème 1 — Rang réduit

Fichier :

"THEOREME_1_RANG_REDUIT_EG_T2G.md"

Objet :

- rangs des matrices (M), (K_0), (K_d) et (C) ;
- contrôles de Krylov et PBH ;
- distinction entre résultats ponctuels et résultats uniformes en (r).

Résultats rapportés :

- Eg : dimensions 20, rang de (K_d) égal à 6 ;
- T2g : dimensions 39, rang de (K_d) égal à 9.

Point ouvert :

- preuve du rang de Krylov pour toute valeur réelle de (r).

Théorème 2 — Résultat déterminantiel

Fichier :

"THEOREME_2_DETERMINANTIEL_EG_T2G.md"

Objet :

- factorisation des résultants ;
- irréductibilité des polynômes ;
- dénombrement des racines positives ;
- propriétés des sous-résultants et multiplicités.

Résultats rapportés :

- Eg : polynôme de degré 30, 7 racines positives ;
- T2g : polynôme de degré 39, 16 racines positives.

Point ouvert :

- distinguer les identités déterminantielles des propriétés matricielles du complément de Schur.

Théorème 3 — Réduction géométrique

Fichier :

"THEOREME_3_REDUCTION_GEOMETRIQUE_EG_T2G.md"

Objet :

- décomposition en champs à divergence nulle et relèvements scalaires ;
- construction explicite des relèvements ;
- localisation géométrique de l'action de (K_d).

Résultats rapportés :

- Eg : décomposition 14 + 6 ;
- T2g : décomposition 30 + 9.

Point ouvert :

- démonstration de la correspondance des directions actives avec les degrés 1, 3 et 5.

Théorème 4 — Réduction par congruence

Fichier :

"THEOREME_4_REDUCTION_PAR_CONGRUENCE_EG_T2G.md"

Objet :

- changements de base rationnels inversibles ;
- identités de congruence ;
- réduction en blocs répétés ou pondérés.

Résultats rapportés :

- T2g : réduction 39 vers 13, avec trois blocs identiques ;
- Eg : réduction 20 vers 10, avec deux blocs pondérés.

Point ouvert :

- compléter et joindre les certificats détaillés des transformations, notamment pour Eg.

3. Dépôt des archives de calcul

Dépôt source :

"hydraglide21/DODECA-T2G-Archives"

Fichiers de référence :

- "matrices_completes_Eg_T2g_exactes.txt"
- "matrices_exactes_noyaux_cubiques_Eg_T2g.txt"
- "rapport_krylov_pbh_Eg_T2g_exact.txt"
- "RESULTANT_SCHUR_EG_V10_EXACT.txt"
- "RESULTANT_SCHUR_T2G_V10_EXACT.txt"

Ces fichiers constituent les références numériques et algébriques à consulter pour les démonstrations.

4. Règles de validation scientifique

Chaque résultat doit être classé dans l'une des catégories suivantes :

1. Démontré : preuve mathématique complète ou identité exacte accompagnée de son certificat.
2. Calcul exact rapporté : résultat issu d'un calcul exact dont le certificat indépendant doit encore être examiné.
3. Proposé : méthode ou identité envisagée, non encore vérifiée.
4. Ouvert : question mathématique restant à résoudre.

Aucun résultat ne doit être déclaré démontré uniquement parce qu'un calcul est annoncé comme réussi.

Les fichiers sources ne doivent pas être écrasés lors des nouvelles vérifications.

5. Programme de travail

Ordre recommandé :

1. Rassembler les certificats exacts du Théorème 1.
2. Vérifier les factorisations et sous-résultants du Théorème 2.
3. Compléter les identités de décomposition géométrique du Théorème 3.
4. Rassembler les matrices de changement de base et certificats du Théorème 4.
5. Étudier les liens entre les quatre théorèmes sans confondre leurs conclusions.

6. Principe général

Le projet distingue systématiquement :

- la géométrie des espaces ;
- les rangs des matrices ;
- les identités déterminantielles ;
- les réductions par congruence.

Ces quatre aspects sont complémentaires, mais leurs conclusions ne sont pas interchangeables.

Objectif final : disposer d'un ensemble cohérent de théorèmes, de preuves exactes et de certificats reproductibles pour les secteurs (E_g) et (T_{2g}).
