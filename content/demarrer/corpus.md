---
title: Préparer un corpus
weight: 3
---

# Préparer un corpus

Un **corpus**, au sens de l'AAD, est un ensemble de **discours** produits dans les mêmes conditions : plusieurs réponses à une même consigne, plusieurs interventions dans un même débat. La méthode compare les discours entre eux. Un corpus doit donc en contenir **au moins deux**.

L'application accepte trois formats d'entrée.

| Entrée | Étapes faites par le programme | Outils nécessaires |
| --- | --- | --- |
| Textes bruts | 1 à 7 | Stanza, Grew, (LLM) |
| Fichiers CoNLL-U | 2 à 7 | Grew, (LLM) |
| Tableaux CSV | 4 à 7 | aucun |

## Textes bruts

Un discours par fichier texte (UTF-8), ou un discours par zone de saisie dans l'interface. Le **nom du discours** est le nom du fichier sans extension, ou le titre saisi. Deux discours ne peuvent pas porter le même nom.

## Fichiers CoNLL-U

**CoNLL-U** est le format texte du projet Universal Dependencies (UD) : une ligne par mot, dix colonnes séparées par des tabulations, une ligne vide entre deux phrases. Un fichier `.conllu` correspond à un discours.

Le programme lit les colonnes `ID`, `FORM`, `LEMMA`, `UPOS`, `FEATS`, `HEAD` et `DEPREL`. Les colonnes `XPOS`, `DEPS` et `MISC` sont ignorées. Les mots composés (`2-3 du`) et les nœuds vides (`8.1`) sont sautés.

Ce format permet de corriger l'analyse syntaxique à la main avant l'extraction, ou de réutiliser une analyse faite par un autre outil. Le CoNLL-U produit par Stanza peut être téléchargé depuis la page **Corpus**.

## Tableaux CSV

Deux fichiers : un pour les énoncés, un pour les relations. Ce parcours reprend la situation du livre, où le linguiste établissait les énoncés à la main.

### Énoncés

| Colonne | Contenu | Obligatoire |
| --- | --- | --- |
| `indice` | numéro de l'énoncé, unique dans tout le corpus | oui |
| `F`, `D1`, `N1`, `V`, `ADV`, `PP`, `D2`, `N2_3` | les huit cases (voir [L'énoncé élémentaire](../methode/enonce.md)) | oui |
| `discours` | nom du discours | non |

Une case vide s'écrit `Ø`. Sans colonne `discours`, le programme ne sait pas quels énoncés viennent du même discours, et il les compare tous entre eux à l'étape 4.

```csv
indice,F,D1,N1,V,ADV,PP,D2,N2_3,discours
1,F1,L,facteur,perdre,Ø,*,U,lettre,recit-1
2,F1,U,enfant,trouver,Ø,*,L,lettre,recit-1
```

### Relations

| Colonne | Contenu | Obligatoire |
| --- | --- | --- |
| `E_i` | énoncé dominant | oui |
| `operateur` | code de l'opérateur (`d1`, `d2`, `phi1`… en 1969 ; `01`, `22`… en 1972) | oui |
| `E_j` | énoncé dépendant | oui |
| `saturation` | `oui` si la relation est ajoutée par saturation | non |
| `variante` | numéro de l'analyse pour une phrase ambiguë (`0`, `1`…) | non |

```csv
E_i,operateur,E_j
1,phi2,2
```

Les codes acceptés sont listés dans le [glossaire des relations](../reference/glossaire-relations.md).

### Contrôles au chargement

Le chargement est refusé, avec un message, si :

- deux énoncés portent le même numéro ;
- une relation renvoie à un numéro d'énoncé absent.
