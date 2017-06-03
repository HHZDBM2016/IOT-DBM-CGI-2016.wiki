
<b>
> In diesem Kapitel zeigen wir auf: </b>

* Geschäftsidee
* Use Case
* Minimum Viable Product
* Design Prinzipien
* IoT Architektur 
* Businessrelevanter Wert (nach E. Fleischer)

# Geschäftsidee
Nachfolgende wird die Geschäftsidee der IoT Applikation HAPPY SLEEPING erläutert. Bei dieser Applikation handelt es sich um eine Sicherheitslösung für Privatpersonen, die alte Smartphones für die Sensorüberwachung wiederverwendet. 

<b>Im weiteren Verlauf wird folgendes erläutet:</b>
* Use Case
* Minimum Viable Product
  * Product Vision Board
  * Lean Canvas Model
  * Value Proposition Canvas
  * Business Process Model
* Design Prinzipien
  * Design Prinzipien für IoT Anwendungen
  * Kernelemente der Software Sicherheit
* IoT Architektur
* Businessrelevanter Wert (nach E. Fleischer)

## Use Case
Die alleinerziehende Mutter Emma lebt mit ihrer kleinen Tochter am Rande eines Waldstücks in einer Einliegerwohnung. Die ungeschützte Terrassentür bereitet ihr ein wenig Sorge im Hinblick auf die steigende Rate von Wohnungseinbrüchen. Emma hat nicht viel Geld, kann sich daher keine Alarmanlage leisten. 
Auf der Suche nach einer Alternative ist sie auf die neue HAPPY SLEEPING Technologie gestoßen, mit welcher sie einfach ihr altes Smartphone als Sicherheitshardware flexibel nutzen kann.
Sie platziert es auf der Innenseite ihrer Terrassentür. Im Falle, dass die Tür aufgemacht wird, fällt das Smartphone um und löst einen Alarm auf ihrem aktuellen Smartphone aus. Somit kann Emma nachsehen was passiert ist oder direkt die Polizei alarmieren.
Dank HAPPY SLEEPING fühlt sich Emma wieder sich in ihrem zu Hause.  


## Minimum Viable Product

