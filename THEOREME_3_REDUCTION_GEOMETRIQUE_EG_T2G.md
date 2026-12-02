Théorème 3 — Réduction géométrique dans les secteurs Eg et T2g

1. Cadre géométrique

On considère le cube de référence :

[
\Omega=[-1/2,1/2]^3.
]

Les espaces étudiés sont les secteurs (E_g) et (T_{2g}), de dimensions respectives 20 et 39.

Les champs vectoriels sont décomposés en deux familles :

- les champs à divergence nulle ;
- les relèvements scalaires, construits à partir de polynômes.

Cette décomposition permet de distinguer géométriquement les directions inactives et les directions sur lesquelles intervient la contribution (K_d).

2. Construction des relèvements scalaires

Pour un polynôme homogène (p) de degré (d), on définit :

[
U_p(x,y,z)=\frac{(xp,yp,zp)}{d+3}.
]

On obtient exactement :

[
\operatorname{div}(U_p)=p.
]

En effet :

[
\operatorname{div}(xp,yp,zp)
=3p+x\partial_xp+y\partial_yp+z\partial_zp.
]

Par l'identité d'Euler pour les polynômes homogènes :

[
x\partial_xp+y\partial_yp+z\partial_zp=dp.
]

Ainsi :

[
\operatorname{div}(U_p)=\frac{d+3}{d+3}p=p.
]

Cette construction fournit un relèvement explicite de chaque polynôme scalaire homogène.

3. Décomposition des espaces

Les dimensions rapportées dans les bases géométriques sont :

Secteur| Dimension totale| Divergence nulle| Relèvements scalaires
Eg| 20| 14| 6
T2g| 39| 30| 9

La décomposition est donc :

[
E_g=E_g^{\mathrm{div}=0}\oplus E_g^{\mathrm{rel}},
]

[
T_{2g}=T_{2g}^{\mathrm{div}=0}\oplus T_{2g}^{\mathrm{rel}}.
]

Les dimensions des deux composantes sont celles indiquées dans le tableau.

4. Répartition par degrés

Les dimensions des familles homogènes sont rapportées comme suit :

Degré| Eg| T2g
1| 2| 3
3| 4| 9
5| 8| 18
Total| 14| 30

Cette répartition décrit les dimensions des familles considérées dans la construction géométrique.

Elle ne prouve pas, à elle seule, que les directions actives de (K_d) correspondent exactement à trois modes de degrés 1, 3 et 5.

Cette dernière interprétation reste une hypothèse géométrique à établir.

5. Structure de la contribution dépendant du paramètre

Dans les bases adaptées à la décomposition géométrique, les formes rapportées de (K_d) sont :

[
K_{d,E}=
\begin{pmatrix}
0_{14} & 0\
0 & D_6
\end{pmatrix},
]

et

[
K_{d,T}=
\begin{pmatrix}
0_{30} & 0\
0 & D_9
\end{pmatrix}.
]

Les blocs nuls correspondent aux sous-espaces de divergence nulle.

Les blocs (D_6) et (D_9) agissent sur les espaces de relèvements scalaires.

Cette structure est cohérente avec les rangs rapportés :

[
\operatorname{rang}(K_{d,E})=6,
\qquad
\operatorname{rang}(K_{d,T})=9.
]

Les identités matricielles exactes et les matrices de changement de base constituent les certificats à consulter pour valider cette représentation.

6. Portée et limites

Le présent théorème concerne la décomposition géométrique des espaces et la localisation de l'action de (K_d).

Il doit être distingué du Théorème 4, qui concerne une réduction algébrique par congruence.

En particulier :

- la décomposition géométrique ne démontre pas automatiquement une congruence en blocs répétés ;
- la réduction commune à trois dimensions actives n'est pas établie par les seules dimensions 6 et 9 ;
- l'identification des directions actives avec les degrés 1, 3 et 5 reste à démontrer.

7. Fichiers de référence

Les fichiers sources sont conservés dans le dépôt d'archives distinct :

- "matrices_completes_Eg_T2g_exactes.txt"
- "matrices_exactes_noyaux_cubiques_Eg_T2g.txt"
- "rapport_krylov_pbh_Eg_T2g_exact.txt"

Les bases adaptées et les identités de décomposition doivent être vérifiées dans ces sources.

8. Statut scientifique

- La construction (U_p) et l'identité de divergence sont démontrées algébriquement.
- Les dimensions 14+6 et 30+9 sont rapportées dans les bases géométriques.
- La structure par blocs de (K_d) est rapportée et doit être rattachée à ses certificats matriciels.
- La correspondance avec trois directions actives de degrés 1, 3 et 5 reste ouverte.

Conclusion : le Théorème 3 décrit la réduction géométrique des secteurs (E_g) et (T_{2g}) par séparation des champs à divergence nulle et des relèvements scalaires. Il ne doit pas être confondu avec la réduction par congruence du Théorème 4.
