---
title: 3. Relations binaires
weight: 3
---

# Étape 3 : relations binaires

<div class="fiche">

**Entrée** : énoncés et phrases analysées · **Sortie** : relations $E_i\ \psi\ E_j$ · **Page** : Relations  
**Fichier** : `modules/relations.py`

</div>

Cette étape relie les énoncés d'une même réalisation (voir [La relation binaire](../methode/relations.md)).

## Procédure

Le programme travaille en deux temps.

1. **Repérer le lien.** À partir de l'arbre et des décisions de Grew, il détermine le type de chaque lien entre deux énoncés.
2. **Le noter.** Il traduit ce type dans la notation de la version demandée : opérateur de l'annexe I en <span class="v69">1969</span>, connecteur de l'annexe 2 en <span class="v72">1972</span>.

Séparer les deux temps permet d'appliquer la même analyse aux deux versions.

## Types de liens repérés

| Lien | Exemple | 1969 | 1972 |
| --- | --- | --- | --- |
| détermination du sujet | le facteur **qui était pressé** | $\delta_1$ | 01 |
| détermination du complément | une lettre **qui venait de loin** | $\delta_2$ | 02 |
| complément circonstanciel | le lapin avait **dans une main**… | $\delta_1$ | 09 (CIRC) |
| argument supplémentaire | Ève donne une pomme **à Adam** | $\alpha$ | 08 (SPE) |
| prédicat recouvert par un nom | une envie **de manger** | $\varphi_6$ | 11 |
| jonction : impersonnel, complétive, modalité | **il faut** que…, assure **que**…, **peut** venir | non noté | 05, 11, 06, 07 |
| conséquence | si… **que** | $\varphi_5$ | 74 |
| ordre dans la séquence | | $\varphi_\alpha$ | non noté |
| mot de liaison | et, lorsque, point… | selon l'annexe I | selon l'annexe 2 |

Pour les mots de liaison, la correspondance est fixée par deux tables du code :

| Mot | 1969 | 1972 |
| --- | --- | --- |
| lorsque, quand | $\varphi_1$ | 22 |
| point (fin de phrase) | $\varphi_2$ | 60 |
| et | $\varphi_3$ | 40 |
| deux-points | $\varphi_4$ | 63 |
| mais, ou, car, puisque, si… | non noté | 47, 49, 71, 72, 80… |

En 1972, un mot de liaison absent de la table est noté `?[mot]`, pour être repéré et ajouté.

## Choix de reconstruction

> [!WARNING]
> **Ce que le livre ne note pas.** En 1969, un lien dont le marqueur n'est pas attesté dans l'annexe I n'est pas noté. La virgule n'y figure pas, ni IMP, ni PRG : le programme ne crée pas d'opérateur pour ce que le livre n'a pas représenté. Ces liens existent en 1972, où le manuel leur donne un connecteur.

| Id | Choix | Raison |
| --- | --- | --- |
| E1-5 | $E_\varphi$ n'est pas stocké | Il créerait de fausses ressemblances à l'étape 4 (voir [La relation binaire](../methode/relations.md)). |
| E3-7 | Ordre $\varphi_\alpha$ ajouté entre les dépendants d'un même énoncé | Saturation, livre p. 62-63. |
| E3-8 | Sujet partagé par des verbes coordonnés | Saturation, livre p. 82. |
| | « ainsi que » noté 40 | La locution n'est pas imprimée dans l'annexe 2 ; « ainsi » et « de même que » sont sous 41. Choix à valider. |
| | « ni » noté 40 | Réécriture du manuel : ni A, ni B → NEG (A) et NEG (B) (p. 54). |
