# Cov2words
Bürgern, die auf der Suche nach kompetenten Handlungsempfehlungen sind, soll mit einer Hotline eine erste Anlaufstelle geboten werden. Hier wird mit den Anrufern ein umfassender Fragebogen zum Thema Ansteckungsrisiko und gesundheitlicher Situation durchgesprochen. Der durchgeführte Fragebogen ist dem Selbsttest der Berliner Charité nachempfunden.

Neben einer kompetenten Handlungsempfehlungen und Informationen zum weiteren Vorgehen, erhält der Anrufer ein Wortpaar. Über die zwei Wörter können im Anschluss, die im Telefonat gemachten Angaben, nachvollzogen werden. Diese Lösung codiert unter Achtung des Datenschutzes ausschließlich das Wortpaar zu dem gegebenem Antwortverlauf und ist somit nicht personenspezifisch.

Es liegt somit im Ermessen des Anrufers, ob er seine Antworten durch Weitergabe der Wörter an Dritte weitergibt. Kliniken und Praxen nutzen bereits den QR-Code als Schnittstelle für ihre existierenden Krankenhausinformationssysteme. Wir wandeln das Wortpaar ebenfalls in einen standardisierten QR-Code um und stützen somit den bereits existierenden Prozess.

## Tabelle
1. <a href="#Start">Der Start</a>
2. <a href="https://github.com/cov2words/cov2words-docs/wiki/Voraussetzungen">Vorausetzungen</a>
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

Im folgenden Abschnitt werden die Grundvoraussetzungen geklärt, die zur Bedienung der Cov2Words Webapp nötig sind. Auch wenn es nach viel aussieht sollte es Ihnen möglich sein, auch ohne große Kenntnisse in den vorgestellten Technologien, eine lauffähige Hotline in 1h-2h zu realisieren. Das haben zu mindest unsere Tests gezeigt. Sollten Sie trotzdem auf irgendwelche Probleme stoßen, die Sie nicht lösen können, zögern Sie nicht und kontaktieren Sie uns im [Slack](https://join.slack.com/t/cov2words/shared_invite/zt-gxpfrfid-pi06UQM~bDh8TzZNzG_vGQ) oder per [Mail](fl@2words.org).  

<a name='Voraussetzung'/>

## Voraussetzungen 

Die Voraussetzung zum Betreiben der cov2words-Webapp sind: 
-AWS Cloud Account
-Firebase Account
-User mit Verständnis von Aussagenlogik 



### aws
Amazon web services ist ein Dienst der eine IT-Infrastruktur auf Abruf bietet. Wir nutzen diesen Service in erster Linie um mit Hilfe von Connect ein digitales Callcenter zu betrieben. Außerdem nutzen wir verschiedene andere Dienste um Berechnungen durchzuführen und eine Webseite zu betreiben. 


#### IAM Rollen

Innerhalb des aws bekommt ein Nutzer verschiedene Rollen, mit denen er Zugriff auf verschiedene Anwendungen bekommt. Sie werden bei Amazon Permission genannt. Um unser Produkt zu hosten brauchen sie folgende Permission:

- AWSLambdaFullAccess
- AWSServiceRoleForAmazonConnect

#### Amazon Connect

Amazon Connect ist ein digitales Callcenter. Es bietet dem Anwender die Möglichkeit verschiedene Gesprächsabläufe vorzudefinieren und automatisiert oder auch mit realen Menschen verschiedene Abläufe durchzuspielen. Wir nutzen Amazon Connect um den Anrufer durch den Fragebogen zu führen und ihm am Ende eine Handlungsempfehlung zu übergeben. Grundkenntnisse in Amazon Connect sind zu empfehlen, das Tool ist jedoch so intuitiv, dass es keine Herausforderung für einen IT-versierten Nutzer sein sollte. 

#### Amazon Lambda 

Amazon Lambda ist ein Dienst der Rechenroutinnen innerhalb der Cloud ausführt. Wir nutzen den Dienst um die Auswertung für den Patienten innerhalb von der Connect Instanz zu berechnen.  

#### Google Firebase

Wir nutzen google Firebase für die Authentifizierung und das Speichern der Fragebögen.

<a name='Connect'/>

## Amazon connect Instanz einrichten

Um die Amazon Connect Instanz einzurichten, meldet man sich in den amazon web services an. In der Suchleiste sucht man nun nach Connect. Und wählt Amazon Connect einrichten aus. Der nun folgende Leitfaden ist relativ intuitiv. Unten ist beschrieben, welche Auswahl zu treffen sind. 


- Region auswählen, -> Frankfurt
- subdomain namen -> frei wählbar
- Admin anlegen,
- eingehende + ausgehende, 
- überprüfen sie die Eingaben,  

Anschließend wird die Instanz eingerichtet, das dauert ca. 60 Sekunden. Anschließend können Sie die Instanz über die URL erreichen und sich mit dem angelegten Admin einloggen.

### Telefonnummer beantragen

Nach dem Sie sich in Amazon connect angemeldet haben, können Sie ihre erste Telefonnummer beantragen. Hierzu wählen Sie auf der linken Dashboard Leiste der Symbol mit dem aufgegabelten Pfeil und wählen Sie die Unter-Option Telefonnummer verwalten. Dort kann man eine neue Nummern beantragen, bearbeiten und löschen. Um eine neue Nummer zu beantragen sollten sie eine Beschreibung hinterlegen. Um eine deutsche Nummer zu bekommen oder eine existierende Nummer zu nutzen, müssen Sie sich an den Support von Amazon wenden. Für Testzwecke empfehlen wir Ihnen erst ein mal eine dänische Nummer zu beantragen, da diese direkt verfügbar sind.  


<a name='Lambda'/>

## Amazon Lambda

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

"Hier kommt Programmiertext rein WOOHOOOw js
<a name='Firebase'/>

## Firebase
google cloud *wikitext suchen*

### Projekt anlegen

Nachdem Sie sich in Firebase eingeloggt haben, legen Sie bitte ein neues Projekt an. Dies geht links oben, neben dem Firebaseschriftzug. Anschließen geben Sie einen Namen, den Sie sich merken können an und wechseln Sie in die Projektübersicht

#### Authentifizierung anlegen

Um die Authentifizierung im späteren System zu ermöglichen müssen Sie in Firebase eine Anmeldemethode wählen. Dazu gehen Sie folgendermaßen vor
- Reiter Entwicklung auswählen
- Anmeldemethode einrichten auswählen
- Email einrichten
 

#### Nutzer anlegen 

Sie können nun über Firebase einen ersten Nutzer mit Email und Passwort anlegen, dies kann er auch später selbst über die Web-App machen. 

#### Database anlegen/ Regeln konfigurieren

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
    ".write": "auth != null",
    "questionaire": {
      ".indexOn": "metadata/owner"
    }
  },
}

