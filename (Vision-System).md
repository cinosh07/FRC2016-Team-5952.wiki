Nous nous sommes basés sur la méthode "Vision processing on an Arm coprocessor" disponible dans les instructions 2017 de First WPiLib.

https://wpilib.screenstepslive.com/s/4485/m/24194/l/682949-vision-processing-on-an-arm-coprocessor

Pour reduire la charge de travail du roborio, notre système de vision utilise un raspberryPI 3 comme coprocesseur avec une webcam branchée dans un des ports USB du RPI 3. Afin d’éviter une surcharge en bandwith sur les ports USB, nous avons décidé d'utiliser un RPI 3 par caméra. Le projet vise a faire faire le traitement de l'images par le processeur du RPI 3 avec la librairie OpenCV et ensuite de le streamer sur la dashboard de la driver station ou le client externe pour RPI3. 

Nous sommes d'avis que l'ordinateur qui contrôle le robot doit garder ses ressource systèmes entièrement disponible au contrôle a distance du robot. C'est avec un client externe, Vision System Client, monté sur un RPI3 équipé d'un écran tactile de 7 pouces avec une resolusion de 800 x 480 pixels placé a coté de l'ordinateur du driver station que nous y arrivons. Sont rôle est de recevoir le stream du serveurs cameras RPI3 numero 1, d'afficher quelques informations pertinentes, comme la distance de la cible et une mire, et des boutons actionnant quelques commandes.

Nous nous servirons de l'outil GRIP de WPI pour générer automatiquement le code java pour les différents algorithmes au traitement de l'image sur les serveurs cameras RPI3.

https://github.com/WPIRoboticsProjects/GRIP

Lorsque le système utilise plus d'une camera, les autres RPI 3 deviennent esclaves du RPI 3 numéro 1 de la chaîne. Ainsi le RPI numéro 1 arrête sa camera USB et reçoit le stream du RPI 3 qui correspond a la caméra sélectionnée. Ensuite le RPI 3 numéro 1 dirige le stream vers le dashboard. Le RPI 3 numéro 1 agit comme un proxy des autres RPI 3 de la chaîne de caméra.

De plus chaque caméra est équipée de son propre senseur ultrasonique afin de donner une idée plus précise de la distance. Les informations envoyés vers le robot et les commandes reçus du robot le sont avec la classe NetworkTables de la WPiLib.

http://wpilib.screenstepslive.com/s/3120/m/7912/l/80205-writing-a-simple-networktables-program-in-c-and-java-with-a-java-client-pc-side

Ensuite nous avons un interface de Vision System avec le système de navigation (navX-MXP Robotics Navigation Sensor). Il comporte gyroscope, accéléromètre, magnétomètre, Intelligent Motion Processor et RoboRIO Expansion I/O offrant une précision au mode autonome et aux commandes d'alignement sur la cible visée par le Vision System.

http://www.kauailabs.com/store/index.php?route=product/product&product_id=56

