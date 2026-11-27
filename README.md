# demo2test

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![PySide6](https://img.shields.io/badge/GUI-PySide6%20%28Qt%206%29-41CD52?logo=qt)
![pytest-bdd](https://img.shields.io/badge/tests-pytest--bdd-0A9EDC?logo=pytest)
![Ollama](https://img.shields.io/badge/LLM-Ollama%20%7C%20OpenAI-black?logo=ollama)
![CI](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=github-actions)
![License](https://img.shields.io/badge/license-MIT-green)

> **D'une démonstration à un test BDD automatisé.** Un testeur joue son scénario dans une application Qt ; demo2test capture les interactions, les abstrait en actions métier, les rattache au catalogue de steps existant (règles → recherche → LLM vérifié) et génère un scénario Gherkin exécutable — puis mesure ce que chaque étage apporte réellement.

<p align="center">
  <img src="docs/demo.gif" alt="Démonstration enregistrée" width="420">
  &nbsp;
  <img src="docs/generated_feature.png" alt="Test Gherkin généré" width="470">
</p>

*À gauche : une démonstration rejouée. À droite : le test généré (65 événements → 5 steps métier + 4 vérifications), exécuté avec succès.*

---

## ✨ Pourquoi ce projet

| Approche | Problème |
|---|---|
| Test GUI manuel | Lent, coûteux à maintenir |
| Enregistrement macro | Scripts fragiles, illisibles, niveau implémentation |
| **demo2test** | **Test au niveau métier, dans le vocabulaire de l'équipe, synchronisé et relu avant intégration** |

L'IA intervient seulement là où les règles ne suffisent pas, ses propositions sont **vérifiées contre la trace**, et son apport est **mesuré** sur un banc d'évaluation avec injection de mutations.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    A[Application Qt<br/>NoC Config Studio] -->|filtre d'événements<br/>+ signaux + observation| B[Enregistreur<br/>trace JSONL]
    B --> C[Regroupement<br/>événements → actions]
    C --> D{Rattachement au catalogue}
    D -->|1| R[Règles<br/>signature exacte]
    D -->|2| S[Recherche<br/>recouvrement + similarité]
    D -->|3| L[LLM + RAG<br/>top-k candidats]
    L --> V[Vérification<br/>ancrage dans la trace]
    D -->|4| G[Steps génériques<br/>filet de sécurité]
    R & S & V & G --> E[Vérifications<br/>checkpoints + règles + LLM vérifié]
    E --> F[.feature Gherkin<br/>+ rapport de relecture]
    F --> X[pytest-bdd + pytest-qt<br/>exécution / régression]
    X --> M[Banc de mutation<br/>9 régressions injectées]
```

| Étape | Module | Ce qu'elle fait |
|---|---|---|
| Instrumentation | `recorder/recorder.py` | Filtre d'événements Qt, signaux, observation des effets, checkpoints `Ctrl+Maj+K` |
| Regroupement | `abstraction/actions.py` | 12 frappes + 2 corrections → 1 action `set` ; clics sans effet → inertes |
| Catalogue | `catalog_import.py` | Extrait du code pytest-bdd par analyse AST — pas de liste à maintenir en double |
| Rattachement | `abstraction/matching.py` | Règles → recherche → LLM vérifié → générique |
| Vérifications | `abstraction/assertions.py` | Checkpoints, règles sur effets observés, LLM vérifié ; délai asynchrone conservé |
| Génération | `gherkin.py` | `.feature` commenté + `review.json` (couverture, propositions rejetées) |
| Exécution | `bdd/steps.py` | Synchronisation par condition (`waitUntil`), jamais par `sleep` fixe |
| Mutations | `bdd/mutants.py` | 9 régressions réalistes injectées pour valider les vérifications générées |

---

## 📊 Résultats

### Banc automatisé (12 démonstrations)

| Stratégie | Précision | Rappel | F1 | Scénarios exacts | Tests exécutables |
|---|---|---|---|---|---|
| `generic` (macro) | 2 % | 4 % | 3 % | 0 % | 100 % |
| `rules` | 88 % | 94 % | 91 % | 75 % | 100 % |
| `rules+retrieval` | 91 % | 96 % | 93 % | 83 % | 100 % |
| **`rules+llm`** | **100 %** | **100 %** | **100 %** | **100 %** | 100 % |
| **`rules+retrieval+llm`** | **100 %** | **100 %** | **100 %** | **100 %** | 100 % |

LLM : `qwen2.5:3b` local (Ollama, CPU, Windows) · température 0 · seulement **3 appels LLM sur 12 démonstrations**.

### Validation indépendante (3 démonstrations enregistrées par une autre personne)

| Stratégie | Précision | Rappel | Scénarios exacts |
|---|---|---|---|
| `rules` | 65 % | 83 % | 33 % |
| `rules+retrieval` | 76 % | 89 % | 67 % |
| **`rules+retrieval+llm`** | **100 %** | **100 %** | **100 %** |

Ce jeu indépendant a révélé **deux bugs**, corrigés depuis et couverts par des tests de non-régression.

Détail complet : [`eval/RESULTS.md`](eval/RESULTS.md) · [`eval/RESULTS_llm.md`](eval/RESULTS_llm.md)

---

## 🛠️ Stack

| Composant | Technologie |
|---|---|
| Application sous test | PySide6 / Qt 6 |
| LLM local | Ollama (`qwen2.5:3b`) |
| API alternative | Compatible OpenAI |
| Framework de tests | pytest · pytest-qt · pytest-bdd |
| CI | GitHub Actions |
| Instrumentation | Filtre d'événements Qt + analyse AST |

---

## 🚀 Installation et utilisation

```bash
pip install -e ".[dev]"

# 1. Enregistrer une démonstration (Ctrl+Maj+K = checkpoint, fermer = arrêt)
demo2test record demo.jsonl

# 2. Générer le test Gherkin
demo2test generate demo.jsonl -n "Configure a NoC" -o features/
demo2test generate demo.jsonl -n "Configure a NoC" --llm ollama:qwen2.5:3b

# 3. Exécuter le test généré
demo2test run features/

# Avec la bibliothèque de steps d'une autre équipe
demo2test generate demo.jsonl --steps path/to/their_steps/ --llm ollama:qwen2.5:3b

# Rejouer le banc sans GPU (résultats identiques)
python eval/run_eval.py --llm replay:eval/llm_cache.json

# Remesurer avec un modèle local
ollama pull qwen2.5:3b
python eval/run_eval.py --llm ollama:qwen2.5:3b --record-llm eval/llm_cache.json

# Tests + banc de mutation
pytest -q
python eval/mutation_eval.py
```

Exemples complets : [`examples/`](examples/) (scénario `.feature`, rapport de relecture, trace brute).

---

## 🔑 Choix de conception

**Identification par nom accessible.** Le même identifiant sert à l'enregistrement, au Gherkin et à l'exécution — levier d'accessibilité pour l'application testée.

**Le catalogue, c'est le code.** Extrait par analyse AST sans import : un step proposé existe forcément dans la bibliothèque exécutable, sans liste à maintenir en double.

**LLM encadré.** Candidats limités aux *k* steps les plus pertinents (RAG), température 0, sortie JSON, puis vérification en trois points (step existant, actions cohérentes, paramètres dans la trace). Une proposition invérifiable est rejetée et tracée — jamais acceptée « par confiance ».

**Le test généré doit pouvoir échouer.** Le banc de mutation exécute les tests contre 9 versions défectueuses de l'application : fausse alerte et absence de détection sont toutes les deux mesurées.

---

## Limites et suites

- Évaluation sur 12 démonstrations et une application : les 100 % montrent que la chaîne fonctionne, pas qu'elle généraliserait telle quelle à une application industrielle.
- Regroupement en actions à base de règles : un modèle de segmentation appris serait l'étape suivante pour des UI plus riches (menus, glisser-déposer).
- La CI exécute déjà les tests générés et publie les scénarios comme artefacts.

---

*Python 3.10+ · PySide6 (Qt 6) · pytest · pytest-qt · pytest-bdd · Ollama / API compatible OpenAI · GitHub Actions*
