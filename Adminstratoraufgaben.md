<a name='Admin'/>

Wir unterscheiden 2 Rollen in unserem Prozess. Auf der einen Seite gibt es einen Admin, der alles verwaltet und aufsetzt und das Backend betreut. Auf der anderen Seite haben wir einen Nutzer, der die eigentlichen Fragebögen erstellt und die logische Auswertung dieser macht. Beide erfordern nicht viel technisches Hintergrundwissen, allerdings sollte der spätere Nutzer Aussagelogik verstehen können. 
Der Administrator verwaltet und konfiguriert die Systeme. Neben der Nutzerverwaltung kümmert er sich in erster Linie darum, dass die Fragebögen die der Nutzer erstellt in der Amazon Cloud hinterlegt werden. 

### Nutzer anlegen im Backend / Passwörter

Neben der Funktion, das sich Nutzer selbst anlegen können, kann auch der Admin einen Nutzer anlegen. Dies macht er über google Firebase
Unter dem Punkt Authentication: Users, kann er Nutzer anlegen, löschen und auch die Passwörter der Nutzer zurücksetzen. 

###  Telefonnummer anlegen im Amazon Connect

Nach dem Sie sich in Amazon connect angemeldet haben, können Sie ihre erste Telefonnummer beantragen. Hierzu wählen Sie auf der linken Dashboard Leiste der Symbol mit dem aufgegabelten Pfeil und wählen Sie die Unter-Option Telefonnummer verwalten. Dort kann man eine neue Nummern beantragen, bearbeiten und löschen. Um eine neue Nummer zu beantragen sollten sie eine Beschreibung hinterlegen. Um eine deutsche Nummer zu bekommen oder eine existierende Nummer zu nutzen, müssen Sie sich an den Support von Amazon wenden. Für Testzwecke empfehlen wir Ihnen erst ein mal eine dänische Nummer zu beantragen, da diese direkt verfügbar sind.


### Transfer Fragebogen

Wenn der Nutzer einen Fragebogen fertiggestellt hat, meldet er sich beim Admin, damit dieser Ihn exportiert und in Amazon Connect importieren kann. Der Nutzer hat zwar die Möglichkeit selbst den Fragebogen zu exportieren, er braucht dafür jedoch die Verknüpfung zur aws Lambda Funktion.


### Fragebogen exportieren

Um den Fragebogen zu exportieren, gehen man auf Clinic Covapp, die auf dem gewählten Webserve gehostet wird.  Nach der Authentifizierung wählt man den Fragebogen der zu exportieren ist aus und drückt auf den "Download"-Knopf. Anschließen öffnet sich ein Fenster

### Lambdafunktion einbinden (einbinden) in importierten Contactflow

In dem Download Fenster muss nun die AmazonLambda Funktion hinterlegt werden.
Sie finden die Verknüpfung zum Funktion in Ihrem aws Account unter lambda und der von ihnen angelegten dertmineWordsforapp - Funktion, ist recht oben ein korpierbarer Link. Er sollte ungefähr so aussehen: 
```javascript
arn:aws:lambda:eu-central-1:xxxxxxxxxxx:function:determineWordsForApp
```
Dannach können Sie die Datei herunterladen. Sie erhalten einen Zip Ordner, der je nach Umfang des Fragebogens mehrere Json Dateien enthält.
  

### Import des Fragebogens in Amazon Connect  

Zum Import in Amazon Connect, wählt man innerhalb der Connect Instanz, die drei gegabelten Pfeil. Dort wählt man Create new Contact Flow aus.
Zum Import des Fragebogens geht man nun rechts oben auf den blauen Pfeil und wählt import flow aus. Anschließend wählen Sie Dateiname_End aus und importieren Sie diese als erste. Dannach gehen Sie auf Save und anschließend auf publish.  Dies wiederholen Sie anschließend mit den anderen Jason Dateien in absteigender Reihenfolge, bis Sie dann als letztes Start importieren. 

>**Wichtig:**
>
>Jede Datei referenziert auf die nachfolgende Datei. Wird die Reihenfolge beim Import nicht eingehalten, müssen die Endpunkte händisch nachgetragen >werden. Dies tun Sie indem Sie auf die rot markierte Stelle klicken und auf die nächste Frage verweisen. 

### Telefonnummer mit Contactflow verbinden

Um den Contact Flow mit einer Nummer zu besetzen, gehen Sie im Amazon Connect auf Weiterleitung und anschließend auf Telefonnummern. 
Nun klicken Sie auf die Telefonnummer, auf welche der Fragebogen laufen soll. Dort setzten Sie dann als Startpunkt Dateinname_Start.

### Testen des Fragebogens

Am besten rufen Sie die Nummer an und testen, Sie ob alles geklappt hat.

### Fragebogen löschen

Um einen hinterlegten Fragebogen in der Webapp zu löschen, müssen Sie sic in Firebase einloggen. 
- Entwicklung
- Real Time Data Base

Hier sind alle Fragebögen gespeichert, wenn Sie einen löschen wollen so klicken Sie einfach rechts neben den Fragenbogen auf das X. 

Einen Fragebogen in der Connect Instanz zu löschen ist momentan nicht möglich. Aber Sie können einfach bestehende flows überschreiben mit anderen. 
