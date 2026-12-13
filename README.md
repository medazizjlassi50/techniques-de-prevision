# Projet Techniques de prévision, ODD 7 : prévoir la production renouvelable en France

Groupe : Rayen Zayen, Yahia Kouroghli, Aziz Jlassi, Amine Akermi, Moetaz Bellaj, Jihed Marzouki
Encadrante : Dr. Hela Hammami · 3LBC BI · 2026/2027

## Contenu du dépôt
| Fichier | Rôle |
|---|---|
| `prevision_ODD7_final.ipynb` | Carnet : collecte (web scraping), 9 étapes, génération du rapport et des diapositives |
| `livrables/rapport_ODD7.docx` | Rapport court (5 pages au plus) |
| `livrables/presentation_ODD7.pptx` | Présentation (8 diapositives) |
| `livrables/serie_mensuelle.csv` | Série mensuelle utilisée (156 mois, 2013-2025) |
| `livrables/*.png` | Figures du rapport |
| `data/metadonnees_collecte.json` | Métadonnées lues sur la page data.gouv.fr (titre, date, licence, lien) et date de collecte |
| `data/eco2mix-national-cons-def.csv` | Fichier source (86 Mo), créé par le scraping ; copie locale utilisée si le réseau est coupé |

## Exécution
1. `pip install pandas numpy matplotlib statsmodels tensorflow ruptures requests beautifulsoup4 python-docx python-pptx ipykernel`
2. Ouvrir le carnet et lancer `Kernel > Restart & Run All` (environ 10 minutes, dont les réseaux de neurones).
3. `FORCER_COLLECTE = True` (cellule de collecte) refait le scraping ; mettre `False` pour réutiliser le fichier déjà présent dans `data/`.
4. Si le réseau est indisponible et que `data/eco2mix-national-cons-def.csv` existe, le carnet l'utilise et l'indique dans `data/metadonnees_collecte.json`.

## Données et sources
RTE, éCO2mix, données nationales consolidées et définitives : https://www.data.gouv.fr/datasets/donnees-eco2mix-nationales-consolidees-et-definitives
