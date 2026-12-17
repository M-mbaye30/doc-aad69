---
title: Formalisation
weight: 5
---

# Formalisation de la méthode AAD69

Cette page reprend la formalisation du document de suivi du stage, établie d'après Pêcheux (1969), chapitre II « Description d'un dispositif d'analyse automatique du processus discursif » et ses annexes, et Haroche & Pêcheux (1972).

**Convention de citation.** « p. X » renvoie au livre de 1969 ; les références du manuel sont toujours marquées « 1972, p. X » ou « 1972, § X ». Les numéros d'algorithmes (Alg. 1 à 8) sont ceux du livre.

**Notation.** Le livre note $\varphi$ une case vide et $p$ la case de la préposition ; le programme et le reste de cette documentation écrivent Ø et PP.

## Vue d'ensemble

![Vue d'ensemble de l'algorithme AAD69](images/formalisation/vue-ensemble.png)

La phase I (sections 2 et 3) enregistre la surface discursive sous forme d'énoncés et de relations ; la phase II (sections 4 et 5) les analyse automatiquement, jusqu'aux domaines, aux hyperdomaines et au processus de production $\Delta_x$.

## 1. Cadre

### 1.1 Le procès de langage

$$A \xrightarrow{\ \mathcal{L},\ D,\ R\ } B$$

A produit en direction de B le discours $D$ dans la langue $\mathcal{L}$, à propos du référent $R$ (annexe V, p. 135). Trois termes corrélatifs :

- $\Gamma_x$ : l'état des conditions de production du discours $D_x$ (vecteur d'états de formations imaginaires, annexe V, déf. 3) ; état, non calculable ;
- $\Delta_x$ : le processus de production, effet de $\Gamma_x$ dans la langue $\mathcal{L}$, c'est-à-dire les opérations de combinaison-substitution qui réalisent $D_x$ (annexe V, déf. 4) ;
- $C_x = D_{x1} \dots D_{xn}$ : le corpus des réalisations attestées de $D_x$, représentatif de $\Gamma_x$ (annexe V, déf. 6).

**But de l'algorithme** : étant donné $C_x$, déterminer $\Delta_x$ (annexe V, déf. 6).

### 1.2 La double hypothèse de l'enregistrement

Deux niveaux d'analyse (les énoncés entre eux, les lexèmes dans l'énoncé) et deux hypothèses sur le langage (p. 40) : (a) toute séquence linguistique est un ensemble structuré d'énoncés en relation, repérables par des lois linguistiques générales ; (b) tout énoncé est composé de lexèmes liés par des rapports morpho-syntaxiques universels.

## 2. Découpage en énoncés élémentaires

### 2.1 Trois unités de surface (postulats 1 à 3, p. 66)

- **Discours** : séquence limitée par deux blancs sémantiques, correspondant à des conditions de production définies (p. 40, 66) ;
- **Phrase** : partie d'un discours limitée par deux marques d'arrêt consécutives (p. 66) ;
- **Proposition** : partie de phrase comportant un seul verbe à un mode personnel (p. 42, 66).

Le point n'est pas un blanc sémantique : opérateur polyvalent (juxtaposition, opposition, conséquence), il relie les propositions du discours, la contiguïté matérielle n'étant pas un critère (p. 40-44).

### 2.2 Restauration de la surface (transformations T1, p. 42-46)

1. rétablir l'ordre canonique à partir des opérateurs et anaphoriques ;
2. regrouper les morphèmes non connexes (« si… que » = « au point que ») ;
3. restaurer les propositions latentes (coordinations) ;
4. libérer les propositions latentes figées (« sitôt la dette reçue »).

La décomposition elle-même suppose des règles (p. 44-45) : « grand et mince » se décompose, « noir et blanc » (drapeau) est indécomposable (Chomsky, cité p. 44).

### 2.3 Le pattern à quatre places (p. 46-47)

