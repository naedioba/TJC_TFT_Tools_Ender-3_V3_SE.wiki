# Modifier les images

> 🇬🇧 [[Editing Images]]

## Trois règles

| Règle | Pourquoi |
| --- | --- |
| **Mêmes dimensions** | L'écran dessine chaque image à un emplacement fixe. Une taille différente est refusée : *Dimensions incorrectes, rien n'a été écrit*. |
| **PNG uniquement** | Le JPG ajoute un bruit de couleur invisible qui gâche la compression et alourdit fortement l'image. |
| **Même nom de fichier** | L'outil retrouve chaque image grâce au numéro au début de son nom (`0000_…`). |

Ne mettez **que les images modifiées** dans votre dossier `modifs`. Toutes les autres sont recopiées à l'identique depuis le fichier d'origine. Une image dont les pixels sont identiques à l'original n'est pas comptée comme modifiée.

## Place disponible

Le fichier de l'écran a une zone de ressources de taille fixe. Le fichier d'origine ne laisse qu'**environ 14 Ko** de libre : les images modifiées doivent donc, au total, se compresser au moins aussi bien que les originales.

| Se compresse bien | Se compresse mal |
| --- | --- |
| Aplats de couleur | Dégradés |
| Formes nettes, pixel art | Photos, textures |
| Texte sur fond uni | Ombres douces, flou, halos |

Après chaque reconstruction, le journal liste les images modifiées de la plus lourde à la plus légère, avec leur ancienne et leur nouvelle taille, et affiche la **marge restante**. Si les images ne tiennent pas, rien n'est écrit et l'outil indique de combien d'octets elles dépassent.

L'écran de démarrage (`0000_240x320.png`, environ 92 Ko) est l'image la plus lourde : simplifier son fond libère beaucoup de place pour les autres.

## Couleurs

L'écran utilise le format **RGB565** (65 536 couleurs). Les couleurs sont arrondies à la valeur RGB565 la plus proche : l'écart est au plus de quelques niveaux par composante. Les dégradés très fins peuvent montrer de légères bandes.

## Trouver la bonne image

- Beaucoup de textes de l'interface sont des images, **une par langue**. Pour changer un libellé en français, modifiez l'image française.
- Parcourez le dossier `images` en grandes miniatures ; les images sont numérotées dans l'ordre où l'écran les stocke, et les images liées sont souvent voisines.

## Logiciels conseillés

Tout logiciel qui enregistre en PNG à la taille exacte convient : GIMP, Paint.NET, Krita, Photopea (en ligne), Photoshop. Désactivez toute option de redimensionnement ou d'« échelle d'export » à l'enregistrement.
