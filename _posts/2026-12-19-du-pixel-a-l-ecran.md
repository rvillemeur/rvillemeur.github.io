---
layout: post
title: "Du pixel à l'écran"
permalink: blog/affichage-pixel-ecran
date: '2026-12-19 08:00:00 -0500'
categories: [Programmation]
tags: [affichage, graphisme, matériel, série affichage]
draft: false
---

Quand j'ai vu pour la première fois un jeu s'animer sur un ordinateur, j'ai tout de suite été fasciné. Mon premier ordinateur était un PC 386 sous DOS 6.22 et Windows 3.11, avec un affichage VGA. Je regardais *Wolfenstein 3D* et *Doom* tourner dessus en me demandant comment tout cela pouvait bien fonctionner. La littérature était pauvre à l'époque. Aujourd'hui encore, on trouve facilement de quoi utiliser une bibliothèque graphique, mais rarement une explication qui part du processeur et arrive jusqu'à l'écran.

C'est ce que je veux faire dans cette série. Mon modèle est le livre *CODE* de Charles Petzold, que j'ai adoré parce qu'il part des portes logiques ET et OU pour construire un petit processeur. Je n'écris pas pour le développeur qui cherche une technologie, mais pour quelqu'un de curieux qui veut comprendre ce qui se passe dans la machine. Il y aura peu de code et surtout des schémas. Quand le code aide, ce sera du Smalltalk, qui se lit presque comme du pseudo-code. Le parcours part du pixel et de la mémoire vidéo, et ira jusqu'à la 3D et aux usages du GPU qui n'ont plus rien à voir avec l'image.

Tout ce qu'on voit sur un écran aujourd'hui, du texte de ce billet à la vidéo d'un jeu, est une image bitmap : une grille de petits points, les pixels, chacun d'une seule couleur. Vue de près, une lettre ou une courbe n'est qu'un escalier de carrés. Et cette grille peut se lire comme une grille d'adresses mémoire : à chaque pixel correspond une case de mémoire, et le nombre rangé dans cette case dit de quelle couleur l'allumer.

Dans l'image la plus simple, un seul bit suffit par pixel : 1 pour allumé, 0 pour éteint. Le poisson ci-dessous fait 23 pixels de large, chaque ligne tient donc dans trois octets, et l'image entière se lit en mémoire comme une suite de lignes, chacune à son adresse.