```

Datenbank-Endpunkt in den Source COde im Unterverzeichnis environments in der Datei environment.ts setzen.
Dort müssen auch die Projekt Credentials eingetragen werden. 
Diese findet man bei Firebase unter 
- Einstellung (Zahnrad)
- Projekteinstellung
- Allgemein 




<a name='Webapp'/>



## Aufspielen Clinic WebApp

Die Clinic Webapp ist das Frontend für den späteren Nutzer und auch das Tool für die spätere Auswertung. Clonen Sie dafür das Repository und hosten Sie es entweder auf einem eigenen Webserver oder über aws amplify / github pages etc. 


<a name='User'/>

# Anwendungsfälle

wir unterscheiden 2 Rollen in unserem Prozess. Auf der einen Seite gibt es einen Admin, der alles verwaltet und aufsetzt und das Backend betreut. Auf der anderen Seite haben wir einen Nutzer, der die eigentlichen Fragebögen erstellt und die logische Auswertung dieser macht. Beide erfordern nicht viel technisches Hintergrundwissen, allerdings sollte der spätere Nutzer Aussagelogik verstehen können. 

<a name='Admin'/>

## Administrator

Der Administrator verwaltet und konfiguriert die Systeme. Neben der Nutzerverwaltung kümmert er sich in erster Linie darum, dass die Fragebögen die der Nutzer erstellt in der Amazon Cloud hinterlegt werden. 

### Nutzer anlegen im Backend / Passwörter

Neben der Funktion, das sich Nutzer selbst anlegen können, kann auch der Admin einen Nutzer anlegen. Dies macht er über google Firebase
Unter dem Punkt Authentication: Users, kann er Nutzer anlegen, löschen und auch die Passwörter der Nutzer zurücksetzen. 

###  Telefonnummer anlegen im Amazon Connect

Nach dem Sie sich in Amazon connect angemeldet haben, können Sie ihre erste Telefonnummer beantragen. Hierzu wählen Sie auf der linken Dashboard Leiste der Symbol mit dem aufgegabelten Pfeil und wählen Sie die Unter-Option Telefonnummer verwalten. Dort kann man eine neue Nummern beantragen, bearbeiten und löschen. Um eine neue Nummer zu beantragen sollten sie eine Beschreibung hinterlegen. Um eine deutsche Nummer zu bekommen oder eine existierende Nummer zu nutzen, müssen Sie sich an den Support von Amazon wenden. Für Testzwecke empfehlen wir Ihnen erst ein mal eine dänische Nummer zu beantragen, da diese direkt verfügbar sind.


### Transfer Fragebogen

Wenn der Nutzer einen Fragebogen fertiggestellt hat, meldet er sich beim Admin, damit dieser Ihn exportiert und in Amazon Connect importieren kann. Der Nutzer hat zwar die Möglichkeit selbst den Fragebogen zu exportieren, er braucht dafür jedoch die Verknüpfung zur aws Lambda Funktion.


#### Fragebogen exportieren

Um den Fragebogen zu exportieren, gehen man auf Clinic Covapp, die auf dem gewählten Webserve gehostet wird.  Nach der Authentifizierung wählt man den Fragebogen der zu exportieren ist aus und drückt auf den "Download"-Knopf. Anschließen öffnet sich ein Fenster

#### Lambdafunktion einbinden (einbinden) in importierten Contactflow

In dem Download Fenster muss nun die AmazonLambda Funktion hinterlegt werden.
Sie finden die Verknüpfung zum Funktion in Ihrem aws Account unter lambda, ist recht oben ein korpierbarer Link. 
Dannach können Sie die Datei herunterladen. Sie erhalten einen Zip Ordner.
  

#### Import des Fragebogens in Amazon Connect  

Zum Import in Amazon Connect, wählt man innerhalb der Connect Instanz, die drei gegabelten Pfeil. Dort wählt man Create new Contact Flow aus.
Zum Import des Fragebogens geht man nun rechts oben auf den blauen Pfeil und wählt import flow aus. Anschließend wählen Sie Dateiname_End aus und importieren Sie diese als erste. Dannach gehen Sie auf Save und anschließend auf publish.  Dies wiederholen Sie anschließend mit den anderen Jason Dateien in absteigender Reihenfolge, bis Sie dann als letztes Start importieren. 

>**Wichtig:**
>
>Jede Datei referenziert auf die nachfolgende Datei. Wird die Reihenfolge beim Import nicht eingehalten, müssen die Endpunkte händisch nachgetragen >werden. Dies tun Sie indem Sie auf die rot markierte Stelle klicken und auf die nächste Frage verweisen. 

#### Telefonnummer mit Contactflow verbinden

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

Um eine Frage zu löschen kann der Nutzer einfach neben den Sortierpfeilen auf den Mülleimer drücken. Dann verschwindet die Frage.

### Undo / Redo Historie

Wenn der Nutzer einen Fehler gemacht hat, kann er die letzte Aktion rückgängig machen, in dem er in der Kopfzeile auf den Pfeil nach Links klickt. Möchte er die Änderung doch behalten, so klickt der Nutzer auf den Pfeil nach rechts. Dies ist ein nützliches Tool um einen bestimmten Stand des Fragebogens wieder herzustellen. 

### Fragebogen speichern

Der Fragebogen wird gespeichert über einen Druck auf die Diskette in der Kopfzeile. Eine automatische Speicherung findet nicht statt, deshalb ist es dringend zu empfehlen möglichst häufig zu speichern.  

### Fragebogen auswählen

Um einen Fragebogen zu wechseln, kann der Nutzer in der Kopfzeile das Drop-Down-Menü "Selecting existing Questionnaire" verwenden


### Fragebogen importieren
 
Um einen Fragebogen zu importieren den eine andere Quelle erstellt hat, gehen Sie auf die CovApp und wählen Sie bei den oberen Reitern Import aus. Anschließend wählen Sie die Json zum Import aus. 

<a name='Auswertung'/>

## Auswertung erstellen 

Die Auswertung bietet die Möglichkeit dem Anrufer bestimmte Sätze mitzuteilen basierend auf seinen Antworten. Um die Auswertung des Fragebogens zu beginnen, klickt der Nutzer auf die Glühbirne und wird um einen Statement-Namen gebeten.  
  
### Statement anlegen

Das Statement ist der Name des Auswertungslogik. Ein komplettes Statement kann am Ende den Status Wahr oder Falsch einnehmen. Auf Basis dieses Status wird dem Anrufer, eine Information mitgeteilt. Es hilft hier einen beschreibenden Namen zu setzen, um leichter die Übersicht zu behalten. Anschließend klickt der Nutzer auf den "Add"-Knopf um das Statement zu kreieren.

### Statement formulieren

Anschließen sollte unter "change True Text" eine Ausgabe eingegeben werden die eintritt, falls das gesamt Statement wahr ist und unter "change false text" eine Ausgabe eingeben werden, die dann eintritt falls das Statement falsch ist. Wenn kein Text eingegeben wird, wird dem Anrufer nichts vorgelesen.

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

Wir hätten gerne die Möglichkeit, die erstellen Fragebögen nicht nur über das Telefon anzubieten. Die Möglichkeit direkt einen Chatbot, eine Web-App etc. anzubieten würde helfen um den Patienten viele verschiedene Möglichkeiten der Selbstdiagnose zu bieten, ohne einen Mehraufwand bei der Erstellungen zu verursachen.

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

Seid ihr Behinert?!!?
ja
