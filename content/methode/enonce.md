---
title: L'énoncé élémentaire
weight: 2
---

# L'énoncé élémentaire

Un **énoncé élémentaire** est la représentation d'une proposition simple sous forme de huit **cases**, toujours dans le même ordre (livre, annexe V, § 8) :

$$E = \langle F,\ D_1,\ N_1,\ V,\ ADV,\ PP,\ D_2,\ N_{2/3} \rangle$$

| Case | Contenu | Exemple : « Le facteur perdit une lettre » |
| --- | --- | --- |
| F | forme du verbe : voix, négation, interrogation, mode, temps | <span class="v69">F1</span> <span class="v72">0004</span> |
| D1 | code du déterminant du sujet | L |
| N1 | sujet (lemme) | facteur |
| V | verbe (lemme) | perdre |
| ADV | adverbe qui porte sur le verbe | Ø |
| PP | préposition du complément ; `*` pour un complément direct | * |
| D2 | code du déterminant du complément | U |
| N2/3 | complément (lemme) | lettre |

Une case sans contenu vaut **Ø**. Les mots sont réduits à leur **lemme**, leur forme de dictionnaire : « perdit » devient « perdre ».

## Case F

La case F code la forme du verbe. Le livre et le manuel ne la notent pas de la même façon.

{{% tabs %}}
{{% tab "1969" %}}
Tableau « Formes de F », livre p. 114.

| Code | Forme |
| --- | --- |
| F1 | indicatif passé simple, actif |
| F2 | indicatif imparfait, actif |
| F3 | subjonctif |
| F4 | copule |
| F5 | passif ou pronominal |

Pêcheux précise que ce tableau ne vaut que pour le corpus d'Alice (p. 113). Les temps absents (présent, futur, conditionnel) donnent donc Ø. La négation n'est pas codée en 1969.

**Infinitif.** Il est absent du tableau, mais l'annexe I lui donne F3 (énoncé 34). La décision actée suit le tableau : aucune forme (V1). Le code donne encore F3 et doit être mis en accord.

> [!WARNING]
> **Pronominaux.** Le tableau p. 114 les classe en F5, mais l'annexe I code « se tenait » en F2 (énoncé 18, p. 117). Le programme suit provisoirement le tableau : F5.
{{% /tab %}}
{{% tab "1972" %}}
Code à quatre chiffres, manuel p. 18.

| Position | Sens | Valeurs |
| --- | --- | --- |
| 1 | voix | 0 actif, 1 passif |
| 2 | statut | 0 affirmatif, 1 négatif, 2 interrogatif, 3 interrogatif et négatif |
| 3 | mode | 0 indicatif, 1 conditionnel, 2 subjonctif, 3 impératif |
| 4 | temps | 0 présent, 1 imparfait, 2 futur, 3 passé composé, 4 passé simple, 5 futur antérieur, 6 plus-que-parfait |

Exemples : « Le facteur perdit la lettre » donne `0004` ; « La lettre ne fut pas perdue » donne `1104`. Un `x` marque une valeur absente du tableau du manuel (infinitif, participe, passé antérieur). Une copule implicite donne `0000` (manuel p. 20).
{{% /tab %}}
{{% /tabs %}}

Le programme décrit d'abord la forme du verbe de façon neutre, à partir des traits de Stanza, puis la traduit dans l'une ou l'autre notation. Une correction de cette description vaut donc pour les deux versions.

## Cases D1 et D2

Le déterminant n'est pas écrit en toutes lettres : il est remplacé par un code qui dit comment le nom est déterminé.

| Déterminant | Singulier | Pluriel | Source |
| --- | --- | --- | --- |
| défini (le, la, les) | L | LS | 1969 p. 114 ; 1972 p. 20 |
| indéfini (un, une, des) | U | DS | 1969 p. 114 ; 1972 p. 20 |
| tout, toute(s) | TL | TS | 1969 p. 114 ; absent du tableau de 1972 |
| démonstratif (ce, ces) | C | CS | 1972 p. 20 |
| nombre (deux soldats) | le nombre en majuscules : DEUX | | 1969, énoncé 16, p. 117 |
| aucun déterminant | Ø | Ø | 1969, annexe I ; 1972 p. 20 |
| autre (possessif…) | le lemme du déterminant (son, notre…) | | choix du programme |

Seul DEUX est attesté chez Pêcheux : les autres nombres et les possessifs suivent une convention du programme.

**Nom repris.** Un nom déjà posé dans un autre énoncé ne reçoit pas le même code dans les deux versions :

| Cas | <span class="v69">1969</span> | <span class="v72">1972</span> | Source |
| --- | --- | --- | --- |
| sujet hérité (« Le valet était enchaîné et encadré ») | Ø | R | 1969, énoncé 16 ; 1972 p. 20 (« R METEO ») |
| nom rétabli à la place d'un relatif | Ø | R | choix AN4 |
| nom rétabli à la place d'un pronom personnel | L ou LS | R | 1969, énoncés 31 et 34 ; 1972 § 3.1412 (choix AN5) |

> [!NOTE]
> L'annexe I n'est pas cohérente pour les pronoms rétablis : l'énoncé 1 donne R pour « ils », les énoncés 21 et 25 donnent Ø pour « lapin ». Le programme suit les énoncés 31 et 34.

**U1 et U2.** Quand un texte oppose « un X » et « l'autre X », les deux sont numérotés pour ne pas être confondus : U1 pour le premier, U2 pour « l'autre » (annexe I, énoncés 21, 22 et 26, p. 117).

## Case ADV

La case ADV reçoit le premier adverbe qui porte sur le verbe (« Alice mangea lentement » : ADV = lentement). Certains adverbes n'y vont pas, parce que le livre les range ailleurs (annexe IV) :

| Adverbes | Vont dans |
| --- | --- |
| négation, modalité, aspect | F |
| lieu, temps | N2/3 |
| degré | ne vont nulle part : ils portent sur un adjectif |
| construits avec « de » + nom (« près du Roi ») | PP et N2/3 : PP = près de, N2/3 = roi |

Les listes de ces adverbes sont dans `AAD69/modules/lexique.py`.
