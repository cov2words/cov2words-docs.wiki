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
Der Fragebogen stellt den späteren Gesprächsablauf da. Hier erstellt der Nutzer den Leitfaden mit Fragen, die der Anrufer erhält. 
--- Welcomenachricht ausformulieren
In der Wilkommensnachricht wird definiert, wie der spätere Anrufer in das Gespräche eingeführt wird. Hierzu muss der Nutzer das Feld Welcome Message befüllen mit einem beliebigen Text in deutscher Sprache.
Dieser Text wird dann später automatisiert dem Hörer vorgelesen. Es ist deshalb wichtig, hier dem Anrufer eine deutliche Erklärung zu lieferen,  was das Ziel der Befragung ist um ihn zu verunsichern. 
--- Verabschiedenachricht ausformulieren
--- Frage hinzufügen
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