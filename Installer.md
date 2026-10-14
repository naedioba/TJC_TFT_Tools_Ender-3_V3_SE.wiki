# Installer

> 🇬🇧 [[Installation]]

Deux versions sont disponibles sur la page [Releases](../releases).

## Version Windows (.exe) — recommandée

1. Téléchargez `TJC_TFT_Tool_1.0_Windows.zip`.
2. Décompressez-le où vous voulez.
3. Double-cliquez sur **`TJC TFT Tool.exe`**. Aucune installation n'est nécessaire ; le manuel est intégré.

Au premier lancement, Windows SmartScreen peut afficher *« Windows a protégé votre ordinateur »*, car le programme n'est pas signé numériquement. Cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**.

| Fichier | Rôle |
| --- | --- |
| `TJC TFT Tool.exe` | Le programme complet, avec son manuel |
| `LISEZMOI - README.txt` | Mode d'emploi court, bilingue |
| `COPYING` | Texte complet de la GNU GPL v3 |
| `source/` | Code source du programme |

## Version Python (Windows, Linux, macOS)

1. Installez **Python 3** depuis python.org. Sous Windows, cochez **Add python.exe to PATH** dans l'installeur.
2. Vérifiez l'installation : `python --version`
3. Installez les deux bibliothèques : `python -m pip install pillow numpy`
4. Téléchargez `TJC_TFT_Tool_1.0_Python.zip` et décompressez-le, de préférence dans un dossier au chemin court (par exemple `C:\ecran`).
5. Double-cliquez sur `tjc_tft_gui.pyw`, ou lancez `python tjc_tft_gui.pyw`.

| Fichier | Rôle |
| --- | --- |
| `tjc_tft_gui.pyw` | Interface graphique |
| `tjc_tft_tool.py` | Moteur, utilisable aussi en [[ligne de commande|Ligne-de-commande]] |
| `aide/` | Manuel intégré (français et anglais) |
| `tjc_tft_tool.ico` | Icône de la fenêtre |
| `COPYING` | Licence |

Sous Windows, tapez `python` et non `python3` : ce dernier ouvre souvent le Microsoft Store.

Tkinter, qui sert à l'interface, est fourni avec Python sous Windows et macOS. Sur certaines distributions Linux, installez-le à part (par exemple `sudo apt install python3-tk`).

Étape suivante : [[Démarrage rapide|Demarrage-rapide]].
