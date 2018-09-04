MyGamify est une platforme d'analyse statistiques dédié à la gamification de diveres platform/média.
Cette platforme doi donc calculé divers représentation graphique et textuelle en temps réele sure des tres gros volumes de donnés.
MyGamify propose de nombreux module et service permetant d'administré l'intégralité d'une opération de gamification (de la gestions statistique, à la gestions des réclamation en pasent par l'expédition des lots des gagnants).

## Pré projet
Au vue de la dansité des fonctionalité et de la volumétrie des utilisateurs il était capitale de choisire les bons outils et surtout la bonne architécture pour le projets.
Cette phase de pré projet durera environs deux semaine durent la quelle nous avont listé les fonctionalité atendue.
Puis il nous à etait demandé de peuser chaque choix technique possible en fonctions de ca scalabilité et du coups de dévelopement suplémentaire éventuellement causé par ses choix.
La facilité de recrutement de dévelopeur compétant sur l'outil à également peusé dans la balance.

## Réfléctions sur l'architecture.

Dans le bute de trouvé la meyeur solution de structure de donné nous avons choisie d'utilisé l'UML affin de pouvoire pencé les fondation du projet en ammont avant la phase de conception.
L'ors de ce travaille nous avons cherché à trouvé les meyeur compromis entres la répartiton de la charge et l'évolutivité.
Nous avons également entisipé divers zone tampon qui servent à précalculé divers valeur (régulierement solicité sur la platforme).

## Bref Résumé des choix technique.

Plateforme développée avec PhP 7.1 sous le frameworck Laravel 5.6. Les donnés sont principalement stocké dans une base de données MariaDB 10.2. Hébergé sur un environement Apache 2.4 / Ubuntu la platforme est déployer via un webhook GitHub. La plus par des assets sont hébergé sur les CDN de cloudflare ou d'autre CDN propriétaire.

Disposant d'une API permettant de gérer l'intégralité des donnés des opérations en POST & PUT (donnés en GET development). Cette API est accessible via un token documenté sur GitHub.

## Liste des autres technologie tiers utiliser (non exaustifs):
Copiller:

WebPack.
CSS:

Sass (scss), Bootstrap.
Java script:

JQuery, React, Datatables, Moment js, Chart js, D3 js.
Autres:

Lonicons, Font Awesome, Google Font, Gravatar.

## Principeaux probleme rencontré et solutions.

### Mise en place d'une structure dynamiques
Nous avions prévue lors de nos divers réléction UML de metre en place une structure dinamique de base de donnés. 
C'est à dire que le basse de donné puisent changé de structure constament en fonctions du nombre de projet actifs sur plateforme affin de mieux répartire la charge serveurs.

Cette solutions nous à certes permis de gagner énormément en performence de calculs mais Laravel (comme tout les framework PHP éxistant alors) n'était pas dutout prévue pour géré ce type de structure.
Il nous falus donc sur écrire tout une partie de Laravel afin de rendre cela possible.

### Monté en charge
En developement web nous somme souvent amener à résoudre des probleme de monté en charge due à un tros gros nombre d'utilisateurs sur la platforme.
En revanche myGamify n'à que tres peux d'utilisateurs (jamais plus d'une 50 aine) néanmoins la plateforme dois géré des calculs complexe sur des volumétrie tres importante.
Ce type de problématiques est extrement spécifiques donc c'est la premiere foi que nous y étont conftonté.

Pour palié à cette spécificité nous avons mis en place divers table tempon qui précalcule constament divers résultat intermédiare.
Nous avons choisie dutilise DataTable server side pour les affichage de donnés brute et D3Js pour les affichage grafique. C'est deux librairie sont consue spécialement pour géré ce type de données.

