Die Hauptaufgabe dieses Projekts bildet die Visualisierung bzw. das Frontend. Es müssen keine dynamischen Daten erzeugt oder bereitgestellt und lediglich die Daten der CDA-Schnittstelle verarbeitet, sowie die Visualisierung mit weiteren statischen Daten angereichert werden. Die so angebotenen Daten sind zudem sehr Kontext spezifisch, wodurch eine Verteilung an Dritte wenig Nährwert tragen würde. Der Großteil aller Berechnungen findet somit im Frontend als Visualisierungsalgorithmen statt, wodurch diesem Bereich für eine Optimierung mehr Zeit und Aufwand zukommen sollte. 

Allgemein ist für die im Konzept genannten Anforderungen eine einfache Client-Server Architektur vollkommen ausreichend. Ist das Konzept vollständig umgesetzt worden, so bieten sich [weitere Funktionen und Anreicherungen](https://github.com/BenPag/cranach/wiki/Weitere-Funktionen-&-Anreicherungen) für eine Implementierung an, welche ggf. Anpassungen der Architektur benötigen. Durch die Wahl solch einer einfachen und reduzierten Struktur können in diesen weiteren Schritten ebenso einfach die benötigten Anpassungen vorgenommen werden, ohne dabei die bestehende Funktionalität zu beeinträchtigen. Folgend werden nun die benötigten Bestandteile, sowie ihre Aufgaben, Ressourcen und ein möglicher Technologiestack genannt.

<kbd class="image">
  <img src="images/architektur.png">
</kbd>

<style>
	.image {
	  display: block;
	  margin-left: auto;
	  margin-right: auto;
	  width: 60%;
	}
</style>

## Backend

### Ressourcen

### Technologiestack

## Frontend
Sämtliche Abschnitte des Frontends müssen hierbei synchronisiert werden und basieren auf derselben Datenbasis, sodass eine Microfrontend