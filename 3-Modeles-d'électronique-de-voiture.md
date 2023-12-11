8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  

![image](https://github.com/arnaudrco/visio/assets/90700891/6c3d7d96-5ff9-4ac5-911c-82b24738ee91)

Site Anumby [ici](https://www.anumby.org/micropython-sur-esp/) Environnement IA [ici](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python) TP sur esp [ici](https://github.com/arnaudrco/CROUS-micro-python/wiki) TP sur Raspberry PICO [ici](https://github.com/anumby-source/raspberry-pico/wiki) cours micro python de Chris [ici](https://github.com/arnaudrco/CROUS-micro-python/blob/main/microPython-2.pptx)

Nous avons regardé différents modèles d'électronique pour la voiture-robot

les branchements sont disponibles  [ici](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki/Connectique-des-capteurs#capteur-ultrason-avec-led-multicolore)


# kit de base 

Nous utilisons le support "shield L293D" avec un esp 8266
ce modèle sert pour la voiture avec ultrason 

![support pour l'électronique des moteurs L293 ](https://github.com/anumby-source/developpement-voiture/blob/main/kit.png)

Le support est très pratique 

* 2 prises d'alimentation en jaune ( camera + ultrason )
* 8 données dont 4 en rouge servent pour commander le moteur ( D1 à D4 )
* 2 entrées analogiques ( cellule solaire )
* 1 interrupteur POWER

![support pour l'électronique des moteurs L293 ](https://github.com/anumby-source/developpement-voiture/blob/main/voiture-camera/pinout.png)

Le module esp avec les entrées/sorties D1 à D8 que nous utilisons :

![esp8266](https://github.com/anumby-source/developpement-voiture/blob/main/esp-ultrason/esp8266.png)

Nous avons branché 2 cellules solaires avec un connecteur horizontal

![solaire](https://github.com/anumby-source/RobotServiceJeunesse2022/blob/main/connecteur-solaire.png)

Nous avons branché un capteur à ultrason avec un connecteur vertical

![ultrason](https://github.com/anumby-source/RobotServiceJeunesse2022/blob/main/connecteur-ultrason.png)

Sur le support nous pouvons brancher des servo-moteurs pour commander le mouvement d'une caméra

![pan-tilt](https://github.com/anumby-source/developpement-voiture/blob/main/pan-tilt.png)

Démo servomoteur : commandez un servomoteur pour une grue ou orienter une webcam sur votre robot

[![servomoteur pour le châssis voiture](https://github.com/arnaudrco/visio/blob/main/servo.png)](https://user-images.githubusercontent.com/90700891/156402292-697312b3-5815-46db-a0f9-fc1f832c97cc.mp4 "servomoteur pour le châssis voiture")

Sur les 8 données, 4 servent pour commander le moteur ( D1 à D4 ), et nous pouvons utiliser les autres pour commander d'autres modules :  amplificateur pour 2 autres moteurs L298 pour actionner une grue de jouet, ou des entrées pour d'autres [capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)

![l298](https://user-images.githubusercontent.com/90700891/156392381-5b2c2a66-36c1-4359-bf46-7a4571b0a055.png)

Essayez les transistors de puissance (MOSFET) si vous voulez alimenter une lampe ou un mettre en route un moteur

![IRFZ44](https://user-images.githubusercontent.com/90700891/156397244-41fe732b-15b9-498d-b7f8-b292f4cc4a9b.png)

# kit avec esp 32 munie d'une caméra  

![pan-tilt](https://github.com/anumby-source/developpement-voiture/blob/main/voiture-camera/esp32.png)

certains modèles esp32 intégrent directement une caméra ( modèle esp32 cam ) 
shield L293D + esp 32 : nous devons adapter le support esp8266 pour le support esp32 (PCB à faire )
il permet de faire de l'identification + reconnaissance IA
(UI à faire )


# kit mixte avec des calculateurs plus puissants

shield L293D + esp8266 + esp 32 + K210 + raspberry PI  ...  : de plus en plus de puissance de calcul 

![multifonction ](https://github.com/anumby-source/developpement-voiture/blob/main/multifonction.png)

Guide pour [servomoteurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)

Les [Montages](https://github.com/anumby-source/jouets/wiki/Montages) ou les 
[jouets](https://github.com/anumby-source/jouets/wiki) sont réalisés en quelques clics en ajoutant un [Processeur](https://github.com/anumby-source/raspberry-pico/wiki#s%C3%A9ances-crous) un  [afficheur](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs#%C3%A9cran-nokia-5110) des [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs) des [servomoteurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)

1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
1. [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
1. [Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
1. [Processeur](https://github.com/anumby-source/raspberry-pico/wiki#s%C3%A9ances-crous)
1. [servomoteurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)

Pages connexes

* [Animation jardin solaire 2023](https://github.com/arnaudrco/festisol/wiki/Animation-Panneaux-solaires)
* [Transmission-des-savoirs](https://github.com/arnaudrco/visio/wiki/Transmission-des-savoirs)
* [Atelier Bois](https://github.com/arnaudrco/exemples/wiki/Atelier-Bois)
* [Atelier numérique](https://github.com/arnaudrco/exemples/wiki/Atelier-num%C3%A9rique)
* [Atelier soudure brasure](https://github.com/arnaudrco/exemples/wiki/Atelier-soudure---brasure)
* [Atelier textile](https://github.com/arnaudrco/exemples/wiki/Atelier-Textile)
* [Batterie](https://github.com/arnaudrco/exemples/wiki/Atelier-Batterie)
* [Poulailler](https://github.com/arnaudrco/exemples/wiki/Poulailler)
* [Eolienne](    https://github.com/arnaudrco/exemples/wiki/Eolienne)
* [Plusieurs-panneaux-solaires](    https://github.com/arnaudrco/exemples/wiki/Plusieurs-panneaux-solaires)

[Proto 204](https://github.com/arnaudrco/exemples/wiki/Proto-204)
