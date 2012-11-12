Téléchargez [Solr](http://lucene.apache.org/solr/).

Lancez le service (à partir du dossier `example`) :

    java -jar start.jar

Constituez un corpus (conséquent) de documents PDF ou récupérez le [corpus fourni](http://moodle.utt.fr/file.php/236/game_conference.zip). Copiez les fichiers PDF dans `exampledocs` et indexez les :

    java -Dauto -jar post.jar *.pdf

Allez dans la [console](http://localhost:8983/solr/#/) d'administration.

Vérifiez le nombre de documents indexés.

Testez quelques requêtes (<i><b>q</b>uery</i>) (avec les options `JSON` et `indent` pour plus de lisibilité).

Demandez le surlignement (<i><b>h</b>igh<b>l</b>ight</i>) du contenu (`content`) et regardez le résultat à la fin de la réponse.

Ne gardez comme liste de champs (<i><b>f</b>ields <b>l</b>ist</i>) que l'identifiant, l'auteur, le titre. Ajoutez de la même manière le rang (<emph>score</emph>).
Que pensez-vous de la qualité moyenne des métadonnées enregistrées dans les documents par leurs auteurs ?

Dans l'explorateur de schéma, observez les valeurs du champ correspondant au texte intégral.
Que vous rappelle la forme de l'histogramme ?

Chargez les 100 termes les plus fréquents. Comment interprétez-vous l'omniprésence de certains termes sans rapport avec le corpus ?  Éditez le fichier de configuration `schema.xml` (sur votre disque dans `example/solr/collection1/conf`) pour corriger ce problème. Puis rechargez la configuration (administration de noyau).

Réindexez le corpus :

    java -Ddata=args  -jar post.jar '<delete><query>*:*</query></delete>'
    java -Dauto -jar post.jar *.pdf
  
Vérifiez que le problème est corrigé.
  
Regardez quels sont les traitements appliqués à cet index et vérifiez (toujours sur votre disque) le contenu des fichiers auxquels il est fait référence.

Testez l'analyseur correspondant (en cliquant sur l'un des points d'interrogation) sur la chaîne `You'll be an O.A.S.I.S. member soon.`.

Comparez ce traitement avec ceux prévus pour les langues anglaises et françaises.

Testez l'analyseur français avec la même phrase traduite en français.

Testez ensuite l'analyseur phonétique. À quoi cela peut-il servir ?