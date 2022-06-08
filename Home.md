L’arbitrage est défini comme l’achat et la vente quasi simultanés de titres ou de devises sur différents marchés afin de tirer parti des écarts de prix.
# Comment pouvons-nous résoudre ce problème?

## Structure des données graphiques
Les graphiques dirigés pondérés peuvent être représentés sous la forme d’une matrice d’adjacence. Pour un graphique avec | V| X | V| sommets, une matrice d’adjacence est une | V| temps | V| matrice de valeurs, où l’entrée de la ligne i et de la colonne j est un entier non nul si et seulement si l’arête  (i, j) est dans le graphique. Si vous souhaitez indiquer un poids d’arête, placez-le dans la ligne i, entrée de la colonne j, et réservez une valeur spéciale (peut-être) pour indiquer une arête absente.

## Trouver l’arbitrage
Les opportunités d’arbitrage se présentent lorsqu’un cycle est déterminé de telle sorte que les pondérations d’arête satisfassent à l’expression suivante
w1 * w2 * w3 * ... * wn > 1

La contrainte ci-dessus de trouver les cycles est plus difficile dans les graphiques. Au lieu de cela, nous devons transformer les poids d’arête du graphique de manière à ce que les algorithmes de graphe standard puissent être appliqués.
Prenons le logarithme des deux côtés, tel que

log(w1) + log(w2) + log(w3) + ... + log(wn) > 0

En prenant le journal négatif, cela devient

(-log(w1)) + (-log(w2)) + (-log(w3)) + ... + (-log(wn)) < 0

## Algorithme de Bellman Ford

Soit G(V, E) un graphe avec des sommets, V, et des arêtes, E.
Soit w(x) le poids du sommet x.
Soit w(i, j) le poids de l’arête du sommet source i au sommet de destination j.
Soit p(j) le prédécesseur du sommet j.

L’algorithme de Bellman-Ford cherche à résoudre le problème du chemin le plus court à source unique. Il est utilisé dans les situations où un sommet source est sélectionné et où les chemins les plus courts vers tous les autres sommets du graphique doivent être déterminés. Après avoir appliqué l’algorithme de Bellman-Ford sur un graphe, chaque sommet maintient le poids du chemin le plus court du sommet source à lui-même et le sommet qui le précède dans le chemin le plus court. Dans chaque itération, toutes les arêtes sont relâchées si [w(i) + w(i, j) < w(j)] et le poids de chaque sommet est mis à jour en conséquence. Après la i-ième itération, l’algorithme trouve tous les chemins les plus courts constitués d’au plus i arêtes.
Une fois que tous les chemins les plus courts ont été identifiés, l’algorithme parcourt en boucle toutes les arêtes et recherche des arêtes qui peuvent encore diminuer la valeur du chemin le plus court. Si nous pouvons encore détendre les bords, alors un cycle de poids négatif a été trouvé puisqu’un chemin peut avoir au plus | V-1 | Bords.

## Conclusion
L’algorithme de Bellman Ford peut être utilisé pour trouver des opportunités d’arbitrage parmi un groupe donné de devises représentées sous forme de graphique. Normalement, ces opportunités existent pour une très courte période de temps, de sorte qu’une personne intéressée à tirer profit d’une telle transaction sans risque doit agir rapidement.