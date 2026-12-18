---
title: 1. Analyse syntaxique
weight: 1
---

# Étape 1 : analyse syntaxique

<div class="fiche">

**Entrée** : textes bruts · **Sortie** : phrases analysées, au format CoNLL-U · **Page** : Corpus, Propositions  
**Fichiers** : `modules/analyse.py`, `modules/conllu.py`, `modules/anaphores.py`

</div>

Cette étape prépare les données. Elle ne contient aucune règle de Pêcheux : elle donne, pour chaque mot, les informations dont les règles des étapes suivantes ont besoin.

## Analyse par Stanza

**Stanza** est un analyseur syntaxique neuronal développé à Stanford. Pour chaque mot, il donne :

| Information | Exemple pour « perdit » |
| --- | --- |
| lemme | perdre |
| catégorie (UPOS) | `VERB` |
| traits morphologiques | `Mood=Ind\|Number=Sing\|Person=3\|Tense=Past` |
| tête | le mot dont il dépend |
| relation de dépendance | `root` |

Ces informations suivent les conventions d'**Universal Dependencies** (UD), un schéma d'annotation commun à plus de cent langues. Les relations les plus utiles ici sont `nsubj` (sujet), `obj` (complément direct), `obl` (complément introduit par une préposition) et `acl:relcl` (proposition relative).

Le résultat est gardé au format CoNLL-U. L'analyse coûte cher, car elle charge un modèle neuronal ; une fois enregistrée, elle se relit sans le recharger.

## Rétablissement des anaphores

Une **anaphore** est un mot qui renvoie à un terme déjà mentionné : dans « Un enfant la trouva », « la » renvoie à « lettre ». Le manuel demande de remplacer chaque pronom par le terme qu'il représente avant de découper la phrase en énoncés (§ 3.12, p. 14). Sans ce remplacement, l'énoncé serait *enfant trouver la*, et ne pourrait pas être comparé à *facteur perdre lettre*.

Le programme remplace le **lemme** du pronom par celui de son antécédent. La forme reste visible : l'énoncé devient *enfant trouver * L lettre*, et l'on sait que « lettre » vient de « la ».

### Pronoms relatifs

L'antécédent d'un relatif (qui, que, dont…) est le nom auquel la relative est rattachée dans l'arbre, par la relation `acl:relcl`. La résolution se fait dans la phrase.

### Pronoms personnels

Sont traités les pronoms de troisième personne : il, elle, ils, elles, le, la, les, lui, leur, eux, ainsi que y et en. Pour chacun, le programme parcourt les phrases précédentes et applique quatre filtres, dans l'ordre :

| Filtre | Règle | Exemple |
| --- | --- | --- |
| 1. Fenêtre | candidats placés avant le pronom, dans la même phrase ou dans les 2 phrases précédentes | |
| 2. Co-arguments | un pronom ne renvoie pas à un autre argument du même verbe | « Elle le remercia » : « le » ≠ « elle » |
| 3. Accord | genre et nombre compatibles ; un trait absent n'exclut pas | |
| 4. Proximité | on garde les candidats de la phrase la plus proche | |

S'il reste plusieurs candidats, un sujet unique, puis une entité déjà reprise, peuvent départager. Pour y et en, un candidat unique qui n'est pas sujet suffit.

Si aucun critère ne suffit, le pronom est marqué **ambigu** : son lemme n'est pas remplacé et l'analyste doit trancher à la main, sur la page **Énoncés**.

Des noms coordonnés (« le Roi et la Reine ») peuvent former une seule entité au pluriel. Pour un pronom pluriel, le groupe passe avant chacun de ses membres.

### Limites

- « là » n'est pas traité.
- Le « il » impersonnel (« il pleut ») et « se » ne sont pas des anaphores : ils sont ignorés.
- Un pronom réfléchi non clitique (« Le garçon garda la lettre pour lui ») reste sans antécédent, car le filtre 2 écarte le sujet.

Le [linguiste LLM](../outils/linguiste-llm.md) peut compléter ou remplacer cette résolution, pronom par pronom.

## Choix de reconstruction

| Id | Choix | Raison |
| --- | --- | --- |
| AN1 | Les anaphores sont rétablies avant l'extraction | Manuel § 3.12. Désactivable dans les réglages. |
| I7 | La table pronom → antécédent est gardée pour chaque réalisation | Affichage, vérification et export (`anaphores.csv`). |
