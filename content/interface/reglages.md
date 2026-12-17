---
title: Réglages
weight: 2
---

# Réglages

Les réglages pilotent la phase II (étapes 4 à 7) et quelques choix d'extraction. Les valeurs par défaut reproduisent les exemples de Pêcheux (annexe III du livre, tableau p. 51 du manuel), **sauf une** : les termes coordonnés en 1969 (voir plus bas). Le bouton « Réglages du livre » rétablit les valeurs par défaut.

Le panneau s'ouvre avec le lien **Réglages modifiés (n)** du bandeau, où n est le nombre d'écarts au livre. Chaque réglage y est accompagné de son explication et des choix de reconstruction qui le justifient (D1, C2…).

![Panneau des réglages](images/interface/reglages.png)

## Liste

| Réglage | Défaut | Autres valeurs | Choix | Étape |
| --- | --- | --- | --- | --- |
| Poids des cases | p. 92 | modifiables case par case | D2, D5 | [4](../etapes/4-comparaison.md) |
| Borne $p_\alpha$ | 28 | tout nombre | D4 | 4, 5 |
| Somme ou moyenne | somme | moyenne | D1, C2 | 4, 5 |
| Alg. 2 (énoncés intermédiaires) | désactivé | activé | D3 | 4 |
| Annulation de la différence répétée | activée | désactivée | D6 | 4 |
| Exclure $\varphi_\alpha$ | oui | non | D8, R2 | 4, 6 |
| Homogénéité des chaînes (1969) | `alg5` | `sequence_commune` | C3 | [5](../etapes/5-domaines.md) |
| Rétablir les anaphores | oui | non | AN1 | [1](../etapes/1-analyse.md) |
| Termes coordonnés en 1969 | séparés | ensemble | LG6 | [2](../etapes/2-enonces.md) |
| Hyperdomaines en 1972 | oui | non | H2 | [7](../etapes/7-hyperdomaines.md) |

## Détail

**Poids des cases.** Les pondérations de la p. 92, que Pêcheux dit « provisoires ». Deux cases vides valent 1, sauf F, N1 et V qui valent 0. Deux copules ε valent 2. `*` compte comme une valeur ordinaire de PP (poids 3).

**Somme ou moyenne.** Le chapitre II écrit la moyenne, $(P_1 + P_2)/2 > p_\alpha$ ; l'annexe III calcule la somme ($13 + 20 = 33 > 28$). Seule la somme reproduit le livre. Avec la moyenne et une borne de 28, aucune zone ne peut être formée.

**Termes coordonnés en 1969.** « séparés » : un énoncé par terme, comme en 1972 (manuel § 3.1423). C'est un choix de l'équipe, pour que les deux versions soient comparables. « ensemble » : un symbole A1 et des énoncés d'appartenance ε3, comme dans l'annexe I. La valeur du livre est donc « ensemble », et la valeur par défaut « séparés » compte comme un écart : c'est pourquoi le bandeau affiche **Réglages modifiés (1)** dès l'ouverture. La question reste ouverte.

## Écarts au livre

Tout réglage différent de la valeur par défaut est un **écart au livre**. La page **Journal** et le fichier `journal.md` de l'export listent chaque écart, avec la valeur du livre, la valeur choisie et l'explication. Une analyse peut donc toujours être refaite à l'identique, ou comparée aux exemples de Pêcheux.
