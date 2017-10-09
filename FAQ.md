Foire aux questions

### J'ai installé le plugin mais le menu Vertigo n'apparaît pas

Cela se produit si Eclipse n'est pas exécuté avec Java 8. Voir les [prérequis](./Prérequis).

___
### Pourquoi le plugin n'apporte pas d'auto-complétion du SQL dans les fichiers KSP ?

Réponse *Expliquez nous de quoi vous avez besoin, on vous expliquera comment vous en passer* :

Les développeurs ont l'habitude de mettre au point les requêtes SQL dans un client SQL en dehors d'Eclipse. Il est donc vain d'essayer de réimplémenter un environnement de client SQL dans Eclipse.

Réponse détaillée : 

Ce serait assez compliqué :
  * Il est inabordable de réimplémenter un client SQL entièrement
  * On pourrait parser le SQL avec une librairie externe (comme [JSqlParser](https://github.com/JSQLParser/JSqlParser))
  * Les requêtes sont dynamiques (tags Java `<%  %>`)

___

### Pourquoi les raccourcis clavier sont aussi compliqués ?

La stratégie était de choisir des raccourcis non utilisés par Eclipse et les plugins utilisés à Klee.

Chacun est libre de changer les raccourcis sur son Eclipse : `Menu Windows > Preferences > General > Keys`

### Pourquoi chroma ?

Chroma = couleur = coloration syntaxique.

### Quelle est la version installée du Plugin ?

Menu `Vertigo > About KSP Plugin`