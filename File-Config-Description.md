* deux propriétés principales: references et entities
* ':' pour designer les type de fichier de configuration
* les objets peuvent avoir des paramètres
* '=' permet d'évaluer des expressions
* '=>' 
* '@' permet de faire l'héritage avec une profondeur limité par la stack!
* '_name' nom d'une entité
* '*if _then _else' condition
* '*for i in [1, 2]' itération
* 'property1 *for i in [1, 2]: i', '*for' devant une propriété retourne une tableau
* '*import [references.*] http://file.xal' pour tous importer
* '*import [references.entite1] http://file.xal' pour importer entite1
* '*import [references.entite1 -> entite4] http://file.xal' pour importer entite1 avec pour aléas entite4