---
title: La relation binaire
weight: 3
---

# La relation binaire

Une **relation binaire** relie deux énoncés d'un même discours : un énoncé **dominant** $E_i$ et un énoncé **dépendant** $E_j$. On l'écrit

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

Certaines relations ne se lisent pas directement dans la phrase : le livre demande de les ajouter (p. 62-63 et 82). C'est la **saturation**. Deux cas sont traités :

- l'ordre $\varphi_\alpha$ entre les énoncés qui dépendent d'un même énoncé ;
- le sujet partagé par des verbes coordonnés.

Ces relations sont marquées `saturation = oui`. La marque ne change pas la relation elle-même : elle sert à la vérification.

## L'énoncé vide $E_\varphi$

Le livre ouvre chaque discours par un énoncé vide : $E_\varphi\ \varphi_0\ E_1$ (postulat 7, p. 66). Le programme ne stocke pas cet énoncé. Ses huit cases vides seraient identiques d'un discours à l'autre et créeraient de fausses ressemblances à l'étape 4. On considère seulement que le premier énoncé de chaque discours en dépend.
