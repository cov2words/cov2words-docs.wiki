# Cov2words
Bürgern, die auf der Suche nach kompetenten Handlungsempfehlungen sind, soll mit einer Hotline eine erste Anlaufstelle geboten werden. Hier wird mit den Anrufern ein umfassender Fragebogen zum Thema Ansteckungsrisiko und gesundheitlicher Situation durchgesprochen. Der durchgeführte Fragebogen ist dem Selbsttest der Berliner Charité nachempfunden.

Neben einer kompetenten Handlungsempfehlungen und Informationen zum weiteren Vorgehen, erhält der Anrufer ein Wortpaar. Über die zwei Wörter können im Anschluss, die im Telefonat gemachten Angaben, nachvollzogen werden (siehe https://wirvsvirus-pwa.firebaseapp.com/). Diese Lösung codiert unter Achtung des Datenschutzes ausschließlich das Wortpaar zu dem gegebenem Antwortverlauf und ist somit nicht personenspezifisch.

Es liegt somit im Ermessen des Anrufers, ob er seine Antworten durch Weitergabe der Wörter an Dritte weitergibt. Kliniken und Praxen nutzen bereits den QR-Code als Schnittstelle für ihre existierenden Krankenhausinformationssysteme. Wir wandeln das Wortpaar ebenfalls in einen standardisierten QR-Code um und stützen somit den bereits existierenden Prozess.

## Tabelle
1. <a href="#Start">Der Start</a>
2. <a href="#Voraussetzung">Vorausetzungen</a>
1. <a href="#Connect">Amazon Connect</a>
1. <a href="#Lambda">Amazon Lambda</a>
1. <a href="#Firebase">Firebase</a>
1. <a href="#webapp">Aufspielen Clinic Webapp</a>
1. <a href="#User">Anwendungsfälle</a>
1. <a href="#Admin">Administrator</a>
1. <a href="#Nutzer">Nutzer</a>
1. <a href="#Fragebogen">Fragebogen erstellen</a>
1. <a href="#Import">Fragebogen importieren</a>
1. <a href="#Auswertung">Auswertung erstellen</a>
1. <a href="#Eval">Auswertung evaluieren</a>
1. <a href="#Export">Fragebogen exportieren</a>
  1. <a href="#Lookout">Ausblick</a>
  1. <a href="#Danksagung">Danksagung</a>
 
<a name='Start'/>

# Der Start

Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
<a name='Voraussetzung'/>

## Voraussetzungen 
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
### aws, firebase
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
### aws IAM roles, Amazon Connect, Amazon Lambda
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. 
<a name='Connect'/>

## Amazon Connect
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. 
### AWS einrichten
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
### Telefonnummer request
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
### Contactflows import 
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
<a name='Lambda'/>

## Amazon Lambda
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
### funktion anlegen und import aus template
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
<a name='Firebase'/>

## Firebase
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
### Projekt anlegen
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
#### Authentication E-Mail-Adresse/Passwort anlegen
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
#### potentiellen Editor anlegen entweder direkt in firebase console oder über webapp signup
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
#### Database anlegen/ regeln konfigurtieren
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
<a name='Webapp'/>

## Aufspielen Clinic WebApp
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
<a name='User'/>

# Anwendungsfälle
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
<a name='Admin'/>

## Administrator
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
### Nutzer anlegen im Backend
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
###  Telefonnummer anlegen im Amazon Connect
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
### Transfer Questionnaire: Fragebogen Export aus Clinic App + Import in Amazon Connect
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
#### Fragebogen exportieren
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
#### import in amazon connect  
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
#### Lambdafunktion einbinden (einbinden) in importierten Contactflow
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
### Testen des Fragebogens
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
### Fragebogen löschen
Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
<a name='Nutzer'/>

## Nutzer

Der Nutzer hat die Rolle den späteren Gesprächsablauf zu definieren. Hierfür kann er Fragen  kreieren, Textpassagen hinterlegen und die Auswertungsschablone erstellen. Wie er dies genau macht klärt der folgende Abschnitt. 

### Nutzer einloggen / registrieren

### Nutzer Registrieren
Falls der Nutzer noch keine Konto-Daten hat, kann er sich über die Signup-Option ein neues Konto erstellen. Dazu gibt er einfach eine Email an und ein Kennwort, welches mindestens 6 Stellen hat. Eine Verifikation der Emailadresse findet nicht statt. 
### Nutzer einloggen 
Wenn der Nutzer bereits ein Konto besitzt kann er sich einfach mit seiner Email-Adresse und seinen Kennwort einloggen. 
### Passwort vergessen  / ändern 
Hat der Nutzer sein Kennwot vergessen oder möchte er dieses ändern, so muss er sich vertrauensvoll an den Adminstrator wenden.
<a name='Fragebogen'/>
 
## Fragebogen erstellen
Der Fragebogen stellt den späteren Gesprächsablauf da. Hier erstellt der Nutzer den Leitfaden mit Fragen, die der Anrufer erhält. Dies tut er in dem er in der Kopfzeile "Create New" auswählt und einen geeignete Namen vergibt. 
### Wilkommensnachricht  ausformulieren
In der Wilkommensnachricht wird definiert, wie der spätere Anrufer in das Gespräche eingeführt wird. Hierzu muss der Nutzer das Feld Welcome Message befüllen mit einem beliebigen Text in deutscher Sprache.
Dieser Text wird dann später automatisiert dem Hörer vorgelesen. Es ist deshalb wichtig, hier dem Anrufer eine deutliche Erklärung zu lieferen,  was das Ziel der Befragung ist und wie diese durchgeführt wird. 
### Verabschiedenachricht ausformulieren
In der Verabschiedung sollte das grundsätzliche weitere Vorgehen beschrieben werden. Wichtig: die Auswertung der Fragen spielt bei der Verabschiedungsnachricht keine Rolle. Es empfiehlt sich auf jeden Falls zu erklären, wofür das bereitgestellte Wortpaar zu nutzen ist. 
### Frage hinzufügen
Um den Fragebogen zu befüllen wird eine einzelne Frage immer über das +-Symbol hinzugefügt. 
Als erste vergibt der Nutzer eine ID, praktisch einen Namen die der Frage zuzuordnen ist. Diese können frei gewählt werden und werden später in der Auswertung zugehörig zur Antwort angezeigt.
### Fragetext definieren 
Der Questiontext beschreibt, die Frage die dem Anrufer vorgelesen wird. Hier hilft es klar und einfach zu formulieren. 
### Fragetyp vergeben (Text/Zahl)
Beim Questiontyp vergibt der Nutzer die Art der Antwort. Radio beschreibt eine Frage mit mehreren Auswahlmöglichkeiten die der Anrufer mit Tastendruck auswählen kann. Mit der Date-Kategorie kann der Anrufer direkt Nummern über das Tastenfeld eingeben, um sie weiterzugeben. 
### Antwortmöglichkeit hinzufügen (bei Radio)
Über das + Feld lassen sich einzelne Antwortmöglichkeiten hinzufügen. Diese werden dem späten Anrufer auch vorgelesen. Die maximale Anzahl von Antwortmöglichkeiten hier ist 9. 
### Antwortmöglichkeit löschen
Die einzelnen Antwortmöglichkeiten lassen sich löschen, in dem der Nutzer auf den Mülleimer rechts neben der Antwortmöglichkeit klickt. 
### Die Fragereihenfolge ändern 
Die Fragereihenfolge lassen sich auf zwei verschiedenen Wegen ändern. In jeder Frage werden Sortier-Pfeile angezeigt, mit Hilfe dieser Pfeile kann der Nutzer die Frage in der Reihenfolge nach oben oder nach unten verschieben. Außerdem gibt es auf der rechten Seite eine Übersicht über alle bisher erstellten Fragen. Dort kann der Nutzer die Fragen mit Drag and Drop neu sortieren. 
### Fragenreihenfolge aufzweigen(fork)
Wenn der Nutzer eine Frage aufzweigen wollen. Um beispielsweise bei einer Antwortmöglichkeit tiefer ins Detail zu gehen, so kann er dies tun in dem er den Fork Schieberegler betätigt. Darauf hin öffnet sich ein Menü, in dem der Nutzer auswählen kann, welche Frage nachfolgend sein soll, er muss nun für jede Antwortmöglichkeit eine Zielfrage definieren. Der Fragebogen läuft nach der geforkten Frage normal der Reihenfolge nach weiter. 
### Frage Löschen
Um eine Frage zu löschen kann der Nutzer einfach neben den Sortierpfeilen auf den Mülleimer drücken. Dann verschwindet die Frage
### Undo / Redo Historie
Wenn der Nutzer einen Fehler gemacht hat, kann er die letzte Aktion rückgängig machen, in dem er in der Kopfzeile auf den Pfeil nach Links klickt. Möchte er die Änderung doch behalten, so klickt der Nutzer auf den Pfeil nach rechts. Dies ist ein nützliches Tool um einen bestimmten Stand des Fragebogens wieder herzustellen. 
### Fragebogen speichern
Der Fragebogen wird gespeichert über einen Druck auf die Diskette in der Kopfzeile. Eine automatische Speicherung findet nicht statt, deshalb ist es dringend zu empfehlen möglichst häufig zu speichern.  
### Fragebogen auswählen
Um einen Fragebogen zu wechseln, kann der Nutzer in der Kopfzeile das Drop-Down-Menü "Selecting existing Questionnaire" verwenden
<a name='Import'/>

## Fragebogen importieren  (fehlt noch)
<a name='Auswertung'/>

## Auswertung erstellen 
Die Auswertung bietet die Möglichkeit dem Anrufer bestimmte Sätze mitzuteilen basierend auf seinen Antworten. Um die Auswertung des Fragebogens zu beginnen, klickt der Nutzer auf die Glühbirne und wird um einen Statement-Namen gebeten.    
### Statement anlegen
Das Statement ist der Name des Auswertungslogik. Ein komplettes Statement kann am Ende den Status Wahr oder Falsch einnehmen. Auf Basis dieses Status wird dem Anrufer, eine Information mitgeteilt. Es hilft hier einen beschreibenden Namen zu setzen, um leichter die Übersicht zu behalten. Anschließend klickt der Nutzer auf den "Add"-Knopf um das Statement zu kreieren.
### Statement formulieren
Anschließen sollte unter "change True Text" eine Ausgabe eingegeben werden die eintritt, falls das gesamt Statement wahr ist und unter "change false text" eine Ausgabe eingeben werden, die dann eintritt falls das Statement falsch ist. Wenn kein Text eingegeben wird, wird dem Anrufer nichts vorgelesen
### Bedingung anlegen
Eine Bedingung ist wie ein kleines Sub-Statement. Sie kann auch Wahr oder Falsch sein, allerdings ist es auch möglich mehrer Bedingung mit Operatoren zu verknüpfen. Beim Hinzufügen der Bedingung wird der Nutzer gebeten, einen beschreibenden Namen zu vergeben 
### Bedingung / Statement Löschen
Eine Bedingung sowie auch ein ganzes Statement kann gelöscht werden in dem man auf den Mülleimer klickt. 
### Wenn/Dann Fall festlegen
Um eine Bedingung zu kreieren, müssen Wenn Dann Fälle vergeben werden. Unter Questions wählt der Nutzer eine Frage aus auf die er referenzieren möchte. Anschließend wählt er ein logischen Operator wie z.B. gleich, größer gleich, ungleich, kleiner gleich. Dennach wird eine Antwortmöglichkeit ausgewählt auf die die Frage verweist. 
Bei einer Radio-Frage sieht eine Wenn dann Fall so aus: Frage 1  == Antwortmöglichkeit a. Wenn der Anrufer nun a) bei Frage 1 auswählt wird der Statement True Text ausgegeben und bei einer anderen Auswahl wird der Statement False Text ausgegeben
### Verkettung anderer Bedingungen durch UND/ODER 
Innerhalb eines Statements können mehrere Bedingungen miteinander verknüpft werden. Hierzu gibt es die logischen und und logischen oder Operatoren. Fügt man innerhalb eines einzelnen Statement eine 2. Condition hinzu, so entsteht zwischen den beiden Conditions automatisch ein freies Feld welches befüllt werden muss 
<a name='Eval'/>

