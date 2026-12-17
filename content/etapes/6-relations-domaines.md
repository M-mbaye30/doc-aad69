---
title: 6. Relations entre domaines
weight: 6
---

# Étape 6 : relations entre domaines

<div class="fiche">

**Entrée** : domaines et graphe des relations · **Sortie** : une relation pour chaque paire de domaines · **Page** : Entre domaines  
**Fichier** : `modules/relations_domaines.py`

</div>

Cette étape situe les domaines les uns par rapport aux autres : ont-ils des points de départ communs ? L'un commande-t-il l'autre dans les discours ?

## Notions

| Notion | Définition |
| --- | --- |
| **dépendance** | $E_n$ dépend de $E_k$, noté $E_k \Rightarrow E_n$, s'il existe une suite de relations qui mène de $E_k$ à $E_n$ dans le graphe d'un discours (p. 104) |
| **origine** d'une séquence | son premier énoncé, « l'énoncé placé à gauche » (p. 106) |
| **commander** | une séquence $S$ commande une séquence $S'$ ($S \rightarrow S'$) si l'origine de $S'$ dépend de l'origine de $S$ |
| **origines** d'un domaine | l'ensemble des origines de ses séquences |

En 1969, les origines d'un domaine sont les énoncés en position 1 de ses chaînes. En 1972, ce sont les énoncés de gauche de ses relations.

## Relations calculées

{{% tabs %}}
{{% tab "1969" %}}

Les relations sont testées dans l'ordre de l'Alg. 7 (p. 106-107) ; la première qui s'applique est retenue. On note $O_x$ et $O_y$ les origines des domaines $D_x$ et $D_y$.

**1. Les origines se recoupent.**

| Relation | Notation | Condition |
| --- | --- | --- |
| origines communes | $D_x \oplus D_y$ | $O_x = O_y$ |
| inclusion | $D_x \supset D_y$ | $O_y \subset O_x$ |
| intersection | $D_x \cap D_y$ | $O_x \cap O_y \neq \emptyset$, sans inclusion |

**2. Les origines sont disjointes.** On regarde alors si l'un des domaines commande l'autre.

| Relation | Notation | Condition |
| --- | --- | --- |
| réciproque | $D_x \rightleftarrows D_y$ | chacun commande des séquences de l'autre |
| disjoints | $D_x \parallel D_y$ | aucun ne commande l'autre |
| dépendance | DEP1 à DEP4 | un seul des deux commande l'autre |

Les quatre degrés de dépendance croisent deux questions :

| | toute séquence de $D_y$ dépend de $D_x$ | pas toutes |
| --- | --- | --- |
| **toute** séquence de $D_x$ commande une séquence de $D_y$ | DEP1 | DEP2 |
| **certaines** séquences de $D_x$ seulement | DEP3 | DEP4 |

{{% /tab %}}
{{% tab "1972" %}}

Manuel, § 3.313, p. 49-50.

| Relation | Condition |
| --- | --- |
| IDORG | origines identiques |
| $D_j$ INCLU $D_i$ | toutes les origines de $D_j$ sont parmi celles de $D_i$ |
| INTER | intersection non vide |
| dépendance possible | origines disjointes, et au moins une origine de l'un commande une origine de l'autre ; elle peut être réciproque |
| aucune | origines disjointes, sans dépendance |

Le manuel ne donne pas de degré de dépendance : ce calcul est, selon lui, « actuellement à l'étude ».

{{% /tab %}}
{{% /tabs %}}

## Choix de reconstruction

| Id | Choix | Raison |
| --- | --- | --- |
| R1 | La dépendance explore **tous** les chemins du graphe | L'organigramme de l'Alg. 6 (p. 105), lu à la lettre, ne suit qu'une branche. |
| R2 | $\varphi_\alpha$ est exclu du graphe | C'est une relation d'ordre, pas une dépendance. |
| R3 | Origines = énoncés de gauche | « Commander » ne dépend que de l'origine : quantifier sur les séquences revient à quantifier sur leurs origines. |
| R4 | Dépendance testée dans les deux sens ; si seul $D_y$ commande $D_x$, on écrit « y DEPk x » | Les quatre flèches du livre sont peu lisibles sur le scan : elles sont nommées DEP1 à DEP4 d'après leurs définitions. |
| R5 | En 1972, « dépendance possible » sans degré | Le manuel ne définit pas de degré. |
| R6 | Un graphe partiel donne un résultat partiel | Avec des tableaux incomplets (comme celui de la p. 51 du manuel), certaines dépendances manquent. |
