---
layout: post
title: "Comment s'affiche quelque chose à l'écran"
permalink: blog/affichage-introduction
date: '2026-12-19 08:00:00 -0500'
categories: [Programmation]
tags: [affichage, graphisme, série affichage]
draft: false
---

Quand j'ai vu pour la première fois un jeu s'animer sur un ordinateur, j'ai tout de suite été fasciné. Mon premier ordinateur était un PC 386 sous DOS 6.22 et Windows 3.11, avec un affichage VGA. Je regardais *Wolfenstein 3D* et *Doom* tourner dessus en me demandant comment tout cela pouvait bien fonctionner. La littérature était pauvre à l'époque. Aujourd'hui encore, on trouve facilement de quoi utiliser une bibliothèque graphique, mais rarement une explication qui part du processeur et arrive jusqu'à l'écran.

C'est ce que je veux faire dans cette série. Mon modèle est le livre *CODE* de Charles Petzold, que j'ai adoré parce qu'il part des portes logiques ET et OU pour construire un petit processeur. Je n'écris pas pour le développeur qui cherche une technologie, mais pour quelqu'un de curieux qui veut comprendre ce qui se passe dans la machine. Il y aura peu de code et surtout des schémas. Quand le code aide, ce sera du Smalltalk, qui se lit presque comme du pseudo-code.

En préparant ces billets, une chose m'a frappé : depuis quarante ans, le principe a très peu changé. Sur mon vieux 386 comme sur un Mac, un iPhone, un téléphone Android ou une tablette, le processeur écrit des nombres dans une zone de mémoire, et un circuit relit cette mémoire plusieurs dizaines de fois par seconde pour savoir quoi envoyer à l'écran.

Le chemin que je compte suivre, un billet à la fois :

- [du pixel à l'écran](/blog/affichage-pixel-ecran) : la mémoire vidéo, et le câble de VGA à HDMI ;
- les couleurs, de 1 à 32 bits, en RVB et en CMJN ;
- le dessin vectoriel : droites, courbes de Bézier et autres primitives ;
- la rastérisation, pour passer d'un dessin vectoriel à des pixels ;
- les transformations 2D : zoom, translation, rotation ;
- le texte, du glyphe dans la police jusqu'à l'écran ;
- les événements, pour interagir avec un dessin ;
- Xorg et Wayland ;
- la 3D et les shaders ;
- le GPU utilisé pour autre chose que l'image, de l'IA au Bitcoin.
