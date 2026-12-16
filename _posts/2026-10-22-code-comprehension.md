--- 
layout: post
title: Compréhension de code à l'ère de l'IA et du vibe-coding
permalink: blog/codecomprehensionIA
date: '2026-10-22 21:15:55 -0500'
categories: [IA, Programmation]
tags: [cyber, IA, code, gouvernance]
comments_id: 14
draft: false
---

Une bonne partie du développement logiciel en entreprise consiste à travailler sur une base de code existante, à ajouter des fonctionnalités, à corriger des bugs. Récemment est apparu le vibe-coding, c'est-à-dire la possibilité de créer ou de modifier un logiciel en dialoguant avec des agents IA à l'aide de prompts, sans écrire directement une ligne de code. Il fait beaucoup parler de lui et ouvre de nouvelles perspectives.

Je vois dans mes fils LinkedIn beaucoup de réactions par rapport à cela. Entre ceux qui annoncent tout piloter à l'aide d'agents et ceux qui se réjouissent du surplus d'activité de maintenance qu'apporteront les applications vibe-codées, toutes les opinions sont représentées.

Une catégorie cependant a retenu mon attention : ceux qui soulignent l'absence de compréhension du code généré par vibe-coding, et ce que cela implique. Les conséquences peuvent être réelles, entre montée en charge impossible, sécurité insuffisamment mise en œuvre, etc.

Or, si l'IA exacerbe ce problème, elle n'en est certainement pas la cause. Prenez une application d'entreprise qui existe depuis plusieurs années : les développeurs ayant travaillé dessus peuvent être nombreux, et il est fort probable que la mémoire du code soit au mieux partielle, voire parfois totalement inexistante.

Le problème de fond est le même ; l'IA en change l'échelle et le rend moins visible derrière une illusion de maîtrise et de confiance qu'on retrouve plus rarement dans le développement traditionnel – au grand dam des décideurs qui aimeraient souvent avoir plus de certitudes de la part de leurs équipes techniques.

Les deux contextes diffèrent sur plusieurs points essentiels :
- Le code legacy en entreprise **a probablement été compris par quelqu'un, à un moment** (bonjour le copié-coller à partir de Stack Overflow :-)). Le code vibe-codé ne l'a peut-être jamais été.
- Le code legacy **a fait ses preuves en production**, ses défauts sont en partie connus. Le code vibe-codé, bien que permettant de créer rapidement des fonctionnalités, n'a pas nécessairement passé le baptême du feu.
- Un humain produit du code mal compris **à son rythme**, l'IA en produit beaucoup plus, beaucoup plus vite. Une revue de code humaine est souvent illusoire de par le volume produit par l'IA.
- Le code généré **a l'air plausible** (propre, bien nommé), ce qui donne une fausse impression de compréhension.

Les conséquences et les remèdes sont similaires dans les deux contextes :
- D'un point de vue **sécurité**, on ne peut pas correctement sécuriser ce qu'on ne comprend pas, encore moins ce qu'on n'a pas été capable de revoir.
- Quelle que soit l'origine du code, les **fondamentaux** restent les mêmes : les tests et la documentation, qui permettent de comprendre le contexte de production du code.

Une note d'espoir. Si l'IA permet de générer du code à grande échelle, elle est aussi excellente pour aider à le comprendre, le cartographier, le documenter. Elle peut également générer des tests de non-régression, refactoriser le code, et automatiser les revues de code, sous le contrôle d'humains qui en restent responsables. Peut-on rêver d'arriver sur une base de code où le contexte d'affaires soit documenté adéquatement ? Où les étapes successives pour le traduire en code soient enfin accessibles au nouveau venu ?
