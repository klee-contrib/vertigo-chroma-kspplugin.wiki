# Fonctionnalités du plugin

Cette page décrit toutes les fonctionnalités que le plugin fournit pour un projet sous Vertigo.

Les fonctionnalités sont également implémentées, pour **toutes les versions antérieures de Kasper (2 à 6)**.

## Editeur KSP

### Coloration syntaxique

  * Grammaire KSP
    * Mots-clés de la grammaire KSP
    * Commentaires
  * SQL pour les Tasks
    * Mots-clés SQL
    * Commentaires SQL
    * Paramètres de la requête
    * Tags Java

[[https://github.com/sebez/vertigo-chroma-kspplugin/blob/master/vertigo-chroma-demo/ColorationSyntaxiqueKsp.gif]]

### Outline
  * Outline navigable et triable

[[https://github.com/sebez/vertigo-chroma-kspplugin/blob/master/vertigo-chroma-demo/Outline.gif]]

### Navigation

La navigation se fait en faisant un `Ctrl + Click` sur un mot du document dans l'éditeur.

  * Vers l'implémentation Java pour les domaines (`DO_DT_OBJET_METIER_DTO`, `DO_DT_OBJET_METIER_DTC`)
  * Vers la définition KSP pour tous les domaines, contraintes, formatter, ...
  * Vers l'implémentation Java pour une Task
  * Vers l'implémentation Java pour un nom de table SQL dans une requête SQL
  * Vers une classe Java pour un nom complet entre guillemets doubles

[[https://github.com/sebez/vertigo-chroma-kspplugin/blob/master/vertigo-chroma-demo/NavigationKsp.gif]]

### Autocomplétion

L'autocomplétion se déclenche avec `Ctrl + Space`. S'il y a une seule proposition, elle est automatiquement sélectionnée.

  * Domaine d'un paramètre de Task SQL
  * Paramètre d'une Task SQL

[[https://github.com/sebez/vertigo-chroma-kspplugin/blob/master/vertigo-chroma-demo/AutocompletionKsp.gif]]

### Tooltip

  * Affichage de la structure d'une table au survol d'un nom de table dans une Task SQL

[[https://github.com/sebez/vertigo-chroma-kspplugin/blob/master/vertigo-chroma-demo/TooltipKsp.gif]]

## Editeur KPR

  * Navigation (`Ctrl + Click`) vers les fichiers KPR et KSP

[[https://github.com/sebez/vertigo-chroma-kspplugin/blob/master/vertigo-chroma-demo/NavigationKpr.gif]]

## Editeur Java

  * Navigation (`Ctrl + Click`) vers la définition KSP à partir d'un nom Java (DTO, Task)

**Remarque** : le plugin se base uniquement sur le **mot Java**, indépendamment de son **sens** (méthode d'une certaine classe...).
Ainsi, si on respecte la même convention de nommage pour la méthode de DAO/PAO, la méthode de service, et la méthode de webservice, on peut naviguer vers la Task KSP directement depuis chacune de ces méthodes.

[[https://github.com/sebez/vertigo-chroma-kspplugin/blob/master/vertigo-chroma-demo/NavigationJava.gif]]

## Recherches globales

Dans le menu principal, le menu `Vertigo` propose :
  * Recherche d'une déclaration KSP par son nom Java (`Ctrl + Shift + D`)
  * Recherche d'une route de webservice (`Ctrl + Alt + Shift + R`)
  * Recherche d'une méthode d'implémentation de service (`Ctrl + Alt + Shift + S`)
  * Recherche d'un DTO (`Ctrl + Alt + Shift + D`)

## Support multi-projets

Si plusieurs projets sont ouverts dans le workspace : 
  * les recherches globales se font dans **tout le workspace**
  * la navigation (`Ctrl + Click`) se fait dans **le projet courant**

## Thème de couleur

Pour les développeurs utilisant le thème `Dark` d'Eclipse (fond noir), la coloration syntaxique de l'éditeur KSP s'adapte automatiquement (les couleurs complémentaires sont utilisées).

[[https://github.com/sebez/vertigo-chroma-kspplugin/blob/master/vertigo-chroma-demo/DarkTheme.gif]]

## Détection de version

Le plugin détecte automatiquement la version de Vertigo/Kasper et adapte les fonctionnalités en fonction.
