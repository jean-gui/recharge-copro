# Recharge de véhicules électriques en copropriété — ZePlug vs Enedis

Rapport HTML **interactif et autonome** (aucune dépendance externe, fonctionne hors-ligne)
comparant le **coût total de possession** pour un copropriétaire, sur la durée, entre deux
solutions de recharge collective :

1. **ZePlug** — opérateur clés en main (3 formules : 3,7 / 7,4 / 11 kW).
2. **Enedis « réseau électrique auto »** (préfinancement + compteur Linky individuel),
   avec libre choix du fournisseur : EDF HP/HC, EDF Tempo, TotalEnergies Charge'Heures,
   Octopus Go, ou un fournisseur personnalisé, et choix de la puissance souscrite (6/9/12 kVA).

## Fonctionnalités

- Tous les paramètres sont **éditables** (consommation, horizon, tarifs, aides, abonnements…).
- **Graphique du coût cumulé** avec zoom par sélection et détection des seuils de rentabilité.
- **Coût mensuel récurrent**, tableau récapitulatif, et tableau des **vitesses de recharge**.
- Mode **Tempo « recharge flexible »** (répartition de la recharge par couleur de jour).
- **Inflation des tarifs** optionnelle (revalorisation annuelle des abonnements et du kWh).
- **Puissance souscrite Enedis** (6/9/12 kVA) majorant l'abonnement selon les grilles réelles.
- Activation/désactivation de chaque scénario, configuration des coûts repliable.
- **Export PDF** (thème clair automatique à l'impression).

## Utilisation

Ouvrir [`rapport-recharge-vehicule-electrique.html`](rapport-recharge-vehicule-electrique.html)
dans un navigateur. Ajuster les valeurs par défaut avec les chiffres réels des devis (ZePlug et
Enedis) au moment du vote en assemblée générale.

> Valeurs par défaut : tarifs publics constatés en juin 2026 — à confirmer/actualiser, notamment
> la contribution individuelle au préfinancement Enedis (issue du devis) et la prime ADVENIR
> (50 % du coût HT, plafonnée à 1 000 € depuis le 1ᵉʳ avril 2026).
