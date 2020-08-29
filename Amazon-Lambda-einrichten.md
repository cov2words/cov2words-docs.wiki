Amazon Lambda ist ein Dienst der Rechenroutinnen innerhalb der Cloud ausführt. Wir nutzen den Dienst um die Auswertung für den Patienten innerhalb von der Connect Instanz zu berechnen.

### Amazon Lambda einrichten

Um Amazon Lambda einzurichten gehen wir genauso vor wie bei der Connect Instanz. Wir loggen uns in die Amazon Web Services ein und geben Lambda in die Suchfunktion ein. Anschließend folgt wieder ein geführter Leitfaden

- Region auswählen -> Frankfurt 
- Create function

Der Link zur Lambdafunktion, wird später beim Export des Fragebogens wichtig. Sie können Ihn entweder Zwischenspeichern oder hier her später zurück kehren.

### Lamdafunktion anlegen und Import aus Template

Um eine neue Funktion anzulegen klicken Sie auf neue Funktion

- Funktionsname: determineWordsForApp
- Laufzeit: Node.js  
- Funktion erstellen drücken

Anschließen muss folgender Text in die jason Datei kopiert werden: 
```javascript
{
	"rules": {
    ".read": "auth != null",
    ".write": false,
    "questionaire": {
      ".indexOn": "metadata/owner",
      ".read": "auth != null",
      ".write": "auth !=null",
      "$questionaire": {
        ".read": "data.child('metadata').child('owner').val() == auth.uid",
        ".write": "data.child('metadata').child('owner').val() == auth.uid"
      }
    }
  },

```
