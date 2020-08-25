```
Information about:
- content devpost/landignpage

Getting started
- voraussetzungen 
-- aws, firebase
--- aws IAM roles, Amazon Connect, Amazon Lambda 

- Amazon Connect Instanz einrichten
-- Telefonnummer request
-- Contactflows import 

- Amazon Lambda
-- funktion anlegen und import aus template

- Firebase
-- Projekt anlegen
--- Authentication E-Mail-Adresse/Passwort anlegen
---- potentiellen Editor anlegen entweder direkt in firebase console oder über webapp signup
--- Database anlegen/ regeln konfigurtieren

- Hosting Clinic WebApp
-- npm build (amplify der firebase hosting)


UseCases
- Administrator
-- Nutzer anlegen im Backend
-- Telefonnummer anlegen im Amazon COnnect
-- Transfer Questionnaire: Fragebogen Export aus Clinic App + Import in Amazon Connect
--- Fragebogen exportieren
--- import in amazon connect  
--- Lambdafunktion einbinden (einbinden) in importierten Contactflow
-- Testen des Fragebogens
-- Fragebogen löschen

# Nutzer

Der Nutzer hat die Rolle den späteren Gesprächsablauf zu definieren. Hierfür kann er Fragen  erstellen, Textpassagen hinterlegen und die Auswertungenschablone erstellen. Wie er dies genau macht klärt der folgende Abschnitt. 

## Nutzer einloggen / registrieren

### Nutzer Registrieren
Falls der Nutzer noch keine Konto-Daten hat, kann er sich über die Signup-Option ein neues Konto erstellen. Dazu gibt er einfach eine Email an und ein Kennwort, welches mindestens 6 Stellen hat. Eine Verifikation der Emailadresse findet nicht statt. 
### Nutzer einloggen 
Wenn der Nutzer bereits ein Konto besitzt kann er sich einfach mit seiner Email-Adresse und seinen Kennwort einloggen. 
### Passwort vergessen  / ändern 
Hat der Nutzer sein Kennwot vergessen oder möchte er dieses ändern, so muss er sich vertrauenvoll an den Adminstrator wenden 
## Fragebogen erstellen
Der Fragebogen stellt den späteren Gesprächsablauf da. Hier erstellt der Nutzer den Leitfaden mit Fragen, die der Anrufer erhält. Dies tut er in dem er in der Kopfzeile "Create New" auswählt und einen geeignete Namen vergibt. 
### Welcomenachricht ausformulieren
In der Wilkommensnachricht wird definiert, wie der spätere Anrufer in das Gespräche eingeführt wird. Hierzu muss der Nutzer das Feld Welcome Message befüllen mit einem beliebigen Text in deutscher Sprache.
Dieser Text wird dann später automatisiert dem Hörer vorgelesen. Es ist deshalb wichtig, hier dem Anrufer eine deutliche Erklärung zu lieferen,  was das Ziel der Befragung ist und wie diese durchgeführt wird. 
--- Verabschiedenachricht ausformulieren
In der Verabschiedung sollte das grundsätzliche weitere Vorgehen beschrieben werden. Wichtig: die Auswertung der Fragen spielt bei der Verabschiedungsnachricht keine Rolle. Es empfiehlt sich auf jeden Falls zu erklären, wofür das bereitgestellte Wortpaar zu nutzen ist. 
--- Frage hinzufügen
Um den Fragebogen zu befüllen wird eine einzelne Frage immer über das +-Symbol hinzugefügt. 
Als erste vergibt der Nutzer eine ID, praktisch einen Namen die der Frage zuzuordnen ist. Diese können frei gewählt werden und werden später in der Auswertung zugehörig zur Antwort angezeigt.
--- Fragetext definieren 
Der Questiontext beschreibt, die Frage die dem Anrufer vorgelesen wird. Hier hilft es klar und einfach zu formulieren. 
--- Fragetyp vergeben (Text/Zahl)
Beim Questiontyp vergibt der Nutzer die Art der Antwort. Radio beschreibt eine Frage mit mehreren Auswahlmöglichkeiten die der Anrufer mit Tastendruck auswählen kann. Mit der Date-Kategorie kann der Anrufer direkt Nummern über das Tastenfeld eingeben, um sie weiterzugeben. 
--- Antwortmöglichkeit hinzufügen (bei Radio)
Über das + Feld lassen sich einzelne Antwortmöglichkeiten hinzufügen. Diese werden dem späten Anrufer auch vorgelesen. Die maximale Anzahl von Antwortmöglichkeiten hier ist 9. 
--- Antwortmöglichkeit löschen
Die einzelnen Antwortmöglichkeiten lassen sich löschen, in dem der Nutzer auf den Mülleimer rechts neben der Antwortmöglichkeit klickt. 
--- Fragenreihenfolge ändern
Die Fragereihenfolge lassen sich auf zwei verschiedenen Wegen ändern. In jeder Frage werden Sortier-Pfeile angezeigt, mit Hilfe dieser Pfeile kann der Nutzer die Frage in der Reihenfolge nach oben oder nach unten verschieben. Außerdem gibt es auf der rechten Seite eine Übersicht über alle bisher erstellten Fragen. Dort kann der Nutzer die Fragen mit Drag and Drop neu sortieren. 
--- Fragenreihenfolge aufzweigen (fork)
Wenn der Nutzer eine Frage aufzweigen wollen. Um beispielsweise bei einer Antwortmöglichkeit tiefer ins Detail zu gehen, so kann er dies tun in dem er den Fork Schieberegler betätigt. Darauf hin öffmet sich ein Menü, in dem der Nutzer auswählen kann, welche Frage nachfolgend sein soll, er muss nun für jede Antwortmöglichkeit eine Zielfrage definieren. Der Fragebogen läuft nach der geforkten Frage normal der Reihenfolge nach weiter. 
--- Frage Löschen
Um eine Frage zu löschen kann der Nutzer einfach neben den Sortierpfeilen auf den Mülleimer drücken. Dann verschwindet die Frage
--- Undo / Redo Historie
Wenn der Nutzer einen Fehler gemacht hat, kann er die letzte Aktion rückgängig machen, in dem er in der Kopfzeile auf den Pfeil nach Links klickt. Möchte er die Änderung doch behalten, so klickt der Nutzer auf den Pfeil nach rechts. Dies ist ein nützliches Tool um einen bestimmten Stand des Fragenbogens wieder herzustellen. 
-- Fragebogen speichern
Der Fragebogen wird gespeichert über einen Druck auf die Diskette in der Kopfzeile. Eine automatische Speicherung findet nicht statt, deshalb ist es dringend zu empfehlen möglichst häufig zu speichern.  
-- Fragebogen auswählen
Um einen Fragebogen zu wechseln, kann der Nutzer in der Kopfzeile das Drop-Down-Menü "Selecting existing Questionnaire" verwenden
-- Fragebogen importieren  (fehlt noch)
-- Auswertung erstellen 
Die Auswertung bietet die Möglichkeit dem Anrufer bestimmte Sätze mitzuteilen basierend auf seinen Antworten. Um die Auswertung des Fragebogens zu beginnen, klickt der Nutzer auf die Glühbirne und wird um einen Statement-Namen gebeten.    
--- Statement anlegen
Das Statement ist der Name des Auswertungslogikteils. Da komplette Statement kann am Ende den Status Wahr oder Falsch einnehmen. Auf Basis dieses Statuses wird dem Anrufer, eine Information mitgeteilt. Es hilft hier einen beschreibenden Namen zu setzen, um leichter die Übersicht zu behalten. Anschließend klickt der Nutzer auf den "Add"-Knopf um das Statement zu kreieren.
--- Statement formulieren
Anschließen sollte unter "change True Text" eine Ausgabe eingegeben werden die eintritt, falls das gesamt Statement wahr ist und unter "change false text" eine Ausgabe eingeben werden, die dann eintritt falls das Statement falsch ist. Wenn kein Text eingegeben wird, wird dem Anrufer nichts vorgelesen
--- Bedingung anlegen
Eine Bedingung ist wie ein kleines Sub-Statement. Sie kann auch Wahr oder Falsch sein, allerdings ist es auch möglich mehrer Bedingung mit Operatoren zu verknüpfen. Beim Hinzufügen der Bedingung wird der Nutzer gebeten, einen beschreibenden Namen zu vergeben 
--- Bedingung / Statement Löschen
Eine Bedingung sowie auch ein ganzes Statement kann gelöscht werden in dem man auf den Mülleimer klickt. 
--- Wenn/Dann Fall festlegen
Um eine Bedingung zu kreeiren, müssen Wenn Dann Fälle vergeben werden. Unter Questions wählt der Nutzer eine Frage aus auf die er referenzieren möchte. Anschließend wählt er ein logischen Operator wie z.B. gleich, größer gleich, ungleich, kleiner gleich. Dennach wird eine Antwortmöglichkeit ausgewählt auf die die Frage verweist. 
Bei einer Radio-Frage sieht eine Wenn dann Fall so aus: Frage 1  == Antwortmöglichkeit a. Wenn der Anrufer nun a) bei Frage 1 auswählt wird der Statement True Text ausgegeben und bei einer anderen Auswahl wird der Statement False Text ausgegeben
--- Verkettung anderer Bedingungen durch UND/ODER 
Innerhalb eines Statements können mehrere Bedingungen miteinander verknüpft werden. Hierzu gibt es die logischen und und logischen oder Operatoren. Fügt man innerhalb eines einzelnen Statement eine 2. Condition hinzu, so entsteht zwischen den beiden Conditions automatisch ein freies Feld welches befüllt werden muss 
--- Statementbedingungen überprüfen
Um zu überprüfen, ob man alles logisch ausgefüllt würde, hat man die Möglichkeit ein Probedurchlauf zu machen, dazu gibt man oben b
--- Statement Speichern
-- Fragebogen exportieren 


outlook
- Fragebogen export zu OnlineSurveys oder Chatbots


credits / Acknowledgements
- Helfer, Hackathons, Stackoverflow, Charité Universidad el Madrido


FAQ
- Seid ihr Behinert?!!?
-- ja
```