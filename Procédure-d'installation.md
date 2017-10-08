## Installation automatique

L'installation automatique passe par un update site Eclipse publié sur le web.

  * Vérifier les [prérequis](./Prérequis)
  * Dans Eclipse : 
    * `Menu Help > Install New Software`
    * `Add`
      * `Name` : laisser vide
      * `Location` : https://sebez.github.io/release/vertigo-chroma-kspplugin
    * Décocher `Group items by category`
    * Décocher `Contact all update sites during install to find required software`
    * Cocher le `KspPluginFeature`.
    * Suivant.
    * Accepter d'installer un plugin non signé
    * Un redémarrage d'Eclipse est demandé

Si le plugin est correctement installé, un menu `Vertigo` est présent dans le menu principal.

![Installation](https://github.com/sebez/vertigo-chroma-kspplugin/blob/master/vertigo-chroma-demo/InstallationAuto.gif)

## Installation manuelle

L'installation manuelle passe par le téléchargement d'une archive.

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

## Mise à jour

Si on passe par l'installation automatique, la mise à jour du plugin peut se faire de manière standard.

  * `Menu Help > Check for updates`

Si la nouvelle version du plugin n'est pas présente, redémarrer Eclipse pour flusher le cache des updates et recommencer.