Das Minimum Viable Product (kurz: MVP), beschreibt unser Produkt HAPPY SLEEPING mit den minimalen Anforderungen und Eigenschaften. Der grundlegende Gedanke bei der Erstellung unseres MVP ist es, ein Produkt möglichst schnell mit nur den nötigsten Funktionen zu erstellen. Jede weiterführende Funktion sollte beim MVP außen vorgelassen werden. Nur die Funktionen, die unbedingt nötig sind, um den eigentlichen Zweck des Produktes zu ermöglichen, werden eingebaut. Dies schont den Ressourceneinsatz in Bezug auf Zeit, Arbeit und Geld. Der Hauptgrund für das Entwickeln unseres MVP ist das Minimieren von Risiken. Wenn man sich für den Weg entscheidet, ein vollwertiges Produkt zu entwickeln und zu veröffentlichen, so kann es zu einer Vielzahl von Problemen kommen welche wiederum einen erhöhten Ressourceneinsatz erfordern.
### Product Vision Board
Die Produktvision bringt das gemeinsame, übergreifende Ziel der Produktentwicklung zum Ausdruck. Mit Hilfe eines Product Vision Board kann dieses Ziel sowie die wichtigsten Informationen zur Erreichung des Ziels gut sichtbar festgehalten werden.
![Product Vision Board](https://s22.postimg.org/eq72lpwn5/Product_Vision_Board.jpg)

### Lean Canvas Model
Das Business Model Canvas  (kurz: BMC) hat sich zum Mittel der Wahl entwickelt, um das Geschäftsmodell und eine Startup Idee zu visualisieren und zu testen, ob diese auch unternehmerisch sinnvoll ist. Jede Idee braucht ein funktionierendes Geschäftsmodell, wenn sie sich langfristig halten und möglichst viele Menschen erreichen möchte.
![Lean Canvas Model](https://s2.postimg.org/x858e0jo9/Business_Model_Canvas.jpg)

### Value Proposition Canvas
Das Value Proposition Canvas (kurz: VPC) liefert eine zusätzliche kundenzentrierte Komponente für das Business Model Canvas. Im Fokus liegt nun die Schöpfung von Wert und Nutzen für den Kunden. Hierbei werden die Zielgruppe systematisch betrachtet und es kann daher zielgerichtet auf Probleme und Bedürfnisse eingegangen werden. In Bezug auf unser Produkt HAPPY SLEEPING werden hierzu die beiden Themengebiete Kundenprofil (Kundenaufgaben, Schmerz, Nutzen) und Werteversprechen (Produkte & Dienstleistungen, Schmerzkiller, Nutzenstifter) untersucht und näher beleuchtet. 
![Value Proposition Canvas](https://s23.postimg.org/wc4iazx2j/Value_Proposition_Canvas.jpg)

### Business Process Model

Das BPM Modell zur HAPPY SLEEPING Technologie ist in die vier Lanes IoT-Nutzer, Smartphone (Auslöser), Cloud-Plattform (Bluemix) und Smartphone II (Empfänger) aufgeteilt. 

Vor dem zu Bett gehen konfiguriert Emma, die alleinerziehende Mutter, die Applikation HAPPY SLEEPING auf ihrem Auslöser-Smartphone und platziert dies an der ungeschützten Terrassentüre. Fortan ist dieses Smartphone im Stand-By-Modus aktiv, um mit der eingebauten Sensorik auf Ereignisse zu reagieren (z. B. Türe geht auf, Smartphone wird gekippt). Die Bewegungsinformationen werden an die Plattform Bluemix übermittelt. Dort findet eine Auswertung der übermittelten Daten statt. Anschließend entscheidet ein Algorithmus darüber, ob es sich um ein positives oder negatives Ereignis handelt. Bei einem positiven Ergebnis sendet die Plattform Bluemix automatisch eine Aufforderung an das Empfänger-Smartphone. Hierbei handelt es sich um eine Push-Notification via Mail (Alarm). Daraufhin reagiert das Empfänger-Smartphone. Emma wacht auf und tötet unmittelbar den Einbrecher. Alle schauen sich an und sind glücklich. 

![BPM - HAPPY SLEEPING](https://s17.postimg.org/gn6bi2lul/BPM-_Modell_v1.0.png)

## Design Prinzipien
Design Prinzipien oder auch in englisch Design Principles sind Vorgaben, die bei der Produktentwicklung einbezogen werden sollten. Sie definieren eine Richtung für ein gemeinsames Ziel der Produktentwicklung. 

### Design Prinzipien für IoT Anwendungen
* Unsichtbarkeit: Die Technologie arbeitet im Hintergrund. Dies bedeutet, dass der Nutzer die Technologie nicht seperat und nicht zusätzlich zum Objekt verwendet. Zudem gibt es keine grafische Benutzeroberfläche.

* Manueller Vorrang: Die Intervention des Anwenders überschreibt automatische Einstellungen. Der manuelle Vorgang muss vom System erkannt und akzeptiert werden.

* Rückkoppelung: Die Unsichtbarkeit darf nicht so weit gehen, dass die Zustände des Systems nicht mehr nachvollziehbar sind.

<b> Quelle: </b> [Unterlagen Decker] Ausgewählte Entwurfsprinzipien (Folie 39) http://kfrusrv1.reutlingen-university.de/moodle/mod/resource/view.php?id=7326

### Kernelemente der Software Sicherheit
Die HAPPY SLEEPING Applikation muss, um den Sicherheitsanforderungen zu genügen, die CIA-Schutzziele erfüllen. Diese CIA-Schutzziele beschreiben die drei wichtigsten Schutzziele in der Informationssicherheit:

* Confidentiality (Vertraulichkeit)

* Integrity (Integrität)

* Availability (Verfügbarkeit) 

Von Vertraulichkeit kann dann gesprochen werden, wenn keine unautorisierte Informationsgewinnung möglich ist. Das bedeutet, dass die Informationen nur Befugten zugänglich sind.

Das Schutzziel Integrität umfasst sowohl die Korrektheit der Daten (Datenintegrität) als auch die korrekte Funktionsweise des Systems (Systemintegrität). 

Unter die Verfügbarkeit fällt der Grad der Funktionalität der informationstechnischen Systeme. Konkret bedeutet dies, dass die Systeme jederzeit betriebsbereit sein sollen und die Verarbeitung der Daten auch korrekt abläuft. 

Bezogen auf unsere Applikation kommt vor allem dem Schutzziel Verfügbarkeit eine besondere Bedeutung zu. Die ständige Verfügbarkeit sowohl des Senders (altes Smartphone) als auch des Empfängers (neues Smartphone) muss durchgängig gegeben sein. Eine eingeschränkte Verfügbarkeit kann zu schwerwiegenden Folgen führen in dem z.B. ein Einbruch gar nicht oder zu spät erkannt wird.
Die Schutzziele Vertraulichkeit und Integrität der Daten müssen zwar ebenfalls berücksichtigt werden, sind jedoch durch die Sicherheitsmechanismen, welche bereits in den Smartphones integriert sind, größtenteils erfüllt. Aufgrund der in den Smartphones installierten Sicherheitsmechanismen ist die Wahrscheinlichkeit einer Datenmanipulation bzw. ein unautorisierter Zugriff gering zu bewerten.


## IoT Architektur
<a href="http://www.xup.in/dl,18432193/IOT_Architektur_IBIMB.png/" target="_blank"><img src="http://www0.xup.in/exec/ximg.php?fid=18432193" border="0"></a>

Die zugrundeliegende IOT Architektur besteht aus vier Kernelementen: 
- IoT Starter App auf Android Phone: dient dem Senden der Sensordaten via MQTT
- IBM IoT Server: dient dem Hosting der Bluemix Plattform sowie der Übertragung der Daten zwischen IoT Starter App und 
                  Bluemix Plattform  
- Bluemix Plattform und Bluemix App: dient dem Empfangen der Sensordaten via MQTT und fungiert als "Gehirn" mit 
                                     hinterlegter Nachrichtenfluss-Logik; sendet Nachrichteninhalt über IoT Server an 
                                     ausgewähltes Endgerät
- Endgerät (z.B Smartphone, Laptop): dient rein als Empfangsgerät für die Alarm-Nachricht; wird per Mail-Protokoll 
                                     übertragen 

## Businessrelevanter Wert (nach E. Fleischer)
Die Gleichung nach Elgar Fleischer beschreibt wie die reale Welt mit Services einhergeht. Im Falle der HAPPY SLEEPING Anwendung dient das physikalische Objekt der Tür in der realen Welt einer Zugangskontrolle in Bezug auf den Service. Die integrative Verbindung der Tür mit der Trigger App (Smartphone mit Sensorik) führt dazu, dass der Nutzen des Services um die ALARM-Nachricht erweitert wird.    

![BPM - HAPPY SLEEPING](https://s17.postimg.org/gqmtjaizz/Fleischer_2.png)
![BPM - HAPPY SLEEPING](https://s22.postimg.org/ts6pkl6sh/Fleischer_1.png)

