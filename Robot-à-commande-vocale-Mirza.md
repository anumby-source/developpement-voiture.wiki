1. [Projet Anumby](https://github.com/anumby-source/developpement-voiture/wiki)
1. [Cas d'utilisation pour le développement logiciel](https://github.com/anumby-source/developpement-voiture/wiki/D%C3%A9veloppement-logiciel)
1. [Développement-IA-en-python](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python)
1. [Robot Service Jeunesse 2023](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)
* [Electronique-de-commande IR](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki/%C3%A9lectronique-de-commande)
* [Robot Caméléon](https://github.com/arnaudrco/exemples/wiki/Cam%C3%A9l%C3%A9on)
* [Commande vocale Mirza](https://github.com/anumby-source/developpement-voiture/wiki/Robot-%C3%A0-commande-vocale-Mirza)
1. [Robot coloré à ultrason Festisol 2022](https://github.com/arnaudrco/festisol/wiki/Festisol-2022)
1. [Robot Service Jeunesse 2022](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki)
1. [Robot tournesol Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
1. [Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)
1. [Electronique du kit 2021](https://github.com/anumby-source/developpement-voiture/wiki/3-Modeles-d'%C3%A9lectronique-de-voiture)
1. [Connectique du kit](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki/Connectique-des-capteurs#capteur-ultrason-avec-led-multicolore)

# Robot à commande vocale 

Mirza dans la chanson de Nino Ferrer ne répondait pas toujours ; amusons nous à ajouter une commande vocale à notre robot 

https://github.com/espressif/esp-sr

Avec un ESP32 ou un ESP32-S3, le mot clé "Hi Lexin" est reconnu pour réveiller l'automate

![image](https://user-images.githubusercontent.com/90700891/224538308-7c90bd39-564d-4a01-ad53-2533cc00f194.png)

avec les modules esp32 M5 

https://www.hackster.io/tinkerdoodle/deep-learning-speech-commands-recognition-on-esp32-b85c28

![image](https://user-images.githubusercontent.com/90700891/224380519-c963509c-dfe3-409a-a812-d5aa2b52dde7.png)

Deep Learning Speech Commands Recognition avec un ESP32

# Robot à commande vocale K210

J'ai utilisé la bibliothèque Maix-SpeechRecognizer et testé les exemples 

https://github.com/anumby-source/developpement-voiture/blob/main/K210_python/Maix-SpeechRecognizer-master.zip

![image](https://user-images.githubusercontent.com/90700891/226360288-f8058d2d-9757-4abd-8a6a-bab39e7097d6.png)


# Robot à réseau de neurones

## réseau de neurones

Le code du programme de reconnaissance de formes du Robot Service Jeunesse 2023 est [ici](https://github.com/anumby-source/RobotServiceJeunesse2023/blob/main/MasterMind/formes.py)

![image](https://user-images.githubusercontent.com/90700891/225354602-321ee792-e8e4-466e-bd4d-c00241e9d30f.png)

Présentation de Chris [ici](https://github.com/anumby-source/RobotServiceJeunesse2023/blob/main/Pr%C3%A9senations/Apprentissage%20neuronal.pdf)

## performances

Extraite du site https://qengineering.eu/deep-learning-with-raspberry-pi-and-alternatives.html

Raspberry Pi 4 B 4x Cortex-A72 CPU VideoCore VI GPU
**32 GFLOPS**

Sipeed Maix Go 2x RISC-V 64-bit CPU 800 MHz - 8 MB 
**0,5 TOPS**

Intel Neural Stick 2 Intel Movidius Myriad X 16 SHAVE cores
**1 TOPS**

Orange Pi AI Stick Lite Lightspeeur NPU
**2.8 TOPS**


Documentation Sipeed Maix M1s [ici](https://wiki.sipeed.com/hardware/en/maix/m1s/other/start.html)
![image](https://user-images.githubusercontent.com/90700891/225840590-3b1a0640-b95a-4407-8eb1-91449aa9591a.png)


Liste des ateliers [ici](https://github.com/arnaudrco/exemples/wiki/Proto-204)