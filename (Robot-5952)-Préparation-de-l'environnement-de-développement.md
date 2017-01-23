====================================================================================================================================
À faire sur votre ordi
====================================================================================================================================

**Créer un compte d'utilisateur sur le site github: https://github.com/**

**Téléchargez et décompressez navx-mxp**

http://www.kauailabs.com/public_files/navx-mxp/navx-mxp.zip

**Téléchargez et décompressez l'outil Grip qui nous sert à générer automatiquement des algorithmes en Java pour la détection des objets dans l'image.**

https://github.com/WPIRoboticsProjects/GRIP/archive/master.zip

**Pour exécuter "GRIP-master" à l'invite de commande tapez: **

`gradlew.bat :ui:run`

**Téléchargez Maven**

http://apache.forsale.plus/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.zip

**Installez Maven: Suivre les instruction sur la page**

https://www.mkyong.com/maven/how-to-install-maven-in-windows/

====================================================================================================================================






====================================================================================================================================
A Télécharger et installer
====================================================================================================================================
http://get.pi4j.com/download/pi4j-1.1.zip

https://tortoisesvn.net/downloads.html

https://www.sdcard.org/downloads/formatter_4/

https://sourceforge.net/projects/win32diskimager/

https://the.earth.li/~sgtatham/putty/latest/x86/putty-0.67-installer.msi

https://winscp.net/download/WinSCP-5.9.3-Setup.exe

https://notepad-plus-plus.org/download/v7.3.1.html

====================================================================================================================================






====================================================================================================================================
Pour Eclipse installer plugins dans le menu Help install new software
====================================================================================================================================

http://download.eclipse.org/buildship/updates/e46/releases/2.x

http://www.eclipse.org/subversive/downloads.php  (Suivre les instructions sur la page)

====================================================================================================================================













====================================================================================================================================
Commandes ordi Windows
====================================================================================================================================
**Commande pour compiler le système de vision.** Les projets sont dans le répertoire workspace de Eclipse Neon. Dans le répertoire racine du projet Eclipse: (Vision System 5952). Tapez à l'invite de commande:

`gradlew.bat build `

Les fichiers compilés vont se retrouver dans le dossier du projet, dans le répertoire /output.

Avec WinSCP se connecter au RPI3 et transférer le contenu compilé du dossier /output vers le répertoire /home/pi/Robot2017/ du Raspberry pi. 

(Si c'est un update du code que vous faites, transférez seulement le fichier CameraVision-all.jar afin d'éviter à avoir à refaire les configurations dans le fichier config.properties en l'écrasant)

====================================================================================================================================

====================================================================================================================================
Commandes et paramètres pour Raspberry Pi 3
====================================================================================================================================
**Image vierge du Raspberry PI** (Téléchargez seulement sur un seul ordinateur du lab de robotique. Sur un qui possède un lecteur de carte SD. Fichier très volumineux de 14Gb)

https://drive.google.com/open?id=0B53vpIVH5AGyZXFFRURWUmlNeUE

**Login rapsberry pi 3:** pi

**Mot de passe rapsberry pi 3:** robot5952

**Mot de passe Wifi du rapsberry pi 3:** raspberry

**WIFI SSID Pour le robot de programmation**

RobotDevCamera1

RobotDevCamera2

**WIFI SSID Pour le robot 2017**

RobotCamera1

RobotCamera2

**Script a exécuter sur le raspberry pi 3 pour le système de vision en mode manuel pour débugage**.

`cd /home/pi/Robot2017`

`./runCameraVision`

**Changer le SSID de l'access point dans le fichier hostapd.conf ** Le but est de pouvoir différencié à quelle RPI3 on se branche pour les configuration et mettre le code dedans. Voir WIFI SSID plus haut.

`sudo nano /etc/hostapd/hostapd.conf `

**le script ./runCameraVision dois s'exécuter automatiquement au lancement du raspberry** (Déjà fais sur l'image vierge. Pour référence seulement)

Référence: http://raspberrypi.stackexchange.com/questions/8734/execute-script-on-start-uent)          

	$ sudo apt-get install screen

	$ mkdir /home/pi/Robot2017   // C'est le repertoire dans lequel on mets le code du camera server

    $ sudo nano /etc/init.d/runCameraVision

	add those 2 lines:
	
	cd /home/pi/Robot2017
	./runCameraServer
	
    Save and exit: Ctrl+X, Y, Enter

    Make the script executable:

    $ sudo chmod 755 /etc/init.d/runCameraVision

    Register script to be run at startup:

    $ sudo update-rc.d runCameraVision defaults

**Définir le wifi du RPI3 comme access point** (Déjà fais sur l'image vierge. Pour référence seulement)

https://frillip.com/using-your-raspberry-pi-3-as-a-wifi-access-point-with-hostapd/

**Désactiver le wifi hotspot du RPI3 au démarrage** 

`sudo nano /etc/init.d/cameravision`

À la fin du document ajouter 

`sudo ifconfig wlan0 down`

`ctrl-x`

`Y`

puis appuyez sur enter

`sudo reboot`

Pour réactiver temporairement le hotspot tapez à l'invite de commande

`sudo ifconfig wlan0 up`

Pour désactiver de nouveau le hotspot tapez à l'invite de commande

`sudo ifconfig wlan0 down`

**Comment stopper le process CameraVision qui tourne en background automatiquement pour pouvoir débuger le code en le lancant manuellement.**

`sudo killall java`
    
====================================================================================================================================
