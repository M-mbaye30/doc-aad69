---
title: 4. Comparaison
weight: 4
---

# Étape 4 : comparaison et zones de similitude

<div class="fiche">

**Entrée** : énoncés et relations de tout le corpus · **Sortie** : zones de similitude · **Page** : Comparaison  
**Fichier** : `modules/comparaison.py`

</div>

C'est la première étape automatique chez Pêcheux. Elle cherche, d'une réalisation à l'autre, des paires de relations construites de la même façon et dont les énoncés se ressemblent. Ces paires sont les **zones de similitude** (1969), que le manuel appelle **quadruplets** (1972) : deux relations, donc quatre énoncés.

La procédure est la même pour les deux versions.

## 1. Comparer deux énoncés

### Vecteur π (Alg. 1, p. 89)

Pour deux énoncés $E_i$ et $E_j$, le **vecteur** $\pi$ note, case par case, si les deux énoncés ont la même valeur :

$$\pi(E_i, E_j) = (\pi_1, \ldots, \pi_8) \qquad \pi_c = \begin{cases} 1 & \text{si la case } c \text{ est identique} \\ 0 & \text{sinon} \end{cases}$$

### Proximité p (p. 92)

La **proximité** $p$ additionne les poids des cases identiques :

$$p(E_i, E_j) = \sum_{c=1}^{8} \pi_c \cdot w_c$$

Les poids $w_c$ sont ceux du livre (p. 92, note 1) :

| | F | D1 | N1 | V | ADV | PP | D2 | N2/3 | Total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| même valeur | 3 | 2 | 5 | 5 | 3 | 3 | 2 | 5 | **28** |
| deux cases vides (Ø) | 0 | 1 | 0 | 0 | 1 | 1 | 1 | 1 | |

Deux cas particuliers :

- deux cases **vides** rapportent le poids de la deuxième ligne ;
- deux **copules** identiques dans V (ε) rapportent 2 au lieu de 5.

Une proximité vaut donc au plus 28, quand les huit cases sont identiques.

### Proximité corrigée P (Alg. 2, p. 93)

L'algorithme 2 corrige $p$ en passant par un énoncé intermédiaire $E_x$ :

$$P(E_i, E_j) = \max\Big(p(E_i, E_j),\ \max_{x}\ \frac{p(E_i, E_x) + p(E_x, E_j)}{2}\Big)$$

Cet algorithme est **désactivé par défaut** (choix D3) : $P = p$.

## 2. Former une zone

Deux relations $E_i\ \psi\ E_k$ et $E_j\ \psi\ E_m$ forment une zone si :

1. elles ont le **même opérateur** $\psi$ ;
2. elles viennent de **deux réalisations différentes** du discours : ce sont deux occurrences de la même construction, dans deux textes du corpus ;
3. leurs énoncés de gauche, puis leurs énoncés de droite, sont assez proches :

$$P_1 + P_2 > 28 \qquad \text{avec } P_1 = P(E_i, E_j) \text{ et } P_2 = P(E_k, E_m)$$

On écrit la zone $(E_i / E_j)\ \psi\ (E_k / E_m)$.

**Exemple** (livre, annexe III) : $P_1 = 13$ et $P_2 = 20$ donnent $33 > 28$ : la zone est retenue.

### Annulation de la différence répétée (Remarque 1, p. 97)

Si les deux énoncés de gauche s'opposent déjà sur une paire de valeurs (par exemple *roi* / *reine*), la même opposition à droite ne doit pas compter une seconde fois comme différence. Le programme remplace alors ces deux valeurs par un même symbole, `x1`, dans les énoncés de droite, avant de calculer $P_2$.

## Choix de reconstruction

| Id | Choix | Raison |
| --- | --- | --- |
| D1 | **Somme** $P_1 + P_2$, pas la moyenne | Le chapitre II écrit $(P_1 + P_2)/2 > p_\alpha$, mais l'annexe III calcule $13 + 20 = 33 > 28$. Seule la somme reproduit l'exemple. |
| D2 | Poids de la p. 92 tels quels | Ils retrouvent 7 des 9 proximités de l'annexe III. Pour les deux autres, ils donnent 13 où le livre écrit 12, sans changer aucune zone. |
| D3 | Alg. 2 désactivé | L'annexe III dit l'avoir « négligé », les calculs étant faits à la main. |
| D4 | Borne = 28 | Valeur de l'annexe III, « la demi-somme des poids maximum de deux couples d'énoncés ». |
| D5 | `*` dans PP compte comme une valeur identique (poids 3) | Nécessaire pour retrouver $p(32, 58) = 20$. |
| D6 | Annulation de la différence répétée activée | Elle fait partie de l'Alg. 3, et l'annexe III ne dit pas l'avoir omise. |
| D7 | Seulement des réalisations différentes | Ce sont les écarts d'une réalisation à l'autre qui font apparaître les substitutions. Deux relations d'un même texte ne sont pas comparées. |
| D8 | $\varphi_\alpha$ ne forme pas de zone | C'est un ordre, pas une dépendance. |

Les poids, la borne, D1, D3, D6 et D8 se changent dans les [réglages](../interface/reglages.md).
