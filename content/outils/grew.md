---
title: Grew
weight: 1
---

# Grew

**Grew** est un outil de **réécriture de graphes** développé par Bruno Guillaume (Inria, Nancy). AAD69 l'utilise à l'étape 2 pour décider de la structure des énoncés à partir de l'arbre de Stanza.

<div class="fiche">

**Fichiers** : `modules/grew/aad69.grs` (règles), `modules/grew/lexiques/*.lex` (listes de mots), `modules/extraction_grew.py` (lecture du résultat)  
**Site** : <https://grew.fr>

</div>

## Ce qu'est une règle

Une **règle** Grew a trois parties :

| Partie | Rôle |
| --- | --- |
| `pattern` | le **motif** à chercher dans l'arbre : des mots, leurs traits, les liens entre eux |
| `without` | (facultatif) ce qui ne doit **pas** être présent |
| `commands` | les **modifications** à faire quand le motif est trouvé |

Exemple : un « être » ou « avoir » employé comme verbe plein, que Stanza a étiqueté auxiliaire.

```grew
rule aux_plein {
  pattern { V [upos=AUX]; V -[1=nsubj|obj|obl|iobj]-> X }
  without { * -[1=aux|cop]-> V }
  commands { V.upos = VERB }
}
```

Lecture : si un mot V est étiqueté `AUX`, qu'il a un sujet ou un complément, et qu'il n'est pas lui-même auxiliaire d'un autre verbe, alors V devient un `VERB`. C'est le cas de « la lettre **était** pour la dame ».

Les règles sont regroupées en **paquets** (`package`). Une **stratégie** (`strat`) dit dans quel ordre appliquer les paquets.

## Ce que Grew écrit dans l'arbre

Grew ne produit pas les énoncés. Il ajoute à l'arbre des informations, que le code Python lit ensuite pour remplir les huit cases.

**Arêtes profondes.** Ce sont des liens ajoutés entre les mots. Leur étiquette commence par `E:`.

| Arête | Sens |
| --- | --- |
| `E:suj` | sujet du prédicat |
| `E:sujc` | autre terme d'un sujet coordonné |
| `E:comp` | complément du prédicat |
| `E:compc` | autre terme d'un complément coordonné |
| `E:attrc` | autre adjectif d'un attribut coordonné |
| `E:quant` | d'un nom de quantité vers le nom compté (« toutes sortes de quadrupèdes ») |
| `E:IMP`, `E:QUE`, `E:PRG1`, `E:PRG2` | jonction entre deux énoncés (connecteurs 05, 11, 06, 07) |

**Traits.** Ce sont des informations posées sur un mot.

| Trait | Sens |
| --- | --- |
| `pred` | le mot est un prédicat : `verbe` ou `attribut` |
| `S` | place (N1 ou N2) d'une proposition dépendante dans l'énoncé qui la domine |
| `sujet_vide` | sujet non exprimé, noté X |
| `copule` | copule implicite |
| `locution`, `fige` | syntagme figé |
| `emphase` | phrase clivée remise dans l'ordre canonique |

## Les deux passes

| Passe | Quand | Paquets, dans l'ordre |
| --- | --- | --- |
| `normaliser` | avant les anaphores | `corrections`, `clivees`, `noms_propres` |
| `main` | après les anaphores | les trois mêmes, puis `predicats`, `figes`, `modalites`, `latents`, `sujets_vides`, `arguments` |

Chaque paquet est appliqué jusqu'à ce qu'aucune de ses règles ne s'applique plus.

## Les paquets

| Paquet | Rôle | Exemples |
| --- | --- | --- |
| `corrections` | corriger ce que Stanza note autrement que les conventions du projet | être plein, « près de », il impersonnel (il faut, il y a, il s'agit de), pronom réfléchi, ellipse dans une coordination |
| `clivees` | remettre une clivée dans l'ordre canonique (manuel § 3.13) | « C'est à cette urgence que nous nous adressons » |
| `noms_propres` | réduire un nom de personne à son noyau | « M. Boris Vallaud » → Boris Vallaud ; « Mme la ministre » → ministre |
| `predicats` | repérer les prédicats | verbe ; attribut avec copule ; attribut sans copule (« rendre obligatoire la prime ») |
| `figes` | traiter les syntagmes figés | verbe support (« avoir besoin », « prendre acte ») |
| `modalites` | relier les propositions : impersonnelle, complétive, PRG1, PRG2 (manuel § 3.1422) | « il convient que », « assurer que », « écouter le train passer », « pouvoir venir » |
| `latents` | ajouter les énoncés latents (G13) | « une trompette dans une main » → trompette ε dans main |
| `sujets_vides` | marquer le sujet non assigné d'un infinitif (X) | « il convient de décider » |
| `arguments` | relier chaque prédicat à ses arguments | sujet, sujet hérité par coordination, complément, nom quantifié, termes coordonnés |

## Les lexiques

Certaines règles dépendent du mot lui-même. Leurs listes sont dans `modules/grew/lexiques/` :

| Fichier | Contenu |
| --- | --- |
| `impersonnels_verbes.lex` | verbes de construction impersonnelle avec complétive (il semble que, il convient de…) |
| `impersonnels_adjectifs.lex` | adjectifs de construction impersonnelle (il est certain que, il est clair que…) |
| `prg2.lex` | verbes de modalité de second type, PRG2 (demander, entendre, faire…) |
| `titres.lex` | titres retirés devant les noms de personnes (M., Mme…) |
| `verbes_de_tenue.lex` | verbes qui ouvrent un énoncé latent (tenir, porter, avoir…) |

Ajouter un mot à un lexique suffit pour que la règle s'applique à lui, sans toucher aux règles.
