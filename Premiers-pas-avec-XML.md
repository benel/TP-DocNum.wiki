> `XML` signifie "langage de balisage extensible". Comme son nom l'indique, il s'agit d'une syntaxe générique que l'on peut *étendre* pour en faire un format (spécifique). L'intérêt de se baser sur XML pour son propre format est que l'on peut réutiliser des traitements (et donc des outils préexistants) génériques : 
> - vérifier que le fichier respecte les spécifications du format (TP n°1),
> - extraire une partie du fichier (TP n°2),
> - transformer le fichier dans un nouveau format (TP n°3). 

## Pré-requis

Précédemment vous avez suivi les instructions pour unifier vos éditeurs (coloration syntaxique des fichiers DTD, RNC, XML et XSL), vos terminaux (bash ou zsh), et à l'intérieur de ces terminaux vous avez accès à `git` et `docker`. Vous avez par ailleurs "cloné" l'entrepôt contenant les exemples que nous utiliserons lors des trois TP. 

## Objectifs de ce premier TP

Au cours de ce TP, nous allons : 
1. Vérifier que la structure d'un fichier respecte les règles génériques de XML,
2. Vérifier que la structure d'un fichier respecte les règles spécifiques d'un format donné (basé sur XML),
3. Définir les règles spécifiques d'un format basé sur XML de sorte qu'il subsume des fichiers existants.

## Démonstration

Commencez par regarder avec attention le [tutoriel sur XML](https://drive2.demo.renater.fr/index.php/s/gRX39p3aMx6eDbt) (7').
N'hésitez pas à poser des questions à votre enseignant.

## Travaux pratiques

### XML "bien formé"

- À l'aide de l'explorateur de fichier, ouvrez `apollinaire_docbook.xml` dans Atom... Ne corrigez pas encore les erreurs...
- Dans un terminal, lancez la commande `xmllint` (sous forme de conteneur comme dans la vidéo) appliquée à ce fichier. Elle va détecter les problèmes de forme XML et uniquement ceux-là. L'enjeu est d'apprendre à interpréter les messages d'erreurs et d'en inférer les règles pour qu'un fichier XML soit considéré comme "bien formé".
- *En fonction des messages d'erreurs*, corrigez le fichier. Il faudra donc lire les intitulés avec attention et repérer le numéro de ligne où l'analyseur réalise qu'il y a un problème (attention, le problème à corriger est parfois avant). Si vous voyez d'autres choses qui semblent être des erreurs mais qui ne sont pas signalées à ce stade, merci de ne pas les corriger tout de suite. Les erreurs de syntaxe ont souvent des effets en cascade : à condition de les traiter dans l'ordre, il est courant qu'en en corrigeant un, les autres disparaissent. 

### XML valide par rapport à un schéma

On appelle "schéma" ou "définition de type de document" (DTD) les règles spécifiques d'un format.
 
#### Correction d'une fichier XML pour instancier un schéma

Dans cette partie, nous utiliserons un [DTD réelle](https://fr.wikipedia.org/wiki/DocBook) utilisée pour rédiger de la documentation technique notamment en informatique.

- Dans un terminal, lancez (sous forme de conteneur comme dans la vidéo) la commande `xmllint` sans argument pour avoir la liste de ses options. Repérer celle qui permet de vérifier la validité par rapport à une DTD.
- Appliquez la commande avec l'option trouvée, toujours sur le même fichier. Mettez en paramètre, le chemin de la DTD à savoir `dtd/docbookx.dtd`. 
- *En fonction des messages d'erreurs*, corrigez le fichier XML. Ne vous effrayez pas de la longueur des messages d'erreur, c'est parce que la DTD est très complète. Repérez le `got` ("je m'attendais à ... et j'ai eu ...").

#### Correction d'un schéma pour subsumer une instance

Dans cette partie, nous définirons notre propre DTD, spécialisée pour les CV. 

- Ouvrez le fichier `xml/apollinaire_cv.xml`. C'est notre exemple : il faudra donc éviter de le modifier.
- Utilisez l'outil adapté pour extraire la structure générique du fichier au format "rnc" (Relax NG compact), plus lisible. 
- En combinant les deux outils, vérifiez que la structure instanciée par le premier fichier subsume le second (indice : le format rng est compatible avec les deux outils). 
- Testez des modifications dans votre schéma RNC (en enlevant ou ajoutant des `?`, en changeant les `+` par des `*`, en remplaçant les `,` par des `&`, en remplaçant un `xsd:NCNAME` par une liste de constantes). Testez ce que cela change lors de la vérification de votre exemple.
- Choisissez la spécification finale du format et argumentez chacun de vos choix auprès de l'enseignant.