Toute proposition réduite prend la forme homogène **sujet + verbe + préposition + complément**, avec $\varphi$ = absence de complément et `*` = préposition vide de l'objet direct. Le cinquième cas (« Ève donne une pomme à Adam ») s'y ramène par l'opérateur $\alpha$ de double écriture (p. 46-47, 82).

### 2.4 Les adjonctions (T2, p. 48-50)

Selon Harris, adjectif, complément de nom et relative sont des énoncés latents (ensemble T2) :

$$N + Adj \to N + (N + \varepsilon + * + Adj) \qquad N + Relative \to N + (N + V + p + SN)$$

Les énoncés latents sont rattachés à l'hôte par les opérateurs d'adjonction : $\delta_1$ (détermine le sujet $N_1$) et $\delta_2$ (détermine le complément $N_{2/3}$). Exemple du livre (p. 50) : « La marchande du petit magasin vend des bonbons à l'anis » donne $S = ((E_1\ \delta_1\ (E_2\ \delta_2\ E_3))\ \delta_2\ E_4)$.

### 2.5 T3 et régularisation (p. 79-85)

T3a (nominalisation) et T3b (voix) ; la régularisation applique T3b dans un seul sens et T3a en générant toutes les solutions, pour multiplier les co-occurrences sans variation sémantique (p. 84-85).

### 2.6 Cas particuliers (p. 78-84)

Ambiguïté de « de » (circonstanciel / complément), complément d'adjectif, relations ternaires (dissociation, appartenance $\varepsilon_3$ + saturation, ou $\alpha$), comparatif ($\varphi_x$), proposition-sujet, ambiguïté irrémédiable (deux enregistrements parallèles liés par saturation, p. 82).

### 2.7 L'énoncé élémentaire et l'énoncé vide

**Proposition réduite** : indissociable par T1 (postulat 4, p. 66). **Énoncé** : proposition dont on ne peut plus extraire d'énoncés adjoints par T2 (postulat 5, p. 66). Il existe un énoncé vide $E_\varphi$ (le blanc sémantique) tel que $E_\varphi\ \varphi_0\ E_1$ (postulat 7, p. 66).

## 3. Repérage des observables linguistiques

### 3.1 L'énoncé comme ensemble ordonné de dimension fixe

Postulat 6 (p. 66) : l'énoncé est l'application d'une forme $F$ à une lexis (p. 76 ; annexe V, déf. 8), huit cases (annexe V, § 8) :

$$E = \langle F,\ D_1,\ N_1,\ V,\ ADV,\ p,\ D_2,\ N_{2/3} \rangle$$

Voir [L'énoncé élémentaire](enonce.md).

### 3.2 Les déterminants (p. 70-71)

Trois dimensions : nombre ; mode de détermination à cinq modalités (visée de la classe, fléchage d'un élément, extraction d'un élément, balayage de la classe, classe comme indice de concept) ; genre (redondant). La case D est vide pour le nom propre, l'adjectif et la reprise dans une adjonction. L'anaphore peut être externe (énonciation) ou interne (énoncé antérieur) ; le pronom est un « signe vide » qui devient « plein » (Benveniste, cité p. 70).

### 3.3 La forme F (p. 72-76)

$$F = \langle statut,\ temps,\ voix,\ mode,\ modalit\acute{e},\ emphase \rangle$$

La personne est redondante et non enregistrée (p. 74). L'annexe IV (C. Fuchs, d'après Culioli) détaille conjugaison et modalités M1 (assertion, négation, injonction), M2 (certain, probable, nécessaire), M3 (appréciatif), M4 (pragmatique, allocutoire, causatif). Le manuel 1972 traite la modalité par programme PRG$_1$ (1972, § 3.1422).

### 3.4 Les notations

