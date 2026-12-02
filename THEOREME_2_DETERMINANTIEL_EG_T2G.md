Théorème 2 — Résultat déterminantiel dans les secteurs Eg et T2g

1. Cadre

On considère les deux secteurs (E_g) et (T_{2g}), avec leurs matrices exactes :

- (E_g) : dimension 20 ;
- (T_{2g}) : dimension 39.

On introduit le pinceau de matrices :

[
P(\lambda,r)=K_0+rK_d-\lambda M.
]

Les matrices sont partitionnées en blocs actifs et complémentaires :

- (E_g) : partition (14+6) ;
- (T_{2g}) : partition (30+9).

Les polynômes (F) et (G) désignent les polynômes associés à la réduction déterminantielle utilisée dans les calculs archivés.

2. Résultat déterminantiel dans Eg

Le résultat rapporté dans le fichier exact est :

[
\operatorname{Res}{\lambda}(F,G)
=c_E H{30}^{,2},
]

où (c_E) est une constante non nulle et (H_{30}) est un polynôme irréductible de degré 30.

Le polynôme (H_{30}) possède exactement 7 racines réelles positives.

Pour chaque racine (\alpha) considérée dans le corps (\mathbb Q(\alpha)), les calculs de sous-résultants rapportent :

[
\deg\gcd(F,G)=1,
]

[
\deg\gcd(F,G')=1,
]

[
\gcd(F,G'')=1,
]

[
\gcd(G,F')=1.
]

Le facteur commun est donc linéaire. Il est simple dans (F) et intervient avec multiplicité 2 dans (G).

Au niveau du déterminant du pinceau, le résultat rapporté est :

[
\det P(\lambda,r)=c'_E F(\lambda,r)^2,
]

avec (c'_E\ne 0).

3. Résultat déterminantiel dans T2g

Le résultat rapporté dans le fichier exact est :

[
\operatorname{Res}{\lambda}(F,G)
=c_T H{39}^{,3},
]

où (c_T) est une constante non nulle et (H_{39}) est un polynôme irréductible de degré 39.

Le polynôme (H_{39}) possède exactement 16 racines réelles positives.

Pour chaque racine (\alpha) considérée dans le corps (\mathbb Q(\alpha)), les calculs de sous-résultants rapportent :

[
\deg\gcd(F,G)=1,
]

[
\deg\gcd(F,G')=1,
]

[
\deg\gcd(F,G'')=1,
]

[
\gcd(F,G''')=1,
]

[
\gcd(G,F')=1.
]

Le facteur commun est linéaire. Il est simple dans (F) et intervient avec multiplicité 3 dans (G).

Au niveau du déterminant du pinceau, le résultat rapporté est :

[
\det P(\lambda,r)=c'_T F(\lambda,r)^3,
]

avec (c'_T\ne 0).

4. Portée du théorème

Ce résultat concerne les identités déterminantielles et les propriétés des polynômes associés.

Il ne démontre pas, à lui seul :

- la divisibilité entrée par entrée du numérateur matriciel de Schur ;
- l'annulation de toutes les entrées de ce numérateur sur les racines ;
- la régularité matricielle du complément de Schur ;
- les rangs et les noyaux de la matrice complète aux racines ;
- l'absence de couplages hors diagonale.

Ces propriétés relèvent d'une étude matricielle complémentaire et ne doivent pas être confondues avec le présent théorème.

5. Fichiers de référence

Les fichiers sources sont conservés dans le dépôt d'archives distinct :

- "RESULTANT_SCHUR_EG_V10_EXACT.txt"
- "RESULTANT_SCHUR_T2G_V10_EXACT.txt"
- "matrices_completes_Eg_T2g_exactes.txt"

6. Statut scientifique

Les factorisations de résultants, les irréductibilités, les nombres de racines positives et les résultats de sous-résultants sont rapportés dans les fichiers de calcul exacts.

Le présent document en fixe la formulation mathématique.

Les certificats détaillés doivent être consultés dans les fichiers sources avant toute validation indépendante de chaque affirmation.

Conclusion : le Théorème 2 porte sur la structure déterminantielle des secteurs (E_g) et (T_{2g}). Il est distinct du Théorème 1 consacré aux rangs réduits et aux contrôles de Krylov.
