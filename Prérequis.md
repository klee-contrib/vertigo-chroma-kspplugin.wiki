## Version de Vertigo/Kasper

Le plugin a été développé avec pour cible principale Vertigo (toute version).

Il supporte également toutes les version de Kasper de 2 à 6 (partiellement).

La version de Kasper d'un projet est automatiquement détectée par le plugin.

## Version d'Eclipse

Le plugin fonctionne (a minima) sur les versions suivantes d'Eclipse : 
  * Oxygen
  * Neon
  * Mars
  * Luna

## Version de Java

**Eclipse doit utiliser une JRE en Java 8** pour pouvoir faire fonctionner le plugin KSP.

Avec une JRE antérieure, le plugin KSP s'installera mais ne sera pas exécuté par Eclipse.

Pour voir quelle JRE utilise Eclipse :
  * `Menu Help > About Eclipse` 
  * `Installation Details`, onglet `Configuration`
  * Variable `java.home`

Pour forcer Eclipse à utiliser une JRE précise, voir ce tuto : 
https://wiki.eclipse.org/Eclipse.ini#Specifying_the_JVM 

**Remarque** : la JRE utilisée par Eclipse pour s'exécuter est **indépendante** de la JRE utilisée dans les projets Java dans Eclipse.
