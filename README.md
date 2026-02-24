# Économie du nucléaire français — Analyse financière

Modèles financiers détaillés pour évaluer la rentabilité du parc nucléaire français, de la première génération CP1 (1982) à l'EPR de Flamanville (2024).

## Fichiers

### `Analyse_Breakeven_EPR_Flamanville.xlsx`

Analyse de rentabilité de l'EPR de Flamanville 3 (1 650 MWe brut / 1 330 MWe net). Modélise les flux de trésorerie sur 60 ans à partir de la mise en service (2024) et calcule le point mort selon différents scénarios de prix et de coût de construction.

**Résultat principal :** au prix régulé de 70 €/MWh et un coût de construction de 19,1 Md€ (Cour des comptes 2020), le breakeven est atteint en **73 ans** — au-delà de la durée de vie de 60 ans. Il faut un prix soutenu > 80 €/MWh pour que le réacteur soit rentable sur sa durée de vie.

4 onglets : Hypothèses · Modèle Financier · Sensibilité · Méthodologie

### `Cycle_de_Vie_Reacteur_Nucleaire_FR.xlsx`

Cycle de vie complet d'un réacteur CP1 900 MWe typique (Gravelines, Tricastin, Dampierre…) de 1982 à 2052. Intègre les 5 phases historiques : âge d'or, maturité, ARENH, crise 2022, et projections post-2026. Inclut les investissements Grand Carénage (VD2 à VD6).

**Résultat principal :** breakeven atteint en **~16 ans** (1998), ROI de **101 %** à 60 ans (profit cumulé ~1,24 Md€ pour un investissement initial de 1,22 Md€). Rentabilité modeste mais solide pour une infrastructure à très long terme.

3 onglets : Hypothèses · Cycle de Vie · Comparaison CP1 vs EPR

## Sources

**Cour des comptes**
- [Les coûts de la filière électronucléaire (2012)](https://www.ccomptes.fr/fr/publications/les-couts-de-la-filiere-electro-nucleaire) — rapport fondateur, première estimation exhaustive des coûts du parc
- [Le coût de production de l'électricité nucléaire — actualisation 2014](https://www.ccomptes.fr/fr/publications/le-cout-de-production-de-lelectricite-nucleaire-actualisation-2014) — mise à jour post-Fukushima, impact du Grand Carénage
- [L'analyse des coûts du système électrique en France (2021)](https://www.ccomptes.fr/fr/publications/lanalyse-des-couts-du-systeme-electrique-en-france) — comparaison inter-filières, coût nucléaire existant ~42-60 €/MWh
- [La filière EPR (janvier 2025)](https://www.ccomptes.fr/fr/publications/la-filiere-epr) — réévaluation Flamanville à 23,7 Md€, rentabilité « médiocre », risques EPR2

**Commission de Régulation de l'Énergie (CRE)**
- [Évaluation des coûts complets du nucléaire historique 2026-2028 (sept. 2025)](https://www.cre.fr/actualites/toute-lactualite/la-commission-de-regulation-de-lenergie-publie-son-evaluation-des-couts-complets-de-production-de-lelectricite-au-moyen-des-centrales-electronucleaires-historiques-pour-la-periode-2026-2028.html) — coût complet retenu : 60,3 €/MWh
- [Rapport complet (PDF)](https://www.cre.fr/fileadmin/Documents/Rapports_et_etudes/2025/Rapport_CRE_Couts_du_nucleaire.pdf) — décomposition détaillée OPEX/CAPEX sur 160 pages

**Agence Internationale de l'Énergie (AIE/IEA)**
- [Projected Costs of Generating Electricity 2020](https://www.iea.org/reports/projected-costs-of-generating-electricity-2020) — LCOE comparatifs nucléaire/renouvelables/fossiles, données de 24 pays

**EDF**
- [Résultats annuels et documents réglementaires](https://www.edf.fr/groupe-edf/espaces-dedies/finance/informations-financieres/publications-financieres) — données de production, investissements, comptes consolidés

**World Nuclear Association (WNA)**
- [Nuclear Power in France](https://world-nuclear.org/information-library/country-profiles/countries-a-f/france) — profil technique du parc, historique des réacteurs CP0/CP1/CP2/N4
- [Economics of Nuclear Power](https://world-nuclear.org/information-library/economic-aspects/economics-of-nuclear-power) — benchmarks internationaux coûts de construction et LCOE

**SFEN (Société Française d'Énergie Nucléaire)**
- [Décryptage du rapport CRE : les 60 €/MWh du nucléaire existant (oct. 2025)](https://www.sfen.org/rgn/decryptage-que-representent-vraiment-les-60-e-mwh-du-nucleaire-existant-calcules-par-la-cre/) — analyse méthodologique
- [Précisions sur le rapport Cour des comptes filière EPR (jan. 2025)](https://www.sfen.org/rgn/precisions-de-la-sfen-sur-le-rapport-de-la-cour-des-comptes-au-sujet-de-la-filiere-epr/) — contexte industriel et comparaison internationale

## Notes méthodologiques

- Tous les montants sont en euros constants 2024 (inflation 2010→2024 : +30 %)
- Facteur de charge : 80 % (EPR) / 76 % historique (CP1)
- Escalade OPEX : +1 %/an réel · Escalade prix : +0,5 %/an réel
- Les modèles sont entièrement paramétrés : modifiez les hypothèses pour tester vos propres scénarios

## Licence

Données publiques, analyse libre de droits. Citez les sources originales si vous réutilisez les chiffres.
