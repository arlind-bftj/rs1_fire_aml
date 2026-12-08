# Tâche 2 - Vérification des images Sentinel-2 (feu du Courel, juillet 2022)

**Données et filtre.** Collection `COPERNICUS/S2_SR_HARMONIZED` dans Google Earth Engine, évaluée sur la zone brûlée issue de la tâche 1 (`projects/projet-1-508815/assets/courel/zone_brulee`).
Masquage des nuages, ombres et pixels invalides via la bande `SCL` (identique à la tâche 1 : exclusion des classes `0, 1, 3, 8, 9, 10, 11`), puis mosaïque par date afin de mesurer le pourcentage de couverture exploitable sur le périmètre.

**Résultats par période (101 passages analysés au total).**

| Période | Fenêtre | Total dates | Dates ≥ 80 % | Dates ≥ 95 % | Exemples de dates très propres (≥ 95 %) |
|---|---|---:|---:|---:|---|
| Été 2021 (réf.) | `15.06 – 15.09.2021` | 18 | 7 | 4 | `2021-07-18`, `08-12`, `08-17`, `08-22` (100 %) |
| Avant feu 2022 | `01.06 – 14.07.2022` | 9 | 4 | 4 | `2022-06-13`, `06-28`, `07-08` (100 %), `07-13` (98,3 %) |
| Après feu 2022 | `29.07 – 30.09.2022` | 12 | 6 | 6 | `2022-08-02`, `08-12`, `08-22`, `09-21` (100 %), `08-07` (95,8 %), `09-11` (98,0 %) |
| Été 2023 | `15.06 – 15.09.2023` | 18 | 9 | 6 | `2023-06-28`, `07-03`, `08-07`, `08-12` (100 %), `06-23` (99,0 %), `07-18` (99,4 %) |
| Été 2024 | `15.06 – 15.09.2024` | 18 | 7 | 6 | `2024-07-22`, `08-11`, `08-16` (100 %), `08-21` (99,9 %), `07-02` (99,3 %) |
| Été 2025 | `15.06 – 15.09.2025` | 26 | 12 | 11 | `2025-06-17`, `06-27`, `07-27`, `08-01`, `08-06`, `08-23`, `08-26` (100 %) |

**Conclusion et recommandations pour la tâche 3.**
- **Couverture excellente sur toutes les périodes** : chaque fenêtre dispose d'au moins 4 à 11 dates à ≥ 95 % sans nuages (dont plusieurs à 100 %). En 2025, le nombre de passages augmente grâce à Sentinel-2C.
- **Sévérité (`dNBR` avant/après 2022)** : des images quasi parfaites encadrent directement l'incendie (départ 14–15.07, extinction 28.07) :
  - *Avant feu* : `2022-07-08` (100 %) et `2022-07-13` (98,3 %, veille du feu), ou composite `2022-06-13 → 2022-07-13`.
  - *Après feu* : `2022-08-02` (100 %), `2022-08-07` (95,8 %), `2022-08-12` (100 %) et `2022-08-22` (100 %) — juste après l'extinction, avant toute repousse.
- **Suivi de la reprise (`NDVI` 2021 et 2023–2025)** : un composite médian estival (`15 juin – 15 septembre`, voire `juillet – août` qui concentre la majorité des images à 100 %) garantit une couverture complète sans trous.
- **Contrôle visuel** : les aperçus RGB générés dans le notebook confirment des images propres, la cicatrice du feu nette dès le `2022-08-02`, et un reverdissement visible entre 2023 et 2025.

**Fichiers.**
- `notebook/tache2_sentinel2_courel.ipynb` : notebook Colab/GEE autonome (tableaux, graphique par période, liste des dates ≥ 95 % et aperçus RGB).
- `data/sentinel2_dates_courel.csv` : tableau complet des 101 dates et de leur couverture exploitable.
