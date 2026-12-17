---
title: Linguiste LLM
weight: 2
---

# Linguiste LLM

Chez Pêcheux, le passage du texte aux énoncés était fait par un linguiste (manuel 1972, p. 13). Dans AAD69, les règles font ce travail. Le **linguiste LLM** intervient là où elles ne suffisent pas : un modèle de langage relit l'analyse et propose des **décisions**. Elles sont appliquées automatiquement, et l'analyste peut refuser ou modifier chacune d'elles.

<div class="fiche">

**Fichiers** : `modules/linguiste.py`, `modules/mistral.py` · **Page** : Linguiste  
**Facultatif** : le programme fonctionne sans le LLM.

</div>

## Principe

```mermaid
flowchart LR
    A[Texte + analyse de Stanza] --> B[LLM : décisions]
    B --> C[Contrôles du code]
    C --> E[Application à l'arbre]
    E --> F[Grew, énoncés]
    E -.-> D[Analyste : refuse ou corrige]
```

Le LLM reçoit le texte **et** l'analyse de Stanza, mots numérotés. Il ne réécrit pas le texte : il rend des décisions qui désignent des mots par leur numéro, chacune avec une raison. Le code vérifie ces décisions, puis applique à l'arbre celles qui passent les contrôles. Stanza n'est pas relancé.

> [!NOTE]
> Une première version faisait réécrire les phrases par le LLM avant de les redonner à Stanza. Le jugement du LLM était juste, mais les phrases réécrites faisaient échouer Stanza. D'où le choix actuel : des décisions sur l'analyse existante.

## Les opérations

| Opération | Question posée au LLM | Effet |
| --- | --- | --- |
| `anaphore` | que représente ce pronom ? | le pronom est rétabli, comme par les règles |
| `sous-entendu` | ce mot dépend-il d'un verbe sous-entendu ? | il est rattaché au verbe répété implicitement (« et dans l'autre un rouleau » : « rouleau » objet de « avait ») |
| `rattachement` | Stanza a-t-il rattaché ce mot au mauvais mot ? | le rattachement est corrigé |
| `latent` | la phrase suppose-t-elle qu'un objet est quelque part ? | un énoncé à copule est ajouté (« trompette ε dans main ») |
| `inseparable` | ces termes coordonnés peuvent-ils être séparés ? | si le sens l'interdit (« le drapeau est blanc et noir », « Pierre et Marie se ressemblent »), ils restent ensemble : un ensemble en 1969 (annexe I), une propriété intermédiaire en 1972 (manuel § 3.1423) |
| `fige` | cet adjectif forme-t-il un syntagme figé avec son nom ? | en 1969, l'énoncé de l'adjectif prend ε′ au lieu de ε (« la cour martiale », livre p. 79-80) |
| `nominalisation` | ce nom recouvre-t-il un verbe ? | le prédicat est rétabli : « la venue de Jean » → Jean venir, relié par QUE (manuel § 3.1425) |
| `double` | ce complément peut-il dépendre de deux mots ? | les deux analyses sont enregistrées (livre p. 82) |

`sous-entendu` et `rattachement` produisent la même décision : un nouveau rattachement, c'est-à-dire une nouvelle tête et une nouvelle relation.

## Contrôles

Chaque décision est vérifiée seule. Elle est écartée, avec son motif, si elle :

- désigne un mot qui n'existe pas ;
- casse l'arbre (cycle, deux racines) ;
- sort des opérations prévues.

Les autres décisions sont gardées.

## Rôle de l'analyste

Les décisions qui passent les contrôles sont **appliquées automatiquement** : l'analyse continue sans attendre. L'analyste les relit ensuite sur la page **Linguiste**, et peut refuser ou modifier chacune d'elles. Les phrases sans suggestion suivent Stanza et les règles.

| Statut | Sens | Appliquée |
| --- | --- | --- |
| acceptée | état d'une suggestion à son arrivée | oui |
| refusée | rejetée par l'analyste : seules les règles s'appliquent | non |
| corrigée | modifiée par l'analyste | oui |
| écartée | rejetée par les contrôles, avec son motif | non |

Toutes les décisions, y compris refusées ou écartées, sont gardées dans l'export (`linguiste.csv`).

## Appels à l'API

| Point | Valeur |
| --- | --- |
| Fournisseur | Mistral (voir [Lancer l'application](../demarrer/lancer.md)) |
| Température | 0 |
| Format de réponse | JSON |
| Cache | `~/.cache/aad69/linguiste_llm.json` |

Grâce au cache, une question déjà posée n'est pas renvoyée : relancer le linguiste sur le même texte donne le même résultat, sans nouvel appel ni nouveau coût. La clé d'API n'est écrite ni dans le code, ni dans le cache, ni dans les journaux.
