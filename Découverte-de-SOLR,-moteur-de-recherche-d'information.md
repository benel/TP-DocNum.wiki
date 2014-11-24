Téléchargez [Solr](http://lucene.apache.org/solr/).

Lancez le service (à partir du dossier `example`) :

    java -jar start.jar

Constituez un corpus (conséquent) de documents PDF ou récupérez le [corpus fourni](http://elearning.utt.fr/file.php/437/game_conference.zip). Copiez les fichiers PDF dans `exampledocs`.
Ouvrez un nouveau terminal dans ce dossier, puis indexez les documents :

    java -Dauto -jar post.jar *.pdf

Allez dans la <a href="http://localhost:8983/solr/#/~cores">console d'administration</a> et vérifiez le nombre de documents indexés.

Sélectionnez le "noyau" et ouvrez l'outil pour faire des requêtes. 
Testez quelques requêtes (<i><b>q</b>uery</i>) (par exemple "serious").

Ne gardez comme liste de champs (<i><b>f</b>ields <b>l</b>ist</i>) que l'identifiant, l'auteur, le titre. Ajoutez de la même manière le rang (<i>score</i>).
Que pensez-vous de la qualité moyenne des métadonnées enregistrées dans les documents par leurs auteurs ?

Demandez le surlignement (<i><b>h</b>igh<b>l</b>ight</i>) du champ (<i><b>f</b>ields <b>l</b>ist</i>) de contenu (<i>content</i>) et regardez le résultat à la fin de la réponse.

Dans l'explorateur de schéma, chargez les termes les plus fréquents du texte (<i>text</i>). Que vous rappelle la forme de l'histogramme ?

Comment interprétez-vous l'omniprésence de certains termes sans rapport avec le corpus ?  Ouvrez le fichier de configuration `schema.xml` (sur votre disque dans `example/solr/collection1/conf`) et modifiez les `copyField`s  pour corriger ce problème. Puis rechargez la configuration (administration de noyau).

Réindexez le corpus :

    java -Ddata=args  -jar post.jar '<delete><query>*:*</query></delete>'
    java -Dauto -jar post.jar *.pdf
  
Vérifiez que le problème est corrigé.
  
Regardez dans le même fichier de configuration quels sont les traitements appliqués à cet index (`fieldType name="text_general"`) et vérifiez (toujours sur votre disque) le contenu des fichiers auxquels il est fait référence.

Testez l'analyseur correspondant (en cliquant sur l'un des points d'interrogation) sur la chaîne `You'll be an O.A.S.I.S. member soon.`.

Comparez ce traitement avec ceux prévus pour la langue française, la langue anglaise (avec ou sans gestion des sigles).

Testez l'analyseur français avec la même phrase traduite en français.

Testez ensuite l'analyseur phonétique. À quoi cela peut-il servir ? Testez votre hypothèse en remplissant l'autre champ de manière adéquate. Est-ce que cela fonctionne aussi bien en français qu'en anglais ?