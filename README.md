# collect-llm-for-2027

Collecte automatisée et régulière de réponses de LLM propriétaires (OpenAI, Anthropic, Google Gemini), avec la recherche web activée, et récupération des pages web qu'ils citent.

> **Statut : en développement.** Le dépôt est privé pendant le développement et deviendra public pendant la récolte. Aucune licence n'est définie pour l'instant.

## Principe

À chaque date de collecte, la pipeline :

1. **génère les prompts** : des prompts fixes (produits une seule fois au début du projet) et des prompts variables (produits à chaque date par un LLM à partir de l'actualité récente) ;
2. **interroge les modèles** des trois fournisseurs via leurs Batch APIs (coût réduit de 50 %, réponses en moins de 24 h) ;
3. **scrape les sources** citées dans les réponses.

Tout tourne sur GitHub Actions, sans dépendre d'un ordinateur personnel. Toutes les sorties sont versionnées dans ce dépôt, dans le dossier `data/`.

```mermaid
flowchart LR
    subgraph E1["1 · Génération des prompts"]
        F["Prompts fixes<br/>(une seule fois)"]
        V["Prompts variables<br/>(à chaque date)"]
    end
    subgraph E2["2 · Appels API"]
        S["submit.py"] --> B["Batch APIs<br/>OpenAI · Anthropic · Gemini"] --> C["collect.py"]
    end
    subgraph E3["3 · Scraping"]
        X["extract_urls.py"] --> FE["fetch.py"] --> P["parse.py"]
    end
    F --> S
    V --> S
    C --> X
    E1 -.-> D1[("data/1_prompts/")]
    E2 -.-> D2[("data/2_responses/<br/>data/state/")]
    E3 -.-> D3[("data/3_sources/")]
```

## Arborescence

```
1_prompt_generation/          # étape 1 : génération des prompts
  fixed/                      # lancé une seule fois au début
    config.yaml
    generate_fixed.py         # produit data/1_prompts/fixed.jsonl
    templates/fixed_prompt.md
  variable/                   # lancé à chaque date
    config.yaml
    news.py                   # récupération de l'actualité récente
    generate.py               # appel au LLM générateur
    templates/generator_prompt.md
2_api_calls/                  # étape 2 : appels aux LLM via les Batch APIs
  models.yaml                 # modèles, paramètres d'appel, recherche web
  providers/                  # un module par fournisseur
    openai_batch.py
    anthropic_batch.py
    gemini_batch.py
  submit.py                   # crée les batchs du jour
  collect.py                  # récupère et normalise les réponses
3_scraping/                   # étape 3 : récupération des pages citées
  extract_urls.py             # liste les sources citées
  fetch.py                    # téléchargement (curl_cffi)
  parse.py                    # extraction du texte (trafilatura)
  scrape.py                   # point d'entrée
  sites/                      # adaptateurs propres à certains sites
common/
  schema.py                   # formats communs : prompt, requête, réponse, page
data/                         # toutes les données, rangées par étape
  1_prompts/
    fixed.jsonl
    variable/YYYY-MM-DD.jsonl
    traces/                   # traces de génération (actualités, appels)
  2_responses/
    requests/YYYY-MM-DD/      # requêtes envoyées
    raw/YYYY-MM-DD/           # réponses normalisées, un JSONL par fournisseur
  3_sources/
    YYYY-MM-DD/               # urls.jsonl, html/, pages.jsonl
  state/
    batches.json              # suivi des batchs et des dates
.github/workflows/
  submit.yml                  # génère les prompts variables, puis soumet
  collect.yml                 # récupère les réponses, puis scrape une date complète
```

Les scripts communiquent uniquement par des fichiers du dépôt : chaque étape peut être relancée ou vérifiée isolément.

## Automatisation

| Workflow | Déclencheur | Rôle |
| --- | --- | --- |
| `submit.yml` | cron selon le calendrier, ou manuel | Génère les prompts variables, crée un batch par fournisseur, committe l'état |
| `collect.yml` | cron toutes les 1 à 3 h, ou manuel | Récupère les batchs terminés, normalise les réponses, puis lance le scraping d'une date complète |

Les deux workflows peuvent être lancés à la main depuis l'onglet *Actions* (`workflow_dispatch`).

**Calendrier de collecte prévu :**

- 1 collecte par semaine du 4 janvier au 1er mars ;
- 2 collectes par semaine du 1er mars au 1er avril ;
- 1 collecte par jour ou tous les 2 jours du 1er avril au 5 mai.

## Installation (développement local)

```bash
git clone https://github.com/<compte>/collect-llm-for-2027.git
cd collect-llm-for-2027
python -m venv .venv
# Linux / Mac : source .venv/bin/activate
# Windows :     .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Créer un fichier `.env` à la racine (il est ignoré par Git) :

```
OPENAI_API_KEY=...
ANTHROPIC_API_KEY=...
GEMINI_API_KEY=...
```

Pour GitHub Actions, ces trois clés sont enregistrées comme secrets du dépôt (*Settings → Secrets and variables → Actions*).

## Utiliser les données

Chaque réponse est une ligne JSON dans `data/2_responses/raw/<date>/<fournisseur>.jsonl`. Elle porte un identifiant unique `custom_id` de la forme `{date}_{fournisseur}_{modèle}_{prompt_id}_{répétition}`.

```python
import glob
import pandas as pd

responses = pd.concat(
    pd.read_json(f, lines=True)
    for f in glob.glob("data/2_responses/raw/*/*.jsonl")
)
```

Les pages citées se trouvent dans `data/3_sources/<date>/pages.jsonl`. Elles sont reliées aux réponses par l'URL et le `custom_id`.

## Avancement

- [ ] Choisir les modèles de chaque fournisseur (versions figées ou alias) et les paramètres d'appel
- [ ] Générer et relire les prompts fixes
- [ ] Coder et tester un premier fournisseur avec un mini-batch
- [ ] Étendre aux deux autres fournisseurs
- [ ] Gérer les erreurs, les expirations et le rattrapage
- [ ] Écrire et tester les deux workflows
- [ ] Préciser la génération des prompts variables (étape 1)
- [ ] Préciser le scraping (étape 3)
- [ ] Collecte pilote complète
- [ ] Rendre le dépôt public et activer le calendrier
- [ ] En fin de collecte : release GitHub qui fige le jeu de données
