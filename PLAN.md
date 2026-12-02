# Mini-projet AML — Reprise de la végétation après un incendie en Galice

**Question.** Comment la sévérité du feu est-elle liée à la vitesse de reprise de la végétation et à l’écart au niveau d’avant le feu ?

**Cas pilote.** Folgoso do Courel, juillet 2022 (EMSR599, zone 01). Comparer les mêmes mois avant le feu et durant les étés 2023 à 2025. Choisir un témoin voisin de couvert comparable et épargné sur la période. Vérifier les feux ultérieurs, dont Larouco en 2025, et écarter les secteurs rebrûlés de toutes les courbes. Les fichiers de `datasets/spainfire/` servent au contexte régional.

## Plan d’analyse

1. **Sévérité.** Calculer le dNBR avec Sentinel‑2 avant et après le feu dans Google Earth Engine via Python. Cartographier les classes et justifier leurs seuils.
2. **Reprise.** Tracer le NDVI par classe avec le témoin. Mesurer le gain annuel moyen du premier au dernier été, l’écart au niveau d’avant le feu au dernier été et, entre deux étés, le gain de NDVI moins celui du témoin. Cartographier l’écart final.
3. **Machine learning.** Choisir après analyse des courbes. Évaluer une régression par son erreur absolue moyenne sur des secteurs réservés, comparée à une prédiction moyenne, ou un regroupement par la silhouette et la stabilité des groupes. Examiner le type de végétation si possible.

## Trois tâches pour démarrer

| Personne | Tâche | Résultat attendu |
|---|---|---|
| 1 | Récupérer le contour et la date du feu, repérer le témoin et vérifier les feux ultérieurs. | Carte du périmètre, du témoin et des éventuels secteurs rebrûlés. |
| 2 | Vérifier les images Sentinel‑2 dans GEE pour l’avant/après et les étés de suivi. | Tableau des dates et de la couverture exploitable après filtrage des nuages et des ombres. |
| 3 | Préparer un essai GEE en Python et le lancer avec les zones et fenêtres validées. | Carte de dNBR et courbes NDVI sur quelques secteurs, avec les mesures de reprise. |

**Rendu.** Rapport court et code source le **19 janvier 2027**. Oral de **15 minutes** prévu le **20 janvier 2027**, date à confirmer.

[Copernicus EMSR599](https://mapping.emergency.copernicus.eu/activations/EMSR599/) · [Périmètres de la Xunta](https://ideg.xunta.gal/servizos/rest/services/PBA/Afeccions_outras_Riscos/MapServer/1) · [Sentinel‑2 dans GEE](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2_SR_HARMONIZED)
