Le développement sur le coeur faible consommation ULP d'un esp32 pour des applications spéciales

![ulp](https://github.com/anumby-source/developpement-voiture/blob/main/ulp.png)

# utilisation pour un réveil par un message GSM

SMS reçu par GSM

Principe

l’ULP est réveillé périodiquement par un timer ( toutes les 100 ms dans mon cas), fait son job et si besoin émet un signal vers le processeur principal puis se rendort.

Si le processeur principal est actif il doit gérer une interruption venant de l’ULP avec quelques infos passée dans la mémoire partagée.

Si le processeur principal est en deepsleep, il est réveillé et il doit  identifier l’origine du réveil et traiter avec les quelques infos passée dans la mémoire partagée.

 

Dans mon cas l’ULP fait deux choses

-          Surveiller le passage à l’état bas d’une pin (signalement par le modem GSM de l’arrivée d’un SMS)

-          Signaler l’état bas d’une pin pendant N cycles (N défini par proc principal)(par ex 450 * 100 ms = 45 s)

 

Pour l’installation de l’environnement ad hoc , j’ai utilisé ce lien : https://github.com/duff2013/ulptool

 
Pour les raisons suivantes :

-          Souhait de mettre l’ESP32 en deepsleep quand il n’a rien à faire, pas pour des pb de consommation mais pour éviter des plantages par « vieillissement du code »

-          Signalement de l’arrivée des SMS par niveau bas imposé par le modem et config matérielle ( TTGO  …)

-          Souhait de réagir sur le changement d’état d’une autre pin (au moins) pour surveiller l’environnement

-          Les fonctionnalités dispo pour la sortie du deepsleep sont : une pin parmi N à l’état haut ou,  N pins toutes à l’état bas : pas souple dans ce dernier cas imposé par le modem GSM 

 