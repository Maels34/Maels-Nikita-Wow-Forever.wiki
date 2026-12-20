🇬🇧 [English version](Map-Ruler)

# Règle de carte (Map Ruler)

Mesure les distances sur la carte du monde comme sur Google Maps : entre deux points, ou le long d'un tracé d'autant de points que tu veux.

<!-- IMAGE: ![Un tracé mesuré à travers une zone, avec le panneau](images/map-ruler/path.png) -->

## Mesurer

1. Ouvre la carte du monde et active la mesure : le **bouton règle** rond sur la carte (sous celui de GatherMate Forever), le menu d'OpenMap, `/regle`, ou un raccourci clavier.
2. **Clic gauche** sur la carte pour ajouter un point, **clic droit** pour retirer le dernier.
3. **Terminer** quand c'est fini : le clic suivant sur la carte commence une nouvelle mesure. Clique sur une mesure terminée (ou son onglet) pour la reprendre.

Les points restent en place quand tu changes de zone ou de zoom, et un tracé peut traverser plusieurs zones.

## Le panneau

Le panneau déplaçable affiche, pour la mesure sélectionnée :

- les **points** et la **distance totale**, le **dernier segment** ;
- **jusqu'au curseur** : la distance du dernier point à ta souris, avant de cliquer ;
- **de vous au dernier point** : à quelle distance tu en es ;
- **boucle** : ferme le tracé pour obtenir son **périmètre** et sa **surface** ;
- les **temps de trajet** à pied, en monture 60 % et en monture 100 %.

Boutons : Mesurer (on/off), Annuler, Boucle, Effacer, Nouvelle mesure, Terminer / Reprendre.

<!-- IMAGE: ![Le panneau : distances, boucle et temps de trajet](images/map-ruler/panel.png) -->

## Plusieurs mesures

Garde jusqu'à **6 mesures** en même temps, chacune avec sa couleur et son onglet dans le panneau. Clique sur un point d'une autre mesure, ou sur son onglet, pour la modifier ; clic droit sur un onglet pour supprimer la mesure. Le panneau compare aussi la mesure sélectionnée aux autres.

<!-- IMAGE: ![Trois mesures de couleurs différentes avec leurs onglets](images/map-ruler/measures.png) -->

## Bouton règle

- **Clic gauche** : mesure on/off
- **Clic droit** : effacer la mesure sélectionnée

## Commandes

| Commande | Effet |
|---|---|
| `/regle` (ou `/ruler`, `/mesure`) | Mesure on/off |
| `/regle effacer` | Effacer la mesure sélectionnée |
| `/regle annuler` | Retirer le dernier point |
| `/regle boucle` | Fermer / ouvrir la boucle |
| `/regle nouvelle` | Commencer une nouvelle mesure |
| `/regle 2` | Choisir la mesure 2 (1 à 6) |

## Raccourcis clavier

Options → Raccourcis → AddOns → Règle de carte : mesure on/off, effacer la mesure en cours, mesure suivante, terminer / reprendre la mesure.