## Statementbedingungen überprüfen
Um zu überprüfen, ob man alles logisch ausgefüllt würde, hat man die Möglichkeit ein Prozessdurchlauf in dem Statement-Generator zu machen, hierzu drückt der Nutzer oben auf die Augen Option und gibt die jeweilige Antwortmöglichkeiten für jede Frage ein. Anschließend drückt er auf Eval und bekommt die Antwort die auch der Anrufer bekommen würde. Dieses Werkzeug, soll helfen zu überprüfen, ob die Statements richtig ausgefüllt wurden. 
### Statement Speichern
Um ein
<a name='Export'/>

## Fragebogen exportieren 

<a name='Lookout'/>

# Blick in die Zukunft
Es gibt noch vielerlei Dinge, die wir gerne umsetzen würden zu denen uns nur leider die Zeit fehlt. Zu ein zwei dieser Sachen, haben wir bereits eine Vision oder auch einen konkreteren Plan, den wir zeitlich jedoch noch nicht umsetzen konnten.
## Fragebogen Export zu OnlineSurveys oder Chatbots
Wir hätten gerne die Möglichkeit, die erstellen Fragebögen nicht nur über das Telefon anzubieten. Die Möglichkeit direkt einen Chatbot, eine Web-App etc. anzubieten würde helfen um den Patienten viele verschiedene Möglichkeiten der Selbstdiagnose zu bieten, ohne einen Mehraufwand bei der Erstellungen zu verursachen
## Vision automatisierte Symtomerkennung
Wir stehen im Austausch mit verschiedenen internationalen Medizinprofessoren um eine Möglichkeit der automatisierten Symptomerkennung mit Hilfe von künstlicher Intelligenz zu prüfen. Patienten tendieren dazu, ihre Symptome nicht objektiv zu beschreiben, eine automatisierte Erkennung von Kurzatmigkeit und anderen Atemwegsproblemen könnte medizinischem Personal, bei einer Diagnose helfen.  
<a name='Danksagung'/>

