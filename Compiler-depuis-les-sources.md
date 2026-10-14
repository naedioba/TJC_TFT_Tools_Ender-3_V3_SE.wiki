# Compiler depuis les sources

> 🇬🇧 [[Building from Source]]

## Prérequis

- Python 3.10 ou ultérieur
- `pip install pillow numpy`
- Pour construire l'exécutable Windows : `pip install pyinstaller`, sous Windows

## Fichiers du projet

| Fichier | Rôle |
| --- | --- |
| `tjc_tft_tool.py` | Moteur : format, codec RLE, CRC, chiffrement, ligne de commande, messages (`MSG`), crédits (`CREDITS_LIST`) |
| `tjc_tft_gui.pyw` | Interface Tkinter, textes de l'interface (`UI`), bouton d'aide |
| `aide/manuel_fr.html`, `aide/manual_en.html` | Manuel intégré |
| `tjc_tft_tool.ico` | Icône |
| `version_info.txt` | Informations de version du .exe |

## Construire le .exe Windows

Depuis le dossier des sources, sous Windows :

```
pyinstaller --noconfirm --clean --onefile --windowed ^
  --name "TJC TFT Tool" ^
  --icon tjc_tft_tool.ico ^
  --version-file version_info.txt ^
  --add-data "aide;aide" ^
  --add-data "tjc_tft_tool.ico;." ^
  tjc_tft_gui.pyw
```

L'exécutable est créé dans `dist\`. Au lancement, le programme cherche le manuel et l'icône dans l'exécutable (`sys._MEIPASS`), à côté du script, puis à côté de l'exécutable.

## Liste de contrôle d'une version

1. Mettez à jour `__version__` dans `tjc_tft_tool.py`.
2. Mettez à jour `filevers`, `prodvers`, `FileVersion` et `ProductVersion` dans `version_info.txt`.
3. Testez : une reconstruction avec un dossier `modifs` vide doit redonner un fichier identique à l'original (`fc /b` sous Windows, `cmp` sous Linux).
4. Construisez le .exe, puis compressez-le avec `COPYING`, `LISEZMOI - README.txt` et le dossier `source/` (exigé par la GPL).
5. Créez le tag `vX.Y.Z` et la release, et mettez à jour l'[[historique des versions|Historique-des-versions]].

## Ajouter une langue

1. Ajoutez un bloc à `MSG` dans `tjc_tft_tool.py` (messages du moteur) et à `UI` dans `tjc_tft_gui.pyw` (textes de l'interface), avec les mêmes clés que `"fr"`.
2. Ajoutez les textes de contribution dans cette langue dans `CREDITS_LIST`.
3. Ajoutez un bouton pour la langue à côté de **FR | EN**, et un fichier de manuel dans `HELP_FILES` et le dossier `aide/`.

## Contribuer

Les signalements de bogues et les pull requests sont les bienvenus dans les [Issues](../issues). Joignez le journal de l'outil et, pour les problèmes liés au format, la version du firmware de votre écran. Les contributions sont acceptées sous licence GNU GPL v3 ou ultérieure.
