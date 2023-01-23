Nous avons regardé différents modeles d'électronique pour la voiture-robot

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
