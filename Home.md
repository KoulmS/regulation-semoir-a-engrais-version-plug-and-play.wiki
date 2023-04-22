bienvenue
 regulation-semoir-a-engrais-version-plug-and-play wiki!

ou trouver les composants

la carte arduino uno sur le site officiel:

https://store.arduino.cc/products/arduino-uno-rev3?gclid=CjwKCAjw6IiiBhAOEiwALNqncYHTMuQKUnF4elb7x7bVcCzWufIBqmTyWv6YzYBOQ2q_6opxIhC0rxoC7bkQAvD_BwE

le shield pour connecter le gps et le potentiomètre:

https://www.gotronic.fr/art-module-grove-base-shield-103030000-19068.htm

ou

https://fr.rs-online.com/web/p/shields-pour-arduino/1743233?cm_mmc=FR-PLA-DS3A-_-google-_-CSS_PLA_FR_FR_Fallback+(July2021)-_-Catch+All+Ad+Group-_-1743233&matchtype=&pla-293946777986&gclid=EAIaIQobChMIhcHrw8O6_gIVFCwGAB28Hw7EEAQYASABEgK1CvD_BwE&gclsrc=aw.ds

la carte et l' antenne gps sim 28:

https://fr.rs-online.com/web/p/modules-gnss-et-gps/1793714?cm_mmc=FR-PLA-DS3A-_-google-_-CSS_FR_FR_Semi-conducteurs_Whoop-_-(FR:Whoop!)+Modules+GNSS+et+GPS-_-1793714&matchtype=&pla-333680702070&gclid=EAIaIQobChMI6-r9h_-9_gIVhOvtCh3MKQiJEAQYAiABEgIiiPD_BwE&gclsrc=aw.ds

ou

https://www.reichelt.com/fr/fr/arduino-grove-gps-sim28-grv-gps-p191289.html

l' écran lcd : 

https://www.e44.com/kits-modules/arduino/module-lcd-clavier-arduino-lcd1602-VMA203.html


Vous n' avez plus qu' a emboîter le tout mettre le code dans l' Arduino et c' est partie

 ****le code****
/*
  Sketch : pour une version plug and play
  Description : commande de distributeur d' engrais localisé entrainé par un moteur 12 v via une carte citron md10pot en fonction de l' avancement
                lu par le module GPS sim28 avec un Arduino uno
  Création : Koulm Stephan 06/04/2023
*/

// Insertion bibliothèque TinyGPS
#include <TinyGPS++.h>

// Déclaration des variables pour le GPS
char data;
double latitude;
double longitude;
double alt; //altitude
double vitesse;
unsigned long nbre_sat;

// Création de l'objet GPS
TinyGPSPlus gps;

// Déclaration des variables pour la liaison série entre Arduno UNO et GPS et de la sortie vers la carte md10
#define RX 2 // Affectation des broches pour la liaison série logicielle
#define TX 3 // de l'Arduino 
#define pinouestbrancherpwm1 11 // intensité haut bas La LED (du moteur aussi) sera quant à elle branchée sur la sortie D5 de l'Arduino Nano (attention : toutes les sorties ne permettent pas de générer un signal PWM)


#include <SoftwareSerial.h> // Insertion de la bibliothèque serie logicielle
SoftwareSerial GPS(RX, TX); // Création de l'objet GPS pour la liaison série
// entre l'Arduino et le module GPS

#include <LiquidCrystal.h>// Insertion de la bibliothèque LCD Keypad Shield
// Création de l'objet lcd (avec les différents ports numériques qu'il utilise)
LiquidCrystal lcd(8, 9, 4, 5, 6, 7);
// creation des Variables pour reglage de dosage et securité de relevage
int valeurpotar;        // Variable qui contiendra la valeur du potentiometre à générer pour calculer les kgha
int valeurSignalPwm1;  // Variable qui contiendra la valeur du rapport cyclique du signal PWM à générer pour faire tourner le moteur
int kgha        = 0;   // Variable qui contiendra le dosage en kilo/ha
int potar       = A4;  //selectionne le pin entrée du potentiometre
int comptage;          // valeur d' attente d' affichage pour eclaircire le lcd
int etarelevage;        // Variable qui contiendra l'etat du relevage
int relevage    = A3;  //selectionne le pin entrée du capteur de relevage
int produitvitkg;  //sera la valeur du produit de la vitesse par les kilo

