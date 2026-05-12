# Simulateur ROI — Avis Vérifiés by Skeepers

Landing page interactive qui mesure l'impact business de la solution **Avis Vérifiés** sur un site e-commerce, à partir des hypothèses commerciales utilisées par Skeepers.

🔗 **[Accéder au simulateur en ligne](https://ykerau-coder.github.io/Impact-Avis-Verifies/)**

## Aperçu

Le simulateur permet de chiffrer, pour un prospect, l'impact estimé des avis clients sur trois leviers :

1. **Taux de conversion** — ventes additionnelles et CA générés sur un produit best-seller.
2. **SEO** — visites supplémentaires liées à la remontée organique des fiches produit, et CA induit.
3. **Retours produits** — retours évités grâce à la consultation des avis, et CA préservé.

Une **synthèse globale** agrège les 3 impacts (CA additionnel + CA préservé) en hypothèses basse et haute.

## Fonctionnalités

- Toggle entre 2 cas client : *publie déjà les avis* / *ne publie pas encore*
- Champ "nom du prospect" pour personnaliser le récap
- Calculs en temps réel (chaque saisie recalcule tous les outputs)
- Export PDF via impression navigateur (Ctrl/Cmd + P)
- Responsive, charte graphique Skeepers
- 100 % statique — aucun backend, aucune donnée envoyée

## Formules de calcul

Reprises du fichier Excel source [`source-CPIs-SEO-TT-retours.xlsx`](./source-CPIs-SEO-TT-retours.xlsx).

### Conversion

```
ventes_additionnelles = nb_ventes × (hyp / (1 + hyp))
prix_unitaire         = CA_produit / nb_ventes  (sinon prix saisi)
CA_additionnel        = ventes_additionnelles × prix_unitaire
```

### SEO

```
visites_organiques  = visites_organiques_directes  (sinon visites × % organique)
couverture          = produits_avec_avis / produits_totaux
visites_addition.   = visites_organiques × couverture × (hyp / (1 + hyp))
CA_additionnel      = visites_additionnelles × panier × taux_conversion
```

### Retours

```
retours_évités = nb_retours × (hyp / (1 + hyp))
CA_préservé    = retours_évités × prix_unitaire
```

> La formule `hyp / (1 + hyp)` ramène une amélioration brute en pourcentage du **total observé** — transformation utilisée dans le fichier Excel d'origine.

## Stack

- HTML / CSS / JavaScript vanilla
- Aucune dépendance externe
- Variables CSS pour la charte Skeepers (primary `#006FF5`)

## Disclaimer

Les estimations sont basées sur des hypothèses indicatives. **Skeepers ne s'engage pas sur l'atteinte de ces résultats**, qui dépendent d'autres facteurs hors de notre contrôle (saisonnalité, qualité du catalogue, intégration technique, etc.).

## Licence

Usage interne Skeepers.
