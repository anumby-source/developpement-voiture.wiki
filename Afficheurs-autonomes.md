Utilisation de modules autonomes avec afficheur  pour réaliser des console de jeux ou des écrans de contrôle 

# Afficheurs couleurs TFT

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/0574ae96-7498-4ca0-b473-b163c2967b2b)


Pas facile à utiliser la première fois ; le site du constructeur n'est pas bavard ; en modifiant le fichier User_Setup_Select.h le programme de test constructeur marche !

"Be sure to comment out the default "#include <User_Setup.h>" line of text in the User_Setup_Select.h file that you add the "#include <User_Setups/TTGO_T_Display.h>" line to. Keeping both lines will cause the screen settings to be incorrect. "

    TFT_eSPI tft = TFT_eSPI(135, 240); 

code pour l'afficheur T-display [ici](https://github.com/anumby-source/developpement-voiture/blob/main/T-display/T-display.ino)

# Encre électronique


![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/0655001e-e886-4efd-932e-892dfd9e14d7)

