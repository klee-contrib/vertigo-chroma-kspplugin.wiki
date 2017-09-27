## Procédure

  * Vérifier les [prérequis](./Prérequis)
  * Récupérer l'archive `KspPluginSite` de [la dernière release](https://github.com/sebez/vertigo-chroma-kspplugin/releases).
  * Décompresser l'archive dans un dossier temporaire.
  * Dans Eclipse : 
    * `Menu Help > Install New Software`
    * `Add > Local` : mettre le dossier du module (contenant le fichier `site.xml`)
    * Laisser le champ nom vide
    * Décocher `Group items by category`
    * Décocher `Contact all update sites during install to find required software`
    * Cocher le `KspPluginFeature`.
    * Suivant.
    * Accepter d'installer un plugin non signé
    * Un redémarrage d'Eclipse est demandé

Si le plugin est correctement installé, un menu `Vertigo` est présent dans le menu principal.


