# Dépannage

> 🇬🇧 [[Troubleshooting]]

## Installation et lancement

| Message ou symptôme | Cause | Solution |
| --- | --- | --- |
| *Windows a protégé votre ordinateur* | Le .exe n'est pas signé numériquement | **Informations complémentaires → Exécuter quand même** |
| L'antivirus bloque ou supprime le .exe | Faux positif courant pour les programmes empaquetés avec PyInstaller | Autorisez le fichier, ou utilisez la version Python |
| Le .exe met quelques secondes à s'ouvrir | Il se décompresse en mémoire au démarrage | Normal |
| *Python est introuvable… Microsoft Store* | Sous Windows, `python3` renvoie vers le Store | Tapez `python` |
| *Impossible de charger tjc_tft_tool.py* | Fichier absent à côté de l'interface, ou bibliothèques non installées | Gardez les deux fichiers ensemble ; lancez `python -m pip install pillow numpy` |
| Double-clic sur le .pyw sans effet | Python non associé aux fichiers .pyw | Réinstallez Python avec l'option PATH, ou lancez `python tjc_tft_gui.pyw` |
| `No module named tkinter` (Linux) | Tkinter non installé | `sudo apt install python3-tk` (ou l'équivalent de votre distribution) |
| *Manuel introuvable* | Version Python : dossier `aide` absent ou déplacé | Replacez `aide/` à côté de `tjc_tft_gui.pyw` |

## Extraction et reconstruction

| Message ou symptôme | Cause | Solution |
| --- | --- | --- |
| `FileNotFoundError` | Mauvais chemin ou mauvais dossier courant | Utilisez **Parcourir…**, ou donnez le chemin complet entre guillemets |
| *Ce fichier n'est pas un .tft TJC de série T1* | Fichier d'un autre écran ou d'une autre imprimante | Utilisez le `tjc.tft` de l'Ender-3 V3 SE |
| *Dimensions incorrectes, rien n'a été écrit* | Image redimensionnée pendant la retouche | Remettez la taille indiquée dans le nom du fichier |
| *Les images modifiées dépassent l'espace disponible de N octets* | Images trop chargées (dégradés, photo, bruit du JPG) | Simplifiez les images en tête du bilan, ou allégez l'écran de démarrage. Voir [[Modifier les images|Modifier-les-images]] |
| Marge d'origine supérieure à environ 14 Ko | Vous êtes parti d'un fichier déjà modifié | Repartez de `tjc_origine.tft` |
| Une ligne de CRC indique **ERREUR** | Fichier abîmé ou modifié par un autre outil | Ne le flashez pas ; refaites la reconstruction depuis l'original |
| Accents mal affichés dans la console Windows | Encodage de la console | Sans effet sur les fichiers produits |

## Sur l'imprimante

| Symptôme | Que faire |
| --- | --- |
| L'écran refuse le fichier | Lancez **Vérifier un .tft** dessus. Si tout est OK, vérifiez que vous avez suivi la procédure de mise à jour de l'écran de Creality et que le fichier s'appelle `tjc.tft`. |
| Une image paraît fausse ou décalée | Vérifiez ses dimensions et qu'il s'agit de la bonne image (variantes de langue). |
| Vous voulez retrouver l'écran d'origine | Flashez `tjc_origine.tft`, renommé `tjc.tft`. |

Toujours bloqué ? Ouvrez une [issue](../issues) en joignant le journal de l'outil et la version du firmware de votre écran.
