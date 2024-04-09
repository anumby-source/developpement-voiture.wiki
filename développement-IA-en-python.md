8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

Amusez vous à faire de l'IA simplement! Pour programmer en micro-python une initiation existe [ici](https://github.com/arnaudrco/CROUS-micro-python/wiki) , avec des modules esp en micro-python [ici](https://github.com/arnaudrco/CROUS-micro-python/wiki) ou sur raspberry-pico [ici](https://github.com/anumby-source/raspberry-pico/wiki)

# le matériel

Il nous faut une caméra et un processeur comme un "esp", un "K210" plus puissant, un processeur INTEL dédié pour l'embarqué 

## module esp32

![image](https://user-images.githubusercontent.com/90700891/190605607-14589568-0c4c-4f78-8645-00108dbf0b6d.png)

C'est le plus économique. Un simple module esp suffit pour faire du traitement d'images comme un système de reconnaissance de visage https://github.com/arnaudrco/exemples/blob/main/read-me-camera.pdf dans le [wiki des jouets](https://github.com/anumby-source/jouets/wiki#%C3%A9tape-4--automates)

## module MAIX

les modules MAIX BIT ont des capacités de traitement de signal vidéo et audio avec un micro MEMS intégré

![K210](https://github.com/anumby-source/developpement-voiture/blob/main/K210_python/K210.png)

module M1s utilisé dans le [Robot-à-commande-vocale-Mirza](https://github.com/anumby-source/developpement-voiture/wiki/Robot-%C3%A0-commande-vocale-Mirza)

![image](https://user-images.githubusercontent.com/90700891/227720083-b52fa390-45f4-46af-b2ef-dcd1d8f87603.png)

Réf : Utiliser un module économique et MicroPython pour créer rapidement des appareils auditifs et de vision basés sur l'IA [ici](https://www.digikey.ch/fr/articles/use-a-low-cost-module-micropython-ai-based-vision-hearing-devices)

## module M5

les modules M5stack très intégrés tiennent dans notre robot : en bleu la caméra K210 , en orange le module de communication esp32 avec l'interface logicielle et un écran de contrôle.

![M5](https://github.com/anumby-source/developpement-voiture/blob/main/K210_python/M5.png)

Le dépôt github contient des exemples de [détection de mouvement](https://github.com/m5stack/M5-ProductExampleCodes/tree/master/V_Function/Motion_Detect)

## autres modules 

D'autres solutions sont possibles comme une camera indépendante reliée en mode SPI sur un esp standard

Ici, un MAIXPY qui intègre un écran, un esp, un K210 

![image](https://user-images.githubusercontent.com/90700891/190608274-bee8ae6c-d55b-4f88-acfa-a0ad2ae656e2.png)


# logiciel 

![image](https://user-images.githubusercontent.com/90700891/229034119-e6f2f454-1f51-4ab7-95a9-de18038ce6c6.png)

Le traitement des images est maintenant bien avancé [Mathworks](https://www.digikey.ch/fr/articles/get-started-machine-learning-hardware-and-software)

## interface en Python sous arduino

![image](https://user-images.githubusercontent.com/90700891/190582440-c442aa0c-981f-42a7-84ff-cd68ed4934c3.png)

La caméra ou le module MAIX BIT avec caméra sont utilisés : brancher la caméra directement sur arduino pour avoir aussitôt l'interface python

![image](https://user-images.githubusercontent.com/90700891/190583219-5eb6eaba-645f-4499-b5e2-bd43c88059a8.png)

## interface en Python sous Thonny

Thonny est pratique pour dialoguer en Python : penser à remplir le numéro de port

![image](https://user-images.githubusercontent.com/90700891/190584706-d591b7c7-5cb5-4ae4-b0b1-d5ce47828196.png)

## logiciel en python sous Linux

prendre la dernière version de maixpy chez le fabricant ; j'ai installé pour le mode d'emploi maixpy-ide-linux-x86_64-0.2.5-installer-archive.7z sur le site https://wiki.sipeed.com/soft/maixpy/en/get_started/env_maixpyide.html

![image](https://user-images.githubusercontent.com/90700891/190367371-a77ab401-1be9-469c-b82f-d171cdda664e.png)

l'installation sous Linux peut demander d'installer l'utilitaire pip

sudo apt-get install pip

La fenêtre s'ouvre 

![image](https://user-images.githubusercontent.com/90700891/190368208-fc8c6b04-4750-423a-9b7e-2161a350dfd5.png)

Brancher votre camera et lancer la connexion : icône verte avec la chaîne brisée

![image](https://user-images.githubusercontent.com/90700891/190368525-ef162ebf-8840-432b-8a32-d5bf3ffc8812.png)

puis lancer le logiciel : icône verte en triangle

![image](https://user-images.githubusercontent.com/90700891/190368626-3774787b-6d47-4160-95cf-ec0bf737b3d4.png)

Vous pouvez maintenant vous voir !

![image](https://user-images.githubusercontent.com/90700891/190368944-634063aa-3e19-4cb0-9124-e4dd36489e1b.png)


## interface logicielle en scratch

Amusez vous à remplir la boucle :

![M5](https://github.com/anumby-source/developpement-voiture/blob/main/voiture-camera/M5.png)

Le logiciel est utilisable en ligne sur [m5stack](https://flow.m5stack.com/)



# références

ici le [code](https://github.com/anumby-source/developpement-voiture/tree/main/K210_python) du développement en python pour une voiture multifonction d'algorithmes de vision

[yolo](https://github.com/anumby-source/developpement-voiture/blob/main/K210_python/yolo.py) “You Only Look Once” : reconnaissance automatique d’images en machine learning, avec Yolo, Python et Tensorflow

[détection-de-visage](https://github.com/anumby-source/developpement-voiture/blob/main/K210_python/face.py) : pensez à télécharger le modèle face_model_at_0x300000.kfpkg avec l'utilitaire du constructeur (kflash_gui)

[reconnaissance-automatique-dimages-en-machine-learning-avec-yolo-python-et-tensorflow](https://nxt-marketing.com/ia/reconnaissance-automatique-dimages-en-machine-learning-avec-yolo-python-et-tensorflow/)

[Parking Space Detection in OpenCV](https://olgarose.github.io/ParkingLot/)


1. [Projet Anumby](https://github.com/anumby-source/developpement-voiture/wiki)
1. [Cas d'utilisation pour le développement logiciel](https://github.com/anumby-source/developpement-voiture/wiki/D%C3%A9veloppement-logiciel)
1. [Robot Service Jeunesse 2023](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)
1. [Robot coloré à ultrason Festisol 2022](https://github.com/arnaudrco/festisol/wiki/Festisol-2022)
1. [Robot Service Jeunesse 2022](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki)
1. [Robot tournesol Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
1. [Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)
1. [Electronique du kit 2021](https://github.com/anumby-source/developpement-voiture/wiki/3-Modeles-d'%C3%A9lectronique-de-voiture)
1. [Connectique du kit](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki/Connectique-des-capteurs#capteur-ultrason-avec-led-multicolore)

[Proto 204](https://github.com/arnaudrco/exemples/wiki/Proto-204)