![Un poisson dessiné en pixels, avec l'adresse mémoire de chaque ligne et la valeur de chaque bit](/assets/images/serie-affichage/poisson-bitmap.svg)

Sous DOS, cette correspondance était à portée de main. En mode VGA 13h, celui de beaucoup de jeux de l'époque, l'écran faisait 320 pixels sur 200, chaque pixel occupait un octet, et la mémoire vidéo commençait à l'adresse A0000 en hexadécimal. L'image entière tenait en 64 000 octets, rangés ligne par ligne : les 320 premiers pour la ligne du haut, les 320 suivants pour la deuxième, et ainsi de suite. Pour allumer le pixel de la colonne x et de la ligne y, il suffisait de calculer son adresse et d'y écrire une valeur.

![Correspondance entre les adresses mémoire et les pixels de l'écran](/assets/images/serie-affichage/memoire-ecran.svg)

En Smalltalk, l'opération tiendrait sur une ligne :

```smalltalk
memoire at: 16rA0000 + (y * 320) + x put: 4.
```

`16rA0000` est la façon d'écrire le nombre hexadécimal A0000 en Smalltalk. La valeur 4 n'est pas directement une couleur : c'est le numéro d'une case dans une palette de 256 couleurs gardée par la carte VGA, et dans la palette par défaut, la case 4 contient du rouge. Les couleurs seront le sujet du prochain billet. *Wolfenstein 3D* et *Doom* utilisaient des variantes plus rusées de ce mode, mais le jeu faisait la même chose : calculer chaque image et la recopier dans la mémoire vidéo, le plus vite possible.

En préparant ces billets, une chose m'a frappé : depuis quarante ans, le principe a très peu changé. Sur mon vieux 386 comme sur un Mac, un iPhone, un téléphone Android ou une tablette, le processeur écrit des nombres dans une zone de mémoire, et un circuit relit cette mémoire plusieurs dizaines de fois par seconde pour savoir quoi envoyer à l'écran.

![La chaîne d'affichage sous DOS et aujourd'hui](/assets/images/serie-affichage/chaine-affichage.svg)

Aujourd'hui, une application n'écrit plus où elle veut. Le système d'exploitation protège la mémoire de chaque programme, et l'on comprend pourquoi du point de vue de la sécurité : un programme qui écrit dans la mémoire vidéo peut aussi lire ce qu'affichent les autres, ou dessiner une fausse fenêtre de mot de passe par-dessus la vraie. L'application demande donc au système une surface où dessiner, et passe par une API graphique : Direct2D ou Direct3D sous Windows, Core Graphics ou Metal sur Mac et iPhone, Skia ou Vulkan sur Android, Cairo sous Linux. Un compositeur assemble ensuite les fenêtres de toutes les applications en une seule image, souvent avec l'aide de la carte graphique. On dessine aussi dans une image cachée pendant qu'une autre est affichée, puis on les échange, pour ne jamais montrer une image à moitié dessinée. Malgré ces couches, on retrouve au bout de la chaîne une zone de mémoire que le contrôleur d'affichage relit ligne par ligne pour l'envoyer à l'écran.

Reste à faire voyager l'image jusqu'à l'écran. Le connecteur VGA bleu à 15 broches, lancé par IBM en 1987, transporte un signal analogique. Trois fils portent le rouge, le vert et le bleu, chacun sous forme d'une tension entre 0 et 0,7 volt : plus la tension monte, plus la couleur est intense. Deux autres fils donnent la synchronisation, l'un pour dire « nouvelle ligne », l'autre « nouvelle image ». Sur la carte, un convertisseur numérique-analogique transforme chaque pixel lu en mémoire en trois tensions, environ 25 millions de fois par seconde pour un affichage en 640 sur 480.

![Signal analogique VGA et signal numérique HDMI](/assets/images/serie-affichage/vga-hdmi.svg)

Ce signal était fait pour l'écran cathodique. Dans le tube, un faisceau d'électrons balaie l'écran ligne par ligne, de gauche à droite et de haut en bas, et son intensité suit directement la tension reçue. Le câble ne transporte pas vraiment des pixels, mais une intensité qui varie dans le temps, et c'est le balayage qui la transforme en image.

Avec les écrans plats, ce modèle a montré ses limites. Un écran LCD a un nombre fixe de pixels, et il doit retrouver, dans une tension continue, où commence et où finit chacun d'eux. L'image partait de nombres en mémoire, devenait une tension dans le câble, puis redevenait des nombres dans l'écran, et chaque conversion abîmait un peu le résultat : image floue, colonnes qui scintillent, bouton d'ajustement automatique pour recaler l'image. Un câble long ou de mauvaise qualité ajoutait du bruit et des ombres.

Le DVI, en 1999, puis le HDMI, en 2002, ont supprimé ces conversions en envoyant directement les nombres. Le HDMI utilise trois paires de fils pour les données et une quatrième pour l'horloge. Chaque pixel arrive avec sa valeur exacte : quand le signal est mauvais, on voit des points parasites ou un écran noir, mais jamais une image floue. Le numérique a aussi permis de faire passer le son dans le même câble, de monter en résolution, et de chiffrer le lien avec HDCP pour qu'on ne puisse pas capturer un film protégé sur le câble. Dans un téléphone ou une tablette, on ne voit pas de câble, mais l'écran est relié au processeur graphique par un lien numérique interne qui fonctionne sur le même principe.

Le HDMI garde pourtant la trace du tube cathodique. Il envoie toujours l'image ligne par ligne et conserve les temps morts dont le faisceau avait besoin pour revenir au début de la ligne suivante ou en haut de l'écran. Un écran plat n'en a plus besoin, alors le HDMI y glisse le son et d'autres informations. Quarante ans plus tard, mon 386 et mon cellulaire font encore la même chose 😀 : remplir une mémoire de nombres, et la relire ligne par ligne.

Dans le prochain billet, on regardera ce que contiennent ces octets : comment un nombre devient une couleur, de 1 à 32 bits, et pourquoi l'imprimeur parle en CMJN quand l'écran parle en RVB.
