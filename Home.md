8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  Mots [clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s)

![image](https://github.com/arnaudrco/visio/assets/90700891/6c3d7d96-5ff9-4ac5-911c-82b24738ee91)

Site Anumby [ici](https://www.anumby.org/micropython-sur-esp/) Environnement IA [ici](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python) TP sur esp [ici](https://github.com/arnaudrco/CROUS-micro-python/wiki) TP sur Raspberry PICO [ici](https://github.com/anumby-source/raspberry-pico/wiki) cours micro python de Chris [ici](https://github.com/arnaudrco/CROUS-micro-python/blob/main/microPython-2.pptx)

# [webcam](https://github.com/arnaudrco/exemples/wiki/Webcam%C3%A9ra)

Vous voulez commencer ? réalisez une caméra installée sur un robot télécommandé ; le projet est rapide

# Préparation des robots 2026

pour programmer 

### 1) Créer un compte sur MaixHub : 
    
    https://maixhub.com

### 2) Récupération du code machine du module M5Stack UnitV (nécessaire pour télécharger le modèle):
   
   voir https://maixhub.com/share/6
   - se logger sur le site MaixHub
   - télécharger key.gen.bin (https://dl.sipeed.com/shareURL/MaixHub_Tools) et le flasher avec 
     kflash_gui sur la carte UnitV à l'adresse 0X000000
   - lancer un terminal (screen, putty, …) et rebooter la carte. Le code apparait dans la fenêtre.

### 3) Installer le firmware : 

Flasher le firmrware (fichier _M5StickV_Firmware_v5.1.2.kfpkg_) avec kflash_gui

M5Stack https://github.com/anumby-source/RobotServiceJeunesse2025/tree/main/Gilles/M5Stack%20UnitV

## apprentissage des panneaux

<img width="517" height="189" alt="image" src="https://github.com/user-attachments/assets/306ee4dd-bfa0-4094-8e94-6621b739f9bc" />

prendre une vitesse lente ; l'adresse à 0x00000 n'est pas correcte pour kmodel. Mettre 0x300000

<img width="519" height="423" alt="image" src="https://github.com/user-attachments/assets/3886e2b4-594b-4ae9-b70c-40ec6c96a90e" />

les fichiers d'apprentissage sont à enregistrer dans K210 ; tout est préparé ; mode d'emploi :

https://github.com/anumby-source/RobotServiceJeunesse2025/tree/main/Gilles/M5Stack%20UnitV

    git clone  --recursive https://github.com/sipeed/kflash_gui.git
    cd kflash_gui
    python3 kflash_gui.py

<img width="520" height="787" alt="image" src="https://github.com/user-attachments/assets/a250f150-8409-4680-860c-25ca91885148" />


## scénario 2026

un petit schéma vaut mieux qu'un discours ; le master va recevoir quelques infos en plus ; nous pourrons tester avec les nouvelles télécommandes de Gilles

<img width="744" height="595" alt="image" src="https://github.com/user-attachments/assets/1c6e523a-bc8f-41ad-8b58-bc913060f7c0" />

La difficulté est d'apprendre à reconnaitre des panneaux 

<img width="680" height="672" alt="image" src="https://github.com/user-attachments/assets/45dd7b9b-5ddc-4b17-9bcb-64ff97bf8e1f" />


L'entraînement des robots pour reconnaître des panneaux de signalisation a été fait avec des images réelles. Le logiciel ajoute des images inversées (mirroir), des rotations et du flou. 

<img width="677" height="665" alt="image" src="https://github.com/user-attachments/assets/f186af56-daaf-4d21-bd57-eed8b3cac6eb" />

## Apprentissage 

comment reconnaitre un chat ou un chien ?

<img width="686" height="436" alt="image" src="https://github.com/user-attachments/assets/0975be29-e37d-4516-a4ea-0450b598209a" />

nous utilisons le logiciel  sur PC 

<img width="336" height="246" alt="image" src="https://github.com/user-attachments/assets/272080a4-bfdb-43f7-a63c-873842eb30c9" />

https://github.com/sipeed/MaixPy

### Reconnaissance

L'apprentissage fournit un fichier (dpkg) enregistré dans la caméra embarquée.

<img width="741" height="260" alt="image" src="https://github.com/user-attachments/assets/26326b5e-1d83-4eb9-8663-87f8c141082f" />

# Préparation des robots 2025 

![image](https://github.com/user-attachments/assets/c41ec6e5-bfa1-4368-bc78-ea1d4bd9f6c5)


Souvent les adolescents se plaignent de ne pouvoir rien faire pour la planète et un sentiment de fatalité les envahit. Pourtant le travail ne manque pas ! Comment décrire tous les projets menés par les membres de l’association ? C’est un travail de Titan mais quelle inventivité et que d’actions concrètes entreprises !


# maquettes

Jouet cassé ou télécommande perdue ? Pas de problème. Pour des jouets abandonnées à réparer, c'est bien d'avoir une solution pour moderniser ou refaire une télécommande perdue

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/55dccb0c-8cbc-4023-946a-379fb95e017f)

## voiture robot avec comptage des pas

avec une roue codeuse, je compte les rotations pour avoir la distance

https://github.com/anumby-source/developpement-voiture/tree/main/odometre

Le prototype est décrit dans https://github.com/ProjetLUDOMAT/Prototypes/tree/main/Electronique/prototype_1


![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/7c738fa3-00e4-4ec1-b62e-82169b13f12a)


### référence

https://github.com/arnaudrco/exemples/wiki/robot-%C3%A0-deux-roues-motoris%C3%A9es#odom%C3%A9trie### 

## voiture robot avec télécommande radio fréquence

### émetteur 

voiture robot avec télécommande radio fréquence à 433MHz : ce type de télécommande est utilisé pour ouvrir les portes de garage, un interrupteur commandé par radio, des volets roulants

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/e09a05bb-9c78-4c6b-8cc1-3ea30d6d3a07)

### récepteur

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/f641f12f-3e20-4262-8ee3-25517b4108ab)

montage sur esp

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/6f6ab7fb-6bbd-4cd9-a3af-ddef1df89514)

