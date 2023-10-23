8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

![image](https://github.com/arnaudrco/visio/assets/90700891/8075128c-4afc-41cb-9e03-9cc61efee443)

Les afficheurs ne sont pas simples à utiliser "tels quels" avec une multitude de fils à relier sur le contrôleur ; il faut ensuite trouver le bon programme et faire marcher quelques démos ; les kits "tout en un" avec un afficheur et un contrôleur intégré sont très pratiques et économiques avec des écrans en couleur ou en papier électronique ( e-paper )

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/e8efa448-9c5b-4859-95f2-cf92cb69e4ac)

# Afficheurs couleurs TFT

Code [Tetris](https://github.com/anumby-source/developpement-voiture/blob/main/T-display/TTgOTetris/TTgOTetris.ino)

Code pour avoir une console de jeux "snake" [ici](https://github.com/anumby-source/developpement-voiture/blob/main/T-display/ESP32_eSPI_snake/ESP32_eSPI_snake.ino)

Code Automate Cellulaire ( jeu de la vie ) [ici](https://github.com/anumby-source/developpement-voiture/blob/main/T-display/life/life.ino)

 Utilisation de modules autonomes T DISPLAY ( marque LILYGO TTGO ) avec afficheur  pour réaliser des console de jeux ou des écrans de contrôle 

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/0574ae96-7498-4ca0-b473-b163c2967b2b)

"Be sure to comment out the default "#include <User_Setup.h>" line of text in the User_Setup_Select.h file that you add the "#include <User_Setups/TTGO_T_Display.h>" line to. Keeping both lines will cause the screen settings to be incorrect. "

Pas facile à utiliser la première fois ; le site du constructeur n'est pas bavard ; en modifiant le fichier User_Setup_Select.h le programme de test constructeur marche !

    TFT_eSPI tft = TFT_eSPI(135, 240); 

code de test du constructeur pour l'afficheur T-display [ici](https://github.com/anumby-source/developpement-voiture/blob/main/T-display/T-display.ino) avec test des 2 boutons, voltage batterie, wifi

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/c596591f-cecc-47de-b8db-128ad37fb5ab)

En cours : une radio internet [ici](https://duino4projects.com/esp32-internet-radio-is-no-game/) 

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/f1511759-7d8c-4934-880f-b31454ab79c8)


# Encre électronique

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/81dd5c7a-1de9-48d7-85bc-06d0f1e0bfc7)

Affichage horloge [ici](https://wiki.dfrobot.com/e-Ink_Display_Module_for_ESP32_SKU_DFR0676)

Les écrans TFT ont besoin d'une alimentation permanente pour rester allumer ; lorsque l'information à lire ne change pas souvent c'est une perte d’énergie ; avec l'encre électronique il n'y a plus besoin de consommer sauf pour régénérer l'affichage !

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/c35cf298-f00b-4968-ac7e-692d472dbbff)

Code pour [e-paper-thermometer](https://www.hackster.io/nickthegreek82/esp32-e-paper-thermometer-b444b3#toc-step-6--the-code-of-the-project-5)

Encore une fois les constructeurs chinois ont des documentations difficiles  ; la difficulté est de trouver le nom du bon afficheur dans la bibliothèque  ; GxEPD2 ( avec la dernière mise à jour ) est une très bonne bibliothèque, particulièrement efficace et riche en modèles : avec un écran et un module esp32 intégré plus de fils ni de soudure !

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/ddf20973-cdd8-47ee-8cba-dfd92962d53a)

Code de test pour module [T5-epaper](https://github.com/anumby-source/developpement-voiture/blob/main/T5-epaper/T5-epaper.ino)

1. [Afficheur-papier-électronique](https://github.com/arnaudrco/exemples/wiki/Afficheur-papier-%C3%A9lectronique)


# test de l'écran sous arduino

Souvent des écrans sont complexes à programmer ; la bibliothèque LovyanGFX est bien pratique avec l'environnement arduino ; code pour TTGO [ici](https://github.com/anumby-source/developpement-voiture/blob/main/T-display/TFT_graphicstest_LGFX/TFT_graphicstest_LGFX.ino)

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/a70c7ff7-805c-4841-b6e5-6c3859cfc598)
1. [Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
1. [Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
1. [Processeur](https://github.com/anumby-source/raspberry-pico/wiki#s%C3%A9ances-crous)
1. [servomoteurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)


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