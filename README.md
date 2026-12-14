# TD1 VéloCité – Qualité des données (BDOE647)

Séance 1 du module BDOE647 (tests d'intégration et migrations de données) : évaluer la qualité de la base legacy VéloCité avant sa migration de MySQL vers PostgreSQL.

## Livrables

| Fichier | Contenu |
| --- | --- |
| `COMPTE_RENDU.md` | Fiche d'anomalies (annexe A) + réponses aux questions des parties 0 à 3 |
| `rules/regles_qualite.yml` | Les 2 règles fournies + 19 règles ajoutées (les 6 dimensions) |
| `reports/rapport_qualite.md` | Rapport du script sur la base legacy (MySQL) |
| `reports/rapport_synthetique.md` | Rapport sur les données synthétiques (partie 3) |

## Relancer les contrôles

```powershell
docker compose up -d
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python scripts/check_quality.py --db-url "mysql+pymysql://velocite:velocite@localhost:3307/velocite_legacy"
```

Variante sans Docker : `--db-url "sqlite:///data/velocite_legacy.db"`.

Les instructions d'origine du kit sont dans `README_kit.md`.