Transmission quelquefois bruitée. La maquette finie 

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/77f69ebb-56a6-4793-8aeb-6dc582068e2a)


code RCswitch [ICI](https://github.com/anumby-source/developpement-voiture/blob/main/RCswitch/RCswitch.ino)

## voiture robot IR

### programme de test 

Il y a souvent pas beaucoup de place ; pour réparer des jouets avec des moteurs, un ampli type l9110 et un esp suffisent pour les télécommander ;  pour le programme de test je relie :

moteur1A D1
moteur1B D2
moteur2A D3
moteur2B D4

https://github.com/anumby-source/developpement-voiture/assets/90700891/a370b253-355f-4edf-8c19-82e633a09f32

les deux moteurs tournent en marche avant, à haute vitesse

le moteur 1 s'arrête complètement, et le moteur 2 part en sens inverse à faible vitesse

le moteur 1 s'arrête complètement, et le moteur 1 part en sens inverse à faible vitesse

code [ICI](https://github.com/anumby-source/developpement-voiture/blob/main/test-l9110/test-l9110.ino)

### avec télécommande IR

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/2ac99423-889e-4ca6-b714-d1bc790199cc)

référence [ICI](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR#ajout-dune-t%C3%A9l%C3%A9commande-sur-un-jouet-ancien)

code [ICI](https://github.com/arnaudrco/exemples/blob/main/Telecommande-IR-servomoteur/IR-esp-mp3-board-sleep/IR-esp-mp3-board-sleep.ino)

### avec télécommande IR et programmation logo-tortue

suivant les jouets à réparer, j'ai réalise une 

* commande avec 2 moteurs indépendants

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/32200c45-f2d6-44b4-b2fa-0f8ff85a2edf)


https://github.com/anumby-source/developpement-voiture/blob/main/test-l9110/IR/IR.ino

* commande pour un moteur et une commande tout-ou-rien

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/24f593ae-572d-4e1e-9b56-779c42565c11)

réalisation avec moteur et commande tout-ou-rien [ICI](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-Grave-Digger)

* avec gyroscope

Pas facile d'avoir des angles droits avec une commande de moteur simple. Pour réaliser un robot qui tourne bien j'ai ajouté une centrale inertielle (MPU6050) avec un affichage des angles en degré. Projet en cours de maquettes de  robots qui trouvent la sortie d'un labyrinthe : cela devrait nous aider pour recycler des jouets !

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/34a3a0d2-026c-4899-86dc-cc7e774bcb72)


