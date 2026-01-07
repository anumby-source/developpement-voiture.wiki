8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

# [Banc-de-test](https://github.com/arnaudrco/exemples/wiki/Banc-de-test)

# [architecture](https://github.com/arnaudrco/exemples/wiki/Drone-architecture)   

Comment avoir une information fiable de l'orientation, des accélérations et une boussole ? J'ai réalisé un banc de test [code BNO ICI](https://github.com/anumby-source/developpement-voiture/blob/main/BNO/BNO.ino) ; les deux fils d'alimentation et les broches D1 et D2 sont à brancher (fil vert SCL et jaune pour SDA ) et cela marche !

<img width="844" height="617" alt="image" src="https://github.com/user-attachments/assets/3b725701-6ef7-4176-bcc3-ec1f6a0b3e53" />

il donne même tous les périphériques I2C connectés : 029 pour l'afficheur et 03C pour l'accéléromètre !

<img width="311" height="160" alt="Capture d’écran du 2025-12-28 16-01-33" src="https://github.com/user-attachments/assets/4c496216-38b0-454f-93d7-5fed71beff6d" />





Module 9 DoF basé sur un circuit BNO055 accéléromètre boussole gyroscope 

<img width="335" height="150" alt="image" src="https://github.com/user-attachments/assets/262ac52b-7228-41b1-8a98-2dd20d608efa" />

le circuit

<img width="495" height="398" alt="image" src="https://github.com/user-attachments/assets/29277ac1-2a9f-4f64-bf12-a1838a1e5bca" />


programme de test

https://github.com/arduino-libraries/BNO055/tree/master/examples/Basic

vue dessous

<img width="419" height="382" alt="image" src="https://github.com/user-attachments/assets/8799739f-8640-4a5c-a01e-b63020f6b839" />

Le circuit ne marche pas ; il fauder souder avec une goutte d'étain PS0 et PS1

<img width="435" height="284" alt="image" src="https://github.com/user-attachments/assets/e30d0b70-8195-46ff-973b-7fc31fe2b887" />

PS1	PS0	Functionality
* 0	0	Standard/Fast I2C Interface
* 0	1	HID over I2C
* 1	0	UART Interface
* 1	1	Reserved

## test adressse

https://github.com/arnaudrco/exemples/blob/main/scanner-i2c/scanner-i2c.ino

# Banc de test 

que faire si cela ne marche pas ? Comment fonctionne chacun des éléments ? la bibliothèque en C n'est pas toujours stable : voici un banc de test cette fois en micropython 

https://github.com/micropython-IMU/micropython-bno055/tree/master

l'adresse par défaut est 0x28 ; pour le modèle testé (suivant broche ADD) j'ai remplacé par 0X29

<img width="753" height="42" alt="image" src="https://github.com/user-attachments/assets/a42aa46f-d236-47ea-aec8-293611a27985" />

## données de sortie


     Orientation Absolue (Vecteur Euler, 100Hz). Données d'orientation trois axes basé sur une sphère de 360°. 
    Orientation Absolue (Quaternion, 100Hz) une sortie quaternion à 4 points. 
    Vecteur de vitesse angulaire - Angular Velocity Vector (100Hz) Trois axes de 'vitesse de rotation' en radian/seconde
     Vecteur d'accélération (100Hz). Trois axes de l'accélération (gravité + mouvement linéaire) en m/s^2
     Force du vecteur du champ magnétique (20Hz) Trois axes du champs magnétique relevé par le senseur, en micro Tesla (µT)
     Vecteur d'accélération linéaire (100Hz) Trois axes de données d'accélération linéaire (accélération moins la gravité) en m/s^2
     Vecteur de Gravité (100Hz) Le trois axes de l'accélération gravitationnelle (moins n'importe quel mouvement) en m/s^2
     Température (1Hz) température ambiante en degrés celsius


## Calibration

https://gps-pie.com/BNO055_config.htm



![gps_pie](https://github.com/user-attachments/assets/7948bd8c-ffc0-485e-8f38-13108a8189f2)

displayCalStatus affiche les 2 bits d'information des états 

<img width="433" height="116" alt="image" src="https://github.com/user-attachments/assets/53f7d2ba-f29f-496a-aeac-d1535a01b8c6" />

Il faut installer circuitpython. Pour atteindre la meilleure calibration

https://learn.adafruit.com/adafruit-bno055-absolute-orientation-sensor/bno055-sensor-calibration-circuitpython

* [Low-Tech](https://github.com/arnaudrco/visio/wiki/Low-Tech) dans le wiki  [Visio](https://github.com/arnaudrco/visio/wiki/Visio)
* [Animation jardin solaire 2023](https://github.com/arnaudrco/festisol/wiki/Animation-Panneaux-solaires) dans le wiki  [Festisol](https://github.com/arnaudrco/festisol/wiki)
* [Atelier Bois](https://github.com/arnaudrco/exemples/wiki/Atelier-Bois) dans le wiki [Proto](https://github.com/arnaudrco/exemples/wiki/Proto-204)
* [Atelier numérique](https://github.com/arnaudrco/exemples/wiki/Atelier-num%C3%A9rique)
* [Atelier soudure brasure](https://github.com/arnaudrco/exemples/wiki/Atelier-soudure---brasure)
* [Atelier textile](https://github.com/arnaudrco/exemples/wiki/Atelier-Textile)
* [Batterie](https://github.com/arnaudrco/exemples/wiki/Atelier-Batterie)

Pour aller plus loin sur les ateliers https://github.com/arnaudrco/exemples/wiki/Proto-204


