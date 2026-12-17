---
title: Choix d'adaptation et limites
weight: 6
---

# Choix d'adaptation et limites

Cette page est la synthèse des choix de reconstruction. Elle reprend les décisions actées dans le document de suivi du stage, validées avec Hugo Dumoulin, et les points que le livre et le manuel laissent ouverts. Le détail de chaque choix se trouve sur la page de l'étape concernée, dans le tableau « Choix de reconstruction », avec ses propres identifiants (D1, C3, R1…).

## Décisions actées

Décisions prises dans le document de suivi et validées avec l'encadrant.

| Id | Choix | Source / remarque |
| --- | --- | --- |
| V1 | L'infinitif ne reçoit aucune forme de F en <span class="v69">1969</span> | Absent du tableau p. 114, présent dans l'annexe I (énoncé 34, p. 117) ; la décision suit le tableau. **À appliquer dans le code** : `forme.py` donne encore F3 à l'infinitif. |
| V2 | Pronominal en <span class="v69">F5</span>, provisoirement | Tableau p. 114 contre annexe I p. 117 (« se tenait » = F2, énoncé 18) ; arbitrage provisoire (voir [L'énoncé élémentaire](enonce.md#case-f)). |
| V3 | Alg. 2 (énoncés intermédiaires) désactivé par défaut : $P = p$ | L'annexe III dit l'avoir « négligé » (p. 123) ; choix D3 de l'[étape 4](../etapes/4-comparaison.md). |
| V4 | Modalité (pouvoir, devoir) : deux énoncés reliés par PRG1, dans les deux versions | Manuel 1972 § 3.1422. **Pas fidèle au livre de 1969** (p. 75 : marque dans F). Voir [Étape 2](../etapes/2-enonces.md#modalités--pouvoir-devoir). |
| V5 | X = terme vidé (1972, p. 20-21), appliqué aux deux codages | Le cas 1969 du référent hors corpus (« il » en ouverture de texte) n'est pas extrait : il est laissé au linguiste. |
| V6 | Symboles de groupe notés A1, A2… | Aucun des deux ouvrages ne donne cette écriture. Elle évite la confusion avec R (reprise, 1972) et X (terme vidé). Voir [Notations](../reference/notations.md). |
| V7 | Termes coordonnés dissociés par défaut, dans les deux versions ; réglage « ensemble » pour reproduire l'annexe I en 1969 | Le livre ne donne pas le critère de choix (p. 45). Voir [Réglages](../interface/reglages.md). |

## Choix de reconstruction transversaux

Choix qui portent sur plusieurs étapes, ou sur le programme dans son ensemble.

| Id | Choix | Raison / source |
| --- | --- | --- |
| RG1 | $\varphi_\alpha$ = relation d'ordre, pas une dépendance | Livre pp. 60-61. Dans le graphe, l'arête est en pointillés et exclue de la disposition en couches ; elle ne forme pas de zone (D8) et n'entre pas dans les dépendances (R2). |
| RG2 | Substitutions symétriques en barres ; orientées en flèches, mais flèches non tracées | Manuel p. 46 et p. 48 (« ne peut pas toujours être résolue automatiquement »). Les flèches des cartes de relations, sur la page Domaines, indiquent le sens de la relation, pas l'implication du manuel. |
| RG3 | Virgule et liaisons non répertoriées non notées en <span class="v69">1969</span> | Absentes de l'annexe I, p. 115. En <span class="v72">1972</span>, la virgule vaut 60, et un mot de liaison inconnu est noté `?[mot]` (voir [Étape 3](../etapes/3-relations.md)). Conséquence de V4 : en 1969, le lien PRG1 entre les deux énoncés d'une modalité n'est pas noté. |
| RG4 | $\varphi_6$ codé, bien que non défini par le livre | Attesté p. 115 (32 $\varphi_6$ 34) ; lecture retenue : prédicat recouvert par un nom ; équivalent 1972 : connecteur 11 (que). |
| RG5 | Pas de repli si Grew est absent | L'extraction s'arrête et l'interface affiche une page d'erreur (`GrewAbsent`), plutôt que de produire en silence des énoncés par une autre méthode. Voir [Grew](../outils/grew.md). |
| RG6 | Volet « Lecture des relations individuelles », inspiré du manuel p. 52 | Une carte par relation, en 1972 seulement, sur la page Domaines (étape 5). |
| RG7 | L'énoncé vide $E_\varphi$ n'est pas stocké | Ses huit cases vides créeraient de fausses ressemblances à l'étape 4 (voir [La relation binaire](relations.md)). |

## Ce que le texte laisse ouvert

Points que le livre et le manuel ne tranchent pas, et que toute reconstruction doit documenter.

| Point ouvert | Traitement retenu |
| --- | --- |
| $\varphi_6$ non défini (ni annexe I, ni annexe V) | codé et interprété (RG4) |
| La liste des connexions n'est close dans aucun des deux textes | 1969 : non noté ; 1972 : `?[mot]` (RG3) |
| Les pondérations de la p. 92 sont « provisoires » et peuvent être des fonctions d'autres variables | poids fixes du livre, réglables (voir [Réglages](../interface/reglages.md)) |
| Conflit entre critère syntaxique et critère anaphorique (structures S4, p. 64-66) | aucune règle automatique ; décision laissée à l'analyste (linguiste LLM et corrections manuelles) |
| Place des modalités : l'annexe IV propose deux solutions non exclusives | le manuel tranche par PRG ; décision « PRG1 partout » (V4) |
| La table des formes de F ne vaut que pour Alice (p. 113 ; « aucune portée définitive », p. 112-113) | les temps absents du tableau donnent Ø |
| « nous » (1<sup>re</sup> personne du pluriel) n'est couvert par aucune source | non traité ; EGO n'est attesté qu'au singulier en 1972 (§ 3.1423) |

## Limites connues

- **Formes F de 1969.** Le tableau du livre ne vaut « qu'à titre d'exemple » pour le corpus d'Alice (p. 113).
- **Orientation des substitutions.** Elle n'est pas résoluble automatiquement (manuel p. 48).
- **Référent hors corpus.** Une anaphore dont le référent est hors du corpus ne peut être distinguée d'un référent plus loin dans le discours : le cas est laissé au linguiste.
- **Erreur signalée par le manuel.** Le manuel signale lui-même une erreur d'analyse sur son exemple (p. 52, note 1 : « mettre en danger » aurait dû être un syntagme figé) ; le programme en tient compte avec les règles de syntagmes figés (G10, voir [Grew](../outils/grew.md)).
- **Comparaison distributionnelle.** Elle n'est pas encore implémentée : voir [Comparaison distributionnelle](../prolongements/comparaison-distributionnelle.md) (phase 2, prévue dans un second temps).
