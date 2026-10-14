# Démarrage rapide

> 🇬🇧 [[Quick Start]]

Cette page remplace l'écran de démarrage en une dizaine de minutes.

## 0. Sauvegarder l'original

Copiez le `tjc.tft` de Creality, renommez la copie `tjc_origine.tft`, et gardez-en une autre copie en lieu sûr. **Repartez toujours de ce fichier.**

## 1. Extraire

1. Ouvrez **TJC TFT Tool**.
2. **Fichier .tft d'origine** → choisissez `tjc_origine.tft`. L'outil propose un dossier `images` et un fichier `sortie\tjc.tft` à côté de lui.
3. Cliquez sur **Extraire les images**. Le journal affiche *2628 images extraites*.

Chaque image s'appelle `numéro_largeurxhauteur.png`. L'image `0000_240x320.png` est l'écran de démarrage.

## 2. Modifier

1. Créez un dossier `modifs`.
2. Copiez-y `0000_240x320.png`.
3. Modifiez-la dans un logiciel de retouche et enregistrez-la **en PNG, sous le même nom, au même format 240×320**.

Voir [[Modifier les images|Modifier-les-images]] pour les règles et conseils.

## 3. Reconstruire

1. **Dossier des images** → choisissez `modifs`.
2. **Fichier .tft de sortie** → par exemple `sortie\tjc.tft`.
3. Cliquez sur **Reconstruire le .tft**.

Le journal affiche la taille de chaque image modifiée, la marge restante et les quatre sommes de contrôle. Elles doivent toutes indiquer **OK**.

## 4. Vérifier et installer

1. Cliquez sur **Vérifier un .tft** : le journal doit se terminer par *Fichier cohérent.*
2. Copiez le nouveau `tjc.tft` sur la carte SD, en suivant la procédure de mise à jour de l'écran décrite par Creality pour votre version.
3. Imprimante éteinte, insérez la carte, allumez, et attendez la fin de la mise à jour **sans couper l'alimentation**.

Pour revenir à l'écran d'origine, flashez `tjc_origine.tft` de la même façon, renommé `tjc.tft`.

## L'interface en bref

| Zone | Contenu |
| --- | --- |
| En haut à droite | Bouton `? Aide` (ou F1) et sélecteur de langue **FR \| EN** |
| Champs | Fichier .tft d'origine, dossier des images, fichier .tft de sortie |
| Boutons principaux | Extraire les images · Reconstruire le .tft · Vérifier un .tft |
| Journal | Vert si tout va bien, rouge en cas d'erreur |
| Bas de fenêtre | État, crédits, *À propos et crédits* |

Le choix de la langue est mémorisé d'une session à l'autre.
