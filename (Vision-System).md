Nous nous sommes basés sur la méthode "Vision processing on an Arm coprocessor" disponible dans les instructions 2017 de First WPiLib.

https://wpilib.screenstepslive.com/s/4485/m/24194/l/682949-vision-processing-on-an-arm-coprocessor

Notre système de vision utilise un raspberryPI 3 comme coprocesseur avec une webcam branchée dans un des ports USB du RPI 3. Afin d’éviter une surcharge en bandwith sur les port USB, nous avons décidé d'utiliser un RPI 3 par caméra. Le projet vise a faire faire le calcul sur l'images par le processeur du RPI 3 avec la librairie OpenCV et ensuite de le streamer sur la dashboard de la driver station.

Lorsque le système utilise plus d'une camera, les autres RPI 3 devienne esclave du RPI 3 numéro 1 de la chaîne. Ainsi le RPI numéro 1 arrête sa camera USB et reçoit le stream du RPI 3 qui correspond a la caméra sélectionnée. Ensuite le RPI 3 numéro 1 dirige le stream vers le dashboard. Le RPI 3 numéro 1 de la chaîne agit comme un proxy des autres RPI 3 de la chaîne de caméra.

De plus chaque caméra est équipée de son propre senseur ultrasonique afin de donner une idée plus précise de la distance. Les informations sont renvoyés vers le robot et les commandes reçus du robot le sont avec la NetworkTables de la WPiLib.

http://wpilib.screenstepslive.com/s/3120/m/7912/l/80205-writing-a-simple-networktables-program-in-c-and-java-with-a-java-client-pc-side

