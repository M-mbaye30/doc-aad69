---
title: Lancer l'application
weight: 2
---

# Lancer l'application

Depuis la racine du dépôt, environnement virtuel activé :

```bash
python AAD69/interface/app.py
```

Ouvrir ensuite <http://127.0.0.1:5000> dans le navigateur. L'application tourne sur la machine : rien n'est envoyé en ligne, sauf les textes soumis au linguiste LLM.

## Activer le linguiste LLM

L'analyse par Stanza et Grew fonctionne sans clé d'API. Le [linguiste LLM](../outils/linguiste-llm.md) est facultatif. Pour l'utiliser, créer à la racine du dépôt un fichier `.env` :

```dotenv
MISTRAL_API_KEY=votre_cle_api
```

| Variable | Rôle | Valeur par défaut |
| --- | --- | --- |
| `MISTRAL_API_KEY` | clé d'API Mistral | aucune |
| `MISTRAL_MODEL` | modèle utilisé | `mistral-large-4` |

L'accès au modèle dépend de l'offre souscrite : un compte gratuit ne garantit pas l'accès au modèle par défaut.

> [!CAUTION]
> Les textes soumis au linguiste sont envoyés à Mistral. N'utiliser que des textes non confidentiels. Le fichier `.env` est ignoré par Git : la clé ne doit jamais être publiée.

## Déroulement d'une analyse

1. Sur la page **Corpus**, charger un corpus (voir [Préparer un corpus](corpus.md)).
2. Choisir la version affichée, dans le bandeau du haut : **Les deux** côte à côte (par défaut), <span class="v69">1969</span> seule ou <span class="v72">1972</span> seule.
3. Avancer d'une page à l'autre avec le bouton « Étape suivante ». Chaque page correspond à une [étape](../etapes/1-analyse.md).
4. Corriger si besoin les énoncés, puis télécharger l'analyse en ZIP (voir [Export](../interface/export.md)).

Les résultats d'une version sont gardés en mémoire une fois calculés : revenir à une version déjà affichée ne relance pas le calcul.

## Corpus d'exemple

En mode développement, la page **Corpus** propose des corpus intégrés, dont le texte d'Alice de l'annexe I. Pour l'activer :

```bash
AAD69_MODE_DEVELOPPEMENT=1 python AAD69/interface/app.py
```
