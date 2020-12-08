Allgemein berechnen Path-Tracking Algorithmen aus Position und Orientierung des Ego-Cars Lenkvorgaben, mit denen einem vorgegebenen Pfad gefolgt werden kann. In unserem Fall werden diese Lenkvorgaben an den Ackermann-Controller in der ROS-Bridge weitergegeben. Alle Algorithmen (bis auf manche Varianten des Model-Predictive-Approaches) geben hierbei lediglich einen Lenkwinkel (lateral control) aus. Gas und Bremse (longitudinal control) können dann über einen einfachen PID-Regler gesteuert werden. Auf dem Bild ist der Informationsfluss grafisch dargestellt.
![](https://github.com/ll7/psaf2/blob/main/documentation/wiki/path-tracking/information-flow-pathtracking.svg)
## Geometrische Algorithmen
Die geometrischen Algorithmen basieren auf dem Bicycle Modell. Dabei wird das kinematische Modell des Autos auf ein steuerbares Vorderrad und ein nicht steuerbares Hinterrad (mit Abstand L) reduziert. 
![](https://github.com/ll7/psaf2/blob/main/documentation/wiki/path-tracking/bicycle.png)
### Pure Pursuit
Bei Pure Pursuit visiert das Ego-Car stehts einen Punkt(Look-Ahead-Point) an, der in einem festen Abstand vor dem Ego-Car auf dem Pfad liegt. Oft wird dieser Abstand proportional zur Geschwindigkeit des Ego-Cars skaliert. So ergibt sich für den Lenkwinkel folgende Formel, wobei alpha der Winkel zwischen dem Ego-Car Heading, und dem Vektor von der Hinterachse zum Look-Ahead Point ist. 
![](https://github.com/ll7/psaf2/blob/main/documentation/wiki/path-tracking/formula-purepursuit.png)
Pure Pursuit ist einfach zu implementieren kann leicht über den Abstand des Look-Ahead-Points getuned werden: hohe Abstände stabilisieren das Lenkverhalten auf Kosten der Spurtreue, kleine Abstände erhöhen die Spurtreue führen aber auch zu Oszillation.
Pure-Pursuit kann gut mit Unstetigkeiten im Pfad umgehen, kann aber insbesondere in engen Kurven nicht exakt dem Pfad folgen.
### Stanley Methode
Die Stanley Methode verwendet als Referenzpunkt die Vorderachse des Ego-Cars. Zu diesem Punkt wird der nächstgelegene Punkt auf dem Pfad ermittelt, und dessen Richtung (theta_e) bestimmt. Um laterale Fehler auszugleichen wird nun noch ein Term hinzugefügt, der das Ego Car direkt auf den Pfad zusteuert, und zwar umso stärker, desto weiter es vom Pfad entfernt ist. Es ergibt sich folgende Formel, wobei e_fa der Abstand zum Pfad und v_x die Geschwindigkeit des Ego Cars ist. k ist ein einstellbarer Gain-Parameter.
![](https://github.com/ll7/psaf2/blob/main/documentation/wiki/path-tracking/formula-stanley.png)
Die Stanley Methode konvergiert unabhängig von den Anfangsbedigungen stets auf den Pfad und ist einfach zu verstehen und zu berechnen. Sie ist gut für niedrige und hohe Geschwindigkeiten geeignet, hat aber Probleme mit Unstetigkeiten im Pfad. Sie ist erprobt und wurde nach dem Fahrzeug Stanley, das die Darpa Grand Challenge gewann, benannt. In diesem kam sie auch zum Einsatz.
## Model Predictive Algorithmen
 