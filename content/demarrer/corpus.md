---
title: Préparer un corpus
weight: 3
---

# Préparer un corpus

Chez Pêcheux, un **discours** ($D_x$) est défini par ses conditions de production : une même consigne, une même situation de débat. Le **corpus** ($C_x = D_{x1} \dots D_{xn}$) rassemble plusieurs **réalisations** de ce discours : plusieurs réponses à la même consigne, plusieurs interventions dans le même débat (annexe V, déf. 6). La méthode compare ces réalisations entre elles. Un corpus doit donc en contenir **au moins deux**.

> [!NOTE]
> **Vocabulaire de l'interface.** Dans l'interface, dans les tableaux CSV et dans l'export, une réalisation est appelée « discours » (« Discours 1 », colonne `discours`). Dans cette documentation, « réalisation » désigne un texte du corpus, et « discours » le discours $D_x$ au sens de Pêcheux.

L'application accepte trois formats d'entrée.

| Entrée | Étapes faites par le programme | Outils nécessaires |
| --- | --- | --- |
| Textes bruts | 1 à 7 | Stanza, Grew, (LLM) |
| Fichiers CoNLL-U | 2 à 7 | Grew, (LLM) |
| Tableaux CSV | 4 à 7 | aucun |

## Textes bruts

Une réalisation par fichier texte (UTF-8), ou une réalisation par zone de saisie dans l'interface (« Discours 1 », « Discours 2 »…). Son **nom** est le nom du fichier sans extension, ou le titre saisi. Deux réalisations ne peuvent pas porter le même nom.

## Fichiers CoNLL-U

**CoNLL-U** est le format texte du projet Universal Dependencies (UD) : une ligne par mot, dix colonnes séparées par des tabulations, une ligne vide entre deux phrases. Un fichier `.conllu` correspond à une réalisation.

Le programme lit les colonnes `ID`, `FORM`, `LEMMA`, `UPOS`, `FEATS`, `HEAD` et `DEPREL`. Les colonnes `XPOS`, `DEPS` et `MISC` sont ignorées. Les mots composés (`2-3 du`) et les nœuds vides (`8.1`) sont sautés.

Ce format permet de corriger l'analyse syntaxique à la main avant l'extraction, ou de réutiliser une analyse faite par un autre outil. Le CoNLL-U produit par Stanza peut être téléchargé depuis la page **Corpus**.

## Tableaux CSV

Deux fichiers : un pour les énoncés, un pour les relations. Ce parcours reprend la situation du livre, où le linguiste établissait les énoncés à la main.

### Énoncés

| Colonne | Contenu | Obligatoire |
| --- | --- | --- |
| `indice` | numéro de l'énoncé, unique dans tout le corpus | oui |
| `F`, `D1`, `N1`, `V`, `ADV`, `PP`, `D2`, `N2_3` | les huit cases (voir [L'énoncé élémentaire](../methode/enonce.md)) | oui |
| `discours` | nom de la réalisation d'où vient l'énoncé | non |

Une case vide s'écrit `Ø`. Sans colonne `discours`, le programme ne sait pas quels énoncés viennent de la même réalisation, et il les compare tous entre eux à l'étape 4.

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
