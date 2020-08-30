## Übersicht
1. <a href="#Voraussetzungen">Vorausetzungen</a>
1. [Amazon Connect einrichten](https://github.com/cov2words/cov2words-docs/wiki/Amazon-Connect-einrichten)
1. [Amazon Lambda einrichten](https://github.com/cov2words/cov2words-docs/wiki/Amazon-Lambda-einrichten)
1. [Firebase konfigurieren](https://github.com/cov2words/cov2words-docs/wiki/Google-Firebase-einrichten)
1. [Aufspielen der Clinic Webapp](https://github.com/cov2words/cov2words-docs/wiki/Aufspielen-der-Clinic-Webapp)

<a id="Voraussetzungen"/>

## Voraussetzungen

Im folgenden Abschnitt werden die Grundvoraussetzungen geklärt, die zur Bedienung der Cov2Words Webapp nötig sind. Auch wenn es nach viel aussieht sollte es Ihnen möglich sein, auch ohne große Kenntnisse in den vorgestellten Technologien, eine lauffähige Hotline in 1h-2h zu realisieren. Das haben zu mindest unsere Tests gezeigt. Sollten Sie trotzdem auf irgendwelche Probleme stoßen, die Sie nicht lösen können, zögern Sie nicht und kontaktieren Sie uns im [Slack](https://join.slack.com/t/cov2words/shared_invite/zt-gxpfrfid-pi06UQM~bDh8TzZNzG_vGQ) oder per [Mail](mail@cov2words.com). 


Die Voraussetzung zum Betreiben der cov2words-Webapp sind: 

- **AWS Cloud Account mit speziellen Rollen**
- **Firebase Account**


### AWS

Amazon web services ist ein Dienst der eine IT-Infrastruktur auf Abruf bietet. Wir nutzen diesen Service in erster Linie um mit Hilfe von Connect ein digitales Callcenter zu betrieben. Außerdem nutzen wir verschiedene andere Dienste um Berechnungen durchzuführen und eine Webseite zu betreiben. 


### IAM Rollen

Innerhalb des aws bekommt ein Nutzer verschiedene Rollen, mit denen er Zugriff auf verschiedene Anwendungen bekommt. Sie werden bei Amazon Permission genannt. Um unser Produkt zu hosten brauchen sie folgende Permission:

- AWSLambdaFullAccess
- AWSServiceRoleForAmazonConnect

### Amazon Connect

Amazon Connect ist ein digitales Callcenter. Es bietet dem Anwender die Möglichkeit verschiedene Gesprächsabläufe vorzudefinieren und automatisiert oder auch mit realen Menschen verschiedene Abläufe durchzuspielen. Wir nutzen Amazon Connect um den Anrufer durch den Fragebogen zu führen und ihm am Ende eine Handlungsempfehlung zu übergeben. Grundkenntnisse in Amazon Connect sind zu empfehlen, das Tool ist jedoch so intuitiv, dass es keine Herausforderung für einen IT-versierten Nutzer sein sollte. 

### Amazon Lambda 

Amazon Lambda ist ein Dienst der Rechenroutinnen innerhalb der Cloud ausführt. Wir nutzen den Dienst um die Auswertung für den Patienten innerhalb von der Connect Instanz zu berechnen.  

### Google Firebase

Wir nutzen google Firebase für die Authentifizierung und das Speichern der Fragebögen.







