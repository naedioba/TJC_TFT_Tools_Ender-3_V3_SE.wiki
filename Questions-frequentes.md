# Questions fréquentes

> 🇬🇧 [[FAQ]]

**Puis-je changer les menus, la disposition, les polices ou les textes générés par l'écran ?**
Non. L'outil ne remplace que des images, à taille identique. Les pages, le code de l'écran et les polices sont repris tels quels.

**Fonctionne-t-il avec d'autres imprimantes ou d'autres écrans TJC/Nextion ?**
Il a été développé et testé avec le `tjc.tft` de l'Ender-3 V3 SE (TJC série T1). D'autres fichiers de série T1 peuvent partager le même format, mais ils n'ont pas été testés. L'outil refuse les fichiers qui ne sont pas de série T1.

**Que faire quand Creality publie un nouveau firmware d'écran ?**
Reconstruisez avec le nouveau `tjc.tft` comme fichier d'origine et votre dossier `modifs`. Cela fonctionne tant que les numéros et dimensions des images n'ont pas changé ; sinon, l'outil signale les images concernées et n'écrit rien.

**Puis-je rendre mon écran inutilisable ?**
L'outil vérifie chaque fichier avant de l'écrire, et l'écran contrôle les sommes de contrôle avant l'installation. En cas de problème, reflasher le `tjc.tft` d'origine rétablit l'écran Creality. Ne coupez jamais l'alimentation pendant une mise à jour.

**Pourquoi certaines images sont-elles stockées sans compression ?**
Comme le compilateur TJC, l'outil ne compresse une image que si cela réduit sa taille. Les images très détaillées sont stockées brutes.

**Puis-je modifier beaucoup d'images à la fois ?**
Oui, tant que le total tient dans la place disponible. Surveillez la ligne *Marge restante*.

**Peut-on agrandir la place disponible ?**
Pas dans la version 1.0 : la zone de ressources garde sa taille d'origine. Déplacer les sections qui la suivent est techniquement possible, mais pas encore réalisé.

**Le résultat est-il identique à ce que produirait l'éditeur officiel TJC ?**
Pour les données d'images, oui : une reconstruction sans image modifiée produit un fichier identique à l'original, octet pour octet.

**Existe-t-il un tutoriel vidéo ?**
Voir la chaîne YouTube de l'auteur [@mamadoubapassioninformatique](https://www.youtube.com/@mamadoubapassioninformatique).
