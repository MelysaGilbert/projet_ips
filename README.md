# Projet IPS

Ce script lit les fichiers d'IPS (Indice de Position Sociale) des collèges et des lycées du Rhône, puis calcule des statistiques (moyenne, minimum, maximum) pour chaque niveau, et écrit une synthèse dans un fichier CSV.

## Les données

Deux fichiers CSV, une ligne par établissement :
- `ips-colleges-rhone.csv` : IPS des 173 collèges du Rhône
- `ips-lycees-rhone.csv` : IPS des 115 lycées du Rhône

Source : DEPP, data.education.gouv.fr

À télécharger et copier dans le dossier `data/` avant de lancer le script.

## Installer

Depuis le dossier du projet ouvert dans VS Code :

```bash
uv venv
uv pip install -r requirements.txt
```
## Lancer
```bash
uv run python main.py

la sortie : 
Niveaux : 2
     niveau  etablissements  ips_moyen  ips_median  ips_min  ips_max
0  collèges             173      110.8       110.5     69.1    154.1
1    lycées             115      112.1       114.7     69.6    153.3
```
## Résultats
```bash
niveau,etablissements,ips_moyen, ips_median, ips_min,ips_max
collèges,173,110.8,110.5,69.1,154.1
lycées,115,112.1,114.7,69.6,153.3

"Il y a plus de collèges que de lycées dans le Rhône, mais un ips moyen equivalent. Ce qui signifie qu'il y a plus d'oseille dans les lycées"