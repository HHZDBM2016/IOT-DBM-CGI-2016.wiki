<b>
> In diesem Kapitel zeigen wir auf: </b>

* IoT App in Bluemix erstellen
* Hinzufügen des Geräts das MQTT Nachrichten an den IOT Server sendet
* Installieren und Konfigurieren der Android App
* Programmieren der Nachrichtenfluss-Logik in Node-RED

# IoT App in Bluemix erstellen 

1. Login auf der Bluemix Plattform oder Erstellen eines neuen Accounts (https://console.ng.bluemix.net/registration)
2. Klick auf **Katalog** 
3. Suchen im Katalog und Klick auf **Internet of Things Platform Starter**
4. Eingeben des Namens für die zu erstellende App. App Name = Hostname, daher einfacher und zwingend einzigartiger Name 
   innerhalb der Bluemix Plattform. Hier "triggerapp"
<a href="http://www.xup.in/dl,15007584/triggapp_erstellen.png/" target="_blank"><img src="http://www0.xup.in/exec/ximg.php?fid=15007584" border="0"></a>
5. Klick auf **Erstellen** 
<a href="http://www.xup.in/dl,17717526/triggapp_ioftservice.png/" target="_blank"><img src="http://www0.xup.in/exec/ximg.php?fid=17717526" border="0"></a>
6. Klick auf **Internet of Things Platform Service**

# Hinzufügen des Geräts das MQTT Nachrichten an den IOT Server sendet 

1. Klick auf **Launch** um die Watson IoT Plattform zu starten 
2. Eine Organization ID wird der App zugeordnet, diese ist nötig um später Geräte zu registrieren und mit dem IoT Server 
   zu verbinden 
<a href="http://www.xup.in/dl,56768974/OrgaID.png/" target="_blank"><img src="http://www0.xup.in/exec/ximg.php?fid=56768974" border="0"></a>
3. Im Menü links Klick auf **Geräte**, dann **Gerätetyp hinzufügen**. Die einzige zwingend notwendige Information ist der 
   Name des Gerätetyps, bei Android Geräten **muss** diesesr "Android" lauten. Alle weiteren Eingeabefelder können 
   übersprungen werden 
4. Das MQTT Sender Gerät hinzufügen, den eben erstellten Gerätetyp auswählen und dem Gerät eine Geräte-ID zuweisen. Diese 
   muss mindestens 12 Zeichen haben und kann bspw. die MAC-Adresse sein. In diesem Fall wurde 010203040506 sowie 
   070809101112 gewählt. Danach kann ein Token generiert oder selbstgewählt werden, in jedem Fall muss dieser notiert 
   werden, da es später keine Möglichkeit gibt ihn zu ändern oder anzeigen zu lassen. Dann Klick auf **Hinzufügen** 
<a href="http://www.xup.in/dl,64123895/GeraeteID.png/" target="_blank"><img src="http://www0.xup.in/exec/ximg.php?fid=64123895" border="0"></a>

# Installieren und Konfigurieren der Android App

Die IoT Starter App für Android wird einzig dafür genutzt, den Acceleration Sensor zu aktivieren und die Sensor Daten via MQTT an den IoT Server zu senden 
1. Im Android Phone in den Sicherheitseinstellungen **Unknown Sources** aktivieren
2. Im Browser die folgende URL eingeben: https://ibm.box.com/v/iotstarterapp-v2 , diese leitet weiter zum Download einer .apk Datei 
3. Herunterladen und Installieren der Datei
4. Öffnen der App, Klick auf **Skip tutorial**
5. Eingeben der Informationen über die **Organization**, **Geräte-ID** und **Token** (Informationen wurden im Abschnitt "Hinzufügen des Geräts das MQTT Nachrichten an den IOT Server sendet" vergeben)
<a href="http://www.xup.in/dl,13654830/18835185_10207485188488175_2113473438_n.jpg/" target="_blank"><img src="http://www0.xup.in/exec/ximg.php?fid=13654830" border="0"></a>
6. Klick auf **Activate sensor** 

# Programmieren der Nachrichtenfluss-Logik in Node-RED

1. Im Browser, öffnen der App-URL: https://triggerapp.eu-gb.mybluemix.net/
2. Klick auf **Go to your Node-RED flow editor**
3. Sichern des Node-RED Editors, vergeben eines Passworts etc. 
4. Erstellen des Node-RED Flows
<a href="http://www.xup.in/dl,19514917/Node-Red-Flow-triggapp.JPG/" target="_blank"><img src="http://www0.xup.in/exec/ximg.php?fid=19514917" border="0"></a>

Flow der **triggerapp** besteht aus vier Hauptkomponenten: 
- ibmiotin: Wird genutzt um "Events" wie bspw. Veränderung der Accelerator-Sensor-Daten die vom zuvor registrierten Gerät 
            zu empfangen und ein msg.payload Objekt erzeugt, das die vom Gerät gesendeten Sensor-Daten enthält. ibmiotin-
            Node muss dafür folgendermaßen konfiguriert werden, sodass sie die Daten des registrierten Sender-Geräts 
            enthält.  
<a href="http://www.xup.in/dl,13541530/ibmiotin.JPG/" target="_blank"><img src="http://www0.xup.in/exec/ximg.php?fid=13541530" border="0"></a>
- switch:   Wird genutzt um Nachrichten aufgrund von bestimmten Werten zu routen. In diesem Fall soll nur eine 
            Alarmnachricht versendet werden, wenn der gesendete Sensor-Wert der y-Achse > 1 ist. Beobachtungen hatten 
            ergeben, dass der y-Wert bei etwa 10 liegt wenn das Sender-Gerät in aufrechter Position ist, und bei etwa 0 
            wenn es in liegender Position ist. 
<a href="http://www.xup.in/dl,20846166/Switch_Edit.JPG/" target="_blank"><img src="http://www0.xup.in/exec/ximg.php?fid=20846166" border="0"></a>
- function: Kann für jegliche gewünschte Funktion genutzt werden. Im diesem Fall definiert sie die zu sendende 
            Alarmnachricht (msg.payload) als "Alarm,Alarm, Einbruchgefahr"
- email:    Wird genutzt um die definierte msg.payload an einen Emailempfänger zu senden. Hierfür muss der Account von dem 
            die Mail gesendet wird (in diesem Fall ein Google Account) und die Empfänger-Adresse konfiguiert werden. Es 
            muss darauf geachtet werden, dass das Passwort des Sender-Kontos nicht länger als 8 Zeichen ist (muss im 
            Zweifelsfall geändert werden) da das Passwort aus ungeklärter Ursache automatisch auf 8 Zeichen gekürtzt wird.
<a href="http://www.xup.in/dl,18557102/Emailnode.JPG/" target="_blank"><img src="http://www0.xup.in/exec/ximg.php?fid=18557102" border="0"></a>

5. Klick auf **Deploy** 