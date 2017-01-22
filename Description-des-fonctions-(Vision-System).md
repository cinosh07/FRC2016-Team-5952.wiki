**Classe CameraManager:** 

`import org.usfirst.frc.team5952.robot.visionSystem.CameraManager;`

C'est une classe singleton. Donc qui unique et accessible dans toute les classes du projet. On doit appeler son constructeur CameraManager.getInstance() pour pouvoir l'initialiser.

`// Initialisation du Camera Manager`
`CameraManager.getInstance().setTeamnumber(5952);`
`CameraManager.getInstance().setInputstreamport(1185);`
`CameraManager.getInstance().setCameraName("Camera1");`

`// Lancer le streaming de la camera usb vers le réseau interne du robot`
`CameraManager.getInstance().startStreaming();`

`// Arrêter le streaming de la camera usb vers le réseau interne du robot`
`CameraManager.getInstance().stopStreaming();`

Le camera manager écoute la NetworkTables pour savoir si il faut lancer ou arrêter le stream sur le réseau ou bien arrêter le stream et le lancer a partir d'une autre caméra branchée sur un deuxième raspberry pi. Dans le code du roborio vous y accédez comme ceci:


