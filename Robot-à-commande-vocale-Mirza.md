Robot à commande vocale Mirza [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/)
1. [Projet Anumby](https://github.com/anumby-source/developpement-voiture/wiki)
1. [Cas d'utilisation pour le développement logiciel](https://github.com/anumby-source/developpement-voiture/wiki/D%C3%A9veloppement-logiciel)
1. [Développement-IA-en-python](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python)
1. [Robot Service Jeunesse 2023](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)
* [Electronique-de-commande IR](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki/%C3%A9lectronique-de-commande)
* [Robot Caméléon](https://github.com/arnaudrco/exemples/wiki/Cam%C3%A9l%C3%A9on)
* [Commande vocale Mirza](https://github.com/anumby-source/developpement-voiture/wiki/Robot-%C3%A0-commande-vocale-Mirza)
* [Robot avec traitement d'images](https://github.com/arnaudrco/exemples/wiki/Robot-traitement-d'images-%C3%A0-r%C3%A9seau-de-neurones)
1. [Robot coloré à ultrason Festisol 2022](https://github.com/arnaudrco/festisol/wiki/Festisol-2022)
1. [Robot Service Jeunesse 2022](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki)
1. [Robot tournesol Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
1. [Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)
1. [Electronique du kit 2021](https://github.com/anumby-source/developpement-voiture/wiki/3-Modeles-d'%C3%A9lectronique-de-voiture)
1. [Connectique du kit](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki/Connectique-des-capteurs#capteur-ultrason-avec-led-multicolore)

# Robot à commande vocale 

Les documentations des modules sont souvent indigentes ; j'ai commencé à réaliser les exemples fournis par les constructeurs ; Mirza dans la chanson de Nino Ferrer ne répondait pas toujours : amusons nous à ajouter une commande vocale à notre robot 

https://github.com/espressif/esp-sr avec un exemple de code [ICI](https://github.com/anumby-source/developpement-voiture/blob/main/esp-sr/esp-sr.ino) le tableau contenant les commandes est sr_commands :

    { 0, "Turn on the light", "TkN nN jc LiT"},
    { 0, "Switch on the light", "SWgp nN jc LiT"},
    { 1, "Turn off the light", "TkN eF jc LiT"},
    { 1, "Switch off the light", "SWgp eF jc LiT"},
    { 1, "Go dark", "Gb DnRK"},
    { 2, "Start fan", "STnRT FaN"},
    { 3, "Stop fan", "STnP FaN"},

Avec un ESP32 ou un ESP32-S3, le mot clé "Hi Lexin" est reconnu pour réveiller l'automate

![image](https://user-images.githubusercontent.com/90700891/224538308-7c90bd39-564d-4a01-ad53-2533cc00f194.png)

avec les modules esp32 M5 

https://www.hackster.io/tinkerdoodle/deep-learning-speech-commands-recognition-on-esp32-b85c28

![image](https://user-images.githubusercontent.com/90700891/224380519-c963509c-dfe3-409a-a812-d5aa2b52dde7.png)

Deep Learning Speech Commands Recognition avec un ESP32

# Robot à commande vocale K210 sous environnement arduino

J'ai utilisé la bibliothèque Maix-SpeechRecognizer et testé les exemples 

https://github.com/anumby-source/developpement-voiture/blob/main/K210_python/Maix-SpeechRecognizer-master.zip

![image](https://user-images.githubusercontent.com/90700891/226360288-f8058d2d-9757-4abd-8a6a-bab39e7097d6.png)

# Robot à commande vocale à base esp

il existe des nouvelles versions espcam avec des instructions neuronales et un microphone avec la version esp32 s3 : pour un robot "mirza" qui répond à des commandes vocales : cela devient possible avec une puissance de calcul réduite et les instructions neuronales

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/ea1a030f-0bb5-46be-aa66-d6cc5673c77d)

# Robot à commande vocale à base Maixduino

Il faut maîtriser platformio mais je peux allumer une lampe en rouge, bleu ou vert avec le micro en langue anglaise avec les modules M1 dock (BL808) et Maixduino (K210) ou enregistrer mes propres commandes en français

https://github.com/Technica-Corporation/Speech_Recognition-Maixduino

* Clearing your Throat: Nothing
* Red:     Change LCD display RED
* Green:   Change LCD display GREEN
* Blue:    Change LCD display BLUE
* Cyan:    Change LCD display CYAN
* Magenta: Change LCD display MAGENTA
* Yellow:  Change LCD display YELLOW

# Robot à commande vocale programmé en Python

Alphabet : lettre A B C D 

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/03479799-e973-446d-a3b5-5592991612ea)


Maix Bit ; la documentation est chinoise ; vidéo impressionnante

https://www.bilibili.com/video/BV1oz4y1C7yE/?spm_id_from=autoNext

### pour reconnaître des mots isolés

https://github.com/sipeed/sipeed_wiki/blob/main/docs/soft/maixpy/en/course/speech/recognizer_mfcc.md

###  reconnaître avec un réseau neuronal

modèle acoustique [ICI](https://github.com/anumby-source/developpement-voiture/blob/main/maix_asr_2900k_0x500000.kmodel)

Le modèle est enregistré avec l'utilitaire kflash. Il faut remplacer 0x000000 par 0x500000 pour le modèle neuronal

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/16b8c2f1-2552-4d5c-b8a5-9dfac58c05d4)

une fois enregistré 

![Capture d’écran 2024-05-17 171530](https://github.com/anumby-source/developpement-voiture/assets/90700891/757926e1-5de4-4033-b0f4-3c8716b2fc5e)

https://github.com/sipeed/sipeed_wiki/blob/main/docs/soft/maixpy/en/course/speech/recognizer_cnn.md


Liste des ateliers [ici](https://github.com/arnaudrco/exemples/wiki/Proto-204)