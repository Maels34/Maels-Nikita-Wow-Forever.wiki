🇬🇧 [English version](Which-Addon)

# Quel addon ? (Which Addon?)

Survole n'importe quelle partie de l'interface pour savoir à quel addon elle appartient. Pratique pour savoir qui dessine un cadre, un bouton ou une ligne d'infobulle, ou pour trouver un conflit entre addons.

<!-- IMAGE: ![Mode inspection : l'encadré à côté du curseur et le cadre entouré](images/which-addon/inspect.png) -->

## Mode inspection

Active-le avec `/quel` (ou `/whichaddon`), le bouton de la minicarte, le menu des addons, ou un raccourci clavier. Déplace ensuite la souris sur l'interface :

- le cadre survolé est **entouré** ;
- un encadré à côté du curseur indique l'**addon** à qui il appartient (l'interface du jeu est indiquée comme Blizzard), le nom du cadre, l'**indice** qui a permis de le trouver, et ses parents ;
- quand un addon a modifié un cadre de Blizzard, l'encadré ajoute **Modifié par** avec cet addon.

| Touche | Effet |
|---|---|
| **Maj** | Écrire le résultat dans le chat (pour le copier ou le partager) |
| **Ctrl** | Figer l'infobulle à l'écran, puis survoler chacune de ses lignes pour voir quel addon l'a ajoutée. Ctrl à nouveau la libère |
| **Échap** | Quitter le mode inspection |

<!-- IMAGE: ![Une infobulle figée : survoler une ligne montre l'addon qui l'a ajoutée](images/which-addon/frozen-tooltip.png) -->

## Comment il trouve l'addon

De l'indice le plus sûr au plus faible, en remontant les parents du cadre jusqu'à ce que l'un réponde :

1. le **nom global** du cadre (le jeu sait quel addon l'a créé) ;
2. le **fichier source** où il a été créé ;
3. les **champs du cadre** (posés par l'addon qui l'a construit) ;
4. en dernier recours, un nom de cadre **commençant par le nom d'un addon** (indiqué comme déduit).

Les cadres que le jeu protège des addons sont indiqués comme protégés.

## Bouton de la minicarte

Clic pour activer / désactiver l'inspection, glisser pour le déplacer. `/quel bouton` le masque ou l'affiche.

## Commandes

| Commande | Effet |
|---|---|
| `/quel` ou `/whichaddon` | Mode inspection on/off |
| `/quel bouton` | Afficher / masquer le bouton de la minicarte |

Raccourci clavier : Options → Raccourcis → AddOns → Quel addon ?. Fonctionne aussi sur retail (12.1).
