# Quelle différence et quelle complémentarité entre la fouille de textes et la recherche de motifs ?

<img width="961" alt="Capture d’écran 2022-12-01 à 10 30 30" src="https://user-images.githubusercontent.com/597307/205017084-8ccb8ab7-c72b-4212-a42b-7387694ed3ea.png">

# Pré-requis

- Le logiciel [Orange](https://orange.biolab.si/download/) de l'Université de Ljubljana doit être installé.
- L'add-on `text` doit être activé.

# Premiers pas

1. Dans l'accordéon à gauche, affichez les actions de fouille de textes. Faites glisser un corpus et un nuage de mots sur la feuille de travail. Modifiez les paramètres du corpus pour choisir les contes de Grimm. Reliez les deux traitements et observez le résultat.
2. Améliorez le résultat avec un traitement intermédiaire (*preprocessing*) filtrant les pronoms, les déterminants, les auxiliaires, etc. : testez d'abord avec une liste de "mots vides" (*stopwords*), puis en ne gardant que les mots spécifiques à un document (*document frequency* ≤ 70%).
3. Chaînez le nuage de mots avec un autre nuage de mots ou avec une concordance. Quel est l'effet du premier sur les seconds ?

# À vous de jouer !

Explorez librement l'application d'autres traitements sur ce corpus (ou sur un autre de votre choix). 

À chaque fois que le flux obtenu vous semble intéressant (d'un point de vue pédagogique ou simplement de son usage), 
décrivez le de manière reproductible dans un nouveau fil de [notre salon RocketChat](https://rocketchat.utt.fr/group/a21_if09_61919). N'oubliez pas :

- de mettre une copie d'écran du diagramme de flux, 
- de préciser les paramètres importants de chaque traitement,
- d'indiquer en quoi les résultats obtenus vous semblent intéressants.
