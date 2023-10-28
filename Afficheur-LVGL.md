8 dépôts github : [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) arnaudrco : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

![image](https://github.com/arnaudrco/visio/assets/90700891/6c3d7d96-5ff9-4ac5-911c-82b24738ee91)

# LVGL avec Tasmota

Essai lvgl ; Tasmota est un outil de domotique très pratique ; avec un écran TTGO

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/acb60d8c-6f21-4acd-8516-7cce4f16a82e)

C'est magique ; je connecte un module esp sur la prise USB ; sur un explorateur type chromium, j'ai enregistré le logiciel TASMOTA avec l'adresse 

    https://arendst.github.io/Tasmota-firmware/

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/4a67edc0-b98e-4b9d-8f60-1d845713702d)

Tous les afficheurs ne sont pas encore installé ; j'ai essayé avec T Display 

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/efe81822-5879-427f-8f65-bffe38589f89)

## références

1. https://github.com/arnaudrco/exemples/wiki/Domotique#tasmota

1. tuto Tasmota [try-a-lvgl-demo-app](https://tasmota.github.io/docs/LVGL_in_10_minutes/#try-a-lvgl-demo-app)

code [autoexec.bep](https://github.com/anumby-source/developpement-voiture/blob/main/T-display/autoexec.be)

# une interface standardisée

je suis perdu dans la multitude des interfaces des affichages ; pour chaque nouvel écran il faudrait pratiquement trouver un nouveau programme pour [Les-afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
; l'avantage d'avoir un écran avec une interface standardisée LVGL est de séparer l'interface visuelle/tactile du projet proprement dit


![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/011140aa-2d89-434e-a61b-03507b9ad231)

# des maquettes

Michel utilise des dongles OBD2 pour lire les infos de consommation de la voiture : un écran LVGL sans smartphone allumé en permanence donne le même résultat

https://github.com/arnaudrco/exemples/wiki/Voiture#sonde-esp32-obd2

# un simulateur sous micropython

j'ai mis micropython avec Thonny 

pour le tester je peux même l'essayer avec le simulateur 

https://github.com/lvgl/lv_micropython

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/cbf3daf0-8c7b-4182-ab1d-dcbeab1fd53f)


# références

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/5dca9cfa-3c8d-45a7-a7d7-2258aeb1cd78)

code de test https://github.com/anumby-source/developpement-voiture/blob/main/sunton/sunton.ino

le modèle a été corrigé pour une puce ST7789

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/e5fad321-3c84-4a4d-8756-8839a29299b5)

document constructeur [ESP32_2.8_inch_240x320](https://wiki.makerfabs.com/Sunton_ESP32_2.8_inch_240x320_TFT_with_Touch.html) 

pages connexes :
1. [Afficheurs-autonomes](https://github.com/anumby-source/developpement-voiture/wiki/Afficheurs-autonomes)
1. [Les-afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
1. [Robot coloré à ultrason Festisol 2022](https://github.com/arnaudrco/festisol/wiki/Festisol-2022)
1. [Projet Anumby](#developpement-voiture)
1. [développement logiciel voiture](https://github.com/anumby-source/developpement-voiture/wiki/D%C3%A9veloppement-logiciel)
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