---
title: "Modélisation des PAMI"
description: "Les chevaliers de la CDR 2027 prennent forme"
categories: [news, robotique]
---

Dans le cadre de la Coupe de France de Robotique 2027, j'ai modélisé un prototype pour les Petits Actionneurs Mobiles Indépendant (PAMI) homologable selon les nouvelles règlementations.

## Cahier des charges

| Type de Contrainte | Point concernée | Contrainte |
|--------------------|-----------------|------------|
| Physique | Hauteur | 150mm < Hauteur < 175mm |
| Physique | Périmètre (non-déployé) | diamètre > 80mm et périmètre inférieur à 600 mm |
| Physique | Périmètre (déployé) | inférieur à 700mm |
| Physique | Poids | < 1.5kg |
| Homologation | Chassis | Le chassis des PAMI doivent posséder un espace de 30mmX30mm afin d'accueillir l'autocollant d'homologation |
| Jeu | Départ | Doivent tenir entièrement dans la zone de départ |
| Jeu | Placement | Les PAMI ne doivent pas être empilé sur la zone de départ (tous au sol) |
| Déplacement | Hauteur max | < 350mm d'altitude |
| Stratégie | Timer | Les PAMI ne doivent pas s'activer avant la 85ème seconde du match |

Pour la modélisation, seules les contraintes physiques sont importantes.

| Point concernée | Contrainte |
|-----------------|------------|
| Hauteur | 150mm < Hauteur < 175mm |
| Périmètre (non-déployé) | diamètre > 80mm et périmètre inférieur à 600 mm |
| Périmètre (déployé) | inférieur à 700mm |
| Poids | < 1.5kg |
| Chassis | Le chassis des PAMI doivent posséder un espace de 30mmX30mm afin d'accueillir l'autocollant d'homologation |

## Modélisation PAMI V1.0

Mon objectif principal était de partir des éléments obligatoires et de leur positionnement global dans le PAMI afin de décider d'une structure globale. Un autre objectif était de prendre avantage sur la taille généreuse de ces nouveaux PAMI afin de créer des espaces assez large pour le passage des cables et faciliter l'assemblage et le travail électronique sur le PAMI monté.

J'ai donc découpé le PAMI en 3 étages.

### Étage 1 - Déplacement et repérage

Le premier tier du PAMI est dédié au placement des roues, step moteurs et télémètre à ultrason pour la détection d'obstacles. Un espace pour un servomoteur est prévu à l'arrière afin de prendre en compte le design préliminaire du canon imaginé par les membres actionneur de l'équipe PAMI.

La base inférieurs du chassis est faite pour être une plaque d'acrylique de dimension 90X92mm. Le support du télémètre à ultrason agis comme le pare-choc. 

{: .note}
>Au vu des actions des PAMI impliquant de rentrer en contact (donc à forte proximité) des PAMI adverses, j'ai choisi de mettre le >télémètre à ultrason de la manière la moins proéminente possible.

J'ai aussi modélisé deux colonnes qui serviront de points de fixations pour les étages supérieurs. Ils agissent en ralonge du pare-choc et fixent les plaques des moteurs.

{% include modele3d.html src="../../assets/models/Assemblage_PAMI_1-3.glb" titre="PAMI étage 1" %}

### Étage 2 - Carte électronique et actionneur

Afin d'avoir plus de facilité à accéder à la carte, j'ai voulu la placer en hauteur dans une zone accesible, j'ai donc choisi l'avant. Les parois intermédaires servent de socle pour le servomoteur de l'actioneur latéral (l'épée) et la batterie possède son espace à l'arrière qui sera compkété au dernier tier. Le reste est laissé creux afin de permettre de passer les cables des différents composant et de pouvoir les relier à la carte.

### Étage 3 - Capot, toit, tirette et BAU

Le troisième et dernier étage est principalement vide car il ne sert qu'a éléver le PAMI jusqu'aux 150mm obligatoires. Il est consitué d'entretoises fixé à une plaque sur lesquelles sont prévu des trous pour le Bouton d'Arrêt d'Urgence (BAU), le support de détecteur magnétique pour la tirette et un trou pour faire passer la batterie.

J'ai aussi voulu ajouter un capot afin de pouvoir ouvrir l'avant et accéder à la carte électronique tout en ne la laissant pas exposée pendant le match.

{% include modele3d.html src="../../assets/models/Assemblage-PAM_v1.glb" titre="PAMI V1.0" %}

## Modélisation PAMI V2.0

Après avoir partagé ma moldélisation auprès des responsables du makerspace (merci à eux), plusieurs points ont été évoqués :
- Le haut n'est pas assez large et pourrais être décompté du périmètre et trop ouvert
- Le capot n'est pas pratique tel-quel

J'ai donc revu ces deux points afin de corriger ces problèmes.

### Mofifications de l'étage 2

Le toit de l'étage 2 est maintenant étendu sur tout le PAMI laissant cependant suffisament de place pour passer les cables. Les fixation du capot se trouve maintenant en bas et le capot lui même est devenu une plaque droite plus simple à découper qu'à imprimer en courber.

{% include modele3d.html src="../../assets/models/Assemblage_PAMI_2-3.glb" titre="PAMI V2.0 étage 2" %}

### Modification de l'étage 3

L'étage 3 s'est aussi étendu sur toute la surface du PAMI maintenu par des entretoises. Un trou pour le verrou du capot a aussi été ajouté.

{% include modele3d.html src="../../assets/models/Assemblage-PAMI_v2.glb" titre="PAMI V2.0 complet" %}