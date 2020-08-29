Wir nutzen google Firebase für die Authentifizierung und das Speichern der Fragebögen.


### Projekt anlegen

Nachdem Sie sich in Firebase eingeloggt haben, legen Sie bitte ein neues Projekt an. Dies geht links oben, neben dem Firebaseschriftzug. Anschließen geben Sie einen Namen, den Sie sich merken können an und wechseln Sie in die Projektübersicht.

### Authentifizierung anlegen

Um die Authentifizierung im späteren System zu ermöglichen müssen Sie in Firebase eine Anmeldemethode wählen. Dazu gehen Sie folgendermaßen vor
- Reiter Entwicklung auswählen
- Anmeldemethode einrichten auswählen
- Email einrichten
 

### Nutzer anlegen 

Sie können nun über Firebase einen ersten Nutzer mit Email und Passwort anlegen, dies kann er auch später selbst über die Web-App machen. 

### Database anlegen/ Regeln konfigurieren

Um die Gesprächsabläufe zu speichern, läuft im Hintergrund eine kleine Datenbank ebenfalls auf Firebase Basis. Die Instanz lässt sich folgendermaßen starten:

- Sie wählen wieder Entwicklung aus
- dort dann die Realtime Database 
- anschließend Datenbank erstellen im Sperrmodus

Der Entrypoint der Datenbank, der Ihnen angezeigt wird, müssen Sie sich für später kopieren in eine Zwischenablage.

RULES: 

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

Datenbank-Endpunkt in den Source Code im Unterverzeichnis environments in der Datei environment.ts setzen.
Dort müssen auch die Projekt Credentials eingetragen werden. 
Diese findet man bei Firebase unter 
- Einstellung (Zahnrad)
- Projekteinstellung
- Allgemein 


