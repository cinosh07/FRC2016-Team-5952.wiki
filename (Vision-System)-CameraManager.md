# **Classe CameraManager** 

`import org.usfirst.frc.team5952.robot.visionSystem.CameraManager;`

**C'est une classe singleton. Donc qui est unique et accessible dans toute les classes du projet. On doit appeler son constructeur CameraManager.getInstance() pour pouvoir l'initialiser et l'utiliser.**


`// Initialisation du Camera Manager`

`CameraManager.getInstance().setTeamnumber(5952);`

`CameraManager.getInstance().setInputstreamport(1185);`

`CameraManager.getInstance().setCameraName("Camera1");`

`// Lancer le streaming de la camera usb vers le réseau interne du robot`

`CameraManager.getInstance().startStreaming();`

`// Arrêter le streaming de la camera usb vers le réseau interne du robot`

`CameraManager.getInstance().stopStreaming();`

## Comment accéder au Vision System sur le RPI a partir du Roborio

Le camera manager écoute la NetworkTables pour savoir si il faut lancer ou arrêter le stream sur le réseau ou bien arrêter le stream et le lancer a partir d'une autre caméra branchée sur un deuxième raspberry pi. Il y envoie aussi les données delta et distance par rapport a la cible.


**Dans les declarations de Robot.java vous placez ceci:**

`public static NetworkTable cameraTable;`

`private static String camera1IP;`

`private static String camera2IP;`


**Dans l'initialisation robotInit()**

`cameraTable = NetworkTable.getTable("Camera");`

`camera1IP = cameraTable.getString("Camera1IP", "null");`

`camera2IP = cameraTable.getString("Camera2IP", "null");`



Pour lancer le stream ou aiguiller une autre camera branchée a un autre raspberry pi. Les commandes disponible sont envoyees sous forme de int entre -1 et 2.

**Commandes:**

-1 ===> Arrêter le stream sur toutes les cameras.

 0 ===> Start le stream en mode une camera.

 1 ===> Start le stream sur la camera 1 et stop le stream sur la camera 2.

 2 ===> Start le stream sur la camera 2 et stop le stream sur la camera 1.


**Exemple démontrant la commande -1 pour arrêter toute les cameras.**

Placez cette commande NetworkTables dans l'initialisation de la commande désirée de votre robot. Une commande exécutée lorsqu'on presse un bouton sur le joystick par exemple.

`Robot.cameraTable.putNumber("SWITCH", -1);`

**Exemple démontrant comment lire la distance et le delta par rapport a la cible vue par la camera choisies.**

Placez cette commande NetworkTables dans boucle de la commande désirée de votre robot. Une commande exécutée lors du mode autonome par exemple.

`Robot.cameraTable.getString("CameraDeltaFromTarget", "null"); // Recevoir le delta par rapport a la cible`

`Robot.cameraTable.getString("CameraDistanceFromTarget", "null"); // Recevoir la distance par rapport a la cible`

