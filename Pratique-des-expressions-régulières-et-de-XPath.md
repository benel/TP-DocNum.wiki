## Exemple "jouet"

Vous êtes chargé de configurer un « moteur sémantique » pour un hôpital psychiatrique.

- En médecine, il est courant que les noms de maladie ou de remèdes suivent des « motifs ». Repérez dans la liste des troubles mentaux qui suit les éléments de structure qui se répètent. Proposez une expression rationnelle permettant de retrouver dans des textes ces troubles ainsi que ceux qui sont composés de la même manière : `agoraphobie`, `claustrophobie`, `exhibitionnisme`, `kleptomanie`, `manie`, `névrose`, `phobie`, `psychose`, `pyromanie`, `somnambulisme`.
- Proposez une autre expression rationnelle permettant de trouver les maladies de ce type : `syndrome de Peter Pan`, `syndrome de Münchausen`, `syndrome d’Angelman`.
- Dans le "dashboard" de votre Mac, lancez le "Regex Widget" (s'il n'y est pas, installez le ; vous le trouverez dans la catégorie `développeur`). Copiez l'intitulé de l'exercice dans la zone de saisie de texte. Activez le mode de recherche `global`. Saisissez les réponses – l'une après l'autre – aux questions précédentes (entre `/`) dans le champ de saisie des expressions rationnelles.
- Corrigez vos expressions jusqu'à ce qu'elle fonctionne. Fusionnez ensuite les deux pour n'en faire qu'une.

## Cas réel

- Récupérez les fichiers nécessaires au TP (avec `git clone`). Prenez connaissance de la structure des fichiers `xml/bch9?.xml`.
- Quel type de motifs peut-on utiliser pour extraire les titres des sections de niveau 1 ? Testez le avec l'utilitaire disponible dans la ligne de commande. Modifiez le motif pour les niveaux 2, puis 3, etc. Apparemment, à quoi correspond chaque niveau de la hiérarchie des titres dans ce fichier ? À quoi correspondent les deux fichiers ?
- En vous appuyant sur les réponses de la question précédente, déterminez ce que l'on dit du **site** de Trypitos en **1995** et **1996** ?
- En archéologie (le domaine de ces documents), `MR` est une abréviation pour l'époque du Minoen récent. Quel type de motifs peut-on utiliser pour trouver les passages qui concernent cette époque ? Testez le avec l'utilitaire disponible dans la ligne de commande. 
- Observez les résultats. Qu'en déduisez-vous sur la nomenclature des datations dans ce champ de l'archéologie ? Proposez un motif permettant d'extraire la datation complète.
- À quel niveau de la hiérarchie des titres, pouvait-on trouver les "Travaux" des écoles étrangères ? Écrivez un motif permettant de retrouver ces titres (utilisez la commande `starts-with(_,_)` de XPath). 
- Modifiez le pour extraire les sections correspondant à ces titres.
- Trouvez les noms des sites qui les accueillent.
- Cherchez dans les fichiers des références à des figures. 
- Trouvez dans les fichiers des références à des figures. Quel type de motifs peut-on utiliser pour les extraire ?
- Proposez une procédure (sans forcément la tester, car l'échappement des caractères est un peu laborieuse) permettant de remplacer automatiquement ces références textuelles par des éléments `figure` avec un attribut `href`. Quelle nouvelle primitive des expressions régulières pourrait-on utiliser ?
- Faites de même avec les références à des numéros précédents du `BCH` (avec par exemple des attributs `année` et `page`).