code télécommande IR avec moteur et calibration par gyro [ICI](https://github.com/anumby-source/developpement-voiture/blob/main/test-l9110/IR-memo-mpu-gyro/IR-memo-mpu-gyro.ino)

### références et code 

code test [ICI](https://github.com/anumby-source/developpement-voiture/blob/main/test-l9110/test-l9110.ino)

logo-tortue [télécommande-pour-faire-avancer-une-tortue](https://github.com/anumby-source/jouets/wiki/Math#une-t%C3%A9l%C3%A9commande-pour-faire-avancer-une-tortue)

code télécommande IR avec 2 moteurs et mémorisation des touches [ICI](https://github.com/anumby-source/developpement-voiture/blob/main/test-l9110/IR-memo/IR-memo.ino)

code télécommande IR avec moteur et commande tout-ou-rien [ICI](https://github.com/arnaudrco/exemples/blob/main/Telecommande-IR-servomoteur/IR-esp-mp3-board-sleep/IR-esp-mp3-board-sleep.ino)

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/0fd354e0-b8f7-439f-a4f1-7d9edc6812dd)

projet par WIFI [Make-Very-Easy-Robot-Car-That-Is-Smartphone-Contro](https://www.instructables.com/Make-Very-Easy-Robot-Car-That-Is-Smartphone-Contro/)

## alimentation de laboratoire

Face avant pour l'alim de labo réalisée. Prises bananes et entretoises en cours de montage. Il ne reste plus qu'à assembler et tester avec une charge passive pour faire sortir un peu de courant

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/b4b7689a-6b87-4b8f-b9a5-a7315c71c5cd)


projet de conception d’alim stabilisée de labo, avec de vieilles alims de PC recyclées à partir d'un composant (alimentation 35 volts 80 W XYS3580) avec Gilles et Jérôme 

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/1ee2c7ba-3018-489f-9eef-3b47fd13ee00)

nous avons au Proto une petite alimentation de 2 A

https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures#courant

## voiture et bateau à hélice

Un ancien lecteur est jeté ; nous pouvons recycler certaines pièces ; pourquoi pas une voiture à hélice avec moteur de lecteur de CD audio

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/5f5fd095-e770-4313-b5f5-325061bbd704)

## référence

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/ecdb858b-b29e-42c0-8507-cc82e522239e)


## Robot simple à ultrason

Jérôme a besoin d'un robot simple à ultrason à construire pour son neveu

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/56ef91e8-4075-4af9-8ec9-a246ddbfef24)

Description [ICI](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki/Connectique-des-capteurs#capteur-ultrason-avec-led-multicolore)

# Veille technologique

Veille technologique, innovation, préparation de nouveaux projets, disposer de maquettes demo/prêt pour les nouveaux ou des expositions comme le [robot-à-deux-roues-motorisées](https://github.com/arnaudrco/exemples/wiki/robot-%C3%A0-deux-roues-motoris%C3%A9es) de Francis

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/41256c84-a3d3-40d9-b588-3924e0a180a1)

## partager des innovations ou des briques technologiques

Une veille informationnelle est déjà réalisée par Fred et de nombreux participants. Nous sommes nombreux à tester "en perruque" chacun dans son coin des modules électroniques nouveaux. Déjà nous avons lancé des achats groupés. Nous voulons aller plus loin en partageant des innovations ou des nouvelles briques technologiques  

## thématiques

je ne sais pas à l'avance quels produits ou technologies seront lancés ; l'objectif est d'anticiper les changements ; le domaine est largement ouvert 

### appareils de mesure

prise pour debug processeur RISC

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/e34184f5-d9cf-4157-8ff8-3ce060662f49)

