# Contrôle de la qualité par la data

Un tableau de bord qui montre, contrôle après contrôle, si un appareil d'analyse chimique mesure toujours juste.

Retrouver le projet sur mon portfolio : **[Quality Control by Data](https://sebastienoger.ca/projets/quality-control-by-data)**

![Carte de contrôle du carbone : le relevé du 8 février 2023 sort des limites](assets/ScreenShot-Detail-par-element.png)

**[Ouvrir la démo](https://sebastienoger.ca/app/quality-control-by-data/)**

**40** contrôles datés · **13** éléments chimiques suivis · **6** éléments en anomalie le même jour, le 8 février 2023

## Le problème

Le 8 février 2023, un laboratoire passe un échantillon d'acier dans son spectromètre, l'appareil qui lit la composition d'un métal. La composition de cet échantillon est connue d'avance : il sert à vérifier la machine.

Le carbone sort à 0,18 % au lieu de 0,202 %. Le cuivre sort à 0,24 % au lieu de 0,23 %. Dans une colonne de chiffres, ces écarts passent pour du bruit.

Rapportés à la variation habituelle de chaque élément, ils racontent autre chose. Ce jour-là, six éléments sur treize sont en anomalie : carbone, manganèse, molybdène, cuivre, vanadium et étain. Au contrôle suivant, le 14 février, les six sont revenus à la normale.

Une machine qui se dérègle ne prévient pas. Si personne ne le voit, toutes les analyses faites entre deux contrôles deviennent douteuses.

## La solution

L'application répond à une question : **la machine mesure-t-elle toujours juste ?**

- **Vue d'ensemble** : un verdict, puis une tuile par élément. Un curseur remonte le temps, mois par mois.
- **Détail par élément** : chaque relevé sur une carte de contrôle, avec ses limites et les interventions de maintenance.
- **Maintenance** : le plan d'entretien et l'historique des interventions.
- **Rapport** : une synthèse à imprimer ou à enregistrer en PDF.

![Vue d'ensemble : un verdict, trois compteurs et une tuile par élément](assets/ScreenShot-vue-ensemble.jpeg)

Les quatre écrans sont présentés dans [docs/ecrans.md](docs/ecrans.md).

## Mon rôle

J'ai conçu seul l'outil d'origine, sous Excel et VBA. Il est toujours en production dans l'entreprise.

Pour cette version web, j'ai défini les règles de calcul, les écrans et les contrôles, puis validé les résultats. Claude Code, l'assistant de programmation d'Anthropic, a écrit le code sous ma direction.

## Construction

![Les relevés Excel sont anonymisés en Python, puis calculés et affichés dans le navigateur](assets/schema.svg)

Python prépare les données. JavaScript, sans bibliothèque externe, fait les calculs et dessine les graphiques. Tout se passe dans le navigateur, sans serveur de calcul.

Pour chaque relevé, l'écart à la valeur certifiée est divisé par la variation habituelle de l'élément (son écart-type, σ) :

| Écart à la valeur certifiée | Statut |
|---|---|
| moins de 2 σ | Conforme |
| de 2 à moins de 3 σ | À surveiller |
| 3 σ et plus | Anomalie |

Les limites tracées sur la carte suivent la moyenne des relevés, à ± 2 σ et ± 3 σ. Si un élément ne varie jamais, l'application affiche « Non évaluable » au lieu d'un faux diagnostic.

Pour aller plus loin : [la méthode de calcul et les variantes écartées](docs/source-analysis.md), [l'architecture](docs/architecture.md).

## Vérification et données

- **Les calculs** passent 66 tests automatiques. Certains comparent les résultats à ceux de l'outil Excel d'origine.
- **Les mesures** sont anonymisées : les deux échantillons de référence s'appellent `STD-A` (25 contrôles, 13 éléments) et `STD-B` (15 contrôles, 10 éléments). Chaque relevé est la moyenne de trois mesures.
- **La maintenance est fictive.** Son affichage montre comment rapprocher une dérive d'une intervention ; il ne permet pas de conclure sur la cause d'un écart.
- **Les classeurs Excel** restent hors du dépôt.

## Limites

- La variation habituelle est calculée sur toute la période, anomalies comprises. Un écart très marqué élargit donc un peu les limites.
- Certains relevés sont arrondis à deux décimales. Le nickel, certifié à 0,106 %, est lu à 0,11 % presque à chaque fois : il reste « à surveiller » sur les 25 contrôles, alors que les points à 0,11 % restent entre les limites de la carte.
- Pour les éléments très stables, un écart minime suffit à déclencher une alerte. L'application le signale au-dessus du graphique.
- La démo en ligne reprend les mêmes mesures et le même moteur de calcul, avec un habillage plus récent et une version anglaise.

## Essayer en local

Il faut Python, et Node.js pour les tests.

```bash
python -m http.server 8000        # puis ouvrir http://localhost:8000
node tests/engine.test.mjs
node tests/compliance.test.mjs
```

## Contact

[Sébastien Oger sur LinkedIn](https://www.linkedin.com/in/s%C3%A9bastien-oger-49009382)
