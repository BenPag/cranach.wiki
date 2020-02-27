Die Hauptaufgabe dieses Projekts bildet die Visualisierung bzw. das Frontend. Es müssen keine dynamischen Daten erzeugt oder bereitgestellt und lediglich die Daten der CDA-Schnittstelle verarbeitet, sowie die Visualisierung mit weiteren statischen Daten angereichert werden. Die so angebotenen Daten sind zudem sehr Kontext spezifisch, wodurch eine Verteilung an Dritte wenig Nährwert tragen würde. Der Großteil aller Berechnungen findet somit im Frontend als Visualisierungsalgorithmen statt, wodurch diesem Bereich für eine Optimierung mehr Zeit und Aufwand zukommen sollte. 

Allgemein ist für die im Konzept genannten Anforderungen eine einfache Client-Server Architektur vollkommen ausreichend. Ist das Konzept vollständig umgesetzt worden, so bieten sich [weitere Funktionen und Anreicherungen](https://github.com/BenPag/cranach/wiki/Weitere-Funktionen-&-Anreicherungen) für eine Implementierung an, welche ggf. Anpassungen der Architektur benötigen. Durch die Wahl solch einer einfachen und reduzierten Struktur können in diesen weiteren Schritten ebenso einfach die benötigten Anpassungen vorgenommen werden, ohne dabei die bestehende Funktionalität zu beeinträchtigen (z.B. durch die Nutzung einfacher Services). Wichtig hierfür ist jedoch eine hohe Modularität der Bestandteile jedes Architektur-Elements. Folgend werden nun die benötigten Bestandteile, sowie ihre Aufgaben, Ressourcen und ein möglicher Technologiestack genannt.

<p align="center">
	<kbd>
  		<img width="70%" src="images/architektur.png">
	</kbd>
</p>

## Backend
Das Backend dieser Anwendung ist vorwiegend für die Aufbereitung der Daten des Archivs zuständig. Nicht alle Attribute dieses Datensatzes werden für die Umsetzung des Konzepts benötigt und so ist eine Reduktion des Payloads gerade im Bezug auf die Performance notwendig. Weiterhin sollten die Daten bereits auf die Darstellung angepasst und umstrukturiert werden. Durch die zentralisierte Umstrukturierung werden die Berechnungen im Frontend minimiert und dieses somit entlastet. Zudem sollte das Backend diese Datenstrukturen für die Suchen und Filter der Anwendung optimierung, da anderweitig aufgrund der Masse von Daten keine performante Eingrenzung möglich ist.

Neben der Umstrukturierung ist das Backend für die Aktualisierung der Daten zuständig. Das CDA wird stetig aktualisiert und so müssen auch die hier erstellten Datensätze in regelmäßigen Abständen auf den neuen Stand gebracht werden. Die hierbei überarbeiteten Datensätze sollten zudem in einer Datenbank abgelegt werden, sodass Berechnungen nicht bei jeder Anfrage eines Nutzers erneut stattfinden müssen.

Ressourcen sollen vom Backend über eine REST-Schnittstelle angeboten werden. Hierzu zählen die Werke, jedoch auch die statisch definierten Ereignisse.

### Bestandteile
Die folgende Darstellung zeigt einen ersten Entwurf der wichtigsten Bestandteile des Backends, welche im Anschluss genauer beschrieben werden. 

<p align="center">
	<kbd>
  		<img width="80%" src="images/backend.png">
	</kbd>
</p>

#### <u>Logic</u>
Sämtliche für die Routen / Ressourcen benötigte Logik. Hier werden Anfragen entgegengenommen, Query-Parameter überprüft, Daten mithilfe des DB-Adapters aus der Datenbank gezogen und formatiert an den Client zurückgegeben.

#### <u>CDA-Fetcher</u>
Der CDA-Fetcher ist für sämtliche Anfragen an das CDA zuständig. Beim Start des Backends und in regelmäßigen Abständen greift es auf die CDA-Schnittstelle zu, um den Datensatz der Anwendung auf dem neusten Stand zu halten. Sollte die CDA-Schnittstelle auch Hooks anbieten (noch unbekannt da diese noch nicht veröffentlicht wurde), so können stattdessen diese genutzt werden.

Nach jeder Abfrage werden die erhaltenen Daten an den Data-Processor weitergeleitet.

#### <a name="processor"></a><u>Data-Processor</u>
Der Data-Processor ist für die Anpassung der Datenstrukturen zuständig. Er reduziert die Daten zu jedem Werk auf eine als notwendig erachtete Sub-Menge. Hierzu zählen die [zur Darstellung benötigten Daten](https://github.com/BenPag/cranach/wiki/Wichtige-Attribute), sowie jene für [Suchen und Filter](https://github.com/BenPag/cranach/wiki/Filter-&-Suche) (siehe [Ressourcen](#ressourcen)). Weiterhin sollten fehlerhafte Ausprägungen soweit möglich ausgebessert werden (Hinweise hierfür werden in der Dokumentation der [CDA-Datenstrukturen](https://github.com/BenPag/cranach/wiki/Datenstrukturen-der-CDA-API) und der [Filter / Suchen](https://github.com/BenPag/cranach/wiki/Filter-&-Suche) gegeben). Letztlich sollte der Data-Processor eine Optimierung der Werke für Suchen und Filter vollziehen. Hierfür kann er beispielsweise ein weiteres Attribut **properties** hinzufügen, welches in einem Array für jeden Filter die zutreffenden Auswahlmöglichkeiten beinhaltet. So müssten Filter lediglich dieses Attribut kontrollieren.

Nach der Umstrukturierung und Anreicherung der Daten werden diese mithilfe des DB-Adapters in die Datenbank eingespeist.

#### <u>DB-Adapter</u>
In den meisten Anwendungen wird ein Adapter für die verwendete Datenbank benötigt, welcher eine reduzierte und an den Anwendungskontext optimierte Funktionsmenge für den Datenbankzugriff bereitstellt. Dieser Adapter wird sowohl für das Setzen, als auch für die Suche der gespeicherten Daten genutzt. Er sollte sowohl für Routen als auch für den Data-Processor erreichbar sein.

### <a name="ressourcen"></a>Ressourcen
Folgend werden alle für das Konzept benötigten Ressourcen aufgelistet und ihr Zweck sowie ihre Strukur beschrieben. Diese Auflistung ist noch sehr kurz, da noch keine Werk spezifischen Operationen benötigt werden. Weitere Ressourcen sind jedoch für einige Funktionen des [Ausblicks](https://github.com/BenPag/cranach/wiki/Weitere-Funktionen-&-Anreicherungen) benötigt und sollten dann bedacht und integriert werden.

#### <u>/ works (GET)</u>
Über diese Ressource kann ein Nutzer alle überarbeiteten Werke erhalten. Da Werke stets dem CDA entnommen werden und keine manuelle Bearbeitung angedacht ist, reicht hier eine GET-Operation. 

##### _Response:_
```jsonc
[{ /* Objekt pro Werk */ }]
```
Werk-Objekte setzen sich hierbei aus den [wichtigen Attributen für eine Dastellung](https://github.com/BenPag/cranach/wiki/Wichtige-Attribute), den für [Suchen](https://github.com/BenPag/cranach/wiki/Filter-&-Suche) benötigten Attributen sowie dem **properties**-Attribut (siehe [hier](#processor)) zusammen, welches auf Filter optimierte Strings enthält.

##### _Query-Parameter:_
* **category:** Die Ausgabe kann auf eine Kategorie beschränkt werden. Bei Performance-Problemen können so die Kategorien nacheinander geladen und visualisiert werden damit der Nutzer ein schnelles Feedback erhält. Ist dieser Parameter nicht angegeben, so werden alle Kategorien angefragt.
* **Limit / Offset:** Eine Pagination um die Visualisierung schrittweise Laden zu können und so ein schnelleres Feedback zu ermöglichen. Das Limit definiert hierbei die maximale Anzahl an Werken und das Offset ab welchem Index hierbei begonnen werden soll. Kann für maximale Optimierung mit dem **category**-Parameter verbunden werden.
* **bestOf:** Wird dieser Parameter mit "true" befüllt, so werden lediglich die Top 100 Werke ausgeliefert. Hierüber kann eine erste Anzeige im Client auf diese beschränkt werden, während alle anderen Werke im Hintergrund geladen werden. So wird eine geringere erste Ladezeit und ein schnelleres Feedback ermöglicht. Die Standardeinstellung ist hier "false".
* **new:** Wird dieser Parameter mit "true" befüllt, so werden lediglich die neusten Werke ausgeliefert. Diese können dann im Frontend hervorgehoben werden.

Zusätzlich könnten hier weitere Filter-und Such-Begriffe übergeben werden, jedoch  sollten Filter und Suchen vorwiegend im Frontend statt finden, da die Übertragungsrate /-zeit eine Performance beeinträchtigen könnte.

##### _Status-Codes:_
* **200:** Werke wurden gefunden und die Anfrage war erfolgreich.
* **404:** Die über den **category**-Parameter angegebene Kategorie wurde nicht gefunden oder das Offset liegt außerhalb des vorhandenen Index-Bereiches.


#### <u>/ events (GET / POST / PUT / DELETE)</u>
Diese Ressource stellt die Ereignisse der allgemeinen Kontextanreicherung dar. Hierbei wird ein Array zurückgegeben, welches alle Ereignisse beinhaltet. Neben der GET-Operation werden hier auch eine POST-, PUT- und DELETE- Operationen angeboten. Da ein gewöhnlicher Nutzer jedoch keine Daten verändern darf, können POST, PUT und DELETE nur mit einem Administrationsschlüssel ausgeführt werden.

##### _Response:_
```jsonc
[
	{
		"x": "Datum des Ereignisses",
		"title": "Beschreibung des Ereignisses",
		"type": "Kategorie des Events / Name des Akteurs",
	},
]
```

##### _Query-Parameter:_
* **type:** Die Ausgabe kann auf einen Typ von Ereignissen beschränkt werden. Bei Performance-Problemen können so die Kategorien nacheinander geladen und visualisiert werden damit der Nutzer ein schnelles Feedback erhält. Ist dieser Parameter nicht angegeben, so werden alle Kategorien angefragt.
* **api_key:** Angabe des Administrationsschlüssels.

##### _Status-Codes:_
* **200, 201, 204:** Ereignisse wurden gefunden / erstellt / bearbeitet / gelöscht und die Anfrage war erfolgreich.
* **401:** Der angegeben Administrationsschlüssel ist inkorrekt bei einer POST-, PUT- oder DELETE Operation.
* **404:** Es wurden keine Ereignisse gefunden bzw. der Typ ist invalide.

#### <u>/ preview_images (GET / POST / PUT / DELETE)</u>
Vorschaubilder, welche für eine Bildleiste genutzt werden können (z.B. für die Zeitspannen-Auswahl als Hintergrund). Neben der GET-Operation werden hier auch eine POST-, PUT- und DELETE- Operationen angeboten. Da ein gewöhnlicher Nutzer jedoch keine Daten verändern darf, können POST, PUT und DELETE nur mit einem Administrationsschlüssel im ausgeführt werden.

##### _Response:_
```jsonc
[
  {
    "from": "Anfangsdatum der Erstellung",
    "to": "Anfangsdatum der Erstellung",
    "title": "Titel des Werks",
    "images": { }, // Objekt wie im images-Attribut der CDA-Datenstruktur,
    "focalPoints": { // Fokuspunkt eines Bildes für die Darstellung des wichtigsten Bildausschnitts
    	"xs": {
    		"x": 70,
    		"y": 100,
    	},
    	// Auch für s, m, l und xl 
    }
  },
]
```

##### _Query-Parameter:_
* **api_key:** Angabe des Administrationsschlüssels.

##### _Status-Codes:_
* **200, 201, 204:** Bilder wurden gefunden / erstellt / bearbeitet / gelöscht und die Anfrage war erfolgreich.
* **401:** Der angegeben Administrationsschlüssel ist inkorrekt bei einer POST-, PUT- oder DELETE Operation.
* **404:** Es wurden keine Bilder gefunden (sollte jedoch nie auftreten).

#### <u>/ metadata (GET)</u>
Für eine Visualisierung benötigte Metadaten. Hierzu zählen die Angabe der maximal abzubildenden Zeitspanne, sowie Daten zu vorhandenen Kategorien und Ereignissen. Da diese von dem Datensatz abhängig sind, wird auch hier nur eine GET-Operation benötigt.

##### _Response:_
```jsonc
[
  {
    "minDate": "Minimum Datum des Datensatzes und der Ereignisse",
    "maxDate": "Maximum Datum des Datensatzes und der Ereignisse",
    "categories": [
		{
			"name": "Kategoriename / Identifikator", // Kann für das dynamische Laden der Kategorien genutzt werden
			"color": "Farbe der Kategorie",
			"workAmount": 100, // Anzahl der Werke in dieser Kategorie (z.B. für Pagination)
		},
	],
    "events": [
    	{
			"name": "Kategoriename / Identifikator",
			"color": "Farbe der Ereignisse",
		},
    ],
  },
]
```

##### _Query-Parameter:_
Hier werden keine Query-Parameter benötigt

##### _Status-Codes:_
* **200:** Metadaten wurden gefunden und die Anfrage war erfolgreich.
* **404:** Es wurden keine Metadaten gefunden (sollte jedoch nie auftreten).

### Technologiestack
Aufgrund des einfachen Aufbaus und der Kapselung des Backends ist hier kein spezieller Technologiestack notwendig. Die Auswahl kann somit aufgrund von Erfahrungswerten getroffen werden.

### Erweiterungen
Stellt sich die Kommunikation über die REST-Schnittstelle als nicht performant genug heraus, so kann über eine Socket-Alternative nachgedacht werden, über welche Daten dynamisch nachgeladen werden können. Werden zudem [weitere Funktionen und Anreicherungen](https://github.com/BenPag/cranach/wiki/Weitere-Funktionen-&-Anreicherungen) implementiert, so könnte die Auslagerung der jeweiligen Aufgabe auf einen entsprechenden Service sinnvoll sein. Werden weitere Anreicherungen einzelner Werke benötigt, so könnten diese in Form einer Middleware zwischen dem Fetchen der Daten und dem Speichern der überarbeiteten Datensätze in die bestehende Architektur integriert werden.

## Frontend
Das Frontend stellt in dieser Anwendung die größte Herausforderung dar. Hier müssen alle Daten vom Backend erfagt und darfestellt werden, wobei Übersichtlichkeit und Performance sicherzustellen sind. Ebenso Gilt hier eine vollständige Synchronisation als Pflicht. Alle Aufgaben, Strukturelemente und Interaktionsmuster können [hier](https://github.com/BenPag/cranach/wiki/Struktur-&-Design) nachgelesen werden.

### Bestandteile
Aufgrund der bisherigen Erfahrungen mit dem Prototypen ist folgend eine beispielhafte Architektur des Frontends gegeben. Sie basiert auf der Umsetzung mit einem komponentenbasierten Framework wie Vue oder React, jedoch können entsprechende Module in jeder Art von Framework umgesetzt werden. Hierbei wurde besonders eine hohe Modularität beachtet. Allgemein besteht das Frontend momentan nur aus einem einzigen View, weshalb diese in der Abbildung nicht gesondert aufgelistet werden.

<p align="center">
	<kbd>
  		<img width="70%" src="images/frontend.png">
	</kbd>
</p>

#### <u>Components</u>
Hier befinden sich alle Strukturelemente des Frontends. Auch wenn diese synchronisiert werden müssen, so sollten sie der Übersichtlichkeit- und Wartungs halber in eigene Komponenten ausgelagert werden. Unter dem Punkt "Navigation" werden in dieser Darstellung ebenfalls die Reiter für Filter, Suche, Einstellungen und Hilfestellungen zusammengefasst, wobei diese wie die Galerie ebenfalls in eigenständige Komponenten ausgelagert werden können (und bei wachsender Komplexität auch sollten).

Die bisherigen Komponenten des [Prototyps](https://github.com/BenPag/cranach/tree/master/prototype/v1.0/src/components) können hierbei als Vorlage dienen, sollten jedoch überarbeitet werden. Lediglich die Zeitspannen-Auswahl befindet sich in einem ausgereiften Zustand und kann so übernommen werden.

#### <a name="store"></a><u>Store</u>
Der Store stellt ein zentrales Modul dar, welches sämtliche darzustellende Datensätze verwaltet. Jede Komponente greift auf diese Daten zu, wodurch bei Änderungen eine automatische Synchronisierung erreicht wird. Da es die Daten verwaltet, ist dieses Modul auch für die Kommunikation mit dem Backend zuständig, wobei hierfür ebenfalls ein [Helfer-Modul](#utils) angelegt werden kann.

#### <a name="utils"></a><u>Utils</u>
Die Utils stellen Helfer-Module dar, welche häufig genutzte Methoden bereitstellen, sodass diese nicht redundant in den einzelnen Komponenten implementiert werden müssen.

##### _Filter:_
Bietet die funktionale Implementierung der Filter an, welche aus dem Navigationsreiter, jedoch auch aus den Visualisierungen erreichbar sein müssen. Für eine Filterung greift dieses Modul auf die Datensätze des [Stores](#store) zu und legen hier auch die gefilterten Werke ab.

##### _Suche:_
Bietet die funktionale Implementierung der Suche an, welche aus dem Navigationsreiter erreichbar sein müssen. Für eine Suche greift dieses Modul auf die Datensätze des [Stores](#store) zu und legen hier auch die gesuchten Werke ab.

##### _Frequenz:_
Für die Visualisierung der Werke müssen den einzelnen Datenpunkten X- und Y- Werte zugeteilt werden. Die X-Werte ergeben sich hierbei aus der Erstellungszeit eines Werks, die Y-Werte müssen jedoch berechnet werden. Hierzu zählt dieses Modul die Anzahl / Frequenz der Werke zu allen Jahren der maximalen Zeitspanne und berechnet die Y-Position anhand des Indexes, der Priorität und der Kategorie eines Werks. Die so erhaltenen Frequenzen werden zudem in der Zeitspannen-Auswahl für die Darstellung des Flächendiagramms benötigt.

##### _Zeit-Rechner:_
Innerhalb von Filtern und den Visualisierungen werden oft Zeitumrechnungen benötigt. Hierzu zählt beispielsweise die Überprüfung, ob sich ein Datum in einer Zeitspanne befindet, welchen prozentualen Anteil eine Zeitspanne von einer anderen Zeitspanne einnimmt oder wo sich ein Datum verhältnismäßig in einer Zeitspanne befindet. Diese Rechnungen werden durch dieses Modul angeboten und so redundanzen in den Komponenten und anderen Modulen vermieden. Hier ist zudem die Nutzung das Packets [momentjs](https://momentjs.com/) ratsam.

### Technologiestack
Allgemein ist auch hier die Auswahl des Technologiestacks nach Präferenz und Erfahrung zu wählen, jedoch birgt die Nutzung von [Vue](https://vuejs.org/) einige Vorteile. Der Prototyp wurde mithilfe dieses Frameworks geschaffen, sodass einige Teilbereiche dieses Prototypen direkt übernommen werden könnten. Sind noch keine Erfahrungen mit komponentenbasierten Frameworks vorhanden, so bietet Vue zudem eine gute Dokumentation und eine steile Lernkurve, sodass schnell mit der Implementierung begonnen werden kann.

Als CSS-Framework wurde hier zudem [Vuetify](https://vuetifyjs.com/en/getting-started/quick-start) genutzt, welches auf den Prinzipien des Material-Designs und dem Flexbox-Ansatz aufbaut. Es enthält eine große Auswahl von vorgefertigten und anpassbaren UI-Komponenten, deren Stil in Interviews durchgehend als positiv empfunden wurde. Zudem ist auch hier eine ausführliche Dokumentation einsehbar, welche reich an Code-Beispielen und Erläuterungen ist.

Letztlich wurden Visualisierungen im Prototypen mit der Bibliothek [Highcharts](https://www.highcharts.com/) umgesetzt, hier speziell mit dem Vue-Modul [highcharts-vue](https://github.com/highcharts/highcharts-vue). Dieses Modul ermöglichte eine schnelle prototypische Entwicklung der Visualisierungen, bot jedoch nicht genügend Anpassungmöglichkeiten (z.B. als Größe von Datenpunkten nur Radius verfügbar und keine getrennte Eingabe von Höhe und Breite möglich). Deshalb sollte bei der Implementierung des Konzepts auf die Nutzung von SVG-Elementen oder einer anderen Bibliothek zurückgegriffen werden. Hier bietet sich [d3.js](https://d3js.org/) an, da es eine hohe Kontrolle und Anpassbarkeit der Darstellung bietet, sowie viele unterstützende Funktionen bereitstellt. Zudem finden sich hierzu viele Lehrbücher, eine ausführliche Dokumentation und viele Beispielimplementierungen auf der Homepage. Für aktuelle Frontend-Frameworks werden einige Überführungen der Bibliothek angeboten, sodass native Funktionen wie two-way databindings nutzbar sind (für Vue beispielsweise [v-chart-plugin](https://github.com/ignoreintuition/v-chart-plugin)).

## Implementierungshinweise
Bei der Implementierung kann durch die hohe Modularität parallel mit Front- und Backend begonnen werden. Im Backend gilt es zunächst die Aufbereitung des Datensatzes zu fokussieren. Da die CDA-Schnittstelle noch nicht bereit gestellt wurde, sollte das Team hier zunächst auf die angebotenen [JSON-Dateien](https://github.com/lucascranach/importer/tree/master/docs/json) zugegreifen. Wurde die Logik hierfür fertig gestellt, so kann der DB-Adapter geplant, implementiert und an den Data-Processor angebunden werden. Die Logik der Ressourcen ist nun implementierbar. Schließlich kann der CDA-Fetcher ergänzt werden, sobald die Schnittstelle bereit steht.

Im Frontend sollte zunächst eine Grundstruktur mit Platzhaltern für die Komponenten erstellt werden. Anschließend gilt es zunächst die Visualisierungen und anschließend Galerie und Navigation einzubinden. Utils werden automatisch parallel zur Schaffung der Komponenten entstehen. Als letztes sollten Filter und Suchen integriert, sowie die Anbindung zum Backend geschaffen werden. Vor dieser Anbindung kann auch hier mit den vorliegenden [JSON-Dateien](https://github.com/lucascranach/importer/tree/master/docs/json) gearbeitet werden.