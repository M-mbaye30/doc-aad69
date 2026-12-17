---
title: Notations
weight: 2
---

# Notations

Symboles utilisés dans le programme, dans l'interface et dans cette documentation.

## Énoncés et cases

| Symbole | Sens | Voir |
| --- | --- | --- |
| $E_i$ | énoncé numéro $i$ (numérotation sur tout le corpus) | [L'énoncé élémentaire](../methode/enonce.md) |
| $E_\varphi$ | énoncé vide qui ouvre chaque discours (postulat 7) ; non stocké | [La relation binaire](../methode/relations.md) |
| Ø | case vide | |
| `*` | dans PP : complément direct, sans préposition | |
| ε | copule (être) dans V | |
| ε′ | copule d'un syntagme figé, en 1969 (« la cour martiale ») | |
| ε3 | appartenance à un ensemble, en 1969 | |
| A1, A2… | symbole de groupe : ensemble de termes coordonnés, en 1969 (choix V6 : écriture absente des deux ouvrages) | |
| X | terme vidé : sujet non exprimé (1972, p. 20-21), appliqué aux deux codages (V5) | |
| S | place d'une proposition dépendante dans l'énoncé qui la domine | |
| L, LS, U, DS, TL, TS, C, CS | codes des déterminants | [Cases D1 et D2](../methode/enonce.md#cases-d1-et-d2) |
| U1, U2 | « un X » et « l'autre X » | |
| F1 à F5 | forme du verbe en 1969 | [Case F](../methode/enonce.md#case-f) |
| `0004`… | forme du verbe en 1972 | |
| `x` | dans un code F de 1972 : valeur absente du tableau du manuel | |

## Relations

| Symbole | Sens |
| --- | --- |
| $\psi$ | opérateur ou connecteur quelconque |
| $E_i\ \psi\ E_j$ | relation de $E_i$ (dominant) vers $E_j$ (dépendant) |
| $\delta_1, \delta_2, \varphi_1 \ldots$ | opérateurs de 1969 |
| 01, 02… 99 | connecteurs de 1972 |
| `?[mot]` | en 1972 : mot de liaison absent de la table des connecteurs |

Liste complète : [Glossaire des relations](glossaire-relations.md).

## Comparaison et domaines

| Symbole | Sens | Voir |
| --- | --- | --- |
| $\pi$ | vecteur des cases identiques de deux énoncés | [Étape 4](../etapes/4-comparaison.md) |
| $p$ | proximité de deux énoncés | |
| $P$ | proximité corrigée par les énoncés intermédiaires | |
| $p_\alpha$ | borne (28 par défaut) | |
| $(E_i / E_j)\ \psi\ (E_k / E_m)$ | zone de similitude ou quadruplet | |
| `x1` | valeur neutralisée par l'annulation de la différence répétée | |
| $h$ | coefficient d'homogénéité (1972) | [Étape 5](../etapes/5-domaines.md) |
| $E_k \Rightarrow E_n$ | $E_n$ dépend de $E_k$ | [Étape 6](../etapes/6-relations-domaines.md) |
| $S \rightarrow S'$ | la séquence $S$ commande $S'$ | |
| $\oplus, \supset, \cap, \rightleftarrows, \parallel$ | relations entre domaines, 1969 | |
| IDORG, INCLU, INTER | relations entre domaines, 1972 | |
| H1, H2… | hyperdomaines | [Étape 7](../etapes/7-hyperdomaines.md) |
| G1, G2… | groupes du regroupement hiérarchique | [Étape 5](../etapes/5-domaines.md#regroupements-complément) |

## Identifiants des choix de reconstruction

| Préfixe | Domaine |
| --- | --- |
| V | décisions actées dans le document de suivi (voir [Choix d'adaptation et limites](../methode/choix-et-limites.md)) |
| RG | choix de reconstruction transversaux (même page) |
| I | pipeline et interface (I1 numérotation, I6 corrections, I7 anaphores) |
| AN | anaphores |
| E1-, E2-, E3- | choix d'extraction des étapes 1, 2 et 3 |
| G | règles Grew |
| LG | linguiste LLM |
| D | comparaison (étape 4) |
| C | chaînes et domaines de 1969 (étape 5) |
| T | domaines de 1972 (étape 5) |
| R | relations entre domaines (étape 6) |
| H | hyperdomaines (étape 7) |
