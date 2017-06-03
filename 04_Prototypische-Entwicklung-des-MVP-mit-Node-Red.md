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

6. Klick auf **Activate sensor** 