# Danksagung
Vielen Dank gilt vor allen unseren Teammitgliedern die uvon Tag 1 an Nächte lang durchgearbeitet haben, im Speziellen Aaron Szerencses, Alexander Schoenhals, Anna Lueders, Christopher Seidemann, Fabian Lueders, Philip Ehret, Ruben Koch, und Thomas Hepp die dieses Projekt ohne Erwartung einer finanzielle Unterstützung getragen haben.
## Helfer, Hackathons
Vielen Dank gilt weiterhin den Organisatoren der Hackathons WirvsVirus, VsVirus, CodevsCovid19, PandemicResponse Hackathon. Nicht nur haben ihre Jurys einen exzellenten Geschmack bewiesen, wir wurden des weiteren auch immer während unseren Vorhaben exzellent unterstützt und haben viele tolle Experten kennengelernt. Im Speziellen wollen wir uns bedanken bei Dr. Thieme von der Charité Berlin für die großartigen Einblicke, die er uns geben konnte zu Beginn der Pandemie und dafür, dass er unseren Fokus auf die wichtigen Bereiche gelenkt hat. Bei Holke Brammer von Projekt Together der viel organisiert hat und uns mit den richtigen Experte zusammengebracht hat. Bei Silvan Leihbacher, Yannick Zehnder und Thimo Hahn von Hack Zürich für die Motivation in den Dürrenperioden, sowie für die Denkanstöße. Sowie bei Dr. Jesus Florer Soler von der Universisdad Madrid und bei Dr. Hugo Alexandre Ferreira Universidade de Lisbo für die fachliche Expertise.   
## Regierungen
Desweiteren möchten wir uns bei der Bundesregierung speziell dem Bundeskanzleramt bedanken für die Durchführung des Hackathons und des Solution Enablers. Außerdem gilt unsere Dank dem Bundesministerium für Bildung und Forschung sowie dem Prototypefund für die finanzielle Unterstützung unseres Vorhabens. Ebenfalls bedanken möchten wir uns bei der Schweizer Regierung für Ihre fachliche und monetäre Unterstützung des Vorhabens, sowie bei der amerikanischen Regierung und des Department of Health & Human Services für die Unterstützung. 
## privater Dank
Vielen Dank geht auch an alle Freunde, Verlobte, Bekannte und Familienmitglieder, die unsere Gefühlsspektren die von fassungsloser Enttäuschung bis hin zu ungerechtfertigter Angeberei reichten, ertragen mussten. 
#FAQ
## Seid ihr Behinert?!!?
###ja
###