Ici ça cause en **french**, y en a marre de tout ce jargon !

But ; aider une personne qui débute avec **processing** a se faire un petit **affichage graphique** sympa et sur mesure.

![](https://github.com/francfly12/Processing-jauge-en-francais/blob/master/index.png)

Surtout, j ai essaye de faire un programme propre et bien documenté. Tout est commente en français a l intérieur.
et si des papi comme moi y arrivent, vous pouvez... Essayez, c est assez simple.

Donc, ça permet d afficher une valeur sur un écran de PC (ou de raspberry).
Le morceau de code en processing affiche une variable, et est facile a adapter pour tout ce que l'on voudra. On pense a des paramètres moteurs (Moto,ULM) , mais ça peut servir a bien d'autres choses.

Ce qu il faut :
- Une valeur a afficher. En général, elle va provenir d'un capteur; une carte Arduino fera l affaire, ou un contrôleur de moteur, ou tout autre chose. En principe cela arrive par le port série, mais on peut penser a la modifier d une autre façon, capteur directement sur la carte, potard, bouton, etc... Mais ici, je ne décris pas cette partie la,  Dans ce morceau de code, la valeur se pilote en montant et descendant la souris. Bref, elle est déjà la.

- Un afficheur : Débrouillez vous, il y a des solutions. Utiliser une carte pour Raspeberry Pi, ou un PC, ou tout ce qui peut faire tourner processing.

- Le code, entre les deux.

Tel quel, ce code affiche une valeur sur une zone de 200x200 pixels. Mais évidemment on peut penser a mettre plusieurs jauges cote a cote, changer les tailles des affichages, les couleurs, etc..
J ai bien documenté le code, en principe tout est dedans pour l adapter.
Par ex. pour changer la taille de 200x200,  a autre chose, revoir quelques valeurs.
Les couleurs de fond et des zones sont également faciles a trouver et modifier.
L aiguille, soit une simple barre, soit un symbole plus évolué.
Dans cet exemple, c est une température qui va jusqu a 150 degrés sur 3/4 de tours. 

En tout cas, c'est une bonne introduction a processing. Si vous ne connaissez pas, il y a d'excellents tutos en ligne et plein d'exemples. C est le moment.
Si vous venez du monde Arduino, tentez le coup! Installez la dernière version de processing.
Passez quelques dizaines de minutes sur les tuto. (Oui, c est de l anglais, bon, mais vous êtes modernes...) C est de l open source, bien sur.
Les exemples sont la pour vous aider.

La référence des affichages est a l origine en haut a gauche. Le truc est qu on modifie les origines des zones d'affichage par des **matrices** (pushMatrix ..... code.....popMatrix) et tout ce qui est au milieu se trouve déplacé ou pivoté.
**Installation:**
Encore une fois,
- Téléchargez et installez processing (win, linux, mac)
- Chargez le fichier jauge_simple.pde
- Clic sur le triangle en haut a gauche dans processing, et ca s execute !
- La souris sert a faire changer la variable d entrée
