---
title: Export
weight: 3
---

# Export

Le bouton **Télécharger l'analyse (ZIP)**, présent sur toutes les pages sauf **Corpus**, produit une archive qui contient les résultats et tout ce qu'il faut pour refaire l'analyse. Les tables sont en CSV, les réglages en JSON, le journal en Markdown.

## Contenu de l'archive

```text
export.zip
├── LISEZMOI.md
├── journal.md
├── corrections.csv            si des énoncés ont été corrigés
├── linguiste.csv              si le linguiste LLM a été lancé
├── reglages_1969.json
├── reglages_1972.json
├── 1969/
│   ├── enonces.csv
│   ├── relations.csv
│   ├── zones.csv
│   ├── chaines.csv            1969 seulement
│   ├── domaines.csv
│   ├── synthese_domaines.csv
│   ├── relations_domaines.csv
│   ├── matrice_relations_domaines.csv
│   ├── hyperdomaines.csv
│   ├── regroupements.csv
│   └── anaphores.csv          si le corpus vient de textes
└── 1972/
    └── … mêmes fichiers, sans chaines.csv
```

Un dossier n'est présent que pour les versions affichées.

## Les fichiers

| Fichier | Contenu |
| --- | --- |
| `journal.md` | provenance du corpus, chiffres clés de chaque version, réglages appliqués, écarts au livre, noms des hyperdomaines, énoncés corrigés |
| `corrections.csv` | une ligne par case corrigée : version, énoncé, case, valeur automatique, valeur retenue |
| `linguiste.csv` | décisions du LLM, appliquées, refusées ou écartées par les contrôles, avec leur raison |
| `reglages_<version>.json` | valeurs exactes de tous les réglages, poids compris |
| `<version>/*.csv` | une table par étape, avec les colonnes affichées dans l'interface |
| `anaphores.csv` | chaque pronom examiné, son antécédent, la règle appliquée et le statut |
| `regroupements.csv` | groupes du regroupement hiérarchique, pour les trois liens, à la borne active |

## Refaire une analyse

Pour reproduire une analyse : charger le même corpus, reporter les valeurs de `reglages_<version>.json` dans les réglages, puis refaire les corrections listées dans `corrections.csv`.

> [!NOTE]
> Les tables `enonces.csv` et `relations.csv` de l'export ne se rechargent pas telles quelles comme [tableaux CSV](../demarrer/corpus.md#tableaux-csv) : leurs colonnes portent d'autres noms (`n°` au lieu de `indice`, `gauche` et `droit` au lieu de `E_i` et `E_j`), et les opérateurs y sont écrits avec leur symbole.
