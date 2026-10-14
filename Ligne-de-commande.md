# Ligne de commande

> 🇬🇧 [[Command Line]]

La version Python s'utilise aussi sans interface graphique. Lancez les commandes depuis le dossier du logiciel.

| Commande | Effet |
| --- | --- |
| `python tjc_tft_tool.py extract <origine.tft> <dossier>` | Extrait toutes les images en PNG dans `<dossier>` |
| `python tjc_tft_tool.py pack <origine.tft> <dossier> <sortie.tft>` | Reconstruit `<sortie.tft>` avec les PNG trouvés dans `<dossier>` |
| `python tjc_tft_tool.py check <fichier.tft>` | Vérifie les quatre sommes de contrôle et la taille du fichier |
| `python tjc_tft_tool.py version` | Affiche la version, le copyright et les crédits |

Ajoutez `--lang fr` ou `--lang en`, n'importe où dans la commande, pour choisir la langue des messages. Par défaut, la langue du système est utilisée.

## Exemples

```
python tjc_tft_tool.py extract tjc_origine.tft images
python tjc_tft_tool.py pack tjc_origine.tft modifs sortie\tjc.tft
python tjc_tft_tool.py check sortie\tjc.tft --lang fr
```

Mettez entre guillemets les chemins qui contiennent des espaces : `"C:\Mes fichiers\tjc_origine.tft"`.

## Exemple de sortie de `pack`

```
Bilan des 1 image(s) modifiée(s) (variation de taille, + = plus lourde) :
  image    0 (240x320) :   92409 ->   81930 octets  (-10479)
  Total : -10479 octets
1 image(s) remplacée(s) : [0]
Marge restante dans la zone ressources : 24847 octets
Fichier écrit : sortie\tjc.tft
  CRC en-tête 1   : OK (lu 0x814491ce, calculé 0x814491ce)
  CRC en-tête 2   : OK (lu 0x69d3abe1, calculé 0x69d3abe1)
  CRC ressources  : OK (lu 0x8b4e6e7a, calculé 0x8b4e6e7a)
  CRC fichier     : OK (lu 0xd8155da0, calculé 0xd8155da0)
  Taille fichier  : OK (lu 0x00722e7c, calculé 0x00722e7c)
```

## Utilisation comme module Python

```python
import tjc_tft_tool as t
t.set_lang("fr")
t.cmd_extract("tjc_origine.tft", "images")
t.cmd_pack("tjc_origine.tft", "modifs", "tjc.tft")
t.cmd_check("tjc.tft")
```

En cas d'erreur (dimensions incorrectes, place insuffisante, fichier non pris en charge), les fonctions lèvent `SystemExit` avec un message explicatif et n'écrivent rien.