Formes de F <span class="v69">1969</span> (annexe I, p. 114) : F1 passé simple, F2 imparfait, F3 subjonctif, F4 copule, F5 passif ou réfléchi ; valables seulement pour la séquence d'Alice (p. 113, « aucune portée définitive », p. 112-113). Code à quatre chiffres voix · statut · mode · temps en <span class="v72">1972</span> (p. 18) ; copule implicite = 0000 (1972, § 3.1414). Formes de D (annexe I, p. 114) : fléchage L/LS, extraction U/DS/U1-U2, balayage TL/TS ; le manuel ajoute X (terme vidé, 1972, § 3.1413) et EGO (1972, § 3.1423). Copules restituées : $\varepsilon$, $\varepsilon'$, $\varepsilon_3$. Voir [Notations](../reference/notations.md).

### 3.5 Les relations entre énoncés (annexe V, déf. 7)

$$\psi = \{\delta_1,\ \delta_2,\ \varphi_1 \dots \varphi_n,\ \varphi_\alpha,\ \alpha\}$$

Structures d'enregistrement de complexité croissante (p. 52-66) : **S1** concaténation, **S2** expansion, **S3** saturation (relation d'ordre $\varphi_\alpha$ entre énoncés directement dominés par un même énoncé, p. 60-64), **S4** plusieurs sources (conflits syntaxe/anaphore laissés au linguiste, p. 64-66). Les postulats 8 à 12 (p. 66-69) autorisent l'analyse automatique : tout énoncé est dominé, la pile se ramène à S3, et l'ensemble non ordonné $\mathcal{B}_x$ des relations binaires suffit à reconstituer la structure. Ensembles produits (annexe V, déf. 8-9) : $\mathcal{E}_x = \{E_\varphi, E_1 \dots E_n\}$, $\mathcal{B}_x = \{b_1 \dots b_q\}$, $b_k = E_i\ \psi_n\ E_j$. Connexions de l'annexe I (p. 115) ; connecteurs numérotés en 1972 (annexe 2, p. 54). Voir [La relation binaire](relations.md).

## 4. Calcul de distances entre énoncés

La syntaxe supposée stable, la spécificité des contraintes combinatoires et du mécanisme $\psi$ représente la distance du discours à la langue, c'est-à-dire l'efficace des conditions de production (p. 88-89). Deux programmes : la comparaison paradigmatique (Alg. 1-2) et la formation des domaines (Alg. 3-7).

### 4.1 Le vecteur binaire π (Alg. 1, p. 89-91)

