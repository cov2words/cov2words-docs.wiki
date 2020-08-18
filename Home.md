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

- User

Der Nutzer hat die Rolle den späteren Gesprächsablauf zu definieren. Hierfür kann er Fragen  erstellen, Textpassagen hinterlegen und die Auswertungenschablone erstellen. Wie er dies genau macht klärt der folgende Abschnitt. 

-- einloggen / registrieren

--- registrieren
Falls der Nutzer noch keine Konto-Daten hat, kann er sich über die Signup-Option ein neues Konto erstellen. Dazu gibt er einfach eine Email an und ein Kennwort, welches mindestens 6 Stellen hat. Eine Verifikation der Emailadresse findet nicht statt. 
--- einloggen 
Wenn der Nutzer bereits ein Konto besitzt kann er sich einfach mit seiner Email-Adresse und seinen Kennwort einloggen. 
--- Passwort vergessen  / ändern 
Hat der Nutzer sein Kennwot vergessen oder möchte er dieses ändern, so muss er sich vertrauenvoll an den Adminstrator wenden 
-- Fragebogen erstellen
Der Fragebogen stellt den späteren Gesprächsablauf da. Hier erstellt der Nutzer den Leitfaden mit Fragen, die der Anrufer erhält. Dies tut er in dem er in der Kopfzeile "Create New" auswählt und einen geeignete Namen vergibt. 
--- Welcomenachricht ausformulieren
In der Wilkommensnachricht wird definiert, wie der spätere Anrufer in das Gespräche eingeführt wird. Hierzu muss der Nutzer das Feld Welcome Message befüllen mit einem beliebigen Text in deutscher Sprache.
Dieser Text wird dann später automatisiert dem Hörer vorgelesen. Es ist deshalb wichtig, hier dem Anrufer eine deutliche Erklärung zu lieferen,  was das Ziel der Befragung ist und wie diese durchgeführt wird. 
--- Verabschiedenachricht ausformulieren
In der Verabschiedung sollte das grundsätzliche weitere Vorgehen beschrieben werden. Wichtig: die Auswertung der Fragen spielt bei der Verabschiedungsnachricht keine Rolle. Es empfiehlt sich auf jeden Falls zu erklären, wofür das bereitgestellte Wortpaar zu nutzen ist. 
--- Frage hinzufügen
Um den Fragebogen zu befüllen wird eine einzelne Frage immer über das +-Symbol hinzugefügt. 
Als erste vergibt der Nutzer eine ID, praktisch einen Namen die der Frage zuzuordnen ist. Diese können frei gewählt werden und werden später in der Auswertung zugehörig zur Antwort angezeigt. 
Der Questiontext beschreibt, die Frage die dem Anrufer vorgelesen wird. Hier hilft es klar und einfach zu formulieren. 
Beim Questiontyp vergibt der Nutzer die Art der Antwort. Radio beschreibt eine Frage mit mehreren Auswahlmöglichkeiten die der Anrufer mit Tastendruck auswählen kann. Mit der Date-Kategorie kann der Anrufer direkt Nummern über das Tastenfeld eingeben, um sie weiterzugeben. 


--- Fragestellung ändern
--- Fragetyp vergeben (Text/Zahl)
--- Antwortmöglichkeit hinzufügen (bei text)
--- Antwortmöglichkeit löschen
--- Fragenreihenfolge ändern
--- Undo Historie
--- Fragenreihenfolge aufzweigen (fork)
--- Frage Löschen
-- Fragebogen auswählen
-- Fragebogen speichern
-- Fragebogen importieren  (fehlt noch)
-- Auswertung erstellen 
--- Statement anlegen
--- Bedingung anlegen
--- Bedingung Löschen
--- Wenn/Dann Fall festlegen
--- Verkettung anderer Bedingungen durch UND/ODER 
--- Statement formulieren
--- Statementbedingungen überprüfen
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