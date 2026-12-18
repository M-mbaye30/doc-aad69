---
title: 5. Domaines
weight: 5
---

# Étape 5 : domaines

<div class="fiche">

**Entrée** : zones de similitude · **Sortie** : domaines · **Page** : Domaines, Regroupements  
**Fichiers** : `modules/domaines.py` (1969), `modules/domaines1972.py` (1972), `modules/regroupements.py`

</div>

Un **domaine** rassemble des énoncés qui se substituent les uns aux autres d'une réalisation à l'autre. C'est le résultat central de la méthode. Les deux versions le construisent différemment.

{{% tabs %}}
{{% tab "1969 : chaînes" %}}

Le livre ne regroupe pas les zones une à une : il les enchaîne d'abord.

### Notions

| Notion | Définition | Exemple (p. 123) |
| --- | --- | --- |
| **chaîne** | suite de zones où la droite de l'une est la gauche de la suivante | $(31/57)\ \varphi_2\ (32/58)\ \delta_2\ (33/59)$ |
| **groupe opérateur** | suite des opérateurs d'une chaîne | $(\varphi_2, \delta_2)$ |
| **séquence** | une des deux lignes d'une chaîne | $(31, 32, 33)$ et $(57, 58, 59)$ |
| **catégorie** | ensemble des chaînes de même groupe opérateur | |
| **domaine** | dans une catégorie, chaînes homogènes entre elles (p. 104) | |

Une chaîne de $n$ opérateurs contient $n + 1$ couples d'énoncés.

### Homogénéité de deux chaînes (Alg. 4 et 5, p. 100-102)

Soit deux chaînes $C$ et $C'$ de même catégorie. Pour chaque paire de couples successifs, $(E_1/E_2)(E_5/E_6)$ dans $C$ et $(E_3/E_4)(E_7/E_8)$ dans $C'$, on calcule quatre valeurs :

$$
\begin{aligned}
P(I) &= P(E_1, E_3) + P(E_5, E_7) \\
P(II) &= P(E_1, E_4) + P(E_5, E_8) \\
P(III) &= P(E_2, E_3) + P(E_6, E_7) \\
P(IV) &= P(E_2, E_4) + P(E_6, E_8)
\end{aligned}
$$

La paire est homogène si **au moins une** des quatre valeurs dépasse la borne (28). Les deux chaînes sont homogènes si **toutes** leurs paires le sont.

### Construction des domaines

Dans chaque catégorie, deux chaînes homogènes sont reliées. Un domaine est un ensemble de chaînes reliées **de proche en proche** : si A est reliée à B et B à C, A, B et C forment un seul domaine.

### Choix de reconstruction

| Id | Choix | Raison |
| --- | --- | --- |
| C1 | Seules les chaînes **maximales** sont gardées | Deux zones qui s'enchaînent forment une seule chaîne, pas deux. C'est ce que fait l'annexe III (p. 124). |
| C2 | Homogénéité : **somme** de deux proximités | Le livre écrit des moyennes (p. 100). Or une moyenne de deux proximités ne dépasse jamais 28 : le test serait toujours négatif. Même choix que D1. |
| C3 | Domaine = chaînes reliées de proche en proche | Le texte ne tranche pas entre « reliées » et « toutes homogènes deux à deux ». L'annexe III (p. 125) tranche : elle met dans un même domaine deux chaînes sans séquence commune, reliées par une troisième. |
| C4 | Exception du $\delta_1$ final **non programmée** | Le livre (p. 102) admet que deux chaînes de catégories différentes soient homogènes si leurs groupes ne diffèrent que par un $\delta_1$ final (« le président » / « le président de la République »). |

Le critère d'homogénéité se choisit dans les réglages :

| Valeur | Critère | Source |
| --- | --- | --- |
| `alg5` (défaut) | test des quatre valeurs, ci-dessus | chapitre II, p. 100-102 |
| `sequence_commune` | les deux chaînes partagent une séquence | annexe III, p. 124 : « deux chaînes sont homogènes si elles comportent une séquence commune » |

{{% /tab %}}
{{% tab "1972 : transitivité" %}}

Le manuel regroupe directement des **relations** (§ 3.22, p. 44-45).

### Règle

Deux relations $R_1$ et $R_2$ appartiennent au même domaine si elles forment un quadruplet, ou s'il existe une relation $R_3$ qui forme un quadruplet avec chacune d'elles. Le manuel parle de **principe de transitivité**.

Le programme construit un graphe : les nœuds sont les relations, les arêtes sont les quadruplets. Un domaine est un ensemble de relations reliées dans ce graphe (une **composante connexe**).

### Coefficient d'homogénéité (p. 45)

Le manuel mesure l'homogénéité de tout le corpus par un coefficient :

$$h = \frac{\text{nombre de quadruplets formés}}{\text{nombre de paires de relations comparées}}$$

Les paires comparées sont celles dont les relations viennent de réalisations différentes. Les relations $\varphi_\alpha$ ne comptent pas, puisqu'elles ne peuvent pas former de quadruplet. $h = 1$ si chaque paire comparée forme un quadruplet : le corpus est alors homogène au maximum.

### Choix de reconstruction

| Id | Choix | Raison |
| --- | --- | --- |
| T1 | Transitivité **complète** | Pris à la lettre, le texte ne parle que d'un intermédiaire $R_3$, et le résultat dépendrait de l'ordre de traitement. |
| T2 | On regroupe des relations, pas des chaînes | Le tableau des domaines (p. 51) a une relation par ligne. |
| T3 | Dénominateur de $h$ = paires de relations de réalisations différentes | « le programme principal commence par comparer les relations binaires de chaque discours à celles de tous les autres discours » (p. 44). |

{{% /tab %}}
{{% /tabs %}}

## Regroupements (complément)

> [!NOTE]
> Ni le livre ni le manuel ne définissent de regroupement hiérarchique. Cette page est un **complément** du projet. Elle est construite sur deux notions du manuel : la proximité entre deux relations (le score de zone de l'étape 4) et la borne de 28.

La page **Regroupements** propose une **classification ascendante hiérarchique** (CAH) des relations : les deux relations les plus proches sont réunies d'abord, puis les groupes entre eux, jusqu'à n'en former qu'un. L'historique des fusions forme un arbre, le **dendrogramme**.

**Distance.** Seules les relations de même opérateur sont comparables. Pour deux relations comparables $a$ et $b$, de score de zone $s(a, b)$ :

$$d(a, b) = 56 - s(a, b)$$

56 est le score maximal d'une zone ($2 \times 28$). Deux relations identiques sont à distance 0.

**Distance entre deux groupes.** Elle se choisit dans la page :

| Lien | Distance entre deux groupes |
| --- | --- |
| simple (défaut) | la plus petite distance entre leurs relations |
| moyen | la moyenne des distances |
| complet | la plus grande distance |

**Couper l'arbre.** On coupe l'arbre au seuil $56 - \text{borne}$, soit 28 avec la borne par défaut : une distance inférieure au seuil équivaut à un score de zone supérieur à la borne. La borne peut être changée sur la page. Chaque groupe obtenu (G1, G2…) est traité comme un domaine.

**Comparer à la méthode.** Les groupes sont comparés aux domaines calculés par la méthode pour la même version, paire de relations par paire de relations : une paire est « commune » si les deux regroupements mettent ses deux relations ensemble. La page donne la précision, le rappel et le F1 de cet accord.
