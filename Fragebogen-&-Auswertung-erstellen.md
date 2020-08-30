Der Nutzer hat die Rolle den späteren Gesprächsablauf zu definieren. Hierfür kann er Fragen  kreieren, Textpassagen hinterlegen und die Auswertungsschablone erstellen. Wie er dies genau macht klärt der folgende Abschnitt. Eine Testumgebung stellen wir unter https://aaron.d2aa1hxr77ymvn.amplifyapp.com/ zur Verfügung 


### Nutzer Registrieren

Falls der Nutzer noch keine Konto-Daten hat, kann er sich über die Signup-Option ein neues Konto erstellen. Dazu gibt er einfach eine Email an und ein Kennwort, welches mindestens 6 Stellen hat. Eine Verifikation der Emailadresse findet nicht statt. 

![login cov2words](https://i.ibb.co/ZXHnD8z/login.png)

### Nutzer einloggen 

Wenn der Nutzer bereits ein Konto besitzt kann er sich einfach mit seiner Email-Adresse und seinen Kennwort einloggen.  

### Passwort vergessen  / ändern 

Hat der Nutzer sein Kennwort vergessen oder möchte er dieses ändern, so muss er sich an den Adminstrator wenden. Dieser kann in der Firebase-Nutzer-Verwaltung, das Passwort zurücksetzen. 
<a name='Fragebogen'/>
 
## Fragebogen erstellen

Der Fragebogen stellt den späteren Gesprächsablauf da. Hier erstellt der Nutzer den Leitfaden mit Fragen, die der Anrufer erhält. Um den Vorgang zu starten wählt er in der Kopfzeile "Create New" aus und vergibt einen geeignete Namen. 

### Statusleiste

![Top Bar Cov2words](https://i.ibb.co/gTGvYyW/Topbar.png) 

Über die Statusleiste können alle wichtigen Funktionen bequem angewählt werden. Hier werden sie kurz im einzelnen schnell zusammengefasst
- **Save** Speichert den momentan Stand des Fragebogens und der Auswertung
- **Add Question** fügt eine neue Frage den Fragebogen hinzu
- **Recom** wechselt zur Auswertung des Fragebogens
- **DL** lässt einen den Fragebogen herunterladen um ihn zur digitalen Hotline zu übertragen
- **RWD** löscht die letzte Eingabe
- **FWD** stellt die gelöschte Eingabe wieder her
- **Export** lokales speichern
- **Import** importieren eines anderen Fragebogens
- **?** Hilfe

### Wilkommensnachricht  ausformulieren

In der Wilkommensnachricht wird definiert, wie der spätere Anrufer in das Gespräche eingeführt wird. Hierzu muss der Nutzer das Feld Welcome Message befüllen mit einem beliebigen Text in deutscher Sprache.
Dieser Text wird dann später automatisiert dem Hörer vorgelesen. Es ist deshalb wichtig, hier dem Anrufer eine deutliche Erklärung zu lieferen,  was das Ziel der Befragung ist und wie diese durchgeführt wird. 

Beispieltext:
```
Hier Beispieltext einfügen
```

### Verabschiedenachricht ausformulieren

In der Verabschiedung sollte das grundsätzliche weitere Vorgehen beschrieben werden. Wichtig: die Auswertung der Fragen spielt bei der Verabschiedungsnachricht keine Rolle. Es empfiehlt sich auf jeden Falls zu erklären, wofür das bereitgestellte Wortpaar zu nutzen ist. 

Beispieltext:
```
Hier Beispieltext einfügen
```

### Frage hinzufügen

Um den Fragebogen zu befüllen wird eine einzelne Frage immer über das +-Symbol hinzugefügt. 
Als erste vergibt der Nutzer eine ID, praktisch einen Namen die der Frage zuzuordnen ist. Diese können frei gewählt werden und werden später in der Auswertung zugehörig zur Antwort angezeigt.

### Fragetext definieren 

Der Questiontext beschreibt, die Frage die dem Anrufer vorgelesen wird. Hier hilft es klar und einfach zu formulieren.  

Beispiel
```
Haben Sie sich während der letzten 2 Wochen in einem Risikogebiet aufgehalten?
```

 
### Fragetyp vergeben (Text/Zahl)

Beim Questiontyp vergibt der Nutzer die Art der Antwort. Radio beschreibt eine Frage mit mehreren Auswahlmöglichkeiten die der Anrufer mit Tastendruck auswählen kann. Mit der Date-Kategorie kann der Anrufer direkt Nummern über das Tastenfeld eingeben, um sie weiterzugeben. 

### Antwortmöglichkeit hinzufügen (bei Radio)

Wenn Sie eine Radio Frage erstellt haben, können Sie unterhalb des Fragetextes über das + Feld einzelne Antwortmöglichkeiten hinzufügen. Diese werden dem späten Anrufer vorgelesen. Die maximale Anzahl von Antwortmöglichkeiten hier ist 10. 
![Fragetext](https://i.ibb.co/2ktQ8Ky/Frage.png)

### Antwortmöglichkeit löschen

Die einzelnen Antwortmöglichkeiten lassen sich löschen, in dem der Nutzer auf den Mülleimer rechts neben der Antwortmöglichkeit klickt.
 
### Die Fragereihenfolge ändern 

Die Fragereihenfolge lassen sich auf zwei verschiedenen Wegen ändern. In jeder Frage werden Sortier-Pfeile angezeigt, mit Hilfe dieser Pfeile kann der Nutzer die Frage in der Reihenfolge nach oben oder nach unten verschieben. Außerdem gibt es auf der rechten Seite eine Übersicht über alle bisher erstellten Fragen. Dort kann der Nutzer die Fragen mit Drag and Drop neu sortieren. 

### Fragenreihenfolge aufzweigen(fork)

Wenn der Nutzer eine Frage aufzweigen wollen. Um beispielsweise bei einer Antwortmöglichkeit tiefer ins Detail zu gehen, so kann er dies tun in dem er den Fork Schieberegler betätigt. Darauf hin öffnet sich ein Menü, in dem der Nutzer auswählen kann, welche Frage nachfolgend sein soll, er muss nun für jede Antwortmöglichkeit eine Zielfrage definieren. Der Fragebogen läuft nach der geforkten Frage normal der Reihenfolge nach weiter. 

### Frage Löschen

Um eine Frage zu löschen kann der Nutzer einfach neben den Sortierpfeilen auf den Mülleimer drücken. Dann verschwindet die Frage.

### Undo / Redo Historie

Wenn der Nutzer einen Fehler gemacht hat, kann er die letzte Aktion rückgängig machen, in dem er in der Kopfzeile auf den Pfeil nach Links klickt. Möchte er die Änderung doch behalten, so klickt der Nutzer auf den Pfeil nach rechts. Dies ist ein nützliches Tool um einen bestimmten Stand des Fragebogens wieder herzustellen. 

### Fragebogen speichern

Der Fragebogen wird gespeichert über einen Druck auf die Diskette in der Kopfzeile. Eine automatische Speicherung findet nicht statt, deshalb ist es dringend zu empfehlen möglichst häufig zu speichern.  

### Fragebogen auswählen

Um einen Fragebogen zu wechseln, kann der Nutzer in der Kopfzeile das Drop-Down-Menü "Selecting existing Questionnaire" verwenden

### Fragebogen importieren
 
Um einen Fragebogen zu importieren den eine andere Quelle erstellt hat, gehen Sie auf die CovApp und wählen Sie bei den oberen Reitern Import aus. Anschließend wählen Sie die Json zum Import aus. 

eine Json Datein zum Import sieht ungefähr so aus:
<details>
  <summary>Quelltext</summary>

```javascript
{
    "metadata": {
        "name": "okjay",
        "owner": "foo@bar.de",
        "uuid": "77926ce0-59eb-495a-9760-4b7b1a916a57",
        "questions": [
            "a86a8d3a-568e-4a2e-bc2c-0a95f1054010",
            "6d237555-5487-4a9b-a7ca-b35ba3fb8c8c"
        ],
        "statements": [
            "14f6989c-b83c-4a8f-8473-b2c1916aacbc"
        ],
        "preludeText": "Okay was ist blyat text",
        "postludeText": "Hallo herzlich wilkommen in der Coronahotline\n",
        "lambdaEndpoint": ""
    },
    "questions": [
        {
            "id": "Frage",
            "text": "Wie geht es dir? ",
            "inputType": "radio",
            "uuid": "a86a8d3a-568e-4a2e-bc2c-0a95f1054010",
            "options": [
                "Gut",
                "nicht so gut"
            ]
        },
        {
            "id": "Frage 2",
            "text": "Wie alt bist du",
            "inputType": "date",
            "uuid": "6d237555-5487-4a9b-a7ca-b35ba3fb8c8c"
        }
    ],
    "statements": [
        {
            "uuid": "14f6989c-b83c-4a8f-8473-b2c1916aacbc",
            "conditions": [
                "d7e67a4a-ca58-4ff8-981a-9a3cabdec959"
            ],
            "trueText": "Das freut mich",
            "falseText": ":("
        }
    ],
    "conditions": [
        {
            "selected": [
                "a86a8d3a-568e-4a2e-bc2c-0a95f1054010"
            ],
            "uuid": "d7e67a4a-ca58-4ff8-981a-9a3cabdec959",
            "value": {
                "val": "0",
                "display": "Gut",
                "offset": 1
            },
            "operand": "=="
        }
    ]
}
```

</details>
<a name='Auswertung'/>

### Auswertung erstellen 

Die Auswertung bietet die Möglichkeit dem Anrufer bestimmte Sätze mitzuteilen basierend auf seinen Antworten. Um die Auswertung des Fragebogens zu beginnen, klickt der Nutzer auf die Glühbirne und wird um einen Statement-Namen gebeten.  

![Auswertung](https://i.ibb.co/syGgCjj/Condition.png)
  
### Statement anlegen

Das Statement ist der Name des Auswertungslogik. Ein komplettes Statement kann am Ende den Status Wahr oder Falsch einnehmen. Auf Basis dieses Status wird dem Anrufer, eine Information mitgeteilt. Es hilft hier einen beschreibenden Namen zu setzen, um leichter die Übersicht zu behalten. Anschließend klickt der Nutzer auf den "Add"-Knopf um das Statement zu kreieren.

### Statement formulieren

Anschließen sollte unter "change True Text" eine Ausgabe eingegeben werden die eintritt, falls das gesamt Statement wahr ist und unter "change false text" eine Ausgabe eingeben werden, die dann eintritt falls das Statement falsch ist. Wenn kein Text eingegeben wird, wird dem Anrufer nichts vorgelesen.

### Bedingung anlegen

Eine Bedingung ist wie ein kleines Sub-Statement. Sie kann auch Wahr oder Falsch sein, allerdings ist es auch möglich mehrer Bedingung mit Operatoren zu verknüpfen. Beim Hinzufügen der Bedingung wird der Nutzer gebeten, einen beschreibenden Namen zu vergeben 

### Bedingung / Statement Löschen

Eine Bedingung sowie auch ein ganzes Statement kann gelöscht werden in dem man auf den Mülleimer klickt.

### Operatoren

Im folgenden Bereich werden sie auf verschiedene Operatoren treffen, diese erklären wir kurz

- **==**  beschreibt das mathematische ist gleich
- **<=**  beschreibt kleiner gleich 
- **>=**  beschreibt größer gleich
- **!=**  beschreibt ungleich
- &&  verkettet mit einem und
- **||**  verkettet mit einem oder


|Operatoren       | Beschreibung  |  
| ------------- |:-------------:||
| ==   | das mathematische ist gleich |
|<=  | das mathematische ist gleich |
| >=   | das mathematische ist gleich |
| !=   | das mathematische ist gleich |
| &&   | das mathematische ist gleich |
| **||**  | das mathematische ist gleich |

### Wenn/Dann Fall festlegen

Um eine Bedingung zu kreieren, müssen Wenn Dann Fälle vergeben werden. Unter Questions wählt der Nutzer eine Frage aus auf die er referenzieren möchte. Anschließend wählt er ein logischen Operator wie z.B. gleich, größer gleich, ungleich, kleiner gleich. Dennach wird eine Antwortmöglichkeit ausgewählt auf die die Frage verweist. 
Bei einer Radio-Frage sieht eine Wenn dann Fall so aus: Frage 1  == Antwortmöglichkeit a. Wenn der Anrufer nun a) bei Frage 1 auswählt wird der Statement True Text ausgegeben und bei einer anderen Auswahl wird der Statement False Text ausgegeben

### Verkettung anderer Bedingungen durch UND/ODER 

Innerhalb eines Statements können mehrere Bedingungen miteinander verknüpft werden. Hierzu gibt es die logischen und und logischen oder Operatoren. Fügt man innerhalb eines einzelnen Statement eine 2. Condition hinzu, so entsteht zwischen den beiden Conditions automatisch ein freies Feld welches befüllt werden muss 
<a name='Eval'/>

### Statementbedingungen überprüfen

Um zu überprüfen, ob man alles logisch ausgefüllt würde, hat man die Möglichkeit ein Prozessdurchlauf in dem Statement-Generator zu machen, hierzu drückt der Nutzer oben auf die Augen Option und gibt die jeweilige Antwortmöglichkeiten für jede Frage ein. Anschließend drückt er auf Eval und bekommt die Antwort die auch der Anrufer bekommen würde. Dieses Werkzeug, soll helfen zu überprüfen, ob die Statements richtig ausgefüllt wurden. 

### Statement Speichern

Um ein Statement zu speichern klickt der Nutzer einfach oben auf die Diskette. Damit speichert er den aktuellen Stand der  Auswertung und des Fragebogens


### Fragebogen exportieren 

Um den Fragegbogen zu exportieren, klickt der Nutzer auf Export. Er bekommt eine Json Datei, die er anderen zur Verfügung stellen kann, oder für sich selber als Sicherung behalten kann. 

