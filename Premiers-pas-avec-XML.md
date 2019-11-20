Pour la plupart des TP nous utiliserons des "ligne de commande UNIX". Si vous n'en avez jamais utilisées, faites vous expliquer par un collègue ou par l'enseignant, la forme générale d'une commande ainsi que les quelques commandes permettant de se déplacer dans un système de fichier (`pwd`, `ls`, `cd`).

Dans le terminal, déplacez vous sur le bureau et téléchargez les TP :  

```shell
git clone https://github.com/benel/TP-DocNum.git
```

## XML "bien formé"

- À l'aide de l'explorateur de fichier, ouvrez `apollinaire_docbook.xml` dans un éditeur avec coloration syntaxique (vim, MacVim, Atom...).
- Dans un terminal, lancez la commande `xmllint` appliquée à ce fichier. Elle va détecter les problèmes de forme XML et uniquement ceux-là. L'un des enjeux est d'apprendre à interpréter les messages d'erreurs, l'autre étant bien-sûr de faire le lien avec les règles vues en cours.
- *En fonction des messages d'erreurs*, corrigez le fichier. Il faudra donc lire les intitulés avec attention et repérer le numéro de ligne où l'analyseur réalise qu'il y a un problème (attention, le problème à corriger est parfois avant). Si vous voyez d'autres choses qui semblent être des erreurs mais qui ne sont pas signalées à ce stade, merci de ne pas les corriger tout de suite. Les erreurs de syntaxe ont souvent des effets en cascade : à condition de les traiter dans l'ordre, il est courant qu'en en corrigeant un, les autres disparaissent. 

## XML valide par rapport à un schéma

### Correction d'une fichier XML pour instancier un schéma

Dans cette partie, nous utiliserons une [DTD réelle](https://fr.wikipedia.org/wiki/DocBook) utilisée pour rédiger de la documentation technique notamment en informatique.

- Dans un terminal, lancez la commande `xmllint` sans argument pour avoir la liste de ses options. Repérer celle qui permet de vérifier la validité par rapport à une DTD.
- Appliquez la commande avec l'option trouvée, toujours sur le même fichier. Mettez en paramètre, le chemin de la DTD à savoir `dtd/docbookx.dtd`. 
- *En fonction des messages d'erreurs*, corrigez le fichier XML.

### Correction d'un schéma pour subsumer une instance

Dans cette partie, nous définirons notre propre DTD, spécialisée pour les CV. 

- Créez un fichier `cv.rnc` et ouvrez le dans votre éditeur.
- Écrivez un schéma au format Relax NG Compact permettant de valider le document `apollinaire_cv.xml`.
- Avec Trang (`java -jar trang.jar`), convertissez le en schéma RNG (Relax NG normal).
- Testez la validité de votre document par rapport à ce schéma RNG (avec `xmllint`). Corrigez si nécessaire votre fichier RNC et recommencez le processus jusqu'à ce que la validation réussisse.
- Convertissez votre schéma en DTD. Corrigez si nécessaire votre fichier RNC et recommencez le processus jusqu'à ce que la conversion réussisse.
- Convertissez votre schéma en XSD. 



