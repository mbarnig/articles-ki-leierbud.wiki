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

| animal            | x: membres (n) | y : longueur (mm) | z: durée de vie (heures) |
| ----------------- | -------------- | ----------------- | ------------------------ |
| éléphant          | 5              | 6000              | 50 * (24 * 365)          |
| chien             | 4              | 500               | 12 * (24 * 365)          |
| perroquet         | 2              | 300               | 60 * (24 * 365)          |
| serpent           | 0              | 1000              | 15 * (24 * 365)          |
| baleine bleue     | 0              | 30000             | 90 * (24 * 365           |
| caméléon nain     | 4              | 15                | 3 * (24 * 365)           |
| moineau           | 2              | 160               | 3 * (24 * 365)           |
| rotifère          | 1              | 0,1               | 4 * 24                   |
| mille-pattes      | >14            | 50                | 7 * (24 * 365)           |
| tortue géante     | 4              | 1200              | 190 * (24 * 365)         |
| éphémère          | 6              | 2                 | 2                        |

Pour créer le diagramme, j'ai demandé à ChatGPT de générer 3 diagrammes 2D et un diagramme 3D avec les trois axes x, y et z, sur une page. Voici le résultat: 

image

Il est parfaitement possible d'identifier les différents animaux à l'aide de leurs positions dans les diagrammes.

Mais qu'est ce qui se passe si j'ajoute des animaux supplémentaires? Il y en a beaucoup qui ont le même nombre de pieds, la même taille et la même durée de vie. Il suffit de passer au quiz "Jolis oiseaux! Nature ou IA?" pour trouver des exemples concrets. Il faut donc ajouter une catégorie de classification supplémentaire, par exemple la couleur des plumes, de la fourrure ou de la peau. Mais de nouveau ce n'est pas suffisant. Il faut des centaines, des milliers, voire des milliards de paramètres pour spécifier correctement chaque animal.

Sur la prochaine page nous allons voir comment l'IA affronte ce défi.

## La représentation d'objets par des vecteurs

La figure suivante montre un exemple de représentation d'un objet réel dans le réseau neuronal d'une IA.

<img width="1340" alt="vecteur" src="https://github.com/user-attachments/assets/6909462c-1507-459d-b5a3-2247e50896e1" />

### Vecteurs

On appelle cette représentation un vecteur avec des nombres fractionnaires, c'est à dire des valeurs réelles comprises dans l'intervalle continue entre 0 et 1. Ces valeurs jouent un rôle fondamentale dans la modélisation, l'apprentissage et la prise de décision automatique.

Dans les réseaux de neurones artificiels, par exemple, les poids synaptiques sont des nombres fractionnaires. Ils représentent l’importance relative des connexions entre neurones et sont ajustés progressivement lors de l’apprentissage. De petites variations fractionnaires de ces poids permettent au modèle d’améliorer sa précision de manière fine et progressive.

Dans la pratique informatique, ces nombres fractionnaires sont représentés en virgule flottante ou parfois en virgule fixe, selon les contraintes matérielles. Les formats à précision réduite (comme le float16 ou les représentations sur 8 bits) sont de plus en plus utilisés en IA afin de diminuer la consommation mémoire et énergétique, tout en conservant des performances acceptables. Cette approche est essentielle pour le déploiement de l’IA sur des systèmes embarqués ou mobiles.

Dans notre cas ce vecteur présente un animal. 

<img width="1088" alt="3-animals" src="https://github.com/user-attachments/assets/3d270d28-a263-4b79-9984-3de50f7173b2" />

À vous de deviner s'il s'agit d'un chien, d'un loup ou d'un mille-pattes. Comme je ne suis pas à l'origine de la classification, je ne le sais pas. Mais il convient que je vous explique le lien entre les nombres fractionnaires dans ce vecteur et les nombre réels dans notre tableau des animaux. Pour le zéro c'est facile. Zéro pieds s'écrit zéro dans les deux cas. Pour le seuil supérieur, le un, on l'associe à la valeur maximale des paramètres du tableau. Pour les pieds, 1 veut dire supérieur ou égal à 14, le seuil défini pour le mille-pattes. Pour la longueur, 1 signifie supérieur ou égal à 30, la taille de la baleine bleue. Et pour la durée, 1 se réfère aux tortues géantes avec une durée de vie de 190 années, où plus. Et pour les valeurs intermédiaires des différents animaux, il faut calculer. Par exemple pour la longueur de l'éléphant, on divise 6 par 30, ce qui fait 0,2. Le recours à des exposants dans les nombres fractionnaires permet de traiter des valeurs très grandes et des valeurs très petites, sans erreurs d'arrondissement.

### Matrices 

Pour pouvoir traiter les trois animaux cités ci-avant par l'IA il faut les présenter sous forme de matrices. Il s'agit d'une table en deux dimensions avec des lignes et des colonnes qui contiennent les trois vecteurs: 

[ vecteur avec les paramètres du chien ],   
[ vecteur avec les paramètres du loup ],   
[ vecteur avec les paramètres du mille-pattes ]   

Pour le cas concret de notre tableau initial, la matrice se présente comme suit:  

| animal | x: membres (n) | y : longueur (mm) | z: durée de vie (heures) |
| ------------- | ------- | ----------------- | ------------------------ |
| éléphant      | 0,357   | 0,2               | 0,263                    |
| chien         | 0,285   | 0,0166666         | 0,0631                   |
| perroquet     | 0,143   | 0,01              | 0,316                    |
| serpent       | 0       | 0,3333333         | 0,0789                   |
| baleine bleue | 0       | 1                 | 0,474                    |
| caméléon nain | 0,285   | 0,0005            | 0,01579                  |
| moineau       | 0,143   | 0,0053333         | 0,01579                  |
| rotifère      | 0,071   | 0,0000033         | 0,0000576                |
| mille-pattes  | 1       | 0,0001666         | 0,0368                   |
| tortue géante | 0,285   | 0,04              | 1                        |

### Tenseurs

Après cette excursion dans le monde des bits qui manipulent des nombres fractionnaires avec virgules flottantes, nous retournons à nos amis les animaux. 
Si on souhaite ajouter d'autres classes, par exemple les plantes et les lauréats du prix Nobel, on utilise un empilement de matrices. Ce schéma mental s'appelle un tenseur 3D.

[ matrice des animaux ],
[ matrice des plantes ],
[ matrice des lauréats du prix Nobel ]

Un tel schéma reste compréhensible pour le commun des humains. Mais si on généralise le tenseur à des dimensions supérieures à trois, avec un mélange de vecteurs et de matrices, la compréhension devient plus difficile et reste souvent réservée à l'IA.

On peut se demander pourquoi faut il étendre les tenseurs à des dimensions multiples. Jusqu'à présent les objets que nous avons classifié appartiennent tous à des organismes vivants. Si on ajoute des objets non-organiques, par exemple des objets matériels comme des bâtiments et des moyens de transport, ainsi que des objets immatériels comme des formules mathématiques, la physique, la chimie et le codage informatique, on arrive rapidement à un nombre élevé de dimensions supplémentaires, car ces objets sont tous caractérisés par d'autres paramètres.

En outre il faut adapter la représentation numérique au type de l'IA. Pour la vision et la reconnaissance d'images on utilise des configurations différentes de celles requises pour la reconnaissance ou la synthèse vocale, respectivement pour la traduction de textes.

Vouloir décrire en détail tous les cas qui peuvent se présenter dépasserait largement le cadre du portail KI-Léierbud.

Dans les prochains chapitres de cette page je vais donc me limiter à présenter la représentation numérique d'objets dans le cerveau d'une IA uniquement  pour une deuxième classe d'application, mais pas la moindre: les modèles IA de langage LLM (Large Language Model).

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


-----------------
ChatGPT 5.2
-----------------

🔍 Approfondissement de la notion de bit et d’octet

Pour approfondir la notion de bit et de byte (octet), je reviens à mon jeu de moulin électronique, présenté dans la vitrine des projets d’IA décisionnelle. Une courte animation illustre une partie opposant un humain, jouant avec des pions noirs, à un ordinateur, qui joue avec des pions rouges.

🤖 Interaction homme–machine dans le jeu de moulin

L’ordinateur ne disposant ni de bras mécaniques pour placer ou déplacer ses pions, ni de caméra pour observer les réactions de son adversaire humain, il communique exclusivement par des diodes électroluminescentes (LED) et des phototransistors.

🔴 Les LED guident l’humain en indiquant où placer ou déplacer les pions de l’ordinateur.

👁️ Les phototransistors détectent les mouvements des pions sur le plateau et vérifient que les actions demandées ont bien été exécutées.

✅ Une LED allumée de façon permanente confirme que l’ordinateur a reconnu une action correcte.

🔢 Un protocole de communication fondé sur les bits

Le protocole de communication entre les deux joueurs repose uniquement sur des bits.

Le plateau du jeu de moulin comporte 24 positions, réparties sur trois carrés concentriques. Une fois un pion placé, il ne peut être déplacé que vers une position voisine libre. Quatre barres latérales, situées au milieu du plateau, permettent le passage des pions d’un carré à l’autre.

Chaque phototransistor distingue seulement deux états :

une position est libre,

ou occupée par un pion.

De même, la LED associée à chaque position reflète ces deux états :

💡 LED éteinte → position libre

💡 LED allumée → position occupée

⏱️ Le clignotement : un bit dans le temps

Le clignotement d’une LED représente un bit qui change de valeur, de 0 à 1 et inversement, à un rythme volontairement lent. Ce clignotement signale qu’une action est requise.

👉 L’humain doit alors placer ou déplacer le pion de l’ordinateur à l’endroit indiqué.

✔️ Le phototransistor détecte l’exécution de l’action, sans toutefois pouvoir distinguer la couleur du pion.

🤝 L’humain n’ayant aucun intérêt à tricher en utilisant ses propres pions, le protocole reste fiable.

Le clignotement de deux LED simultanément indique à l’humain comment déplacer un pion de l’ordinateur.
Lorsqu’un moulin est fermé par l’ordinateur, le clignotement d’une LED désigne le pion de l’humain à retirer.

🧮 Du bit à l’octet : une analogie avec l’image numérique

Les huit positions d’un carré du plateau peuvent être vues comme un byte (octet).
Les trois carrés du jeu correspondent alors à trois octets, ce qui est, par exemple, suffisant pour décrire un pixel d’image numérique à l’aide des trois couleurs fondamentales :

🎨 RGB = Rouge, Vert, Bleu

⏳ Le rôle essentiel du temps en informatique

Il est important de retenir que, dans un processus informatique, ce ne sont pas seulement les deux états du bit (0 et 1) qui comptent, mais aussi le temps.

Dans cet exemple :

🐢 le protocole de communication est très lent, avec des vitesses de l’ordre de 1 bit toutes les quelques secondes ;

⚡ en revanche, le calcul interne de la réponse de l’ordinateur est bien plus rapide, ce qui est perceptible dans la vidéo d’animation.

🚀 Des bits lents aux communications modernes

Dans les protocoles de communication actuels entre l’homme et la machine, notamment dans les applications d’intelligence artificielle contemporaine, les échanges se font à des vitesses de plusieurs milliards de bits par seconde.

👉 Ce contraste met en évidence le chemin parcouru entre une communication élémentaire basée sur des LED et les interfaces numériques modernes, tout en reposant toujours sur la même unité fondamentale : le bit.

-----------------
ChatGPT 5.2
-----------------
<html><body>
<!--StartFragment--><h2 data-start="243" data-end="296">🧠 Représentation d’objets dans le cerveau de l’IA</h2>
<p data-start="298" data-end="545">Maintenant que la notion de <strong data-start="326" data-end="333">bit</strong> repose sur des fondations solides dans l’esprit des lecteurs, il convient d’expliquer comment ces bits sont utilisés pour <strong data-start="456" data-end="496">représenter des objets du monde réel</strong> dans le cerveau d’une intelligence artificielle.</p>
<p data-start="547" data-end="727">Pour illustrer cette idée, je m’appuie sur un exposé de <strong data-start="603" data-end="622">Cédric Lothritz</strong>, présenté dans l’article <em data-start="648" data-end="726">« Est-ce que l’IA atteint le niveau C2 du test de langue luxembourgeoise ? »</em>.</p>
<hr data-start="729" data-end="732">
<h2 data-start="734" data-end="780">🐾 Choisir un exemple concret : les animaux</h2>
<p data-start="782" data-end="944">Prenons comme exemple des <strong data-start="808" data-end="819">animaux</strong>. Afin de pouvoir les représenter de manière numérique, nous commençons par les classer selon deux caractéristiques simples :</p>
<ul data-start="946" data-end="1077">
<li data-start="946" data-end="1012">
<p data-start="948" data-end="1012">🔢 <strong data-start="951" data-end="975">le nombre de membres</strong> (pieds ou bras), exprimé en unités ;</p>
</li>
<li data-start="1013" data-end="1077">
<p data-start="1015" data-end="1077">📏 <strong data-start="1018" data-end="1031">la taille</strong> (longueur du corps), exprimée en millimètres.</p>
</li>
</ul>
<p data-start="1079" data-end="1273">Bien que nous ayons appris comment les nombres décimaux peuvent être représentés par des bits, nous revenons ici au <strong data-start="1195" data-end="1214">système décimal</strong> afin de simplifier la description de cette classification.</p>
<hr data-start="1275" data-end="1278">
<h2 data-start="1280" data-end="1349">🦵 Le nombre de membres : une catégorisation imparfaite mais utile</h2>
<p data-start="1351" data-end="1608">La majorité des animaux possède <strong data-start="1383" data-end="1399">quatre pieds</strong>. Certains, comme les serpents, n’en ont <strong data-start="1440" data-end="1449">aucun</strong>.<br data-start="1450" data-end="1453">
Dans le cas des oiseaux et des poissons, la situation est plus ambiguë :<br data-start="1525" data-end="1528">
👉 les ailes et les nageoires doivent-elles être considérées comme des membres ?</p>
<p data-start="1610" data-end="1643">Pour les besoins de cet exemple :</p>
<ul data-start="1644" data-end="1878">
<li data-start="1644" data-end="1706">
<p data-start="1646" data-end="1706">🐦 les oiseaux sont classés comme animaux à <strong data-start="1690" data-end="1704">deux pieds</strong> ;</p>
</li>
<li data-start="1707" data-end="1768">
<p data-start="1709" data-end="1768">🐟 les poissons sont classés comme animaux <strong data-start="1752" data-end="1766">sans pieds</strong> ;</p>
</li>
<li data-start="1769" data-end="1878">
<p data-start="1771" data-end="1878">🐌 les escargots et 🪱 les vers de terre sont considérés comme ayant <strong data-start="1840" data-end="1858">un seul membre</strong>, leur corps entier.</p>
</li>
</ul>
<p data-start="1880" data-end="2144">Chez les insectes, il faut savoir compter avec précision : beaucoup ont <strong data-start="1952" data-end="1965">six pieds</strong>.<br data-start="1966" data-end="1969">
Quant au mille-pattes, bien qu’il n’en ait pas réellement mille, indiquer le nombre exact risquerait de dépasser l’échelle du diagramme. J’introduis donc un <strong data-start="2126" data-end="2143">seuil maximal</strong>.</p>
<p data-start="2146" data-end="2323">Comme les poulpes ont huit bras et les calamars parfois dix, ce seuil doit être suffisamment élevé pour distinguer ces animaux des insectes. J’ai fixé ce seuil à <strong data-start="2308" data-end="2322">14 membres</strong>.</p>
<p data-start="2325" data-end="2600">Il existe peu d’animaux à trois membres, mais chez certains invertébrés, comme les étoiles de mer, le nombre de tentacules peut être <strong data-start="2458" data-end="2468">impair</strong>.<br data-start="2469" data-end="2472">
Enfin, je considère que la <strong data-start="2499" data-end="2523">trompe de l’éléphant</strong> est un membre à part entière, ce qui lui donne un total de <strong data-start="2583" data-end="2599">cinq membres</strong>.</p>
<hr data-start="2602" data-end="2605">
<h2 data-start="2607" data-end="2658">📐 La taille des animaux : un problème d’échelle</h2>
<p data-start="2660" data-end="2831">En ce qui concerne la taille, l’animal le plus long est la <strong data-start="2719" data-end="2736">baleine bleue</strong>, qui peut dépasser <strong data-start="2756" data-end="2769">30 mètres</strong>. À l’opposé, les animaux les plus petits incluent notamment :</p>
<ul data-start="2833" data-end="3102">
<li data-start="2833" data-end="2886">
<p data-start="2835" data-end="2886">🔬 Crustacé microscopique (rotifère) : <strong data-start="2874" data-end="2884">0,1 mm</strong></p>
</li>
<li data-start="2887" data-end="2936">
<p data-start="2889" data-end="2936">🐝 Guêpe féerique (<em data-start="2908" data-end="2919">Mymaridae</em>) : <strong data-start="2923" data-end="2934">0,15 mm</strong></p>
</li>
<li data-start="2937" data-end="2978">
<p data-start="2939" data-end="2978">🐸 <em data-start="2942" data-end="2965">Paedophryne amauensis</em> : <strong data-start="2968" data-end="2976">7 mm</strong></p>
</li>
<li data-start="2979" data-end="3010">
<p data-start="2981" data-end="3010">🐟 <em data-start="2984" data-end="2997">Paedocypris</em> : <strong data-start="3000" data-end="3008">8 mm</strong></p>
</li>
<li data-start="3011" data-end="3063">
<p data-start="3013" data-end="3063">🦎 Caméléon nain (<em data-start="3031" data-end="3048">Brookesia micra</em>) : <strong data-start="3052" data-end="3061">15 mm</strong></p>
</li>
<li data-start="3064" data-end="3102">
<p data-start="3066" data-end="3102">🦇 Chauve-souris bourdon : <strong data-start="3093" data-end="3102">30 mm</strong></p>
</li>
</ul>
<p data-start="3104" data-end="3304">L’échelle de tailles s’étend donc de <strong data-start="3141" data-end="3171">0,1 millimètre à 30 mètres</strong>, ce qui rend une représentation linéaire totalement illisible.<br data-start="3234" data-end="3237">
📊 Il est donc nécessaire d’utiliser une <strong data-start="3278" data-end="3303">échelle logarithmique</strong>.</p>
<hr data-start="3306" data-end="3309">
<h2 data-start="3311" data-end="3365">⏳ Ajouter une troisième dimension : la durée de vie</h2>
<p data-start="3367" data-end="3528">Même avec le nombre de membres et la taille, de nombreux animaux restent indiscernables. Il faut donc introduire une <strong data-start="3484" data-end="3513">troisième caractéristique</strong>, par exemple :</p>
<ul data-start="3530" data-end="3575">
<li data-start="3530" data-end="3575">
<p data-start="3532" data-end="3575">⏱️ <strong data-start="3535" data-end="3554">la durée de vie</strong>, exprimée en heures.</p>
</li>
</ul>
<p data-start="3577" data-end="3593">Celle-ci varie :</p>
<ul data-start="3594" data-end="3701">
<li data-start="3594" data-end="3653">
<p data-start="3596" data-end="3653">de <strong data-start="3599" data-end="3618">quelques heures</strong> pour certains insectes aquatiques,</p>
</li>
<li data-start="3654" data-end="3701">
<p data-start="3656" data-end="3701">jusqu’à <strong data-start="3664" data-end="3675">190 ans</strong> pour les tortues géantes.</p>
</li>
</ul>
<p data-start="3703" data-end="3795">Là encore, une <strong data-start="3718" data-end="3743">échelle logarithmique</strong> est indispensable pour la représentation graphique.</p>
<hr data-start="3797" data-end="3800">
<h2 data-start="3802" data-end="3844">📊 Exemple de tableau de représentation</h2>
<p data-start="3846" data-end="3944">Avec ces trois catégories (membres, taille, durée de vie), on peut dresser un tableau de données :</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Animal | x : membres (n) | y : longueur (mm) | z : durée de vie (heures)
-- | -- | -- | --
Éléphant | 5 | 6000 | 50 × (24 × 365)
Chien | 4 | 500 | 12 × (24 × 365)
Perroquet | 2 | 200 | 60 × (24 × 365)
Serpent | 0 | 1000 | 15 × (24 × 365)
Baleine bleue | 0 | 30000 | 90 × (24 × 365)
Caméléon nain | 4 | 15 | 3 × (24 × 365)

</div></div>
<p data-start="4351" data-end="4533">À partir de ces données, il est possible de générer <strong data-start="4403" data-end="4426">trois diagrammes 2D</strong> et <strong data-start="4430" data-end="4449">un diagramme 3D</strong>, avec les axes x, y et z, afin de visualiser la position relative de chaque animal.</p>
<hr data-start="4535" data-end="4538">
<h2 data-start="4540" data-end="4581">🧩 Limites de la classification simple</h2>
<p data-start="4583" data-end="4739">Grâce à ces diagrammes, il est possible d’identifier plusieurs animaux par leur position.<br data-start="4672" data-end="4675">
Mais que se passe-t-il lorsque l’on ajoute davantage d’animaux ?</p>
<p data-start="4741" data-end="4764">👉 Beaucoup partagent :</p>
<ul data-start="4765" data-end="4846">
<li data-start="4765" data-end="4791">
<p data-start="4767" data-end="4791">le même nombre de pieds,</p>
</li>
<li data-start="4792" data-end="4816">
<p data-start="4794" data-end="4816">une taille comparable,</p>
</li>
<li data-start="4817" data-end="4846">
<p data-start="4819" data-end="4846">une durée de vie similaire.</p>
</li>
</ul>
<p data-start="4848" data-end="4954">Le quiz <em data-start="4856" data-end="4892">« Jolis oiseaux ! Nature ou IA ? »</em> fournit d’ailleurs des exemples concrets de cette difficulté.</p>
<p data-start="4956" data-end="5036">Il devient alors nécessaire d’ajouter de <strong data-start="4997" data-end="5027">nouvelles caractéristiques</strong>, comme :</p>
<ul data-start="5037" data-end="5136">
<li data-start="5037" data-end="5064">
<p data-start="5039" data-end="5064">🎨 la couleur des plumes,</p>
</li>
<li data-start="5065" data-end="5096">
<p data-start="5067" data-end="5096">🐕 la texture de la fourrure,</p>
</li>
<li data-start="5097" data-end="5136">
<p data-start="5099" data-end="5136">🦎 la couleur ou le motif de la peau.</p>
</li>
</ul>
<p data-start="5138" data-end="5171">Mais même cela reste insuffisant.</p>
<hr data-start="5173" data-end="5176">
<h2 data-start="5178" data-end="5216">🚀 Vers des milliards de paramètres</h2>
<p data-start="5218" data-end="5524">Pour représenter fidèlement chaque animal, il faut <strong data-start="5269" data-end="5335">des centaines, des milliers, voire des milliards de paramètres</strong>.<br data-start="5336" data-end="5339">
C’est précisément ainsi que fonctionnent les <strong data-start="5384" data-end="5432">modèles modernes d’intelligence artificielle</strong> : ils construisent des représentations extrêmement riches et multidimensionnelles du monde.</p>
<p data-start="5526" data-end="5671">👉 <strong data-start="5529" data-end="5554">Sur la prochaine page</strong>, nous verrons comment l’IA relève ce défi à l’aide de vecteurs de grande dimension et de réseaux neuronaux profonds.</p><!--EndFragment-->
</body>
</html>

---------------
ChatGPT 5.2
---------------
🧠 La représentation d’objets par des vecteurs

La figure suivante illustre un exemple de représentation d’un objet réel à l’intérieur du réseau neuronal d’une intelligence artificielle.

image

➡️ Vecteurs : une description numérique des objets

On appelle cette représentation un vecteur, composé de nombres fractionnaires, c’est-à-dire de valeurs réelles comprises dans l’intervalle continu [0, 1]. Ces valeurs jouent un rôle fondamental dans la modélisation, l’apprentissage et la prise de décision automatique en intelligence artificielle.

Dans les réseaux de neurones artificiels, par exemple, les poids synaptiques sont des nombres fractionnaires. Ils représentent l’importance relative des connexions entre neurones et sont ajustés progressivement lors de l’apprentissage. De très petites variations fractionnaires de ces poids permettent au modèle d’améliorer sa précision de manière fine et progressive.

💻 Représentation informatique des nombres fractionnaires

Dans la pratique informatique, ces nombres fractionnaires sont représentés :

soit en virgule flottante,

soit, dans certains cas, en virgule fixe, selon les contraintes matérielles.

Les formats à précision réduite (comme float16 ou des représentations sur 8 bits) sont de plus en plus utilisés en IA afin de :

réduire la consommation de mémoire,

diminuer la consommation énergétique,

tout en conservant des performances jugées acceptables.

Cette approche est particulièrement importante pour le déploiement de l’IA sur des systèmes embarqués ou mobiles.

🐾 Un vecteur pour représenter un animal

Dans notre cas, le vecteur présenté correspond à la représentation numérique d’un animal.

image

À vous de deviner :
👉 s’agit-il d’un chien, d’un loup ou d’un mille-pattes ?

Comme je ne suis pas à l’origine de la classification utilisée, je ne peux pas répondre avec certitude. En revanche, il est important d’expliquer le lien entre les nombres fractionnaires du vecteur et les valeurs réelles du tableau des animaux introduit précédemment.

🔢 Normalisation des paramètres

Le principe est le suivant :

0 correspond à la valeur minimale du paramètre
👉 par exemple, 0 pied est représenté par 0 dans les deux cas.

1 correspond à la valeur maximale définie pour le paramètre :

🦵 pour le nombre de membres :
1 signifie “supérieur ou égal à 14”, le seuil fixé pour le mille-pattes ;

📏 pour la longueur :
1 signifie “supérieur ou égal à 30 m”, la taille maximale de la baleine bleue ;

⏳ pour la durée de vie :
1 correspond aux tortues géantes, avec une longévité de 190 ans ou plus.

Pour les valeurs intermédiaires, il faut effectuer un calcul de normalisation.

🔍 Exemple :
La longueur de l’éléphant est d’environ 6 mètres.
Rapportée à la longueur maximale de 30 mètres, on obtient :

6÷30=0,2
6÷30=0,2

La valeur 0,2 est alors utilisée dans le vecteur.

Le recours à des exposants dans les nombres fractionnaires (via la virgule flottante) permet de représenter à la fois des valeurs très grandes et des valeurs très petites, tout en limitant les erreurs d’arrondi.

Généralisation des paramètres normalisés

L’intelligence artificielle repose sur la manipulation de données numériques représentant des phénomènes réels souvent continus. Dans ce cadre, les nombres normalisés et fractionnaires jouent un rôle central, car ils permettent de modéliser la nuance, l’incertitude et la progression graduelle, éléments essentiels aux systèmes intelligents.

🧠⚙️ Réseaux de neurones et apprentissage automatique

Dans les réseaux de neurones artificiels, chaque connexion entre neurones est associée à un poids fractionnaire. Par exemple, un poids de 0,003 ou −0,75 indique l’influence relative d’une entrée sur la sortie du réseau. Lors de l’apprentissage, ces poids sont ajustés par de très petites variations fractionnaires à l’aide d’algorithmes d’optimisation comme la descente de gradient. Cette finesse permet au modèle d’apprendre progressivement des relations complexes dans les données.

🎯📈 Probabilités et prise de décision

Les systèmes d’IA produisent souvent des scores de probabilité compris entre 0 et 1. En reconnaissance d’images, un modèle peut estimer qu’une photo contient:
un chat avec une probabilité de 0,92,
un chien avec une probabilité de 0,07,
un autre objet avec une probabilité de 0,01.
Ces valeurs fractionnaires permettent au système de prendre des décisions pondérées et d’exprimer son degré de confiance.

🗣️📚 Traitement du langage naturel (NLP)

Dans le traitement automatique du langage, les mots sont représentés par des vecteurs de nombres fractionnaires (embeddings). La similarité entre deux mots est souvent exprimée par une valeur fractionnaire :
similarité (roi, reine) ≈ 0,9
similarité (roi, voiture) ≈ 0,1
Ces valeurs permettent aux systèmes de traduction automatique, de recherche sémantique ou de résumé de comprendre le sens des textes.

👁️🖼️ Vision par ordinateur

En vision artificielle, les pixels sont souvent normalisés entre 0 et 1. De plus, les coordonnées des objets détectés sont exprimées par des valeurs fractionnaires, par exemple :
x = 0,35, y = 0,18
largeur = 0,42, hauteur = 0,60
Cela permet aux modèles de fonctionner indépendamment de la résolution de l’image.

📉🔧 Optimisation et fonctions de coût

Les algorithmes d’IA évaluent leurs performances à l’aide de fonctions de coût fractionnaires. Une erreur de 0,02 indique un modèle plus performant qu’une erreur de 0,15. Ces valeurs guident l’amélioration progressive des modèles lors de l’entraînement.

🧮 Matrices : traiter plusieurs objets simultanément

Pour que l’IA puisse traiter plusieurs animaux à la fois (par exemple un chien, un loup et un mille-pattes), il est nécessaire de regrouper leurs vecteurs dans une matrice.

Une matrice est une table à deux dimensions, composée de lignes et de colonnes, où chaque ligne correspond à un vecteur :

[ vecteur représentant le chien ]
[ vecteur représentant le loup ]
[ vecteur représentant le mille-pattes ]


👉 Cette structure permet à l’IA de :

comparer plusieurs objets,

effectuer des calculs en parallèle,

apprendre des régularités statistiques à grande échelle.



🎯 Conclusion

Les vecteurs permettent de transformer des objets complexes du monde réel en représentations numériques continues, tandis que les matrices permettent de manipuler efficacement des ensembles d’objets. Ces deux notions constituent un pilier fondamental du fonctionnement des systèmes d’intelligence artificielle modernes.


---------
Prière de générer un diagramme 3D pour classer des animaux  sur base des critéres x, y et z. 

L'axe vertical x est échelonnée linéairement de 0 à 14. Elle indique le nombre de membres des animaux.

L'axe horizontal y est échelonnée logarithmiquement de 0,1 millimètres jusquà 30 mètres. Elle indique la taille des animaux.

L'axe perpendiculaire z est échelonnée logarithmiquement d'une heure jusqu'à 190 ans. Elle indique la durée de vie des animaux.

Les animaux à positionner dans les diagrammes avec des petites illustrations sont relevés ci-après: 
animal | x | y | z |,    
éléphant | 5 | 6000 | 50 * (24 * 365) |,    
chien | 4 | 500 | 12 * (24 * 365) |,   
perroquet | 2 | 300 | 60 * (24 * 365) |,    
serpent | 0 | 1000 | 15 * (24 * 365) |,     
baleine bleue | 0 | 30000 | 90 * (24 * 365) |,   
caméléon nain | 4 | 15 | 3 * (24 * 365) |,   
moineau | 2 | 160 | 3 * (24 * 365) |,   
rotifère | 1 | 0,1 | 4 * 24 |,   
mille-pattes | >14 | 50 | 7 * (24 * 365) |, 
tortue géante | 4 | 1200 | 190 * (24 * 365) |,  
éphémère | 6 | 2 | 2 |

-----------------
english translation by ChatGPT 5.2
---------------
Please generate a 3D diagram to classify animals based on the criteria x, y, and z.    
The x-axis is linearly scaled from 0 to 14. It represents the number of limbs of the animals.    
The y-axis is logarithmically scaled from 0.1 millimeters to 30 meters. It represents the body length of the animals.   
The z-axis is logarithmically scaled from one hour to 190 years. It represents the lifespan of the animals.    
The animals to be positioned in the diagrams with small pictures (emojis) are listed below:   

Animal | x | y | z |,   
Elephant | 5 | 6000 | 50 × (24 × 365) |,        
Dog | 4 | 500 | 12 × (24 × 365) |,       
Parrot | 2 | 300 | 60 × (24 × 365) |,      
Snake | 0 | 1000 | 15 × (24 × 365) |,      
Blue whale | 0 | 30000 | 90 × (24 × 365) |,      
Dwarf chameleon | 4 | 15 | 3 × (24 × 365) |,      
Sparrow | 2 | 160 | 3 × (24 × 365) |,       
Rotifer | 1 | 0.1 | 4 × 24 |,       
Millipede | >14 | 50 | 7 × (24 × 365) |,        
Giant tortoise | 4 | 1200 | 190 × (24 × 365) |,      
Mayfly | 6 | 2 | 2 |       

-----------------------
Please generate three 2D diagrams and one 3D diagram on the same page to classify animals based on the criteria x, y, and z.
The vertical x-axis is linearly scaled from 0 to 14. It represents the number of limbs of the animals.
The horizontal y-axis is logarithmically scaled from 0.1 millimeters to 30 meters. It represents the body length of the animals.
The perpendicular z-axis is logarithmically scaled from one hour to 190 years. It represents the lifespan of the animals.
The animals to be positioned in the diagrams are listed below:

Animal | x | y | z    
Elephant | 5 | 6000 | 50 × (24 × 365)    
Dog | 4 | 500 | 12 × (24 × 365)     
Parrot | 2 | 300 | 60 × (24 × 365)    
Snake | 0 | 1000 | 15 × (24 × 365)     
Blue whale | 0 | 30000 | 90 × (24 × 365)    
Dwarf chameleon | 4 | 15 | 3 × (24 × 365)    
Sparrow | 2 | 160 | 3 × (24 × 365)     
Rotifer | 1 | 0.1 | 4 × 24     
Millipede | >14 | 50 | 7 × (24 × 365)      
Giant tortoise | 4 | 1200 | 190 × (24 × 365)    
Mayfly | 6 | 2 | 2     

------------------
La représentation des valeurs par des nombres avec virgule fixe ne permet pas de calculer avec la précision requise du fait de l'arrondissement des valeurs très petites. Si on utilise la notation scientifique, aussi appelée notation exponentielle, on peut écrire la durée de vie de l'éphèmère comme valeur précise
2,283105e-4 au lieu de la valeur arrondie 0,00023
Il est vrai que pour la durée de vie, qui peut varier sensiblement d'un individu à l'autre, cette précision n'est pas nécessaire, mais pour d'autres caractéristiques cela peut être important.
Pour cette raison la notation scientifique est utilisée dans les calculs des IAs avec la forme générale a*e-n où
a -> mantisse ou significande
e-n -> exposant décimal (négatif ou positif)
Une question se pose. Est-ce qu'une mantisse peut être négative ? En général, oui. Il suffit de penser aux températures, aux étages dans un parking ou à un compte bancaire découvert commes paramètres. Dans notre exemple, non. Seuls les exposants sont négatifs ou positifs pour les trois caractéritiques des animaux.
Tableau des animaux représenté en notation scientifique décimale

Si on écrit les paramètres des animaux dans notre exemple en notation scientifique décimale, on obtient le tableau suivant:

À partir des données du tableau, il est possible de générer trois diagrammes 2D et un diagramme 3D, avec les axes x, y et z, afin de visualiser la position relative de chaque animal. J'ai demandé à des générateurs d'images par IA de créer ces diagrammes. Les seuls qui ont réussi à produire des résultats satisfaisants sont le générateur «GPT Image-1.5» intégré dans ChatGPT-5.2 et le générateur «Nano Banana Pro» de Google. 

Les illustrations générées sont affichées ci-après:

À noter que les deux générateurs d'images IA n'ont pas réussi à positionner correctement les animaux dans les diagrammes 3D. Ce n'est pas gênant pour notre exemple, car je souhaite seulement montrer le principe et poser la question ce qui se passe lorsqu'on ajoute davantage d’animaux.

🧩 Limites de la classification simple

Beaucoup d'animaux partagent :
le même nombre de pieds,
une taille comparable,
une durée de vie similaire,

et seront alors localisés dans les mêmes positions.


-------
ChatGPT
--------
Représentation des valeurs et limites de la virgule fixe   

La représentation des valeurs au moyen de nombres à virgule fixe ne permet pas toujours d’effectuer des calculs avec la précision requise, en particulier lorsque l’on manipule des valeurs très petites, qui sont alors arrondies.
En revanche, l’utilisation de la notation scientifique, également appelée notation exponentielle, permet de conserver une bien meilleure précision. Par exemple, la durée de vie de l’éphémère peut être exprimée de manière plus fidèle sous la forme :
2,283105
×
10
−
4
2,283105×10 
−4
 
au lieu de la valeur arrondie :
0,00023

Il est vrai que, dans le cas de la durée de vie d’un animal — qui peut varier sensiblement d’un individu à l’autre — une telle précision n’est pas indispensable. En revanche, pour d’autres caractéristiques, cette précision peut s’avérer essentielle.

Notation scientifique et calculs en intelligence artificielle
Pour cette raison, la notation scientifique est largement utilisée dans les calculs réalisés par les systèmes d’intelligence artificielle. Elle s’écrit sous la forme générale :
a
×
10
n
a×10 
n
 
où :
a
a est la mantisse (ou significande),
n
n est l’exposant décimal, qui peut être positif ou négatif.

La mantisse peut-elle être négative ?
Une question naturelle se pose : une mantisse peut-elle être négative ?
En général, oui. Il suffit de penser à des paramètres comme :
la température (au-dessous de zéro),
les niveaux dans un parking souterrain,
ou un solde bancaire négatif.
Dans notre exemple, toutefois, ce n’est pas le cas :
les mantisses sont toujours positives, et seules les valeurs des exposants peuvent être négatives ou positives pour les trois caractéristiques étudiées (nombre de membres, taille, durée de vie).

Tableau des animaux en notation scientifique décimale
Si l’on exprime les paramètres des animaux de notre exemple en notation scientifique décimale, on obtient un tableau de valeurs homogène, adapté aussi bien à l’analyse numérique qu’à la visualisation graphique.
À partir des données de ce tableau, il est possible de générer :
trois diagrammes 2D,
et un diagramme 3D,
avec les axes x, y et z, afin de visualiser la position relative de chaque animal dans l’espace des caractéristiques.

Génération des diagrammes par IA
J’ai demandé à plusieurs générateurs d’images basés sur l’IA de produire ces diagrammes. Les seuls ayant fourni des résultats satisfaisants sont :
le générateur GPT Image-1.5, intégré dans ChatGPT-5.2,
et le générateur Nano Banana Pro de Google.
Les illustrations générées sont présentées ci-après.
Il convient toutefois de noter que les deux générateurs n’ont pas réussi à positionner parfaitement les animaux dans les diagrammes 3D. Cela n’est pas problématique dans le cadre de cet exemple, car l’objectif est avant tout d’illustrer le principe général et de préparer la question suivante.

🧩 Limites d’une classification simple

Lorsque l’on ajoute un plus grand nombre d’animaux, on constate rapidement que beaucoup d’entre eux partagent :
le même nombre de membres,
une taille comparable,
une durée de vie similaire.
Ils se retrouvent alors localisés aux mêmes positions dans les diagrammes. Cette observation met en évidence les limites d’une classification fondée sur un petit nombre de paramètres et prépare naturellement l’introduction de représentations vectorielles de très grande dimension, telles qu’elles sont utilisées dans les modèles modernes d’intelligence artificielle.

--------

💾🔢 Représentation binaire des nombres fractionnaires

Maintenant que nous avons compris les fondations des paramètres normalisés et fractionnaires dans le système décimale, nous devons retourner au système binaire, car les ordinateurs ne sont pas capables de gérer des nombres décimaux.

Un nombre comme 3,2567e−2 est une écriture décimale destinée aux humains. Elle est utilisée pour l'affichage, la lecture, l'écriture dans des rapports, les logs et les résultats scientifiques.

🔢💻 Virgule flottante binaire

Le format pour stocker ce nombre en mémoire d'un ordinateur s'appelle virgule flottante binaire. Il est standardisé par la norme IEEE 754 et s'écrit sous la forme suivante :

<img width="480" alt="virgule-fractionnaire-binaire" src="https://github.com/user-attachments/assets/f396d3ab-26c3-4146-876d-b5e8d702e84c" />

le nombre est converti en binaire,

arrondi à la précision disponible,

et stocké sous forme : signe | exposant binaire | mantisse binaire

Standard IEEE 754

Le standard IEEE 754 est une norme internationale qui définit comment les ordinateurs représentent et manipulent les nombres à virgule flottante en binaire.

🧾 Définition simple

IEEE 754 est le standard qui dit :

comment stocker un nombre réel en binaire,

comment calculer avec ces nombres,

comment gérer les cas particuliers (±∞, NaN, zéros, arrondis).

Il est utilisé partout : processeurs, GPU, calcul scientifique, IA, finance, jeux vidéo.

🧠 Pourquoi cette norme existe ?

Les ordinateurs ne savent manipuler que des bits (0 et 1).
Or, beaucoup de nombres décimaux (comme 0,1) ne peuvent pas être représentés exactement en binaire.

Exemple fameux : 
0.1 + 0.2 = 0.30000000000000004

Ce n’est pas un bug ❌
C’est une conséquence normale d’IEEE 754, car 0,1 et 0,2 sont approximés en binaire.

👉 IEEE 754 fournit donc :

un compromis précis et standardisé,

un comportement prévisible et reproductible,

les mêmes résultats sur toutes les machines.

5️⃣ Formats IEEE 754 courants

Format   | Bits | Précision    |
---------|------|--------------| 
bfloat16 | 16   | très faible  |      
float16  | 16   | faible       |
float32  | 32   | standard     | 
float64  | 64   | élevée       |    

Plus il y a de bits:
✔ plus la précision est grande
❌ plus la mémoire et l’énergie consommées augmentent

🧱 Structure du nombre float32 (simple précision)
Élément | Taille
-- | --
Signe | 1 bit
Exposant | 8 bits
Mantisse | 23 bits
Total | 32 bits
 
⚠️ Valeurs spéciales gérées par IEEE 754

La norme définit explicitement :

+∞ / −∞ (dépassement de capacité),

NaN (Not a Number, ex. 0/0),

+0 et −0,

les règles d’arrondi.

👉 Sans cette norme, chaque machine ferait différemment.


🔢 Qu’est-ce que float16 et bfloat16 ?

Ce sont deux formats de nombres à virgule flottante sur 16 bits, utilisés pour accélérer les calculs et réduire la mémoire, surtout sur GPU/TPU.

Ils suivent l’esprit de IEEE 754, mais avec des compromis différents.

🧠 Comparaison synthétique
Critère  | float16 | bfloat16 |
-------- | ------- | -------- |
Signe    |   1     |    1     |
Bits     |   16    |    16    |
Exposant |   5     |    8     |
Mantisse |   10    |    7     |

👉 Différence clé :

float16 privilégie la précision (mantisse plus longue : 10 bits)

bfloat16 privilégie la plage de valeurs (exposant plus large : 8 bits)

📐 Conséquences pratiques
🎯 Précision

float16 : meilleure précision locale (≈ 3 décimales)

bfloat16 : précision plus faible (≈ 2 décimales)

🌍 Plage de valeurs (dynamique)

float16 : plage limitée → risque d’overflow/underflow

bfloat16 : même plage que float32 → beaucoup plus robuste

🤖 Usage en intelligence artificielle
🔹 float16

Très utilisé pour l’inférence

Performant sur GPU modernes

Peut nécessiter des techniques de stabilisation (loss scaling)

🔹 bfloat16

Très utilisé pour l’entraînement

Plus stable numériquement

Préféré sur TPU et de plus en plus sur GPU

------------------
ChatGPT pour Tenseurs
---------------------------
🧩 Tenseurs

Après cette excursion dans le monde des bits et des nombres fractionnaires à virgule flottante, revenons à nos amis… les animaux 🐾.

Jusqu’à présent, nous avons représenté nos objets sous forme de vecteurs et de matrices. Si nous souhaitons ajouter d’autres classes d’objets — par exemple les plantes 🌱 ou les lauréats du prix Nobel 🏅 — il devient naturel d’empiler des matrices.

Ce schéma mental correspond à ce que l’on appelle un tenseur à trois dimensions (tenseur 3D) :

```
[ matrice des animaux ],
[ matrice des plantes ],
[ matrice des lauréats du prix Nobel ]
```
Un tel empilement reste relativement intuitif et compréhensible pour la plupart des humains.
📐 Pourquoi des tenseurs de dimension élevée ?

Dès que l’on généralise les tenseurs à des dimensions supérieures à trois, en combinant vecteurs, matrices et empilements multiples, la compréhension devient rapidement plus abstraite et reste souvent réservée aux systèmes d’IA eux-mêmes.

Pourquoi une telle complexité est-elle nécessaire ?

Jusqu’ici, nos exemples concernaient uniquement des organismes vivants. Si l’on ajoute :

des objets non organiques (bâtiments 🏢, moyens de transport 🚗✈️),

des objets immatériels (formules mathématiques ➗, concepts de physique ⚛️, de chimie 🧪, ou encore du code informatique 💻),

on introduit immédiatement de nouveaux paramètres spécifiques à chaque catégorie. Chaque paramètre supplémentaire correspond à une nouvelle dimension dans l’espace de représentation.

On atteint alors très rapidement des espaces à dizaines, centaines, voire milliers de dimensions.

🤖 Des tenseurs adaptés au type d’IA

Il est également essentiel d’adapter la représentation numérique au type d’application IA :

👁️ Vision artificielle et reconnaissance d’images

🗣️ Reconnaissance et synthèse vocale

🌍 Traduction automatique et traitement du langage

Chaque domaine utilise des structures tensorielles différentes, optimisées pour la nature des données traitées.

Décrire de manière exhaustive tous les cas possibles dépasserait largement le cadre du portail KI-Léierbud.

🎯 Focalisation sur une classe majeure : les modèles de langage

Dans les chapitres suivants, nous allons donc nous concentrer sur une deuxième grande classe d’applications, qui n’est certainement pas la moindre :
👉 les modèles de langage de grande taille, ou LLM (Large Language Models).

🗣️ Représentation des éléments de langage dans les LLM

L’article « Est-ce que l’IA atteint le niveau C2 du test de langue luxembourgeoise ? » introduit les LLM dans le contexte spécifique de la langue luxembourgeoise.

Ici, nous allons analyser plus généralement la chaîne linguistique et la hiérarchie symbolique des langues.

Au lieu de classifier des objets du monde physique, nous traitons désormais des éléments de langage.

La hiérarchie linguistique, du plus petit au plus grand élément, peut être résumée ainsi :

`caractère → lettre → jeton (token) → mot → phrase → texte`   

🔤 Le caractère (character)

Un caractère est la plus petite unité symbolique d’un texte.
Il correspond à un code numérique unique dans un système d’encodage comme ASCII ou Unicode.

Certains caractères sont :

visibles (lettres, chiffres, ponctuation),

invisibles (espaces, retours à la ligne, tabulations),

ou purement techniques (symboles de contrôle).

🅰️ La lettre (letter)

Une lettre est un caractère alphabétique servant à représenter un son linguistique.
Les lettres appartiennent à un alphabet donné : latin, grec, cyrillique, etc.

👉 Toutes les lettres sont des caractères, mais tous les caractères ne sont pas des lettres.

🧩 Le jeton (token)

Le jeton est l’unité de base réellement manipulée par les LLM.

Un token peut représenter :

une lettre,

une partie de mot,

un mot entier,

un symbole,

ou même un espace.

Les accents, suffixes, préfixes et variations morphologiques sont souvent intégrés dans les tokens selon les règles du tokeniseur utilisé par le modèle.
📝 Le mot (word)

Un mot est une unité linguistique dotée d’un sens dans une langue donnée.

Dans un LLM, un mot est généralement représenté par un ou plusieurs tokens.

👉 La notion de mot est intuitive pour l’humain, mais secondaire pour l’IA, qui raisonne principalement en tokens.

📖 La phrase (sentence)

Une phrase est une séquence structurée de mots exprimant une idée complète.
Pour un LLM, une phrase est une suite ordonnée de tokens, enrichie par :

la syntaxe,

le contexte,

les relations sémantiques internes.

📚 Le texte (text)

Un texte est un ensemble cohérent de phrases.
Dans un modèle de langage, il est représenté comme un grand tenseur, intégrant :

les tokens,

leur position,

le contexte global,

et les relations à longue portée entre les éléments.

🧠 Conclusion

Les tenseurs constituent le support mathématique fondamental permettant aux IA de représenter :

des objets physiques,

des concepts abstraits,

et désormais, le langage humain.

Ces représentations tensorielles donnent naissance aux notions clés d’embeddings, d’attention et de compréhension contextuelle dans les modèles de langage modernes. Ces thèmes seront développés dans des articles spécifiques, tout comme les codes, les qubits et les formats de données particuliers mentionnés dans l’introduction de la présente contribution.

