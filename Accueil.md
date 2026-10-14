# TJC TFT Tool

> 🇬🇧 **English version: [[Home]]**

**TJC TFT Tool** permet de personnaliser les images de l'écran de la Creality **Ender-3 V3 SE** : écran de démarrage, icônes, fonds et libellés.

Il extrait en PNG les 2 628 images contenues dans le fichier de l'écran `tjc.tft`, puis reconstruit un nouveau `tjc.tft` que l'écran accepte, avec toutes ses sommes de contrôle recalculées. Les images inchangées sont recopiées octet pour octet ; les images modifiées sont réencodées exactement comme le fait le compilateur TJC.

## En bref

| | |
| --- | --- |
| Écran pris en charge | Écran d'origine de l'Ender-3 V3 SE (TJC, série T1), fichier `tjc.tft` |
| Systèmes | Windows (.exe, sans installation) · tout système avec Python 3 |
| Interface | Graphique, bilingue français / anglais · ligne de commande |
| Manuel | Intégré (bouton `? Aide` ou F1), consultable hors ligne |
| Licence | GNU GPL v3 ou ultérieure |

## Principe

1. **Extraire** les images du `tjc.tft` d'origine.
2. **Modifier** les images voulues, en gardant leurs dimensions exactes.
3. **Reconstruire** un nouveau `tjc.tft`.
4. **Vérifier** le fichier, puis l'installer sur l'imprimante.

Commencez par **[[Installer]]**, puis suivez le **[[Démarrage rapide|Demarrage-rapide]]**.

## Pages

- [[Installer]]
- [[Démarrage rapide|Demarrage-rapide]]
- [[Modifier les images|Modifier-les-images]]
- [[Ligne de commande|Ligne-de-commande]]
- [[Dépannage|Depannage]]
- [[Questions fréquentes|Questions-frequentes]]
- [[Fonctionnement technique|Fonctionnement-technique]] : description technique du format `tjc.tft`
- [[Compiler depuis les sources|Compiler-depuis-les-sources]]
- [[Crédits et licence|Credits-et-licence]]
- [[Historique des versions|Historique-des-versions]]

## Important

- **Conservez toujours une copie du `tjc.tft` d'origine.** Le reflasher rétablit l'écran Creality.
- Ce logiciel n'est affilié ni à Creality, ni à TJC, ni à Nextion, et il est fourni sans aucune garantie.

## Crédits

Cet outil repose sur le travail de rétro-ingénierie de **Clark Scheff (0xD34D)** et **Max Zuidberg (projet UNUF)**. Voir [[Crédits et licence|Credits-et-licence]].
