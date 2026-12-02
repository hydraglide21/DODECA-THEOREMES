Théorème 4 — Réduction par congruence dans les secteurs Eg et T2g

1. Objet

On étudie les matrices exactes (K_{d,E}) et (K_{d,T}), associées respectivement aux secteurs (E_g) et (T_{2g}).

Le but est de rechercher des changements de base rationnels inversibles qui mettent ces matrices sous forme de blocs répétés.

Cette réduction est une transformation algébrique par congruence :

[
A\longmapsto S^TAS.
]

Elle est distincte de la décomposition géométrique du Théorème 3.

2. Réduction du secteur T2g

On considère une matrice rationnelle inversible :

[
S_T\in M_{39}(\mathbb Q).
]

Le déterminant rapporté est :

[
\det(S_T)=\frac{3}{128}\ne0.
]

La congruence rapportée pour la contribution (K_{d,T}) est :

[
S_T^T K_{d,T}S_T

I_3\otimes K_{d,T,13}.
]

Ici :

- (I_3) est la matrice identité d'ordre 3 ;
- (K_{d,T,13}) est une matrice réduite d'ordre 13 ;
- (\otimes) désigne le produit de Kronecker.

La matrice initiale de dimension 39 est donc représentée par trois blocs identiques de dimension 13.

Les rangs rapportés sont :

[
\operatorname{rang}(K_{d,T})=9,
]

[
\operatorname{rang}(K_{d,T,13})=3.
]

L'identité de congruence et l'inversibilité de (S_T) constituent les éléments centraux du certificat à conserver.

3. Réduction du secteur Eg

On considère une matrice rationnelle inversible :

[
S_E\in M_{20}(\mathbb Q).
]

Le déterminant rapporté est :

[
\det(S_E)=-\frac18\ne0.
]

La forme de congruence rapportée est :

[
S_E^TAS_E=H_E\otimes A_{E,10},
]

avec :

[
H_E=
\begin{pmatrix}
1&0\
0&3
\end{pmatrix}.
]

La matrice initiale de dimension 20 est ainsi ramenée à une matrice réduite de dimension 10, avec deux blocs pondérés.

Pour la contribution (K_{d,E}), le rang initial rapporté est 6.

Si la congruence précédente s'applique exactement à (K_{d,E}), elle implique une matrice réduite de rang 3.

Les coefficients détaillés de (S_E) et de (K_{d,E,10}) doivent toutefois être associés au certificat avant de considérer cette réduction comme entièrement vérifiée.

4. Invariance du rang par congruence

Soit (S) une matrice carrée inversible.

Alors :

[
\operatorname{rang}(S^TAS)=\operatorname{rang}(A).
]

En effet, la multiplication à gauche par (S^T) et à droite par (S) ne modifie pas le rang.

Cette propriété explique pourquoi les rangs des matrices initiales et réduites doivent être compatibles avec les identités de congruence.

5. Distinction avec le Théorème 3

Les deux théorèmes ne décrivent pas la même opération.

Théorème 3 — Réduction géométrique :

- décomposition en sous-espaces ;
- séparation des champs à divergence nulle et des relèvements scalaires ;
- interprétation géométrique des directions actives.

Théorème 4 — Réduction par congruence :

- changement de base rationnel ;
- identité (S^TAS) ;
- apparition de blocs répétés ou pondérés ;
- réduction algébrique de la taille des matrices.

Une réduction géométrique ne prouve pas automatiquement une identité de congruence.

6. Portée et limites

Les identités de congruence rapportées concernent principalement (K_d).

Elles ne suffisent pas à démontrer que toutes les matrices (M), (K_0) et (K_d) se réduisent simultanément sous la même transformation.

Toute affirmation de réduction simultanée exige des identités exactes supplémentaires.

Il faut également distinguer :

- l'identité de congruence ;
- l'inversibilité du changement de base ;
- la réduction du rang ;
- l'interprétation physique ou géométrique des blocs répétés.

7. Fichiers et certificats de référence

Les matrices sources sont conservées dans le dépôt d'archives distinct :

- "matrices_completes_Eg_T2g_exactes.txt"
- "matrices_exactes_noyaux_cubiques_Eg_T2g.txt"

Les matrices (S_T), (S_E) et les matrices réduites doivent être conservées avec leurs coefficients rationnels exacts et leurs certificats de vérification.

8. Statut scientifique

- T2g : identité de congruence et déterminant de (S_T) rapportés comme résultats exacts ; certificat détaillé à joindre.
- Eg : forme de congruence et déterminant de (S_E) rapportés ; coefficients et certificat détaillé à compléter.
- Réduction simultanée de toutes les matrices : non établie ici.
- Interprétation géométrique des blocs répétés : à étudier séparément.

Conclusion : le Théorème 4 formalise la réduction algébrique par congruence des matrices des secteurs (E_g) et (T_{2g}), en distinguant les identités rapportées des certificats encore à compléter.
