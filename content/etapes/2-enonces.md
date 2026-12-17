---
title: 2. Énoncés élémentaires
weight: 2
---

# Étape 2 : énoncés élémentaires

<div class="fiche">

**Entrée** : phrases analysées · **Sortie** : énoncés à 8 cases · **Page** : Linguiste, Énoncés  
**Fichiers** : `modules/extraction_grew.py`, `modules/grew/aad69.grs`, `modules/forme.py`, `modules/determinant.py`, `modules/commun.py`

</div>

Cette étape fait le travail du linguiste de Pêcheux : découper chaque phrase en propositions simples, et écrire chacune sous la forme d'un [énoncé élémentaire](../methode/enonce.md).

## Partage du travail

| Qui | Décide | Comment |
| --- | --- | --- |
| [Grew](../outils/grew.md) | la **structure** : quels mots sont des prédicats, qui est sujet ou complément de quoi, quelle proposition dépend de quelle autre | règles de réécriture appliquées à l'arbre de Stanza |
| Python | le **contenu des cases** : code de F, codes des déterminants, lemmes, prépositions | lecture des décisions de Grew |

Grew écrit ses décisions dans l'arbre sous forme d'**arêtes profondes** : des liens ajoutés entre les mots, avec une étiquette qui commence par `E:`. Par exemple, `E:suj` relie un prédicat à son sujet. Le code Python ne cherche pas les arguments lui-même : il lit ces arêtes.

## Ordre des opérations

```mermaid
flowchart LR
    A[Arbre de Stanza] --> B[Grew : passe normaliser]
    B --> C[Anaphores]
    C --> D[Grew : passe main]
    D --> E[Remplissage des 8 cases]
    E --> F[Énoncés]
```

La passe « normaliser » corrige la forme de l'arbre (il impersonnel, clivées, noms propres). Elle doit venir **avant** les anaphores : sinon le « il » de « il faut » serait pris pour un pronom et remplacé par un antécédent (« il faut » deviendrait « ministre falloir »).

La passe « main » repère les prédicats, les modalités, les complétives et les arguments. Le détail des règles est sur la page [Grew](../outils/grew.md).

## Un prédicat, un énoncé

Un **prédicat** est un verbe, ou un mot accompagné d'une copule (être). Chaque prédicat donne un énoncé. Dans le tableau, les énoncés sont écrits en abrégé (sans F ni déterminants), avec les connecteurs du manuel.

| Phrase | Énoncés |
| --- | --- |
| Le facteur perdit une lettre. | (facteur perdre * lettre) |
| La lettre était pour la dame. | (lettre être pour dame) |
| Pierre écoute le train passer. | (Pierre écouter * train) PRG2 (train passer) |
| Jules peut venir à Paris. | voir ci-dessous |

## Modalités : pouvoir, devoir

Le livre et le manuel ne les traitent pas de la même façon :

- **manuel 1972** : deux énoncés reliés par le connecteur PRG1 (06) : (JULES POUVOIR Ø Ø) PRG1 (JULES VENIR À PARIS) (§ 3.1422221, p. 27-28) ;
- **livre 1969** : un seul énoncé, la modalité étant une marque dans F : « Je peux venir demain » = « Je viens demain + modalité du possible » (p. 75).

Le programme applique le traitement du manuel **dans les deux versions** : deux énoncés (décision V4). Pour 1969, ce n'est pas fidèle au livre. Comme le livre n'a pas d'opérateur pour PRG1, le lien entre les deux énoncés n'est pas noté en 1969 (RG3). Voir [Choix d'adaptation et limites](../methode/choix-et-limites.md).

## Énoncés latents

Un **énoncé latent** est une proposition que la phrase suppose sans l'écrire. Le livre en rétablit dans l'annexe I : « il avait une trompette dans une main » donne aussi *trompette ε dans main* (énoncé 22). Le programme traite un seul cas : un objet tenu, porté ou possédé à un endroit nommé dans la même phrase (règle G13).

## Corriger un énoncé

Chaque énoncé peut être corrigé à la main sur la page **Énoncés**. La correction est gardée à part de l'énoncé produit automatiquement (voir [Corrections](../interface/pages.md#corrections)).
