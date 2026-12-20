🇬🇧 [English version](Craft-Bench)

# Établi de l'artisan (Craft Bench)

Planifie tes fabrications : ce qu'elles coûtent en matériaux, ce qu'il te reste à acheter une fois ton stock déduit, s'il vaut mieux acheter ou fabriquer les composants intermédiaires, et ce que rapporte la revente.

![L'établi avec quelques recettes](images/craft-bench/bench.jpg)

## Prérequis

- **My Forever Recipe Book** (obligatoire) : les recettes de tous les métiers.
- **Auctionator** (facultatif) : prix de l'hôtel des ventes et des marchands. Sans lui, saisis les prix à la main.
- **OneForAll** (facultatif) : plan de progression et recettes de la guilde, voir [plus bas](#avec-oneforall).

## Ouvrir l'établi

- `/etabli` ou `/craftbench`
- Le bouton de la minicarte (clic gauche), ou un raccourci clavier (Options → Raccourcis → AddOns)
- L'onglet **Établi de l'artisan** de n'importe quelle fenêtre de métier

## L'établi

Cherche n'importe quelle recette en français ou en anglais, choisis la quantité et ajoute-la à la liste de fabrication. Une liste commune à tous les métiers, ou seulement celle du métier choisi.

Chaque recette a sa carte :

- **Coût** : à l'unité, ce qu'il **reste à acheter** stock déduit, et le total sans stock.
- **Revente** : valeur HV après la taxe de 5 %, et le **bénéfice**.
- **État d'un coup d'œil** : une bande de couleur indique si ce personnage peut la fabriquer maintenant (vert, avec combien), la connaît mais manque de matériaux (jaune), ou ne la connaît pas ou n'a pas le niveau (rouge, avec le reroll qui la connaît).
- **Fabriquer ×N** lance la fabrication, fenêtre du métier ouverte. Chaque fabrication décompte la recette, qui sort de la liste une fois tout fabriqué.
- **Où l'apprendre** : survole le nom de la recette pour voir les maîtres de ta faction (zone, coordonnées, prix), marchands, butins, quêtes… et le prix d'un patron à l'HV.

![Une carte : bande d'état, coût, revente et bénéfice](images/craft-bench/card.jpg)

![Infobulle sur le nom d'une recette : où l'apprendre](images/craft-bench/recipe-tooltip.jpg)

## Liste de courses : acheter ou fabriquer

La liste de courses est un arbre : les composants fabriqués (rouleaux d'étoffe…) affichent leurs propres matériaux dessous, avec **acheter ou fabriquer** à l'unité et ce que l'option la moins chère fait économiser.

- La fabrication n'est proposée que pour les métiers de tes personnages ; tu peux forcer l'achat ou la fabrication de chaque composant.
- **Liste Auctionator** crée la liste d'achat Auctionator correspondante en un clic.
- **Vider la liste** vide l'établi (avec confirmation).

![Liste de courses en arbre avec acheter ou fabriquer](images/craft-bench/shopping-list.jpg)

![La liste de courses à droite de l'établi](images/craft-bench/bench.jpg)

## Stock

L'établi lit les sacs de tous tes personnages à la connexion et la banque à chaque ouverture. Un stock comme `36 (30)` veut dire 36 sur ce personnage et 30 ailleurs (banque ou rerolls) ; survole-le pour le détail par personnage.

## Comparer

Mets plusieurs fabrications côte à côte, avec une quantité pour toutes ou une par recette. Chaque composant affiche besoin, stock, manque et coût, et sa part du total ; la fabrication la moins chère est signalée. Boutons : **+ Établi**, **+ Liste**, retirer, **Tout retirer**.

![La page de comparaison](images/craft-bench/compare.jpg)

## Liste à l'écran

Une petite fenêtre déplaçable qui reste affichée pendant que tu joues (clic droit sur le bouton de la minicarte, ou `/etabli liste`) :

- les recettes que tu épingles (**+ Liste** sur une carte), avec - / + / retirer et un bouton lecture qui fabrique ;
- les matériaux possédés face aux besoins ;
- sa propre recherche pour ajouter des recettes à la volée.

![La liste à l'écran](images/craft-bench/onscreen-list.jpg)

## Dans la fenêtre de métier et le chat

- Dans la fenêtre de n'importe quel métier, **+ Établi** et **+ Liste** ajoutent la recette sélectionnée (autant de fabrications que la quantité de la fenêtre).
- Maj + clic sur un objet pour le lier dans le chat.
- **Ctrl + Maj + clic** sur une recette l'envoie avec sa quantité et ses matériaux sur le canal où ta boîte de chat est ouverte, une ligne par matériau. Boîte de chat fermée : un aperçu visible par toi seul.
- Les enchantements sont répertoriés dans Enchantement.

![+ Établi et + Liste dans la fenêtre de métier](images/craft-bench/profession-window.jpg)

Une recette envoyée avec Ctrl + Maj + clic : l'aperçu quand la boîte de chat est fermée, puis l'envoi sur le canal de guilde.

![Aperçu visible par toi seul](images/craft-bench/mychat.jpg)

![Recette envoyée sur le canal de guilde](images/craft-bench/mychatguild.jpg)

## Avec OneForAll

OneForAll n'est pas modifié ; l'établi ne fait que s'y ajouter :

- un bouton **Établi de l'artisan** sur son assistant de progression envoie le plan dans l'établi (remplacer la liste ou ajouter) ;
- chaque carte de l'établi indique combien de membres de la guilde connaissent la recette ; survole pour savoir qui (vert en ligne, gris hors ligne).

## Deux apparences

Le cadre classique du jeu, ou un **thème sombre** épuré avec un menu latéral pour les pages. Change avec le bouton en haut à droite ou `/etabli apparence`.

![Apparence classique](images/craft-bench/skins1.jpg)

![Thème sombre](images/craft-bench/skins2.jpg)

## Commandes

| Commande | Effet |
|---|---|
| `/etabli` ou `/craftbench` | Ouvrir / fermer l'établi |
| `/etabli liste` | Liste à l'écran |
| `/etabli apparence` | Apparence classique / sombre |
| `/etabli bouton` | Afficher / masquer le bouton de la minicarte |
