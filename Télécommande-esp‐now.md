8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  Mots [clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s)

Pour les enfants, j'évite les écrans. Souvent une application à télécharger sur smartphone sert de télécommande. Comment réaliser une télécommande simple ? Exemple en utilisant un micro contrôleur esp et un joystck de jeu

Pas toujours facile de trouver la bonne documentation. Je recommande de lire avant les cours [CROUS](https://github.com/arnaudrco/CROUS-micro-python/wiki) ; j'ai remis quelques explications sommaires 

# Télécommande par wifi ( esp S2 )

<img width="223" height="199" alt="image" src="https://github.com/user-attachments/assets/948b0982-5e38-4a46-a3e4-61f393a27bdb" />

Montage de Gilles ; voici le montage de dessus

<img width="501" height="511" alt="image" src="https://github.com/user-attachments/assets/15ea7932-e89b-436f-a4b5-aa4961b5ee55" />

soudage PCB

<img width="503" height="501" alt="image" src="https://github.com/user-attachments/assets/8e57fd5b-ac69-4c12-9ae2-0e3722980dfa" />



# Télécommande avec affichage OLED

## esp32 C3

<img width="325" height="304" alt="image" src="https://github.com/user-attachments/assets/eaaaf0fd-445d-430b-b042-384b2ed999cd" />

Le code en python utilisant OLED est [ici](https://github.com/anumby-source/developpement-voiture/blob/main/mac.py)

<img width="699" height="644" alt="image" src="https://github.com/user-attachments/assets/0a7c3991-f689-42fc-9a55-40b1e5c60969" />

pour un ecran OLED , j'ai installé la bibliothèque SSD1306

<img width="516" height="260" alt="ssd" src="https://github.com/user-attachments/assets/6ab9a587-3775-4139-9801-f3610e22f1c2" />


## esp32 S3

La documentation n'est pas terrible ; j'ai trouvé une solution simple : aucun câble n'est nécessaire

<img width="735" height="644" alt="image" src="https://github.com/user-attachments/assets/5b5a837c-4922-42a8-8e74-f5432f15fe0d" />


les broches sont scl=1 et sda=2

<img width="424" height="168" alt="mac" src="https://github.com/user-attachments/assets/abeea2fe-05f2-4092-9500-73e10d8537b4" />



# Télécommande de voiture

<img width="373" height="293" alt="image" src="https://github.com/user-attachments/assets/e26e6714-132e-419e-aa29-515ea93fd977" />

https://github.com/anumby-source/RobotServiceJeunesse2025/wiki

https://github.com/anumby-source/RobotServiceJeunesse2025/tree/main/Gilles/telecommande

photo [CROUS](https://github.com/arnaudrco/CROUS-micro-python/wiki#affichage-sur-%C3%A9cran-oled)

# Test antenne 

les antennes des modules esp sont souvent fragiles ; des antennes [alternatives](https://peterneufeld.wordpress.com/2025/03/04/esp32-c3-supermini-antenna-modification/) existent

<img width="660" height="373" alt="image" src="https://github.com/user-attachments/assets/02518889-db83-4d02-a6f4-9f861859cfaa" />

# Réalisation de modules de communication


<img width="302" height="395" alt="image" src="https://github.com/user-attachments/assets/a38343ea-1293-4b9d-b55e-85f8baf9e831" />


https://docs.arduino.cc/tutorials/nano-esp32/esp-now/

<img width="747" height="376" alt="image" src="https://github.com/user-attachments/assets/8cc1af71-5d2f-4b73-bf1e-84656c02aa7a" />



# Télécommande de drone

https://github.com/gildeb/Drone-Anumby/blob/main/Micropython/telecommande_drone.py

    import network
    import espnow
    from machine import Pin, ADC
    from time import sleep_ms, ticks_ms
    from math import sqrt

# En langage C

## Émetteur


/*
  Rui Santos & Sara Santos - Random Nerd Tutorials
  Complete project details at https://RandomNerdTutorials.com/esp-now-esp32-arduino-ide/
  Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files.
  The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
*/

    #include <esp_now.h>
    #include <WiFi.h>

// REPLACE WITH YOUR RECEIVER MAC Address
uint8_t broadcastAddress[] = {0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF};

// Structure example to send data
// Must match the receiver structure
typedef struct struct_message {
  char a[32];
  int b;
  float c;
  bool d;
} struct_message;

// Create a struct_message called myData
struct_message myData;

esp_now_peer_info_t peerInfo;

// callback when data is sent
void OnDataSent(const uint8_t *mac_addr, esp_now_send_status_t status) {
  Serial.print("\r\nLast Packet Send Status:\t");
  Serial.println(status == ESP_NOW_SEND_SUCCESS ? "Delivery Success" : "Delivery Fail");
}
 
void setup() {
  // Init Serial Monitor
  Serial.begin(115200);
 
  // Set device as a Wi-Fi Station
  WiFi.mode(WIFI_STA);

  // Init ESP-NOW
  if (esp_now_init() != ESP_OK) {
    Serial.println("Error initializing ESP-NOW");
    return;
  }

  // Once ESPNow is successfully Init, we will register for Send CB to
  // get the status of Trasnmitted packet
  esp_now_register_send_cb(OnDataSent);
  
  // Register peer
  memcpy(peerInfo.peer_addr, broadcastAddress, 6);
  peerInfo.channel = 0;  
  peerInfo.encrypt = false;
  
  // Add peer        
  if (esp_now_add_peer(&peerInfo) != ESP_OK){
    Serial.println("Failed to add peer");
    return;
  }
}
 
void loop() {
  // Set values to send
  strcpy(myData.a, "THIS IS A CHAR");
  myData.b = random(1,20);
  myData.c = 1.2;
  myData.d = false;
  
  // Send message via ESP-NOW
  esp_err_t result = esp_now_send(broadcastAddress, (uint8_t *) &myData, sizeof(myData));
   
  if (result == ESP_OK) {
    Serial.println("Sent with success");
  }
  else {
    Serial.println("Error sending the data");
  }
  delay(2000);
}

## Recepteur


/* receiver
  Rui Santos & Sara Santos - Random Nerd Tutorials
  Complete project details at https://RandomNerdTutorials.com/esp-now-esp32-arduino-ide/  
  Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files.
  The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
*/

#include <esp_now.h>
#include <WiFi.h>

// Structure example to receive data
// Must match the sender structure
typedef struct struct_message {
    char a[32];
    int b;
    float c;
    bool d;
} struct_message;

// Create a struct_message called myData
struct_message myData;

// callback function that will be executed when data is received
void OnDataRecv(const uint8_t * mac, const uint8_t *incomingData, int len) {
  memcpy(&myData, incomingData, sizeof(myData));
  Serial.print("Bytes received: ");
  Serial.println(len);
  Serial.print("Char: ");
  Serial.println(myData.a);
  Serial.print("Int: ");
  Serial.println(myData.b);
  Serial.print("Float: ");
  Serial.println(myData.c);
  Serial.print("Bool: ");
  Serial.println(myData.d);
  Serial.println();
}
 
void setup() {
  // Initialize Serial Monitor
  Serial.begin(115200);
  
  // Set device as a Wi-Fi Station
  WiFi.mode(WIFI_STA);

  // Init ESP-NOW
  if (esp_now_init() != ESP_OK) {
    Serial.println("Error initializing ESP-NOW");
    return;
  }
  
  // Once ESPNow is successfully Init, we will register for recv CB to
  // get recv packer info
  esp_now_register_recv_cb(esp_now_recv_cb_t(OnDataRecv));
}
 
void loop() {

}

# Références

[télécommande vocale](https://github.com/anumby-source/developpement-voiture/wiki/Robot-%C3%A0-commande-vocale-Mirza)

[télécommande IR](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR)

[diverses](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR)
