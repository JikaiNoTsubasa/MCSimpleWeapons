Ce projet représente un mod minecraft 1.20.1 pour forge.
C'est un mod de forge (blacksmith) pour forger des armes custom 3d (blockbench, que je ferai moi meme).

Le principe est d'avoir des mini jeu pour pouvoir forger une arme. Les noms seront en anglais.

# Lingot chaud
Les lingots peuvent etre chauffé dans une forge (block custom avec interface custom). Le lingot (cuivre, fer, or, diamant et netherite) est placé dans le bloc (genre de four qui n'accepte que 1 lingot et des combustibles comme le four actuel). Le lingot chauffe et se transforme en Lingot chaud (de chaque type correspondant). Le lingot chaud, au bout de 1 min redevient un lingot normal s'il n'est pas travaillé entre temps (peu importe ou il se trouve, dans l'inventaire, par terre, etc).
Le lingot devra afficher le temps restant.

Recette block de forge:
[cobbled deeslate][cobbled deeslate][cobbled deeslate]
[cobbled deeslate][campfire][cobbled deeslate]
[cobbled deeslate][cobbled deeslate][cobbled deeslate]

# Lames
Les lames sont le début du craft, il faut les forger à partir d'un lingot chaud (copper, fer, or, diamant et netherite) sur une enclume de forge (block custom 3d). C'est un block avec une interface custom.
L'interface se compose comme suis:
- En entrée un seul lingot chaud. Si le lingot se refroidi alors l'interface (mini jeu) se désactive.
- Le mini jeu: une barre de "chargement" s'affiche en dessous, un espace dans cette barre (d'une couleur differente) représente le moment ou le joueur va devoir clicker sur un bouton "Forger". Un curseur sur déplace de gauche à droite à une vitesse constante. Si le joueur appuie sur le bouton quand le curseur est dans la zone, alors le lingot prend +1 de forge (stocké dans le lingot, meme quand il est refroidi, le joueur peu alors le chauffer à nouveau pour le replacer sur l'enclume), si le lingot atteint 10 de forge il se transforme en lame du type correspondant.
Si le curseur atteint le bout à droite sans que le joueur n'appuie sur le bouton ou que le bouton est appuyé en dehors de la zone, alors le lingot prend +1 de casse. A 5 de casse, le lingot est cassé et disparait.
Le placement de la zone est aléatoire, la taille de la zone est aléatoire, mais de plus en plus petite plus le lingot est rare (cuivre la plus large, netherite la plus fine).

Voici la liste de lames qui existes (modele custom 2d pixel):
- Lame de cuivre
- Lame de fer
- Lame d'or
- Lame de diamant
- Lame de netherite

Je te laisse choisir la recette de l'enclume.

# Chaudron de forge
Une fois la lame obtenue, il faut la placer dans une chaudron de forge, c'est la meme chose qu'un chaudron normal mais on peu faire un click droit dessus avec la lame dans la main (pas de notion de chaleur ici). Une fois fait, la lame se transforme en Lame émoussée sw cuivre (ou fer, or etc). Et le niveau d'eau dans le chaudron descend d'une unité.

Je te laisse choisir la recette du chaudron.

# Meule à aiguiser
C'est un block custom 3d représentant une meule à aiguiser. Elle permet de transformer la lame émoussé en épée. C'est aussi un mini jeu sous forme d'interface. On place la lame dans le carré d'entré, puis le mini jeu se lance, propose moi des idées pour aiguiser la lame.

# Ton travail
Ton but est de plannifier le developpement et de concevoir le mod ensuite.
Pour les models 3d et les textures customs, prépare seulement les placeholder, j'ajouterais les éléments graphiques moi meme, pareil pour les interface ui, donne moi juste les détails des placements.
Crée un fichier plus détaillé des éléments proposés ici et base toi dessus pour développer la solution.
Pose moi des questions sur ce que tu as un doute.