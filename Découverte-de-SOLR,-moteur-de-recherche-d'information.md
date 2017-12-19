Dans ce TP, nous allons utiliser Solr (un moteur de recherche utilisé dans les intranets des plus grandes entreprises) afin d'explorer le contenu des articles d'un colloque en 2009 et en 2017.

- Téléchargez [Solr](http://lucene.apache.org/solr/).
- À partir du dossier de Solr, lancez son service en ligne de commande : 
```shell
bin/solr start
```
- Ouvrez dans un navigateur le service : http://localhost:8983/
- En ligne de commande, créez deux index, un pour 2009 l'autre pour 2017 : 
```shell
bin/solr create -c cnt2009
bin/solr create -c cnt2017
``` 
- Téléchargez sur votre bureau [les articles à indexer](https://filesender.renater.fr/?s=download&token=c17aaa64-6da7-1143-51d4-42baff8a4ff8). Puis faites les indexer par le moteur de recherche : 
```shell
bin/post -c cnt2009 ~/Desktop/CnT/2009
bin/post -c cnt2017 ~/Desktop/CnT/2017
``` 
- Dans l'application Web d'administration, sélectionnez chacun de vos index l'un après l'autre et : 
  - vérifiez que la plupart de vos documents sont indexés,
  - ouvrez l'outil pour tester les requêtes (`query`), en survolant les champs leur signification apparaît, 
  - comme chaîne à rechercher indiquez par exemple `participation`, ne gardez comme champs dans les résultats que l'identifiant, l'auteur, le titre. Ajoutez de la même manière le rang (`score`), Que pensez-vous de la qualité moyenne des métadonnées enregistrées dans les documents par leurs auteurs ?
- Dans l'explorateur de schéma : 
  - chargez les termes les plus fréquents du texte (`_text_`). Que vous rappelle la forme de l'histogramme ? 
  - Chargez quelques milliers de terme ? Comment interprétez-vous l'omniprésence de certains termes sans rapport avec le corpus ? La différence entre les termes représentatifs du corpus de 2009 et de celui de 2017 pourrait-elle intéresser  la communauté scientifique qui les a produit ?
- Il y aurait moyen de nettoyer l'index en changeant la configuration de l'index. Jetez un coup d'oeil au dossier `server/solr/cnt2017/conf`. Quels fichiers seraient à modifier et dans quelle direction ?
- Retournez dans l'explorateur de schéma et repérez le type qui a été associé à `_text_`. Déployez la liste des traitements appliqués à ce type lors de l'indexation et de la requête. Quels traitements ont été vus en cours ? Quels sont ceux que vous découvrez.
  - Testez l'analyseur correspondant (en cliquant sur l'un des points d'interrogation) sur la chaîne `You'll be an O.A.S.I.S. member soon.`.
  - Comparez ce traitement avec tous ceux prévus pour la langue anglaise (`text_en*`) puis celui de la langue française.
  - Testez l'analyseur français avec la même phrase traduite en français.
  - Testez ensuite l'analyseur phonétique. À quoi cela peut-il servir ? Testez votre hypothèse en remplissant l'autre champ de manière adéquate. Est-ce que cela fonctionne aussi bien en français qu'en anglais ?