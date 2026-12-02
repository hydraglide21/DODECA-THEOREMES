Théorème 1 — Rang réduit dans les secteurs Eg et T2g

1. Cadre

On considère les secteurs (E_g) et (T_{2g}), construits sur le cube ([-1/2,1/2]^3).

Les matrices exactes sont définies dans les bases complètes :

- secteur (E_g) : dimension 20 ;
- secteur (T_{2g}) : dimension 39.

On note :

- (M) la matrice de masse ;
- (K_0) la matrice de raideur de référence ;
- (K_d) la contribution dépendant du paramètre (r) ;
- (C) la matrice des observations centrales.

2. Résultats exacts de rang rapportés

Secteur| rang(M)| rang(K0)| rang(Kd)| rang(C)
Eg| 20| 20| 6| 2
T2g| 39| 39| 9| 3

Ces rangs sont rapportés dans les fichiers de calcul exacts du projet. Les certificats détaillés devront être associés au présent document.

3. Contrôle de Krylov et PBH

On considère :
[
A=M^{-1}(K_0+rK_d), \qquad B=M^{-1}C^T
]

et la matrice de Krylov :
[
Q=[B,AB,\ldots,A^{N-1}B].
]

Les rangs rapportés pour les valeurs (r=0,1,10) sont :

- (E_g) : rang 20 ;
- (T_{2g}) : rang 39.

Ces vérifications ponctuelles ne démontrent pas le rang complet pour toute valeur réelle de (r).

4. Portée et limites

Les rangs de (K_d) et de (C) sont deux résultats distincts.

Le rang commun réduit égal à 3 n'est pas déduit des seuls rangs 6 et 9 de (K_d).

La correspondance géométrique des directions actives avec les degrés 1, 3 et 5 reste une hypothèse à démontrer.

5. Fichiers de référence

- "matrices_completes_Eg_T2g_exactes.txt"
- "matrices_exactes_noyaux_cubiques_Eg_T2g.txt"
- "rapport_krylov_pbh_Eg_T2g_exact.txt"

Ces fichiers sont conservés dans le dépôt d'archives distinct.

6. Statut scientifique

- Les rangs de matrices sont rapportés comme résultats de calcul exact.
- Les contrôles de Krylov sont rapportés pour trois valeurs de (r).
- Le rang de Krylov pour tout (r) reste à établir.
- La réduction commune de rang 3 reste à certifier.
- L'interprétation géométrique en degrés 1, 3 et 5 reste ouverte.

Conclusion : ce document fixe l'énoncé et les résultats connus du Théorème 1, sans transformer les points encore ouverts en résultats démontrés.
