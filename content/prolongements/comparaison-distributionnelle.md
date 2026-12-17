---
title: Comparaison distributionnelle
weight: 1
---

# Comparaison avec la sémantique distributionnelle

> [!NOTE]
> **À venir.** Cette partie n'est pas encore implémentée. La page décrit ce qui est prévu.

## Question

L'AAD et la **sémantique distributionnelle** partent de la même idée : des mots qui apparaissent dans les mêmes contextes ont des sens proches. Elles ne la mettent pas en œuvre de la même façon.

| | AAD69 | Méthodes distributionnelles |
| --- | --- | --- |
| Unité comparée | l'énoncé, la relation entre énoncés | le mot |
| Contexte | les huit cases de l'énoncé | les mots voisins |
| Corpus | petit, homogène, produit dans les mêmes conditions | souvent très grand |
| Connaissance préalable | aucune | pour les modèles préentraînés, un très grand corpus extérieur |
| Résultat | domaines propres au corpus | similarité générale entre mots |

La comparaison cherche à savoir où les deux approches se rejoignent, où elles divergent, et ce que chacune saisit que l'autre ne saisit pas.

## Démarche prévue

1. **Formaliser** la formation des domaines comme un regroupement (*clustering*) d'énoncés ou de relations. La page [Regroupements](../etapes/5-domaines.md#regroupements-complément) en est une première forme.
2. **Remplacer** la proximité de Pêcheux, fondée sur l'identité des mots case par case, par une distance distributionnelle, en gardant le même regroupement. Distances envisagées : cooccurrences, plongements lexicaux (word2vec), plongements contextuels (CamemBERT).
3. **Comparer** les groupes obtenus aux domaines d'AAD69, avec des mesures d'accord entre deux regroupements : l'**ARI** (*Adjusted Rand Index*) et la **NMI** (*Normalized Mutual Information*).

## Questions ouvertes

- Corpus de référence pour la comparaison.
- Niveau de comparaison : mots dans une case, énoncés, ou relations.
