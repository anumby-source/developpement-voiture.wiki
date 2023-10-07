8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

![image](https://github.com/arnaudrco/visio/assets/90700891/8075128c-4afc-41cb-9e03-9cc61efee443)

Utilisation de modules autonomes avec afficheur  pour réaliser des console de jeux ou des écrans de contrôle 

# Afficheurs couleurs TFT

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/0574ae96-7498-4ca0-b473-b163c2967b2b)


Pas facile à utiliser la première fois ; le site du constructeur n'est pas bavard ; en modifiant le fichier User_Setup_Select.h le programme de test constructeur marche !

"Be sure to comment out the default "#include <User_Setup.h>" line of text in the User_Setup_Select.h file that you add the "#include <User_Setups/TTGO_T_Display.h>" line to. Keeping both lines will cause the screen settings to be incorrect. "

    TFT_eSPI tft = TFT_eSPI(135, 240); 

code pour l'afficheur T-display [ici](https://github.com/anumby-source/developpement-voiture/blob/main/T-display/T-display.ino)

# Encre électronique


![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/0655001e-e886-4efd-932e-892dfd9e14d7)