void setup() {
  //Initialisation des liaisons série

  pinMode(pinouestbrancherpwm1, OUTPUT);//la pin est defini en sortie
  produitvitkg = 0;                     // les valeurs de depart debute a zero
  etarelevage = 0;
  valeurSignalPwm1 = 0;
  comptage = 0;
  GPS.begin(9600);    // initialisation de la liaison série du GPS pour reception données
  Serial.begin(9600);
  Serial.println("Initialisation liaisons series");//message
  lcd.begin(16, 2);              // Démarrage de l'écran
  lcd.setCursor(0, 0);           // Positionnement du curseur au début
  lcd.print("Initialisation"); // Message
  lcd.setCursor(0, 1);           // Positionnement du curseur au débutdeuxieme ligne
  lcd.print("liaisons series"); // Message
}

void loop() {
  while (GPS.available()) {//des que le gps est viable
    data = GPS.read();     //lire les données du gps

    Serial.print(data);    //afficher les données du gps
    gps.encode(data);      //encoder les données pour les rendre utilisable

    if (gps.location.isUpdated()) // si la localisation gps est adapté
    {
      latitude = gps.location.lat(); //definir les données dans la valeur attribué
      longitude = gps.location.lng();
      alt = gps.altitude.meters();
      vitesse = gps.speed.kmph();
      nbre_sat = gps.satellites.value();

      Serial.print("Vitesse (km/h)="); Serial.println(vitesse);//afficher les données derriére le message et passer a la ligne
      Serial.print("Nbre de satellites="); Serial.println(nbre_sat);
      Serial.print("comptage"); Serial.println(comptage);

      comptage ++;//sert a activer la majoriter des fonctions d' affichage seulement une fois de temps en temps pour que l' ecran lcd reste bien lisible
      etarelevage = analogRead(relevage); //lire l' etat du relevage read
      Serial.print("etat du relevage"); Serial.println(etarelevage);

      if (vitesse > 1.80 )// si la vitesse depasse 1.8 km/h
      {
        if (etarelevage > 850) //si le relevage est baisser
        {
          produitvitkg = kgha * vitesse;//faire le produit de kg/ha par la vitesse
          valeurSignalPwm1 = map(produitvitkg, 1, 4500, 20, 255);// map= Conversion tension-> rapport cyclique
          //il faut convertir les mesures vitesse*kgha en valeur 0-255 pwm pour la carte MD10
          analogWrite(pinouestbrancherpwm1, valeurSignalPwm1);     //envoie la valeur pwm convertie vers la carte MD10
          lcd.setCursor(0, 1);           // Positionnement du curseur début de ligne 1
          lcd.print(vitesse);            // affiche la vitesse
          lcd.setCursor(9, 1);           // positione le curseur au 9 de la ligne 1
          lcd.print(valeurSignalPwm1);   // affiche la vitesse
        }
        else                                                        //si non
        {
          analogWrite(pinouestbrancherpwm1, 0);                    //ramene la valeur pwm donc le moteur a 0
          lcd.setCursor(9, 1);
          lcd.print(valeurSignalPwm1);
        }

      }
      else                                                        //si non
      {
        analogWrite(pinouestbrancherpwm1, 0);                    //ramene la valeur pwm donc le moteur a 0
        lcd.setCursor(9, 1);
        lcd.print(valeurSignalPwm1);
      }
      if (comptage > 10 )
      {


        valeurpotar = analogRead(potar);// lire la valeur depuis le potentiometre
        kgha = map(valeurpotar, 0, 250, 30, 3000);//transforme la valeurpotar en kg

        lcd.clear();
        lcd.setCursor(0, 0);
        lcd.print("vit  sat pwm kg");
        lcd.setCursor(5, 1);
        lcd.print(nbre_sat);
        lcd.setCursor(0, 1);
        lcd.print(vitesse);
        lcd.setCursor(9, 1);
        lcd.print(valeurSignalPwm1);
        lcd.setCursor(13, 1);
        lcd.print(kgha);
        comptage = 0;    // remise a zero du compteur
      }
    }
  }
}

