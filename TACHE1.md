# Tâche 1 — Zones d'étude du feu du Courel (juillet 2022)

**Feu.** Folgoso do Courel – A Pobra do Brollón, n° Xunta `2022270109` (Copernicus EMSR599, AOI01).
Départ les 14–15.07.2022 (surtout foudre), extinction le 28.07.2022 à 11 h 53.
Cinq départs de feu se sont rejoints (deux à Vilamor, Seceda, deux à Saa) : Seceda est inclus dans le périmètre.
→ L'image « après feu » doit être prise **après le 28.07.2022**.

**Périmètre.** Périmètre officiel de la Xunta : **12 838 ha**. Copernicus EMSR599 : 13 249 ha (écart ≈ 3 %).

**Exclusions.** Petits feux de 2017 à 2025 qui touchent le périmètre : **3 ha** au total.
Zone analysable : **12 835 ha**. Pas de feu important après 2022 (Larouco 2025 n'a pas atteint la zone).

**Végétation avant le feu (CORINE 2018).** Landes / bruyères 50 %, conifères 23 %, feuillus 17 %, forêt-arbustes en mutation 7 %.

**Zone témoin.** Anneau de 1 à 5 km autour du feu ; pixels jamais brûlés entre 2012 et 2026 (Xunta + MODIS) ;
même gamme d'altitude que le feu (580–1 228 m) ; témoin défini **par classe CORINE**.

| Classe | ha brûlé | ha témoin | NDVI 2021 brûlé | NDVI 2021 témoin | Alt. brûlé | Alt. témoin | Écart moyen 2017–21 | Std de l'écart |
|---|---|---|---|---|---|---|---|---|
| 322 Landes / bruyères | 6 410 | 5 551 | 0,673 | 0,716 | 958 | 930 | −0,044 | 0,006 |
| 312 Conifères | 2 985 | 1 787 | 0,693 | 0,714 | 857 | 756 | −0,013 | 0,005 |
| 311 Feuillus | 2 198 | 5 607 | 0,772 | 0,840 | 738 | 847 | −0,072 | 0,004 |
| 324 Forêt-arbustes | 939 | 1 384 | 0,701 | 0,785 | 870 | 947 | −0,087 | 0,004 |

**Validation.** De 2017 à 2021, le NDVI d'été de la zone brûlée et du témoin évoluent en parallèle dans les 4 classes
(std de l'écart ≤ 0,006). Le témoin est un peu plus vert, mais l'écart est constant : il s'annule dans
« gain de NDVI moins gain du témoin » (différence de différences).

**Limites.** Altitude du témoin différente d'environ 100 m pour les feuillus et les conifères ;
légère baisse du NDVI des conifères brûlés en 2021, juste avant le feu.

**Fichiers.**
- Assets GEE : `projects/projet-1-508815/assets/courel/zone_brulee` et `projects/projet-1-508815/assets/courel/temoin`
  (valeur du pixel = classe CORINE : 322, 312, 311, 324)
- `notebooks/tache1_zones_courel.ipynb` : notebook autonome qui reconstruit tout
- `data/` : périmètre, zone d'étude, exclusions (GeoJSON), tableau de validation (CSV)
- `figures/` : carte HTML et graphique de validation du témoin

Sources : [Copernicus EMSR599](https://mapping.emergency.copernicus.eu/activations/EMSR599/) ·
[Périmètres de la Xunta](https://ideg.xunta.gal/servizos/rest/services/PBA/Afeccions_outras_Riscos/MapServer/1) ·
communiqués de la Consellería do Medio Rural (juillet 2022)
