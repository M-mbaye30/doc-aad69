---
title: 7. Hyperdomaines
weight: 7
---

# Étape 7 : hyperdomaines

<div class="fiche">

**Entrée** : relations entre domaines · **Sortie** : hyperdomaines numérotés · **Page** : Hyperdomaines  
**Fichier** : `modules/hyperdomaines.py`

</div>

Un **hyperdomaine** est un groupe de domaines qui ont des origines en commun. Dans l'exemple du livre, 29 domaines (p. 125) donnent 10 hyperdomaines (p. 126). L'analyste les nomme ensuite d'après leur fonction dans le discours : « naissance », « réception de l'ordre », « combat »… Certains hyperdomaines ne contiennent qu'un domaine.

## Règle

Deux domaines **se recoupent** s'ils ont au moins une origine commune, c'est-à-dire s'ils sont reliés par :

| <span class="v69">1969</span> | <span class="v72">1972</span> |
| --- | --- |
| $\oplus$, $\supset$, $\subset$ ou $\cap$ | IDORG, INCLU ou INTER |

Un hyperdomaine est un ensemble de domaines qui se recoupent **de proche en proche** : si A recoupe B et B recoupe C, A, B et C forment un seul hyperdomaine.

Pour chaque hyperdomaine, le programme calcule aussi l'**origine commune** à tous ses domaines. Si elle est vide, l'hyperdomaine ne vérifie pas la lecture stricte du livre (« au moins une origine commune » à tous les domaines), et l'interface le montre.

## Nommer les hyperdomaines

Le programme numérote les hyperdomaines dans l'ordre d'apparition de leurs domaines. Il ne les nomme pas : le nom est une interprétation de l'analyste (p. 126). La page **Hyperdomaines** permet de saisir un nom pour chacun ; les noms sont repris dans le journal et dans l'export.

## Choix de reconstruction

| Id | Choix | Raison |
| --- | --- | --- |
| H1 | Regroupement de proche en proche | Le découpage obtenu est unique. L'origine commune à tous les domaines est affichée pour contrôle. |
| H2 | Calculés aussi en 1972, marqués « extension, absente du manuel » | Le mot n'apparaît pas dans le manuel. Désactivable dans les réglages. |
| H3 | Numérotés, pas nommés | Le nom relève de l'analyste. |
