---
title: La relation binaire
weight: 3
---

# La relation binaire

Une **relation binaire** relie deux énoncés d'une même réalisation : un énoncé **dominant** $E_i$ et un énoncé **dépendant** $E_j$. On l'écrit

$$E_i\ \psi\ E_j$$

où $\psi$ est l'**opérateur** (1969) ou le **connecteur** (1972) qui dit de quelle relation il s'agit (livre, annexe V, § 9).

Exemple : « Le facteur qui était pressé perdit une lettre » donne deux énoncés, $E_1$ = *facteur perdre lettre* et $E_2$ = *facteur être pressé*. $E_2$ détermine le sujet de $E_1$. On note $E_1\ \delta_1\ E_2$ en 1969, $E_1\ 01\ E_2$ en 1972.

## Les deux notations

| | <span class="v69">1969</span> | <span class="v72">1972</span> |
| --- | --- | --- |
| Symboles | lettres grecques : $\delta_1, \delta_2, \varphi_1 \ldots \varphi_5, \varphi_\alpha$ | nombres à deux chiffres : 01, 02, 05… 99 |
| Source | livre, annexe I, p. 115 | manuel, annexe 2, p. 54 |
| Liste | courte, propre au corpus d'Alice | longue, organisée par familles de connecteurs |

Le tableau complet des codes est dans le [glossaire des relations](../reference/glossaire-relations.md).

> [!NOTE]
> La numérotation des $\varphi$ n'est pas fixe dans le livre. Au chapitre I, elle change d'un exemple à l'autre ($\varphi_1$ = « soudain » p. 76, « puisque » p. 79). Le programme suit l'annexe I, qui est sa référence.

## Dans les fichiers

Dans les tableaux CSV et dans le code, les opérateurs de 1969 s'écrivent sans lettres grecques :

| Code | Symbole | Code | Symbole |
| --- | --- | --- | --- |
| `d1` | $\delta_1$ | `phi4` | $\varphi_4$ |
| `d2` | $\delta_2$ | `phi5` | $\varphi_5$ |
| `phi0` | $\varphi_0$ | `phi6` | $\varphi_6$ |
| `phi1` | $\varphi_1$ | `phi_alpha` | $\varphi_\alpha$ |
| `phi2` | $\varphi_2$ | `alpha` | $\alpha$ |
| `phi3` | $\varphi_3$ | | |

Les connecteurs de 1972 s'écrivent tels quels (`01`, `22`…).

## Relations ajoutées par saturation

### Le problème

Le programme ne garde pas l'arbre de chaque phrase : il garde une **liste de relations binaires**, sans ordre. Pêcheux pose que cette liste doit suffire à reconstruire toute la structure du discours (postulats 8 à 12, p. 66-69). Or deux informations ne se lisent dans aucune relation prise isolément :

- **l'ordre** de deux énoncés qui dépendent du même énoncé ;
- **le partage d'un sujet** entre deux verbes coordonnés.

La **saturation** consiste à ajouter les relations qui portent ces informations (structure S3, p. 60-64 ; p. 82). Une liste ainsi complétée est dite **saturée**.

### Cas 1 : l'ordre des dépendants (φα)

Quand plusieurs énoncés dépendent directement d'un même énoncé, le programme les range dans l'ordre du texte et relie chaque énoncé au suivant par $\varphi_\alpha$.

Exemple : « Le facteur qui était pressé perdit une lettre qui venait de loin. »

| Relation | Origine |
| --- | --- |
| $E_1$ δ1 $E_2$ : (facteur perdre \* lettre) δ1 (facteur être \* pressé) | lue dans la phrase |
| $E_1$ δ2 $E_3$ : (facteur perdre \* lettre) δ2 (lettre venir de loin) | lue dans la phrase |
| $E_2$ φα $E_3$ | **ajoutée par saturation** |

Avec trois dépendants $A$, $B$ et $C$, le programme ajoute $A$ φα $B$ et $B$ φα $C$ : chaque énoncé est relié au suivant, pas à tous les autres.

### Cas 2 : le sujet partagé

Quand deux verbes coordonnés ont le même sujet, ce qui précise ce sujet vaut pour les deux verbes. Le livre le note sur chacun (p. 82).

Exemple (texte d'Alice) : « Le Valet de Cœur était enchaîné et encadré de deux soldats. »

| Relation | Origine |
| --- | --- |
| (valet enchaîner) φ3 (valet encadrer de deux soldat) | lue dans la phrase : « et » |
| (valet enchaîner) δ1 (valet ε de Cœur) | lue dans la phrase : « de Cœur » précise le sujet |
| (valet encadrer de deux soldat) δ1 (valet ε de Cœur) | **ajoutée par saturation** |

Sans la troisième relation, « de Cœur » ne serait rattaché qu'au premier verbe.

### Dans le programme

| | <span class="v69">1969</span> | <span class="v72">1972</span> |
| --- | --- | --- |
| Ordre des dépendants | φα | non noté : le manuel n'a pas de connecteur d'ordre |
| Sujet partagé | δ1 | 01 |

Les relations ajoutées par saturation sont marquées `saturation = oui` dans les tables et dans l'export. La marque ne change rien au calcul : elle permet de distinguer ce que la phrase dit de ce que le programme a complété.

$\varphi_\alpha$ n'étant pas une dépendance, il ne forme pas de zone de similitude (choix D8) et n'entre pas dans les dépendances entre domaines (choix R2). Voir aussi le [glossaire](../reference/glossaire-relations.md#φα-la-relation-dordre).

## L'énoncé vide $E_\varphi$

Le livre ouvre chaque réalisation par un énoncé vide, le blanc sémantique qui la sépare des autres : $E_\varphi\ \varphi_0\ E_1$ (postulat 7, p. 66). Le programme ne stocke pas cet énoncé. Ses huit cases vides seraient identiques d'une réalisation à l'autre et créeraient de fausses ressemblances à l'étape 4. On considère seulement que le premier énoncé de chaque réalisation en dépend.
