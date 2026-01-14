# Bits
* [bit.txt](https://github.com/mbarnig/articles-ki-leierbud/blob/main/documents/bit.txt)
* [bits-and-bytes.txt](https://github.com/mbarnig/articles-ki-leierbud/blob/main/documents/bits-and-bytes.txt)
* [AI-Days-Lothritz](https://github.com/mbarnig/articles-ki-leierbud/blob/main/documents/AI_days_en.pptx)
--------
Pour approfondir davantage la notion du bit et du byte je retourne à mon jeu de moulin électronique qui est présenté dans la vitrine des projets de l'IA décisionelle. La petite animation suivante montre un humain qui joue avec des pions noirs contre un ordinateur qui utilise des pions rouges. Comme l'ordinateur ne dispose pas de mécanisme pour placer et déplacer ses pions il guide l'humain moyennant des diodes lumineuses (LED) pour le faire à sa place. Comme l'ordinateur ne dispose pas de caméra pour voir les réactions de son interlocuteur il se base sur des phototransistors pour identifier les mouvements des pions noirs et pour vérifier que l'humain a correctement manipulé les pions rouges. Il confirme la conformité des actions par l'allumage permanente des LEDs.

vidéo

Ce protocole de communication entre les deux joueurs est basé uniquement sur des bits. Le plateau du jeu de moulin comporte 24 positions réparties sur trois carrés. Une fois qu'un pion a été placé on peut seulement le bouger vers une position voisine libre. Quatre barres latérales aux milieux du plateau de jeu permettent de déplacer les pions entre deux carrés. Le phototransistor distingue deux états : une position est libre ou occupée par un pion. La diode lumineuse confirme que l'ordinateur est conscient des deux états. La LED est éteinte à côté d'une position libre et allumée à côté d'une position occupée par un pion. Le clignotement de la LED constitue un bit qui change de valeur 0 à 1 et inversément dans un rythme lent. Il signale qu'une action est requise. L'humain doit placer le pion de l'ordinateur sur la position indiquée. Le phototransistor signale l'exécution, mais sans pouvoir vérifier la couleur du pion. Mais l'humain n'a aucun intérêt à tricher en mettant ses propres pions. Le clignotement de deux diodes luminescentes avertit l'humain comment déplacer les pions de l'ordinateur. Dans le cas d'un moulin fermé par l'ordinateur, le clignotement de la diode indique le pion de l'humain à enlever. 

Les huit positions sur un carré du plateau de jeu forment un byte (octet). Les trois bytes correspondants aux trois carrés sont par exemple suffisant pour décrire un pixel d'une image numérique avec les trois couleurs fondamentales (RGB = rouge, vert, bleu).

Il importe de retenir que non seulement les deux états d'un bit jouent un rôle dans un processus informatique, mais également le temps. Dans le présent exemple il s'agit d'un protocole de communication lent avec des vitesses de 1 bit par plusieurs secondes. Évidemment le calcul de la réaction de l'ordinateur est plus rapide ce qui est visible dans la vidéo d'animation.

Dans les protocoles de communication entre hommes et machines d'une application IA contemporaine on utilise aoujourd'hui des vitesses de plusieurs milliards de bits par seconde.




* exemples de Cedric Lothritz et de ..

