---
title: Accueil
weight: 1
---

# AAD69

AAD69 est une réimplémentation en Python de l'**analyse automatique du discours** (AAD) de Michel Pêcheux. Le programme part de textes français et calcule toutes les étapes de la méthode, jusqu'aux domaines sémantiques et aux hyperdomaines. Les résultats se consultent dans une interface web locale.

La méthode est décrite dans deux textes, qui servent de référence à tout le projet :

| Abréviation | Référence |
| --- | --- |
| **le livre**, <span class="v69">1969</span> | Michel Pêcheux, *Analyse automatique du discours*, Paris, Dunod, 1969. |
| **le manuel**, <span class="v72">1972</span> | Claudine Haroche et Michel Pêcheux, *Manuel pour l'utilisation de la méthode d'analyse automatique du discours (AAD)*, T.A. Informations, 1972, n° 1. |

Le livre et le manuel ne codent pas les énoncés de la même façon. L'application produit donc deux sorties à partir du même corpus : une sortie 1969 et une sortie 1972.

## Contenu de cette documentation

| Section | Pour |
| --- | --- |
| [Démarrer](demarrer/installation.md) | installer le programme, le lancer, préparer un corpus |
| [La méthode](methode/principe.md) | comprendre les notions de Pêcheux utilisées dans le programme |
| [Formalisation](methode/formalisation.md) | la formalisation d'ensemble de la méthode, du procès de langage aux hyperdomaines |
| [Les étapes](etapes/1-analyse.md) | savoir ce que calcule chaque étape et comment |
| [Outils](outils/grew.md) | Grew et le linguiste LLM, les deux outils de l'extraction |
| [Interface](interface/pages.md) | utiliser l'application, régler l'analyse, exporter les résultats |
| [Référence](reference/glossaire-relations.md) | codes, notations, fichiers du code, bibliographie |

## Principe de reconstruction

Le programme fait ce que font le livre et le manuel, et ne fait pas ce qu'ils ne font pas. Aucune convention n'est ajoutée pour un cas que les deux textes ne traitent pas : le cas est signalé.

Quand les textes se contredisent, ou quand ils restent ambigus, le choix retenu porte un identifiant (D1, C3, R1…). Ces choix sont présentés dans un tableau « Choix de reconstruction » à la fin de chaque étape. La plupart peuvent être changés dans les [réglages](interface/reglages.md). Les décisions actées, les choix qui concernent plusieurs étapes et les limites connues du programme sont rassemblés dans [Choix d'adaptation et limites](methode/choix-et-limites.md).

> [!NOTE]
> Cette documentation décrit l'état du dépôt au 16 décembre 2026.
