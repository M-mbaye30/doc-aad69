---
title: Organisation du code
weight: 3
---

# Organisation du code

```text
AAD69/
├── modules/          calcul de la méthode (paquet Python « aad69 »)
│   └── grew/         règles Grew et lexiques
└── interface/        application web Flask (paquet « interface »)
    ├── templates/    gabarits HTML, un par page
    └── static/       feuille de style, script, polices
docs/                 glossaire des relations
support/              textes de Pêcheux (PDF), scripts d'essai
pyproject.toml        dépendances et installation
```

Le calcul n'appelle jamais l'interface. L'interface appelle une seule fonction, `pipeline.executer`, et affiche les résultats.

## Modules de calcul

| Fichier | Étape | Rôle |
| --- | --- | --- |
| `modele.py` | | structures de base : `Enonce`, `RelationBinaire`, `Graphe` ; codes des opérateurs de 1969 |
| `analyse.py` | 1 | texte brut → CoNLL-U, avec Stanza |
| `conllu.py` | 1 | lecture du format CoNLL-U |
| `anaphores.py` | 1 | rétablissement des anaphores |
| `extraction_grew.py` | 2 | application des règles Grew et remplissage des 8 cases |
| `forme.py` | 2 | case F, en 1969 et en 1972 |
| `determinant.py` | 2 | cases D1, D2 et ADV |
| `commun.py` | 2 | fonctions communes de l'extraction (lemmes, prépositions…) |
| `lexique.py` | 2 | listes de mots du français utilisées par les règles Python |
| `linguiste.py` | 2 | linguiste LLM : décisions, contrôles, application |
| `mistral.py` | 2 | appel à l'API Mistral, avec cache |
| `relations.py` | 3 | relations binaires et leurs deux notations |
| `comparaison.py` | 4 | $\pi$, $p$, $P$, zones de similitude |
| `domaines.py` | 5 | chaînes, homogénéité, domaines de 1969 |
| `domaines1972.py` | 5 | domaines par transitivité, coefficient d'homogénéité |
| `regroupements.py` | 5 bis | regroupement hiérarchique et accord avec les domaines |
| `relations_domaines.py` | 6 | relations entre domaines |
| `hyperdomaines.py` | 7 | hyperdomaines |
| `reglages.py` | | réglages, valeurs du livre, liste des écarts |
| `reference.py` | | lecture des tableaux CSV |
| `pipeline.py` | 1-7 | enchaînement des étapes ; construction du corpus |

## Modules de l'interface

| Fichier | Rôle |
| --- | --- |
| `app.py` | routes Flask : une par page et par action |
| `etat.py` | état de la session : corpus, version affichée, réglages, corrections, résultats en mémoire |
| `tables.py` | mise en forme des résultats en tableaux, pour l'affichage et l'export |
| `graphe_svg.py` | dessin des graphes de relations |
| `propositions.py` | affichage des phrases analysées |
| `export.py` | construction de l'archive ZIP |

## Utiliser le calcul sans l'interface

Le paquet `aad69` peut être appelé directement depuis Python, par exemple pour traiter un corpus de tableaux CSV :

```python
from aad69.reference import charger_enonces, charger_relations
from aad69.pipeline import corpus_depuis_tables, executer
from aad69.reglages import Reglages

corpus = corpus_depuis_tables(charger_enonces("enonces.csv"),
                              charger_relations("relations.csv"))
resultats = executer(corpus, Reglages(version="1969"))

print(len(resultats.zones), "zones,", len(resultats.domaines), "domaines")
```

`Reglages()` sans argument donne les réglages du livre.
