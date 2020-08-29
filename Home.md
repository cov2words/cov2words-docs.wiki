# Cov2words
Bürgern, die auf der Suche nach kompetenten Handlungsempfehlungen sind, soll mit einer Hotline eine erste Anlaufstelle geboten werden. Hier wird mit den Anrufern ein umfassender Fragebogen zum Thema Ansteckungsrisiko und gesundheitlicher Situation durchgesprochen. Der durchgeführte Fragebogen ist dem Selbsttest der Berliner Charité nachempfunden.

Neben einer kompetenten Handlungsempfehlungen und Informationen zum weiteren Vorgehen, erhält der Anrufer ein Wortpaar. Über die zwei Wörter können im Anschluss, die im Telefonat gemachten Angaben, nachvollzogen werden. Diese Lösung codiert unter Achtung des Datenschutzes ausschließlich das Wortpaar zu dem gegebenem Antwortverlauf und ist somit nicht personenspezifisch.

Es liegt somit im Ermessen des Anrufers, ob er seine Antworten durch Weitergabe der Wörter an Dritte weitergibt. Kliniken und Praxen nutzen bereits den QR-Code als Schnittstelle für ihre existierenden Krankenhausinformationssysteme. Wir wandeln das Wortpaar ebenfalls in einen standardisierten QR-Code um und stützen somit den bereits existierenden Prozess.

## Tabelle
1. <a href="https://github.com/cov2words/cov2words-docs/wiki/Voraussetzungen">Vorausetzungen</a>
1. <a href="https://github.com/cov2words/cov2words-docs/wiki/Amazon-Connect-einrichten">Amazon Connect einrichten</a>
1. <a href="https://github.com/cov2words/cov2words-docs/wiki/Amazon-Lambda-einrichten">Amazon Lambda einrichten</a>
1. <a href="https://github.com/cov2words/cov2words-docs/wiki/Google-Firebase-einrichten">google Firebase konfigurieren</a>
1. <a href="https://github.com/cov2words/cov2words-docs/wiki/Aufspielen-der-Clinic-Webapp">Aufspielen Clinic Webapp</a>
1. <a href="https://github.com/cov2words/cov2words-docs/wiki/Adminstratoraufgaben">Administrator</a>
1. <a href="#Nutzer">Nutzer</a>
1. <a href="#Fragebogen">Fragebogen erstellen</a>
1. <a href="#Import">Fragebogen importieren</a>
1. <a href="#Auswertung">Auswertung erstellen</a>
1. <a href="#Eval">Auswertung evaluieren</a>
1. <a href="#Export">Fragebogen exportieren</a>
  1. <a href="#Lookout">Ausblick</a>
  1. <a href="#Danksagung">Danksagung</a>
 



<a name='Nutzer'/>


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
