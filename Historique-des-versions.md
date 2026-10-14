# Historique des versions

> 🇬🇧 [[Changelog]]

## v1.0.0 — octobre 2026

Première version publique.

- Extraction des 2 628 images du `tjc.tft` de l'Ender-3 V3 SE en PNG
- Reconstruction d'un `tjc.tft` valide : encodeur RLE fidèle au compilateur TJC, polices déplacées, en-tête 2 rechiffré, quatre CRC recalculés
- Vérification des quatre CRC et de la taille du fichier
- Bilan de taille par image modifiée et marge restante
- Protections : original protégé, dimensions vérifiées, aucune écriture si les images ne tiennent pas
- Interface graphique bilingue français / anglais, langue mémorisée
- Manuel bilingue intégré (bouton `? Aide`, F1), consultable hors ligne
- Ligne de commande avec `--lang fr|en`
- Exécutable Windows (sans installation) et version Python (`pillow` et `numpy` seulement)
