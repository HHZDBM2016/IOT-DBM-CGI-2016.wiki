# Geschäftsidee
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.

## Use Case
Die alleinerziehende Mutter Emma lebt mit ihrer kleinen Tochter am Rande eines Waldstücks in einer Einliegerwohnung. Die ungeschützte Terrassentür bereitet ihr ein wenig Sorge im Hinblick auf die steigende Rate von Wohnungseinbrüchen. Emma hat nicht viel Geld, kann sich daher keine Alarmanlage leisten. 
Auf der Suche nach einer Alternative ist sie auf die neue HAPPY SLEEPING Technologie gestoßen, mit welcher sie einfach ihr altes Smartphone als Sicherheitshardware flexibel nutzen kann.
Sie platziert es auf der Innenseite ihrer Terrassentür. Im Falle, dass die Tür aufgemacht wird, fällt das Smartphone um und löst einen Alarm auf ihrem aktuellen Smartphone aus. Somit kann Emma nachsehen was passiert ist oder direkt die Polizei alarmieren.
Dank HAPPY SLEEPING fühlt sich Emma wieder sich in ihrem zu Hause.  


# Minimum Viable Product

Das Minimum Viable Product (kurz: MVP), beschreibt unser Produkt „Happy Sleeping“ mit den minimalen Anforderungen und Eigenschaften. Der grundlegende Gedanke bei der Erstellung unseres MVP ist es, ein Produkt möglichst schnell mit nur den nötigsten Funktionen zu erstellen. Jede weiterführende Funktion sollte beim MVP außen vorgelassen werden. Nur die Funktionen, die unbedingt nötig sind, um den eigentlichen Zweck des Produktes zu ermöglichen, werden eingebaut. Dies schont den Ressourceneinsatz in Bezug auf Zeit, Arbeit und Geld. Der Hauptgrund für das Entwickeln unseres MVP ist das Minimieren von Risiken. Wenn man sich für den Weg entscheidet, ein vollwertiges Produkt zu entwickeln und zu veröffentlichen, so kann es zu einer Vielzahl von Problemen kommen welche wiederum einen erhöhten Ressourceneinsatz erfordern.
## Product Vision Board
Die Produktvision bringt das gemeinsame, übergreifende Ziel der Produktentwicklung zum Ausdruck. Mit Hilfe eines Product Vision Board kann dieses Ziel sowie die wichtigsten Informationen zur Erreichung des Ziels gut sichtbar festgehalten werden.
![Product Vision Board](https://s9.postimg.org/ldo6vq4mn/Product_Vision_Board.jpg)

## Lean Canvas Model
Das Business Model Canvas  (kurz: BMC) hat sich zum Mittel der Wahl entwickelt, um das Geschäftsmodell und eine Startup Idee zu visualisieren und zu testen, ob diese auch unternehmerisch sinnvoll ist. Jede Idee braucht ein funktionierendes Geschäftsmodell, wenn sie sich langfristig halten und möglichst viele Menschen erreichen möchte.
![Lean Canvas Model](https://s11.postimg.org/hr0v8ydyb/Lean_Canvas.jpg)

## Value Proposition Canvas
Das Value Proposition Canvas (kurz: VPC) liefert eine zusätzliche kundenzentrierte Komponente für das Business Model Canvas. Im Fokus liegt nun die Schöpfung von Wert und Nutzen für den Kunden. Hierbei werden die Zielgruppe systematisch betrachtet und es kann daher zielgerichtet auf Probleme und Bedürfnisse eingegangen werden. In Bezug auf unser Produkt „Happy Sleeping“ werden hierzu die beiden Themengebiete Kundenprofil (Kundenaufgaben, Schmerz, Nutzen) und Werteversprechen (Produkte & Dienstleistungen, Schmerzkiller, Nutzenstifter) untersucht und näher beleuchtet. 
![Value Proposition Canvas](https://s23.postimg.org/wc4iazx2j/Value_Proposition_Canvas.jpg)

## Business Process Modeling

Das BPM Modell zur Happy Sleeping Technologie ist in die vier Lanes IoT-Nutzer, Smartphone (Auslöser), Cloud-Plattform (Bluemix) und Smartphone II (Empfänger) aufgeteilt. 

Vor dem zu Bett gehen konfiguriert Emma, die alleinerziehende Mutter, die Applikation Happy Sleeping auf ihrem Auslöser-Smartphone und platziert dies an der ungeschützten Terrassentüre. Fortan ist dieses Smartphone im Stand-By-Modus aktiv, um mit der eingebauten Sensorik auf Ereignisse zu reagieren (z. B. Türe geht auf, Smartphone wird gekippt). Die Bewegungsinformationen werden an die Plattform Bluemix übermittelt. Dort findet eine Auswertung der übermittelten Daten statt. Anschließend entscheidet ein Algorithmus darüber, ob es sich um ein positives oder negatives Ereignis handelt. Bei einem positiven Ergebnis sendet die Plattform Bluemix automatisch eine Aufforderung an das Empfänger-Smartphone. Hierbei handelt es sich um eine Push-Notification (Alarm). Daraufhin reagiert das Empfänger-Smartphone. Emma wacht auf und tötet unmittelbar den Einbrecher. Alle schauen sich an und sind glücklich. 

![BPM - Happy Sleeping](https://s17.postimg.org/gn6bi2lul/BPM-_Modell_v1.0.png)

# Design Prinzipien
Design Prinzipien oder auch in englisch Design Principles sind Vorgaben, die bei der Produktentwicklung einbezogen werden sollten. Sie definieren eine Richtung für ein gemeinsames Ziel der Produktentwicklung. 

## Design Prinzipien für IoT Anwendungen
* Unsichtbarkeit: Die Technologie arbeitet im Hintergrund. Dies bedeutet, dass der Nutzer die Technologie nicht seperat und nicht zusätzlich zum Objekt verwendet. Zudem gibt es keine grafische Benutzeroberfläche.

* Manueller Vorrang: Die Intervention des Anwenders überschreibt automatische Einstellungen. Der manuelle Vorgang muss vom System erkannt und akzeptiert werden.

* Rückkoppelung: Die Unsichtbarkeit darf nicht so weit gehen, dass die Zustände des Systems nicht mehr nachvollziehbar sind.

_Quelle: Ausgewählte Entwurfsprinzipien (Folie 39) http://kfrusrv1.reutlingen-university.de/moodle/mod/resource/view.php?id=7326_

## Kernelemente der Software Security
Integrität: Die Integrität eines System wird durch das Konzept gewährleistet, dass nur autorisierte Benutzer über autorisierte Methoden und Verfahren Informationen ändern könnnen.

Vertraulichkeit: Die Vertraulichkeit ist das Konzept, dass den unberechtigten Zugriff auf spezifische Informationen und Werkzeuge verhindert.

Verfügbarkeit: Die Verfügbarkeit definiert, dass autorisierte Benutzer auf das System zugreifen können.

_Quelle: 9 Software Security Design Principles https://dzone.com/articles/9-software-security-design_

# IoT Architektur
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.

# Businessrelevanter Wert (nach E. Fleischer)
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
