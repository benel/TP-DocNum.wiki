`XML` signifie "langage de balisage extensible". Comme son nom l'indique, ce n'est pas à proprement parler un format mais une structure générique que l'on peut étendre en faire un format spécifique. L'intérêt de se baser sur XML pour son propre format est que l'on peut réutiliser des traitements (et donc des outils préexistants) génériques : 

- vérifier que le fichier respecte les spécifications du format (TP n°1),
- extraire une partie du fichier (TP n°2),
- transformer le fichier dans un nouveau format (TP n°3). 

**Objectifs du TP** : Au cours de ce TP, nous allons : 
1. Vérifier que la structure d'un fichier respecte les règles génériques de XML,
2. Vérifier que la structure d'un fichier respecte les règles spécifiques d'un format basé sur XML,
3. Définir les règles spécifiques d'un format basé sur XML de sorte qu'il subsume des fichiers existants.

**Pré-requis** : Précédemment vous avez : 

- installé Atom (éditeur avec coloration syntaxique),
- au choix : 
  - testé le terminal de macOS,
  - installé Ubuntu sous WSL2 (vous devrez installer **en plus** `xmllint` avec la commande `sudo apt install libxml2-utils`).
- "cloné" l'entrepôt Git de l'UE. 

## XML "bien formé"

- À l'aide de l'explorateur de fichier, ouvrez `apollinaire_docbook.xml` dans Atom... Ne corrigez pas encore les erreurs...
- Dans un terminal, lancez la commande `xmllint` appliquée à ce fichier. Elle va détecter les problèmes de forme XML et uniquement ceux-là. L'enjeu est d'apprendre à interpréter les messages d'erreurs et d'en inférer les règles pour qu'un fichier XML soit considéré comme "bien formé".
- *En fonction des messages d'erreurs*, corrigez le fichier. Il faudra donc lire les intitulés avec attention et repérer le numéro de ligne où l'analyseur réalise qu'il y a un problème (attention, le problème à corriger est parfois avant). Si vous voyez d'autres choses qui semblent être des erreurs mais qui ne sont pas signalées à ce stade, merci de ne pas les corriger tout de suite. Les erreurs de syntaxe ont souvent des effets en cascade : à condition de les traiter dans l'ordre, il est courant qu'en en corrigeant un, les autres disparaissent. 

## XML valide par rapport à un schéma

### Correction d'une fichier XML pour instancier un schéma

Dans cette partie, nous utiliserons une [DTD réelle](https://fr.wikipedia.org/wiki/DocBook) utilisée pour rédiger de la documentation technique notamment en informatique.

- Dans un terminal, lancez la commande `xmllint` sans argument pour avoir la liste de ses options. Repérer celle qui permet de vérifier la validité par rapport à une DTD.
- Appliquez la commande avec l'option trouvée, toujours sur le même fichier. Mettez en paramètre, le chemin de la DTD à savoir `dtd/docbookx.dtd`. 
- *En fonction des messages d'erreurs*, corrigez le fichier XML. Ne vous effrayez pas de la longueur des messages d'erreur, c'est parce que la DTD est très complète. Repérez le `got` ("je m'attendais à ... et j'ai eu ...").

### Correction d'un schéma pour subsumer une instance

Dans cette partie, nous définirons notre propre DTD, spécialisée pour les CV. 

- Créez un fichier `cv.rnc` et ouvrez le dans votre éditeur.
- Écrivez un schéma au format Relax NG Compact permettant de valider le document `apollinaire_cv.xml`.
- Avec Trang (`java -jar trang.jar`), convertissez le en schéma RNG (Relax NG normal).
- Testez la validité de votre document par rapport à ce schéma RNG (avec `xmllint`). Corrigez si nécessaire votre fichier RNC et recommencez le processus jusqu'à ce que la validation réussisse.
- Convertissez votre schéma en DTD. Corrigez si nécessaire votre fichier RNC et recommencez le processus jusqu'à ce que la conversion réussisse.
- Convertissez votre schéma en XSD. 



