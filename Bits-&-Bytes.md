# Bits
* [bit.txt](https://github.com/mbarnig/articles-ki-leierbud/blob/main/documents/bit.txt)
* [bits-and-bytes.txt](https://github.com/mbarnig/articles-ki-leierbud/blob/main/documents/bits-and-bytes.txt)
* [AI-Days-Lothritz](https://github.com/mbarnig/articles-ki-leierbud/blob/main/documents/AI_days_en.pptx)
--------
## Approfondissement de la notion du Bit
Pour approfondir davantage la notion du bit et du byte je retourne à mon jeu de moulin électronique qui est présenté dans la vitrine des projets de l'IA décisionelle. La petite animation suivante montre un humain qui joue avec des pions noirs contre un ordinateur qui utilise des pions rouges. Comme l'ordinateur ne dispose pas de mécanisme pour placer et déplacer ses pions il guide l'humain moyennant des diodes lumineuses (LED) pour le faire à sa place. Comme l'ordinateur ne dispose pas de caméra pour voir les réactions de son interlocuteur il se base sur des phototransistors pour identifier les mouvements des pions noirs et pour vérifier que l'humain a correctement manipulé les pions rouges. Il confirme la conformité des actions par l'allumage permanente des LEDs.

vidéo

Ce protocole de communication entre les deux joueurs est basé uniquement sur des bits. Le plateau du jeu de moulin comporte 24 positions réparties sur trois carrés. Une fois qu'un pion a été placé on peut seulement le bouger vers une position voisine libre. Quatre barres latérales aux milieux du plateau de jeu permettent de déplacer les pions entre deux carrés. Le phototransistor distingue deux états : une position est libre ou occupée par un pion. La diode lumineuse confirme que l'ordinateur est conscient des deux états. La LED est éteinte à côté d'une position libre et allumée à côté d'une position occupée par un pion. Le clignotement de la LED constitue un bit qui change de valeur 0 à 1 et inversément dans un rythme lent. Il signale qu'une action est requise. L'humain doit placer le pion de l'ordinateur sur la position indiquée. Le phototransistor signale l'exécution, mais sans pouvoir vérifier la couleur du pion. Mais l'humain n'a aucun intérêt à tricher en mettant ses propres pions. Le clignotement de deux diodes luminescentes avertit l'humain comment déplacer les pions de l'ordinateur. Dans le cas d'un moulin fermé par l'ordinateur, le clignotement de la diode indique le pion de l'humain à enlever. 

Les huit positions sur un carré du plateau de jeu forment un byte (octet). Les trois bytes correspondants aux trois carrés sont par exemple suffisant pour décrire un pixel d'une image numérique avec les trois couleurs fondamentales (RGB = rouge, vert, bleu).

Il importe de retenir que non seulement les deux états d'un bit jouent un rôle dans un processus informatique, mais également le temps. Dans le présent exemple il s'agit d'un protocole de communication lent avec des vitesses de 1 bit par plusieurs secondes. Évidemment le calcul de la réaction de l'ordinateur est plus rapide, ce qui est visible dans la vidéo d'animation.

Dans les protocoles de communication entre hommes et machines d'une application IA contemporaine on utilise aujourd'hui des vitesses de plusieurs milliards de bits par seconde.

## Représentation d'objets dans le cerveau de l'IA

Maintenant que les bits reposent sur des fondations solides dans les cerveaux des lecteurs, il convient d'expliquer comment ils sont utilisés pour représenter des objets du monde réel dans les cerveaux de l'IA. Pour ce faire, je me base sur un exposé de Cédric Lothritz qui est présenté dans l'article "Est-ce que l'IA atteint le niveau C2 du test de langue luxembourgeoise?"

Nous allons prendre comme exemple des animaux. Nous allons les classer d'abord suivant deux caractéristiques : 
* le nombre de membres (pieds ou bras), exprimé en unités
* la taille (longueur), exprimée en millimètres

Comme nous avons appris comment les nombres décimaux peuvent être représentés par des bits, je vais retourner au système décimal pour simplifier la description de la classification.

La majorité des animaux a 4 pieds. Certains animaux comme les serpents n'ont pas de pieds. Dans le cas des oiseaux et des poissons c'est ambiguë. Est-ce que les ailes et les nageoires sont des membres? À vous de décider. J'ai classé les oiseaux comme animaux avec 2 pieds et les poissons comme animaux sans pieds. Et les escargots et verres de terre. Je considère que leur corps entier constitue un pied unique. Pour les insectes il faut bien savoir compter. Il y en a beaucoup qui ont six pieds. Bien que le mille-pattes n'a pas mille pieds, je risque de dépasser l'échelle du diagramme si je mets le nombre exact. Je souhaite donc introduire un seuil. Comme les poulpes ont huit bras et les calamars même dix, le seuil doit être supérieur pour pouvoir différencier les nautiles et les insectes. J'ai fixé le seuil à 14. Je ne connais pas d'animaux qui ont trois membres, mais chez les invertébrés, comme les étoiles de mer, le nombre de tentacules peut être impair. Je suis en outre d'avis que le trompe d'un éléphant est un membre et je lui accorde donc cinq points.

En ce qui concerne la taille des animaux, le plus long est la baleine bleue qui peut dépasser 30 mètres. Les animaux les plus petits sont relevés dans la liste qui suit :  

* Crustacé microscopique (rotifère) : 0,1 mm
* Guêpe féerique (Mymaridae) : 0,15 mm
* 🐸 Grenouille Paedophryne amauensis : 7 mm
* 🐟 Poisson Paedocypris : 8 mm
* 🦎 Caméléon nain (Brookesia micra) : 15 mm
* Chauve-souris bourdon : 30 mm
 
La classification par taille est plus complexe à présenter dans un diagramme du fait que l'échelle s'étend de 0,1 mm jusqu'à 30 mètres.
Il faut donc utiliser une échelle logarithmique, car l'échelle linéaire serait illisible.

Comme il y a de nombreux animaux qui ont le même nombre de pieds et les mêmes tailles, la classification est insuffisante pour différencier toutes les espèces. On va introduire une troisième caractéristique, par exemple la longueur de vie. Elle varie de quelques heures pour certains insectes aquatiques jusqu`à 190 ans pour les tortues géantes. Pour la représentation graphique de la durée de vie il faut donc également utiliser une échelle logarithmique.

Avec ces trois catégories on peut maintenant dresser un tableau incluant plusieurs animaux et présenter le positionnement sous forme graphique.

Comme exemple j'ai dressé le tableau suivant :  

| animal | x: membres (n) | y : longueur (mm) | z: durée de vie (heures) |
| ------------- | ------- | ----------------- | ------------------------ |
| éléphant      | 5       | 6000              | 50 * (24 *351)           |
| chien         | 4       | 500               | 12 * (24 *351)           |
| perroquet     | 2       | 200               | 60 * (24 *351)           |
| serpent       | 0       | 1000              | 15 * (24 *351)           |
| baleine bleue | 0       | 30000             | 90 * (24 *351)           |
| caméléon nain | 4       | 15                | 3 * (24 *351)            |

Pour créer le diagramme, j'ai demandé à ChatGPT de générer 3 diagrammes 2D et un diagramme 3D avec les trois axes x, y et z, sur une page. Voici le résultat: 

image

Il est parfaitement possible d'identifier les différents animaux à l'aide de leurs positions dans les diagrammes.

Mais qu'est ce qui se passe si j'ajoute des animaux supplémentaires? Il y en a beaucoup qui ont le même nombre de pieds, la même taille et la même durée de vie. Il suffit de passer au quiz "Jolis oiseaux! Nature ou IA?" pour trouver des exemples concrets. Il faut donc ajouter une catégorie de classification supplémentaire, par exemple la couleur des plumes, de la fourrure ou de la peau. Mais de nouveau ce n'est pas suffisant. Il faut des centaines, des milliers, voire des milliards de paramètres pour spécifier correctement chaque animal.

Sur la prochaine page nous allons voir comment l'IA affronte ce défi.

## La représentation d'objets par des vecteurs

La figure suivante montre un exemple de représentation d'un objet réel dans le réseau neuronal d'une IA.

image

### Vecteurs

On appelle cette représentation un vecteur avec des nombres fractionnaires, c'est à dire des valeurs réelles comprises dans l'intervalle continue entre 0 et 1. Ces valeurs jouent un rôle fondamentale dans la modélisation, l'apprentissage et la prise de décision automatique.

Dans les réseaux de neurones artificiels, par exemple, les poids synaptiques sont des nombres fractionnaires. Ils représentent l’importance relative des connexions entre neurones et sont ajustés progressivement lors de l’apprentissage. De petites variations fractionnaires de ces poids permettent au modèle d’améliorer sa précision de manière fine et progressive.

Dans la pratique informatique, ces nombres fractionnaires sont représentés en virgule flottante ou parfois en virgule fixe, selon les contraintes matérielles. Les formats à précision réduite (comme le float16 ou les représentations sur 8 bits) sont de plus en plus utilisés en IA afin de diminuer la consommation mémoire et énergétique, tout en conservant des performances acceptables. Cette approche est essentielle pour le déploiement de l’IA sur des systèmes embarqués ou mobiles.

Dans notre cas ce vecteur présente un animal. 

image

À vous de deviner s'il s'agit d'un chien, d'un loup ou d'un mille-pattes. Comme je ne suis pas à l'origine de la classification, je ne le sais pas. Mais il convient que je vous explique le lien entre les nombres fractionnaires dans ce vecteur et les nombre réels dans notre tableau des animaux. Pour le zéro c'est facile. Zéro pieds s'écrit zéro dans les deux cas. Pour le seuil supérieur, le un, on l'associe à la valeur maximale des paramètres du tableau. Pour les pieds, 1 veut dire supérieur ou égal à 14, le seuil défini pour le mille-pattes. Pour la longueur, 1 signifie supérieur ou égal à 30, la taille de la baleine bleue. Et pour la durée, 1 se réfère aux tortues géantes avec une durée de vie de 190 années, où plus. Et pour les valeurs intermédiaires des différents animaux, il faut calculer. Par exemple pour la longueur de l'éléphant, on divise 6 par 30, ce qui fait 0,2. Le recours à des exposants dans les nombres fractionnaires permet de traiter des valeurs très grandes et des valeurs très petites, sans erreurs d'arrondissement.

### Matrices 

Pour pouvoir traiter les trois animaux cités ci-avant par l'IA il faut les présenter sous forme de matrices. Il s'agit d'une table en deux dimensions avec des lignes et des colonnes qui contiennent les trois vecteurs: 

[ vecteur avec les paramètres du chien ],
[ vecteur avec les paramètres du loup ],
[ vecteur avec les paramètres du mille-pattes ]

Pour le cas concret de notre tableau initial, la matrice se présente comme suit 👍  

[ 
[
[

### Tenseurs

Si on souhaite ajouter d'autres classes, par exemple les plantes et les lauréats du prix Nobel, on utilise un empilement de matrices. Ce schéma mental s'appelle un tenseur 3D.

[ matrice des animaux ],
[ matrice des plantes ],
[ matrice des lauréats du prix Nobel ]

Un tel schéma reste compréhensible pour le commun des humains. Mais si on généralise le tenseur à des dimensions supérieures à trois, avec un mélange de vecteurs et de matrices, la compréhension devient plus difficile et reste souvent réservée à l'IA.

On peut se demander pourquoi faut il étendre les tenseurs à des dimensions multiples. Jusqu'à présent les objets que nous avons classifié appartiennent tous à des organismes vivants. Si on ajoute des objets non-organiques, par exemple des objets matériels comme des bâtiments et des moyens de transport, ainsi que des objets immatériels comme des formules mathématiques, la physique, la chimie et le codage informatique, on arrive rapidement à un nombre élevé de dimensions supplémentaires, car ces objets sont tous caractérisés par d'autres paramètres.

En outre il faut adapter la représentation numérique au type de l'IA. Pour la vision et la reconnaissance d'images on utilise des configurations différentes de celles requises pour la reconnaissance ou la synthèse vocale, respectivement pour la traduction de textes.

Vouloir décrire en détail tous les cas qui peuvent se présenter dépasserait largement le cadre du portail KI-Léierbud.

Sur la prochaine page je vais donc me limiter à présenter seulement la représentation numérique d'objets dans le cerveau d'une deuxième classe d'applications IA, mais pas la moindre: les modèles IA de langage LLM (Large Language Model).

## Présentation des éléments de langage dans les LMMs

L'article "Est-ce que l'IA atteint le niveau C2 du test de langue luxembourgeoise?" introduit le concept des LLMs dans le cas particulier de la langue luxembourgeoise. Ci-après nous allons analyser la chaîne linguistique et la hiérarchie symbolique des langues. Au lieu de classifier des objets vivants, nous traitons des éléments de langage.

La hiérarchie se présente comme suit, des éléments les plus petits au plus grands :  

caractère > lettre > jeton (token) > mot > phrase > texte

### 🔤 Le caractère (character)
Un caractère est la plus petite unité symbolique d’un texte.
Il correspond à un code informatique unique dans un système d’encodage comme ASCII ou Unicode.
Certains caractères ne sont pas visibles, comme les espaces, les retours à la ligne, ou les symboles de contrôle.

### 🅰️ La lettre (letter)
Une lettre est un caractère alphabétique, c’est-à-dire un symbole utilisé pour représenter un son linguistique.
Les lettres appartiennent à un alphabet donné (latin, grec, cyrillique, etc.).

### 🧩 Le jeton (token)
Un jeton

Accents

### Le mot 
Un mot

### La phrase 
Une phrase

### Le texte
Un texte 

---------
Prière de dresser un diagramme de classification d'animaux avec trois axes.
L'axe vertical x est échelonnée linéairement de 0 à 14. Elle indique le nombre de membres des animaux.
L'axe horizontal y est échelonnée logarithmiquement de 0,1 millimètres jusquà 30 mètres. Elle indique la taille des animaux.
L'axe perpendiculaire z est échelonnée logarithmiquement d'une heure jusqu'à 200 ans. Elle indique la durée de vie des animaux.
Les animaux suivants sont à inclure dans les positions adéquates dans le diagramme.
Un éléphant aux coordinates x=5 y=6 z=50
Un chien aux coordinates x=4 y= 0,5 z=12
Un perroquet aux coordinates x=2 y=0,2 z=60
Un serpent aux coordinats x=0 y=1 z=15

prière d'ajouter les animaux suivants et de présenter les 3 diagrammes 2D et le diagramme 3D sur une page :
Une baleine bleue x=0 y=30 z=90
Un caméléon nain X=4 y=0,015 z=3