À tout couple $(E_i, E_j)$, un nombre binaire de huit chiffres : $\pi_k = 1$ si les termes de la classe $k$ sont identiques, 0 sinon. $\pi(E_i, E_j) = \pi(E_j, E_i)$. Les $n(n-1)/2$ couples se répartissent en catégories $G_i$ (relation d'équivalence « avoir même π »). La proximité n'est pas transitive (p. 90).

### 4.2 La pondération (p. 91-92)

$$p(E_i, E_j) = \sum_k \alpha_k \, p_k$$

Pondérations « à titre provisoire » (p. 92, note 1) :

| | F | D1 | N1 | V | ADV | PP | D2 | N2/3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| identité $x_1/x_1$ | 3 | 2 | 5 | 5 | 3 | 3 | 2 | 5 |
| identité vide $\varphi/\varphi$ | — | 1 | — | — | 1 | 1 | 1 | 1 |
| identité $\varepsilon/\varepsilon$ | — | — | — | 2 | — | — | — | — |

Valeur maximum d'un couple : **28**. Les coefficients, présentés comme provisoires, peuvent être des fonctions d'autres variables (p. 92). Le programme reprend cette table telle quelle. Voir [Étape 4](../etapes/4-comparaison.md).

### 4.3 La proximité rapportée à l'ensemble P (Alg. 2, p. 92-96)

L'existence d'énoncés intermédiaires modifie la proximité : si $[p(E_i, E_k) + p(E_k, E_j)]/2 > p(E_i, E_j)$, la proximité tient compte de $E_k$. Le résultat est $P(E_i, E_j)$. **Précision de terminologie** : la mesure du livre est une proximité paradigmatique (similarité pondérée, symétrique), non une métrique au sens strict.

## 5. Clustering des énoncés en domaines sémantiques

### 5.1 Zones de similitude (p. 96-97)

Si $\mathcal{B}_x$ contient deux relations de même opérateur, $E_i\ \psi_k\ E_m$ et $E_j\ \psi_k\ E_n$, et si $[P(E_i, E_j) + P(E_m, E_n)]/2 > p_\alpha$ (borne fixée), alors $(E_i/E_j)\ \psi_k\ (E_m/E_n)$ est une zone de similitude (p. 97). Pour $p_\alpha$, le livre propose « la demi-somme des valeurs maximum » (cf. annexe III, p. 122). Annulation de la différence répétée : une opposition répétée n'est transcrite qu'une fois ($b/c = x_1$, Remarque 1, p. 97).

> [!NOTE]
> Le programme compare la **somme** $P_1 + P_2$ à la borne, et non la moyenne : seule la somme reproduit l'exemple de l'annexe III (choix D1, [Étape 4](../etapes/4-comparaison.md)).

### 5.2 Chaînes de similitude (Alg. 3, p. 97-100)

Suite de $n \geq 1$ zones imbriquées ; le **groupe opérateur** (série ordonnée des opérateurs en tête de la chaîne) définit la catégorie de la chaîne.

### 5.3 Homogénéité (Alg. 4-5, p. 100-102)

Deux chaînes d'une même catégorie sont homogènes si leurs zones successives le sont deux à deux ; le test calcule quatre expressions $P(I)$ à $P(IV)$, moyennes des proximités croisées, et retient l'homogénéité si l'une dépasse la borne $p_s$. Cas particulier : adjonction finale $\delta_1$ métonymique (p. 102).

> [!NOTE]
> Comme pour les zones, le programme compare des **sommes** : une moyenne de deux proximités ne dépasse jamais 28 (choix C2, [Étape 5](../etapes/5-domaines.md)).

### 5.4 Les domaines sémantiques (p. 104-107)

Un domaine est l'ensemble des chaînes d'une même catégorie, adjonctions comprises, homogènes entre elles. Dimension = nombre de lignes × nombre de colonnes. Deux séquences d'un même domaine reçoivent la même interprétation sémantique. La lecture relève du **principe de la double différence** (p. 110) : différence interne (invariant $\Delta_x$) et différence externe (absence spécifique).

### 5.5 Dépendances entre domaines (Alg. 6-7, p. 106-107)

Origine $O(S_n)$ = énoncé placé à gauche de la séquence. Relations entre domaines : $D_x \oplus D_y$ (origines totalement communes), $D_x \supset D_y$ (inclusion), $D_x \cap D_y$ (intersection) ; quand les origines sont disjointes, quatre degrés de dépendance notés par des flèches ($D_x \Rightarrow D_y$ pour le premier, $D_x \to D_y$ pour le troisième), une relation réciproque, et $D_x \mid D_y$ (disjoints). Le programme nomme les quatre degrés DEP1 à DEP4 et note la relation réciproque $\rightleftarrows$ (voir [Étape 6](../etapes/6-relations-domaines.md)).

### 5.6 Hyperdomaines et densité sémantique

Les **hyperdomaines** regroupent les domaines ayant au moins une origine commune (exemple de l'annexe III, p. 126 : huit récits de Jeanne d'Arc, 126 énoncés, 140 relations, 29 domaines, 10 hyperdomaines). **Densité sémantique** $\gamma_x = 2h'_x / n_x(n_x - 1)$ et **congruence** de deux ensembles d'énoncés (Alg. 8, annexe II, p. 118-120) : un corpus $C_i$ congruent avec le noyau enrichit le corpus.

## 6. Ce que le texte laisse ouvert

Sept points que ni le livre ni le manuel ne fixent, et que toute reconstruction doit documenter ($\varphi_6$ non défini ; liste des connexions non close ; pondérations provisoires ; conflits S4 laissés au linguiste ; place des modalités ; portée de l'annexe I ; « nous » non couvert) : voir [Choix d'adaptation et limites](choix-et-limites.md).
