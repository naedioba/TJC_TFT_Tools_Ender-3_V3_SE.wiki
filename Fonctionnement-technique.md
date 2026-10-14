# Fonctionnement technique

> 🇬🇧 [[How It Works]]

Cette page décrit le format `tjc.tft` tel qu'observé sur le firmware de l'écran de l'Ender-3 V3 SE (TJC, série T1) et tel qu'implémenté dans `tjc_tft_tool.py`. Toutes les valeurs sont en petit-boutiste (little-endian). Les champs non décrits ici sont recopiés sans modification.

## Organisation du fichier

| Plage | Contenu |
| --- | --- |
| `0x00`–`0xC7` | En-tête 1 (en clair) |
| `0xC8`–`0x18F` | En-tête 2 (49 mots chiffrés + CRC en clair) |
| … | Chargeur et autres données (inchangés) |
| `0x10000` → `0x10000 + taille des ressources` | Zone de ressources : table des sections, autres ressources, **images**, **polices**, remplissage à zéro |
| après la zone de ressources | Code utilisateur (inchangé) |
| 4 derniers octets | CRC du fichier entier |

## En-tête 1

| Position | Signification |
| --- | --- |
| `0x15` | Série du modèle : `100` = T1. Les autres valeurs sont refusées. |
| `0x34` | Adresse de la zone de ressources (`0x10000`) |
| `0x38` | Nombre de sections dans la table des sections |
| `0x3C` | Taille totale du fichier |
| `0x40` | Taille de la zone de ressources (`0x700000`, fixe) |
| `0x44` | **CRC des ressources** |
| `0xC4` | **CRC de l'en-tête 1** (sur `0x00`–`0xC3`) |

## En-tête 2

Les 49 mots de `0xC8`–`0x18B` sont chiffrés avec un flux de clé dérivé d'un nonce et d'une clé fixes ; la transformation de chaque mot ne dépend pas des données, si bien que le chiffrement est l'inverse exact du déchiffrement. L'algorithme provient du travail de Clark Scheff. Le CRC en `0x18C` est stocké en clair et calculé sur les octets **chiffrés**.

Mots déchiffrés utilisés par l'outil :

| Mot (position) | Signification |
| --- | --- |
| 8 (`0xE8`) | Adresse absolue du bloc d'images |
| 12 (`0xF8`) | Adresse absolue du bloc de polices |
| 15 (`0x104`) | Nombre d'images (2 628) |

## Table des sections

En `0x10000`, une entrée de 12 octets par section : position relative à `0x10000`, taille, et un troisième mot conservé tel quel. L'outil repère les sections des images et des polices en comparant leur position avec l'en-tête 2.

## Bloc d'images

Une table d'entrées de 24 octets, une par image, suivie des données des images :

| Octets | Champ |
| --- | --- |
| 0–3 | Indicateurs (conservés tels quels) |
| 4–7 | Numéro de l'image |
| 8–11 | Position des données, relative au début du bloc d'images |
| 12–13 | Largeur |
| 14–15 | Hauteur |
| 16–19 | Taille des données |
| 20–23 | Réservé |

Chaque image commence par un en-tête de 20 octets. Si l'octet 0 vaut `0`, les pixels RGB565 bruts suivent. S'il vaut `4`, les données sont compressées en RLE et le mot en position 4 indique la fin des données RLE.

### Format RLE

- L'image est encodée par **bandes de 4 lignes** ; une série ne déborde jamais d'une bande.
- Les données forment une suite de **groupes de 20 octets** : un mot de 32 bits contenant huit compteurs de 4 bits, puis huit couleurs RGB565.
- Si le premier compteur vaut `0xF`, le groupe contient **8 pixels bruts** (l'encodeur écrit le mot `0x1111111F`).
- Sinon, chaque compteur répète sa couleur ; le premier compteur vaut au plus 14, les autres au plus 15. Les emplacements inutilisés gardent les couleurs du groupe précédent.
- Après les données RLE, un **index des bandes** donne, pour chaque bande, la position de son premier groupe et celle d'une liste d'octets indiquant le nombre de pixels produits par chaque groupe.
- Une image n'est compressée que si le résultat est plus petit que les données brutes.

L'encodeur reproduit la sortie du compilateur TJC : réencoder les 1 994 images compressées du fichier d'origine donne des octets identiques, sauf pour deux images dont les octets de remplissage inutilisés contenaient de la mémoire non initialisée.

## Sommes de contrôle

Les quatre utilisent le même CRC : **CRC-32, polynôme `0x04C11DB7`, valeur initiale `0xFFFFFFFF`, non réfléchi, sans XOR final, où chaque octet est traité comme un mot de 32 bits gros-boutiste `00 00 00 b`.** C'est l'algorithme documenté par le projet UNUF (Max Zuidberg).

| CRC | Stocké en | Porte sur |
| --- | --- | --- |
| En-tête 1 | `0xC4` | `0x00`–`0xC3` |
| En-tête 2 | `0x18C` | octets chiffrés `0xC8`–`0x18B` |
| Ressources | `0x44` | toute la zone de ressources, remplissage compris |
| Fichier | 4 derniers octets | tout sauf les 4 derniers octets, puis XOR avec `fichier[0x03] ^ fichier[0x2E] ^ fichier[0x3C]` |

L'implémentation utilise `zlib.crc32` de la bibliothèque standard de Python, avec inversion de l'ordre des bits en entrée et en sortie : aucune bibliothèque supplémentaire n'est nécessaire.

## Étapes de la reconstruction

1. Conserver les données d'origine des images inchangées ; réencoder les images modifiées.
2. Reconstruire le bloc d'images (table + données) et placer le bloc de polices juste après.
3. Vérifier que l'ensemble tient dans la zone de ressources ; remplir le reste de zéros.
4. Mettre à jour la table des sections et l'adresse des polices dans l'en-tête 2, puis rechiffrer l'en-tête 2.
5. Recalculer les CRC dans l'ordre : en-tête 2, ressources, en-tête 1, fichier entier.

La taille du fichier ne change jamais.