la sonde est branchée sur un PICO

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/87f5e962-cf23-4fc1-bad7-dfa6e61b513d)


valise de test pour prise OBD2

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/b6531d3d-15c7-469f-96f1-b99c240c2e52)

### rétro-ingénierie

montre avec écran TFT ou encre papier

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/3a520fca-da1b-4984-94a8-a1e32fd7d276)

### nouvelles technologies 

interface LVGL pour écrans de toutes sortes ( tactile résistif, capacitif, papier ..) 

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/caec8305-4692-4135-a17c-3e713b0ae1f7)


# Nouveaux projets 

Robot anumby

* réseau de neurones ( réaliser un robot avec intelligence embarquée )
* code Python embarqué 
* voiture rustique ( ultrason , IR )
* voiture avec moteur d'imprimante
* pendule inversé ( Self Balancing Robot en micropython )


Fusée

avec centrale inertielle ( dont un boomerang instrumenté avec une centrale inertielle  )
enregistrement sur carte SD 
adaptation d'une hélice sur un moteur brushless de récupération (HDD ou lecteur CD/DVD ).


# developpement-fusée

[video](https://github.com/anumby-source/developpement-voiture/blob/main/2023%20Forum%20Fus%C3%A9e%20Anumby%201%2013%20Mo.mp4)

https://github.com/anumby-source/developpement-voiture/assets/90700891/f345b688-687d-4fde-9351-c557d0be1087

Future base aéronavale de anumby/polytechnique [ici](https://github.com/anumby-source/developpement-voiture/wiki/Fus%C3%A9e)

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/4b839729-c771-494b-af31-53ed70fc9e31)


# developpement-voiture
developpement de robots : une voiture multicapteur ; nous regardons ensemble les évolutions possibles du modèle en partant de cette base simple à fabriquer : construire soi-même le support, ajouter des capteurs, préparer un habitacle avec des éclairages, installer une caméra pour faire de l'IA.. [Qwirkle](https://github.com/anumby-source/RobotServiceJeunesse2023)

est un jeu de placement et de logique de type dominos dans lequel les joueurs essaient de marquer des points en plaçant leurs pièces. Le robot peut même jouer avec nous 

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/d012abb2-deb8-4c0f-9e86-535ffbe82385)

# le kit anumby voiture-robot
Anumby propose aux nouveaux adhérents de monter soi-même sa voiture-robot. 10 nouveaux kits ont été disponibles en avril 2022 pour les nouveaux membres. La voiture-robot obéit à des ordres simples pour avancer, reculer ou tourner

