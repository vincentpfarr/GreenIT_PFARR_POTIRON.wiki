Welcome to the GreenIT_PFARR_POTIRON wiki!

1] Introduction

Dans le cadre de l’amélioration de la consommation énergétique de notre entreprise ainsi que de l’impact écologique dans le monde, il est nécessaire d’analyser les consommations de nos différents outils électriques.
Ce projet aura pour but de donner un aperçu des consommations énergétiques de notre cluster de serveurs Web, hébergés sur Raspberry PI. Notre ambition finale est de réduire leurs consommations énergétiques.
Nous travaillons en groupe de deux personnes du service informatique. 
POTIRON Baptiste
PFARR Vincent
Ce rapport sera une preuve de l’amélioration de notre impact environnemental.


2] Récupération de la puissance consommée en temps réel

Le but est de pouvoir analyser la consommation en temps réel du raspberry, pour ensuite effectuer des tests d'optimisation. Plusieurs méthodes de mesure sont possibles

Méthode 1 : 
A l’aide d’un câble USB composé d'une résistance de shunt relié sur les GPIO sur raspberry, nous alimentons le raspberry puis calculons l'intensité courant circulant dans le câble à l’aide d’un ampèremètre, puis un voltmètre branché en dérivation sur la résistance de shunt afin d'analyser la tension. Le but final étant d'obtenir la puissance en Watt, en effectuant la formule P=UI.

![](http://img15.hostingpics.net/pics/727959resistanceshunt.png)


Résultats : Mesures faussées car la résistance de shunt était abimée. 


Méthode 2 : 

Comme la méthode 1, il est possible de relier un Arduino et un Raspberry pour que l'arduino calcule la consommation en temps réel du raspberry. Avec la loi U=RI, nous avons pu créer un bout de code exécuté par l'arduino pour calculer. Le code est noté dans le dépôt : "arduino.c". 

![](http://img15.hostingpics.net/pics/550108arduino.png)

Résultats : L'arduino donnait des valeurs faussées car la résistance de shunt était abimée. 

Méthode 3 : 
Nous pouvons utiliser un testeur de port USB, et récupérer la puissance toutes les secondes afin de tracer une courbe de consommation. Ce type de matériel coûte de 6 à 8€. 

![](http://img15.hostingpics.net/pics/426357testeur.png)

Source : http://www.framboise314.fr/jai-teste-pour-vous-un-testeur-de-port-usb/

S’en procurer : http://www.ebay.fr/itm/0-3A-OLED-USB-Charger-Capacity-power-Current-Voltage-Detector-Tester-Meter-Case-/281430306088?hash=item41868dad28:g:~oQAAOSwpDdVZH-F


Méthode 4 : 
A l'aide d'un générateur de tension, nous alimentons le raspberry et voyons la puissance consommée en temps réel. Nous pouvons donc ainsi optimiser le rasperry et relever la consommation. 


Méthode d'optimisation du Raspberry

Pour optimiser la consommation du raspberry, plusieurs options sont possibles : 

- Désactiver le port HDMI
- undercloaker la fréquence du CPU 
- Définir des paliers min et max de fréquence du CPU
- Réduire la RAM fourni au CPU
- Réduire la RAM consommée pour la vidéo(~-20mA)
- Enlever le câble ethernet (~-20mA)

Plusieurs de ces paramètres sont à inclure dans le fichier config.txt du raspberry. 

`force_turbo=0	`
`arm_freq_min=200	`
`core_freq_min=100	`
`sdram_freq_min=100	`
`over_voltage_min=0	`

Pour les tests, le raspberry sera alimenté par un générateur de tension nous donnant la puissance consommée, puis, à l'aide d'un adaptateur serie/USB, nous nous connecterons au raspberry via les GPIO. A l'aide du logiciel putty (115200bauds), il est possible de se connecter.

Rappel schéma electronique : 

![](http://www.jameco.com/Jameco/workshop/circuitnotes/raspberry_pi_circuit_note_fig2a.jpg)

/!\ L'adaptateur USB/Serie devra être connecté à la masse. Connecter sur la pin 8 le file blanc et sur la pin 10 le file vert.

Schéma du montage
![](http://img15.hostingpics.net/pics/57725820160118140436.jpg)


Instruction pour les tests : 
- Débrancher les câbles RJ45 et HDMI
- Brancher la Clé USB
- Se connecter en série sur le Raspberry (115200 bauds)
- Déposer les fichiers de tests dans le dossier /home/test
- Retirer la clé USB
- Lancer les jeux de test

 

 
