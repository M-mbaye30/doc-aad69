---
title: Principe
weight: 1
---

# Principe de la méthode

L'AAD compare plusieurs réalisations d'un même discours, c'est-à-dire des textes produits dans les mêmes conditions (voir [Préparer un corpus](../demarrer/corpus.md)). Elle cherche, d'une réalisation à l'autre, les termes qui occupent la même place dans des constructions semblables, et qui peuvent donc **se substituer** l'un à l'autre. Ces substitutions dessinent des **domaines sémantiques** propres au corpus. Aucun dictionnaire ne les fixe à l'avance : c'est la comparaison qui les fait apparaître.

## Les deux phases

Le livre distingue deux phases.

- **Phase I, l'analyse linguistique.** Chaque discours est décomposé en énoncés élémentaires reliés entre eux. Chez Pêcheux, ce travail était fait à la main par un linguiste (manuel 1972, p. 13).
- **Phase II, le traitement automatique.** Les énoncés et leurs relations sont comparés d'une réalisation à l'autre, jusqu'aux domaines et aux hyperdomaines.

Dans AAD69, la phase I est aussi automatisée, avec Stanza, Grew et un LLM. L'analyste peut corriger chaque énoncé avant la phase II. Le schéma de la méthode de Pêcheux, avec ses notations, est sur la page [Formalisation](formalisation.md#vue-densemble).

## Les sept étapes

```mermaid
flowchart TD
    T[Texte brut] --> E1[1. Analyse syntaxique<br/>Stanza]
    E1 --> E2[2. Énoncés élémentaires<br/>Grew]
    E2 --> E3[3. Relations binaires]
    E3 --> E4[4. Comparaison<br/>zones de similitude]
    E4 --> E5[5. Domaines]
    E5 --> E6[6. Relations entre domaines]
    E6 --> E7[7. Hyperdomaines]
    CSV[Tableaux CSV] -.-> E4
    CONLL[CoNLL-U] -.-> E2
```

| Étape | Phase | Entrée | Sortie |
| --- | --- | --- | --- |
| [1. Analyse syntaxique](../etapes/1-analyse.md) | I | texte brut | phrases analysées (CoNLL-U) |
| [2. Énoncés élémentaires](../etapes/2-enonces.md) | I | phrases analysées | énoncés à 8 cases |
| [3. Relations binaires](../etapes/3-relations.md) | I | énoncés | relations $E_i\ \psi\ E_j$ |
| [4. Comparaison](../etapes/4-comparaison.md) | II | relations de réalisations différentes | zones de similitude |
| [5. Domaines](../etapes/5-domaines.md) | II | zones | domaines |
| [6. Relations entre domaines](../etapes/6-relations-domaines.md) | II | domaines | inclusions, intersections, dépendances |
| [7. Hyperdomaines](../etapes/7-hyperdomaines.md) | II | relations entre domaines | groupes de domaines |

## Numérotation des énoncés

Les énoncés sont numérotés sur **tout le corpus**, sans recommencer à chaque réalisation, comme dans le tableau p. 51 du manuel. Un numéro désigne donc un seul énoncé, quelle que soit sa réalisation.