[![capteur à ultrason](https://github.com/anumby-source/developpement-voiture/blob/main/esp-ultrason/ultrason.png)](https://user-images.githubusercontent.com/90700891/155990377-5c4f1362-04a4-40f6-9944-eb9b7a41df36.mp4 "cliquez : capteur à ultrason")



# robot multi fonctionnel
De nouveaux capteurs pour la voiture-multicapteur ! Toutes les idées sont bonnes ! Vous pouvez ajouter à la voiture-robot de nouveaux capteurs, un capot lumineux ou refaire le socle. Nous vous aidons à réaliser vos projets

![affiche](https://github.com/anumby-source/developpement-voiture/blob/main/couteau_suisse.png)

développement autour d'une voiture évoluée : Les ateliers de robotique ont beaucoup de succès et ANUMBY a utilisé un kit de montage et un logiciel maison pour réaliser soi-même une voiture commandée par WIFI 

Le codage du logiciel n'a pas intéressé les nouveaux arrivants parce que l'intérêt immédiat était de repartir après une journée d'initiation avec chacun sa voiture ; nous regardons ensemble les évolutions possibles du modèle en partant de cette base simple à fabriquer : construire soi-même le support (socle), ajouter des capteurs, préparer un habitacle avec des éclairages, installer une caméra pour faire de l'IA..

# le socle

nous utilisons le socle en plexiglas des voitures jouets avec une électronique du commerce calculateur esp8266 et une électronique de commande de puissance L293D ; des variantes sont possibles en utilisant du bois ou du carton plutôt que du plastique

Le socle en bois est réalisé avec fixant les 2 moteurs avec des vis à [bois](https://github.com/anumby-source/developpement-voiture/wiki/Atelier-Bois)

![affiche](https://github.com/anumby-source/developpement-voiture/blob/main/bois.JPG)

Nous pouvons réaliser un socle en carton solide avec plusieurs épaisseurs de cartons collées ensemble comme le propose Marianne du Repair Café d'Orsay

![affiche](https://github.com/anumby-source/developpement-voiture/blob/main/carton.JPG)

Nous pouvons aussi ajouter des capteurs avec un socle en bois

![affiche](https://github.com/anumby-source/developpement-voiture/blob/main/esp-ultrason-simple/socle_bois.png)

Réalisation du socle [bois](https://github.com/anumby-source/developpement-voiture/wiki/Atelier-Bois)

# robots à commandes simples

## par wifi

## par la lumière

suiveur de lumière avec le Robot Service Jeunesse [2022](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki)
suiveur de ligne avec le Robot éclairé Festisol [2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)
robot de la ludothèque 

## par couleur 

voir dans la  [ludothèque](https://github.com/arnaudrco/exemples/wiki/Ludoth%C3%A8que)

le robot change de direction suivant la couleur de la pastille

![image](https://user-images.githubusercontent.com/90700891/224647963-9a6b77c1-8ccd-4634-ad5a-9069b56bc731.png)

## par formes

![image](https://user-images.githubusercontent.com/90700891/224642167-5e51ed94-de50-4e25-a6cf-eb43ca06a3b2.png)

 des méthodes statistiques utilisent le nombre d'intersection des figures avec des droites suivant des orientations aléatoires pour distinguer des formes : ainsi avec les lettres nous avons en horizontal respectivement en sortie 2 2 et 4 et en vertical 2 1 et 1

les réseaux de neurones pour faire de la reconnaissance de forme sont très efficaces actuellement

# utilisation de l'intelligence artificielle (IA) 

Ceci va demander de l'apprentissage de notre part. Chris utilise un kit Réseau de Neurones associé au kit logiciel OpenVino et une caméra + PI pour se former à cet outillage:
- conduite automatique
- reconnaissance d'un trajet
- reconnaissance de panneaux

# références

- OpenVino: https://docs.openvino.ai/latest/index.html
- Kit Réseau neurones: https://docs.rs-online.com/aa5a/A700000007838951.pdf

* [références robots](https://github.com/arnaudrco/visio/wiki/R%C3%A9f%C3%A9rences#robots)
* [Code robot SJ2022](https://github.com/anumby-source/RobotServiceJeunesse2022/blob/main/code/auto-test-multicouleur/READ-ME.md)
* [Code robot SJ2022 avec télécommande IR](https://github.com/gildeb/Voitures/blob/main/Robot%20Jerome/README.md)

1. [socle en bois](https://github.com/anumby-source/developpement-voiture/wiki/Atelier-Bois)
1. [Robot coloré à ultrason Festisol 2022](https://github.com/arnaudrco/festisol/wiki/Festisol-2022)
1. [Projet Anumby](#developpement-voiture)
1. [Cas d'utilisation pour le développement logiciel](https://github.com/anumby-source/developpement-voiture/wiki/D%C3%A9veloppement-logiciel)
1. [Robot Service Jeunesse 2023](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)
* [Electronique-de-commande IR](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki/%C3%A9lectronique-de-commande)
* [Robot Caméléon](https://github.com/arnaudrco/exemples/wiki/Cam%C3%A9l%C3%A9on)
* [Commande vocale Mirza](https://github.com/anumby-source/developpement-voiture/wiki/Robot-%C3%A0-commande-vocale-Mirza)
* [Robot avec traitement d'images](https://github.com/arnaudrco/exemples/wiki/Robot-traitement-d'images-%C3%A0-r%C3%A9seau-de-neurones)
1. [Robot coloré à ultrason Festisol 2022](https://github.com/arnaudrco/festisol/wiki/Festisol-2022)
1. [Robot Service Jeunesse 2022](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki)
1. [Robot tournesol Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
1. [Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)
1. [Électronique du kit](https://github.com/anumby-source/developpement-voiture/wiki/3-Modeles-d'%C3%A9lectronique-de-voiture)
1. [Connectique du kit](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki/Connectique-des-capteurs#capteur-ultrason-avec-led-multicolore)
1. [Tableau de correspondance GPIO](https://github.com/arnaudrco/CROUS-micro-python/wiki/Tableau-de-correspondance-GPIO-DATA)
1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Atelier Bois pour capteur ultrason](https://github.com/anumby-source/developpement-voiture/wiki/Atelier-Bois)
1. [Développement Python sur K210](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python)
1. [Derniers projets](https://github.com/arnaudrco/exemples/wiki/Derniers-projets)
1. [Archives](https://github.com/arnaudrco/exemples/wiki/Archives)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)
1. [Mode d'emploi pour ajouter des animations](https://github.com/arnaudrco/visio/wiki/Mode-d'emploi-pour-ajouter-des-animations)
1. [Mode d'emploi pour utiliser le processeur ULP](https://github.com/anumby-source/developpement-voiture/wiki/D%C3%A9veloppement-sur-le-coeur-faible-consommation-ULP-d'un-esp32)


https://github.com/arnaudrco/exemples/wiki/Proto-204

[Mots clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s)

A [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
[Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
[Animations2021](https://github.com/arnaudrco/visio/wiki/Animations-2021)
[Animations2022](https://github.com/arnaudrco/visio/wiki/Animations-2022)
[Animations2023](https://github.com/arnaudrco/visio/wiki/Animations-2023)
[Animations2024](https://github.com/arnaudrco/visio/wiki/Animations-2024)
[Archives](https://github.com/arnaudrco/exemples/wiki/Archives)
B
[Boite à outils](https://github.com/anumby-source/jouets/wiki#%C3%A9tape-1--la-bo%C3%AEte-%C3%A0-outils)
[Boomerang](https://github.com/arnaudrco/exemples/wiki/Boomerang)
C
[Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
[CLIMAT](https://github.com/arnaudrco/visio/wiki/CLIMAT)
[code anumby](https://github.com/anumby-source/developpements_raspberry)
[CROUS](https://github.com/arnaudrco/CROUS-micro-python/wiki)
[cymbales électroniques](https://github.com/arnaudrco/festisol/wiki/Reparation-de-jouets)
D
[Développements](https://github.com/arnaudrco/visio/wiki/D%C3%A9veloppements)
[Domotique / Énergie / Objets connectés](https://github.com/arnaudrco/exemples/wiki/Domotique)
E
[électricité](https://github.com/arnaudrco/exemples/wiki/Installation-%C3%A9lectrique)
[Electroménager](https://github.com/arnaudrco/exemples/wiki/%C3%A9lectrom%C3%A9nager)
[Eolienne](https://github.com/arnaudrco/exemples/wiki/Eolienne)
[Escape Game](https://github.com/arnaudrco/exemples/wiki/Escape-Game)
F
[Festisol](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
[Festisol](https://github.com/arnaudrco/festisol/wiki/Festisol-2022)
G
[Gometz le Chatel](https://github.com/arnaudrco/visio/wiki/REPAIR-CAFE-%C3%A0-GOMETZ-LE-CHATEL)
[GPIO](https://github.com/arnaudrco/CROUS-micro-python/wiki/Tableau-de-correspondance-GPIO-DATA)
I
[Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
[Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
[IR](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR)
[jardin solaire](https://github.com/arnaudrco/festisol/wiki/Animation-Panneaux-solaires)
J
[Jeux informatiques anciens](https://github.com/arnaudrco/exemples/wiki/Jeux-anciens)
[Jouets](https://github.com/anumby-source/jouets/wiki)
[Jouets pour petit](https://github.com/arnaudrco/exemples/wiki/Jouets-%C3%A0-construire-pour-tout-petit)
[Jouets amusants](https://github.com/arnaudrco/exemples/wiki/Jouets-amusants)
L
[Logiciels](https://github.com/arnaudrco/exemples/wiki/Logiciels-libres-PC)
[Low-Tech](https://github.com/arnaudrco/visio/wiki/Low-Tech)
[LUDOMAT](https://github.com/arnaudrco/visio/wiki/LUDOMAT)
[ludothèque](https://github.com/arnaudrco/exemples/wiki/Ludoth%C3%A8que)
M
[Machine à café](https://github.com/arnaudrco/exemples/wiki/Machine-%C3%A0-caf%C3%A9)
[Math](https://github.com/anumby-source/jouets/wiki/Math)
[micropython](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki/Serveur-Web)
[Mini-Austin-avec-batterie-plomb](https://github.com/arnaudrco/exemples/wiki/Mini-Austin-avec-batterie-plomb)
[Mode-d'emploi](https://github.com/arnaudrco/visio/wiki/Mode-d'emploi-pour-ajouter-des-animations)
[Montages](https://github.com/anumby-source/jouets/wiki/Montages)
N
[nvme](https://github.com/arnaudrco/exemples/wiki/Carte-m%C3%A8re-PC-avec-acc%C3%A9l%C3%A9ration-nvme)
O
[Olympiade](https://github.com/arnaudrco/visio/wiki/OLYMPIADE)
[Organigramme](https://github.com/arnaudrco/visio/wiki/Organigramme)
P
[PC](https://github.com/arnaudrco/exemples/wiki/Tour-PC)
[Photovoltaïque](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-une-installation-photo-volta%C3%AFque)
[Pico W600](https://github.com/arnaudrco/CROUS-micro-python/wiki/Pico-W600)
[Piscine](https://github.com/arnaudrco/exemples/wiki/Piscine)
[Processeur](https://github.com/anumby-source/raspberry-pico/wiki)
[Proto](https://github.com/arnaudrco/exemples/wiki/Proto-204)
[python](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python)
R
[Raspberry pico](https://github.com/anumby-source/raspberry-pico/wiki)
[Répéteur WiFi](https://github.com/arnaudrco/exemples/wiki/R%C3%A9p%C3%A9teur-WiFi-programm%C3%A9-en-Python)
[Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)
[Robot tournesol](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
[Robot](https://github.com/arnaudrco/exemples/wiki/robot-%C3%A0-deux-roues-motoris%C3%A9es#odom%C3%A9trie###)
[Rust](https://github.com/anumby-source/jouets/wiki/Rust)
S
[Service Jeunesse](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)
[Simulateur](https://github.com/arnaudrco/exemples/wiki/simulateur-de-vol)
[Smartphone](https://github.com/arnaudrco/exemples/wiki/Telephone-portable)
[Sonnette programmable](https://github.com/anumby-source/jouets/wiki/Sonnette-programmable)
[Status](https://github.com/arnaudrco/visio/blob/main/Statuts%20RCO%20TMP.pdf)
[Stockage](https://github.com/arnaudrco/exemples/wiki/stockage-d'%C3%A9nergie)
T
[télécommande IR pour tractopelle](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR)
[Télécommandes diverses](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande)
[Tiers Lieu](https://github.com/arnaudrco/visio/wiki/Tiers-Lieu)
[Tournesol](https://github.com/arnaudrco/exemples/wiki/Projet-Tournesol-:-Commande-de-cellule-solaire)
[Transmission](https://github.com/arnaudrco/visio/wiki/Transmission-des-savoirs)
V
[Video](https://github.com/arnaudrco/visio/wiki/Video)
[Visio](https://github.com/arnaudrco/visio/wiki/Visio)
Z [Zéro déchet](https://github.com/arnaudrco/visio/wiki/D%C3%A9fi-Z%C3%A9ro-D%C3%A9chet)





