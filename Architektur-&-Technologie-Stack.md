Die Hauptaufgabe dieses Projekts bildet die Visualisierung bzw. das Frontend. Es müssen keine dynamischen Daten erzeugt oder bereitgestellt werden, lediglich die Daten der CDA-Schnittstelle werden verarbeitet. Außerdem erfolgt eine Anreicherung der Visualisierung mit weiteren statischen Daten. Die so angebotenen Daten sind sehr kontextspezifisch, wodurch eine Verteilung der Schnittstelle an Dritte wenig Mehrwert bietet. Der Großteil aller Berechnungen findet im Frontend in Form von Visualisierungsalgorithmen statt, wodurch diesem Bereich für eine Optimierung mehr Zeit und Aufwand zukommen sollte. 

Allgemein ist für die im Konzept genannten Anforderungen eine einfache Client-Server Architektur vollkommen ausreichend. Wurde das Konzept vollständig umgesetzt, so bieten sich [weitere Funktionen und Anreicherungen](https://github.com/BenPag/cranach/wiki/Weitere-Funktionen-&-Anreicherungen) für eine Implementierung an, welche gegebenenfalls Anpassungen der Architektur benötigen. Durch die Wahl einer einfachen und reduzierten Struktur können in diesen weiteren Schritten ebenso die benötigten Anpassungen vorgenommen werden, ohne dabei die bestehende Funktionalität beispielsweise durch die Nutzung einfacher Services zu beeinträchtigen. Wichtig hierfür ist jedoch eine hohe Modularität der Bestandteile jedes Architektur-Elements. Im Folgenden werden die benötigten Bestandteile sowie ihre Aufgaben, Ressourcen und ein möglicher Technologiestack genannt.

<p align="center">
	<kbd>
  		<img width="70%" src="images/architektur.png">
	</kbd>
</p>

## Backend

Das Backend dieser Anwendung ist vorwiegend für die Aufbereitung der Daten des CDAs zuständig. Nicht alle Attribute dieses Datensatzes werden für die Umsetzung des Konzepts benötigt und so ist eine Reduktion des Payloads gerade in Bezug auf die Performance notwendig. Weiterhin sollten die Daten bereits an die Darstellung angepasst und umstrukturiert werden. Durch die zentralisierte Umstrukturierung werden die Berechnungen im Frontend minimiert und dieses somit entlastet. Zudem sollte das Backend diese Datenstrukturen für die Suchfunktionen und die Filter der Anwendung optimieren, da anderweitig aufgrund der Masse von Daten keine performante Eingrenzung möglich ist.

Neben der Umstrukturierung ist das Backend für die Aktualisierung der Daten zuständig. Das [CDA](http://lucascranach.org) wird stetig aktualisiert und so müssen auch die hierbei erstellten Datensätze in regelmäßigen Abständen auf den neuen Stand gebracht werden. Die überarbeiteten Datensätze sollten zudem in einer Datenbank abgelegt werden, so dass Berechnungen nicht bei jeder Anfrage eines Nutzers erneut stattfinden müssen.

Ressourcen sollen vom Backend über eine REST-Schnittstelle angeboten werden. Hierzu zählen die Werke, sowie die statisch definierten Ereignisse.

### Bestandteile

Die folgende Darstellung zeigt einen ersten Entwurf der wichtigsten Bestandteile des Backends, welche im Anschluss genauer beschrieben werden. 

<p align="center">
	<kbd>
  		<img width="80%" src="images/backend.png">
	</kbd>
</p>

#### Logic

Sämtliche für die Routen bzw. Ressourcen benötigte Logik. Hier werden Anfragen entgegengenommen, Query-Parameter überprüft, Daten mithilfe des DB-Adapters aus der Datenbank gezogen und formatiert an den Client zurückgegeben.

#### CDA-Fetcher

Der CDA-Fetcher ist für sämtliche Anfragen an das CDA zuständig. Beim Start des Backends und danach greift er in regelmäßigen Abständen auf die CDA-Schnittstelle zu, um den Datensatz der Anwendung auf dem neusten Stand zu halten. Sollte die CDA-Schnittstelle auch Hooks anbieten, so können stattdessen diese genutzt werden. Aktuell kann dazu jedoch noch keine Aussage getroffen werden, da die Schnittstelle noch nicht veröffentlicht wurde.

Nach jeder Abfrage werden die erhaltenen Daten an den Data-Processor weitergeleitet.

#### <a name="processor"></a>Data-Processor

Der Data-Processor ist für die Anpassung der Datenstrukturen zuständig. Er reduziert die Daten zu jedem Werk auf eine als notwendig erachtete Sub-Menge. Hierzu zählen die [zur Darstellung benötigten Daten](https://github.com/BenPag/cranach/wiki/Wichtige-Attribute), sowie jene für [Suchen und Filter](https://github.com/BenPag/cranach/wiki/Filter-&-Suche) (siehe [Ressourcen](#ressourcen)). Weiterhin sollten fehlerhafte Ausprägungen soweit möglich ausgebessert werden. Hinweise hierfür werden in der Dokumentation der [CDA-Datenstrukturen](https://github.com/BenPag/cranach/wiki/Datenstrukturen-der-CDA-API) und der [Filter / Suchen](https://github.com/BenPag/cranach/wiki/Filter-&-Suche) gegeben. Letztlich sollte der Data-Processor eine Optimierung der Werke für die Suche und Filter vollziehen. Hierfür kann er beispielsweise ein weiteres Attribut **properties** hinzufügen, welches in einem Array für jeden Filter die zutreffenden Auswahlmöglichkeiten beinhaltet. So müssten Filter lediglich dieses Attribut kontrollieren.

Nach der Umstrukturierung und Anreicherung der Daten werden diese mithilfe des DB-Adapters in die Datenbank eingespeist.

#### DB-Adapter

In den meisten Anwendungen wird ein Adapter für die verwendete Datenbank benötigt, welcher eine reduzierte und an den Anwendungskontext optimierte Funktionsmenge für den Datenbankzugriff bereitstellt. Dieser Adapter wird sowohl für das Setzen, als auch für die Suche der gespeicherten Daten genutzt. Er sollte für Routen sowie für den Data-Processor erreichbar sein.

### <a name="ressourcen"></a>Ressourcen
Nachfolgend werden alle für das Konzept benötigten Ressourcen aufgelistet und ihr Zweck sowie ihre Strukur beschrieben. Diese Auflistung ist sehr komprimiert, da noch keine werkspezifischen Operationen benötigt werden. Weitere Ressourcen werden jedoch für einige Funktionen des [Ausblicks](https://github.com/BenPag/cranach/wiki/Weitere-Funktionen-&-Anreicherungen) benötigt und sollten dann bedacht und integriert werden.

#### / works (GET)
Über diese Ressource kann ein Nutzer alle überarbeiteten Werke erhalten. Da Werke stets dem CDA entnommen werden und keine manuelle Bearbeitung angedacht ist, reicht hier eine GET-Operation. 

##### Response
```jsonc
[{ /* Objekt pro Werk */ }]
```
Werk-Objekte setzen sich hierbei aus den [wichtigen Attributen für eine Darstellung](https://github.com/BenPag/cranach/wiki/Wichtige-Attribute), den für [Suchen](https://github.com/BenPag/cranach/wiki/Filter-&-Suche) benötigten Attributen sowie dem **properties**-Attribut (siehe [hier](#processor)) zusammen, welches für Filter optimierte Strings enthält.

##### Query-Parameter

* **category:** Die Ausgabe kann auf eine Kategorie beschränkt werden. Bei Performance-Problemen können so die Kategorien nacheinander geladen und visualisiert werden, damit der Nutzer ein schnelles Feedback erhält. Ist dieser Parameter nicht angegeben, so werden alle Kategorien angefragt.
* **Limit / Offset:** Eine Paginatio,n um die Visualisierung schrittweise Laden zu können und so ein schnelleres Feedback zu ermöglichen. Das Limit definiert hierbei die maximale Anzahl an Werken und das Offset, ab welchem Index hierbei begonnen werden soll. Kann für maximale Optimierung mit dem **category**-Parameter verbunden werden.
* **bestOf:** Wird dieser Parameter mit "true" befüllt, so werden lediglich die Top 100 Werke ausgeliefert. Hierüber kann eine erste Anzeige im Client auf diese beschränkt werden, während alle anderen Werke im Hintergrund geladen werden. So wird eine geringere erste Ladezeit und ein schnelleres Feedback ermöglicht. Die Standardeinstellung ist hier "false".
* **new:** Wird dieser Parameter mit "true" befüllt, so werden lediglich die neusten Werke ausgeliefert. Diese können dann im Frontend hervorgehoben werden.

Zusätzlich könnten hier weitere Filter-und Such-Begriffe übergeben werden, jedoch  sollten Filter und Suchen vorwiegend im Frontend stattfinden, da die Übertragungsrate und -zeit eine Performance beeinträchtigen könnten.

##### Status-Codes
* **200:** Werke wurden gefunden und die Anfrage war erfolgreich.
* **404:** Die über den **category**-Parameter angegebene Kategorie wurde nicht gefunden oder das Offset liegt außerhalb des vorhandenen Index-Bereiches.

#### / events (GET / POST / PUT / DELETE)

Diese Ressource stellt die Ereignisse der allgemeinen Kontextanreicherung dar. Hierbei wird ein Array zurückgegeben, welches alle Ereignisse beinhaltet. Neben der GET-Operation werden hier auch POST-, PUT- und DELETE- Operationen angeboten. Da ein gewöhnlicher Nutzer jedoch keine Daten verändern darf, können POST, PUT und DELETE nur mit einem Administrationsschlüssel ausgeführt werden.

##### Response

```jsonc
[
	{
		"x": "Datum des Ereignisses",
		"title": "Beschreibung des Ereignisses",
		"type": "Kategorie des Events / Name des Akteurs",
	},
]
```

##### Query-Parameter

* **type:** Die Ausgabe kann auf einen Typ von Ereignissen beschränkt werden. Bei Performance-Problemen können so die Kategorien nacheinander geladen und visualisiert werden, damit der Nutzer ein schnelles Feedback erhält. Ist dieser Parameter nicht angegeben, so werden alle Kategorien angefragt.
* **api_key:** Angabe des Administrationsschlüssels.

##### Status-Codes

* **200, 201, 204:** Ereignisse wurden gefunden, erstellt, bearbeitet oder gelöscht und die Anfrage war erfolgreich.
* **401:** Der angegeben Administrationsschlüssel ist inkorrekt bei einer POST-, PUT- oder DELETE Operation.
* **404:** Es wurden keine Ereignisse gefunden bzw. der Typ ist invalide.

#### / preview_images (GET / POST / PUT / DELETE)

Vorschaubilder, welche für eine Bildleiste genutzt werden können, beispielsweise für die Zeitspannen-Auswahl als Hintergrund. Neben der GET-Operation werden hier auch POST-, PUT- und DELETE- Operationen angeboten. Da ein gewöhnlicher Nutzer jedoch keine Daten verändern darf, können POST, PUT und DELETE nur mit einem Administrationsschlüssel ausgeführt werden.

##### Response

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

##### Query-Parameter

* **api_key:** Angabe des Administrationsschlüssels.

##### Status-Codes

* **200, 201, 204:** Bilder wurden gefunden, erstellt, bearbeitet oder gelöscht und die Anfrage war erfolgreich.
* **401:** Der angegeben Administrationsschlüssel ist inkorrekt bei einer POST-, PUT- oder DELETE Operation.
* **404:** Es wurden keine Bilder gefunden. Dieser Fall sollte nie auftreten.

#### / metadata (GET)

Für eine Visualisierung benötigte Metadaten. Hierzu zählen die Angabe der maximal abzubildenden Zeitspanne sowie Daten zu vorhandenen Kategorien und Ereignissen. Da diese von dem Datensatz abhängig sind, wird auch hier nur eine GET-Operation benötigt.

##### Response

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
##### Query-Parameter

Hier werden keine Query-Parameter benötigt

##### Status-Codes

* **200:** Metadaten wurden gefunden und die Anfrage war erfolgreich.
* **404:** Es wurden keine Metadaten gefunden. Dieser Fall sollte nie auftreten.

### Technologiestack

Aufgrund des einfachen Aufbaus und der Kapselung des Backends ist hier kein spezieller Technologiestack notwendig. Die Auswahl kann somit aufgrund von Erfahrungswerten getroffen werden.

### Erweiterungen

Stellt sich die Kommunikation über die REST-Schnittstelle als nicht performant genug heraus, so kann über eine Socket-Alternative nachgedacht werden, über welche Daten dynamisch nachgeladen werden können. Werden zudem [weitere Funktionen und Anreicherungen](https://github.com/BenPag/cranach/wiki/Weitere-Funktionen-&-Anreicherungen) implementiert, so könnte die Auslagerung der jeweiligen Aufgabe auf einen entsprechenden Service sinnvoll sein. Werden weitere Anreicherungen einzelner Werke benötigt, so können diese in Form einer Middleware zwischen dem Fetchen der Daten und dem Speichern der überarbeiteten Datensätze in die bestehende Architektur integriert werden.

## Frontend

Das Frontend stellt in dieser Anwendung die größte Herausforderung dar. Hier müssen alle Daten vom Backend erfragt und dargestellt werden, wobei Übersichtlichkeit und Performance sicherzustellen sind. Ebenso gilt hier eine vollständige Synchronisation als essentiell. Alle Aufgaben, Strukturelemente und Interaktionsmuster können [hier](https://github.com/BenPag/cranach/wiki/Struktur-&-Design) nachgelesen werden.

### Bestandteile

Aufgrund der bisherigen Erfahrungen mit dem Prototyp ist nachfolgend eine beispielhafte Architektur des Frontends gegeben. Sie basiert auf der Umsetzung mit einem komponentenbasierten Framework wie Vue oder React, jedoch können entsprechende Module in jeder Art von Framework umgesetzt werden. Hierbei wurde besonders eine hohe Modularität beachtet. Allgemein besteht das Frontend momentan nur aus einem einzigen View, weshalb diese in der Abbildung nicht gesondert aufgelistet werden.

<p align="center">
	<kbd>
  		<img width="70%" src="images/frontend.png">
	</kbd>
</p>

#### Components

Hier befinden sich alle Strukturelemente des Frontends. Auch wenn diese synchronisiert werden müssen, sollten sie in Anbetracht der Übersichtlichkeit und Wartung in eigene Komponenten ausgelagert werden. Unter dem Punkt "Navigation" werden in dieser Darstellung ebenfalls die Reiter für Filter, Suche, Einstellungen und Hilfestellungen zusammengefasst, wobei diese wie die Galerie ebenfalls in eigenständige Komponenten ausgelagert werden können und bei wachsender Komplexität auch sollten.

Die bisherigen Komponenten des [Prototyps](https://github.com/BenPag/cranach/tree/master/prototype/v1.0/src/components) können hier als Vorlage dienen, sollten jedoch überarbeitet werden. Lediglich die Zeitspannen-Auswahl befindet sich in einem ausgereiften Zustand und kann in dieser Form übernommen werden.

#### <a name="store"></a>Store

Der Store stellt ein zentrales Modul dar, welches sämtliche darzustellende Datensätze verwaltet. Jede Komponente greift auf diese Daten zu, wodurch bei Änderungen eine automatische Synchronisierung erreicht wird. Da es die Daten verwaltet, ist dieses Modul auch für die Kommunikation mit dem Backend zuständig, wobei hierfür ebenfalls ein [Helfer-Modul](#utils) angelegt werden kann.

#### <a name="utils"></a>Utils

Die Utils stellen Helfer-Module dar, welche häufig genutzte Methoden bereitstellen, so dass diese nicht redundant in den einzelnen Komponenten implementiert werden müssen.

##### Filter

Bietet die funktionale Implementierung der Filter an, welche aus dem Navigationsreiter, jedoch auch aus den Visualisierungen erreichbar sein müssen. Für eine Filterung greift dieses Modul auf die Datensätze des [Stores](#store) zu und legt hier die gefilterten Werke ab.

##### Suche

Bietet die funktionale Implementierung der Suche an, welche aus dem Navigationsreiter erreichbar sein muss. Für eine Suche greift dieses Modul auf die Datensätze des [Stores](#store) zu und legt hier die gesuchten Werke ab.

##### Frequenz

Für die Visualisierung der Werke müssen den einzelnen Datenpunkten X- und Y- Werte zugeteilt werden. Die X-Werte ergeben sich hierbei aus der Erstellungszeit eines Werks, die Y-Werte müssen jedoch berechnet werden. Hierzu zählt das Modul die Anzahl bzw. Frequenz der Werke zu allen Jahren der maximalen Zeitspanne und berechnet die Y-Position anhand des Indexes, der Priorität und der Kategorie eines Werks. Die somit erhaltenen Frequenzen werden in der Zeitspannen-Auswahl für die Darstellung des Flächendiagramms benötigt.

##### Zeit-Rechner

Innerhalb von Filtern und den Visualisierungen werden oft Zeitumrechnungen benötigt. Hierzu zählt beispielsweise die Überprüfung, ob sich ein Datum innerhalb einer spezifischen Zeitspanne befindet, welchen prozentualen Anteil eine Zeitspanne von einer anderen Zeitspanne einnimmt oder wo sich ein Datum verhältnismäßig innerhalb einer Zeitspanne befindet. Diese Rechnungen werden durch das Modul angeboten, wodurch Redundanzen in den Komponenten und anderen Modulen vermieden werden können. Dazu ist die Nutzung das Packets [momentjs](https://momentjs.com/) ratsam.

### Technologiestack

Allgemein ist hier die Auswahl des Technologiestacks nach Präferenz und Erfahrung zu wählen, jedoch bringt die Nutzung von [Vue](https://vuejs.org/) einige Vorteile. Der Prototyp wurde mithilfe dieses Frameworks geschaffen, so dass einige Teilbereiche direkt übernommen werden können. Sind noch keine Erfahrungen mit komponentenbasierten Frameworks vorhanden, so bietet Vue zudem eine gute Dokumentation und eine steile Lernkurve, so dass schnell mit der Implementierung begonnen werden kann.

Als CSS-Framework wurde hier zudem [Vuetify](https://vuetifyjs.com/en/getting-started/quick-start) genutzt, welches auf den Prinzipien des Material-Designs und dem Flexbox-Ansatz aufbaut. Es enthält eine große Auswahl von vorgefertigten und anpassbaren UI-Komponenten, deren Stil in [Interviews](https://github.com/BenPag/cranach/wiki/Interviews) durchgehend als positiv empfunden wurde. Zudem ist auch hier eine ausführliche Dokumentation einsehbar, welche reich an Code-Beispielen und Erläuterungen ist.

Letztlich wurden Visualisierungen im Prototyp mit der Bibliothek [Highcharts](https://www.highcharts.com/) umgesetzt, hier speziell mit dem Vue-Modul [highcharts-vue](https://github.com/highcharts/highcharts-vue). Dieses Modul ermöglichte eine schnelle prototypische Entwicklung der Visualisierungen, bot jedoch nicht genügend Anpassungmöglichkeiten, so ist unter anderem nur der Radius als Größe von Datenpunkten verfügbar und es ist keine getrennte Eingabe von Höhe und Breite möglich. Deshalb sollte bei der Implementierung des Konzepts auf die Nutzung von SVG-Elementen oder einer anderen Bibliothek zurückgegriffen werden. Hier bietet sich [d3.js](https://d3js.org/) an, da es eine hohe Kontrolle und Anpassbarkeit der Darstellung bietet und zudem viele unterstützende Funktionen bereitstellt. Hierzu finden sich viele Lehrbücher, eine ausführliche Dokumentation und Beispielimplementierungen auf der Homepage. Für aktuelle Frontend-Frameworks werden einige Überführungen der Bibliothek angeboten, so dass native Funktionen wie two-way databindings nutzbar sind (für Vue beispielsweise [v-chart-plugin](https://github.com/ignoreintuition/v-chart-plugin)).

## Implementierungshinweise

Bei der Implementierung kann durch die hohe Modularität parallel mit Front- und Backend begonnen werden. Im Backend gilt es zunächst die Aufbereitung des Datensatzes zu fokussieren. Da die CDA-Schnittstelle noch nicht veröffentlicht wurde, sollte das Team hier zunächst auf die bereitgestellten [JSON-Dateien](https://github.com/lucascranach/importer/tree/master/docs/20201009) zugreifen. Wurde die Logik hierfür fertig gestellt, so kann der DB-Adapter geplant, implementiert und an den Data-Processor angebunden werden. Die Logik der Ressourcen ist an dieser Stelle implementierbar. Schließlich kann der CDA-Fetcher ergänzt werden, sobald die Schnittstelle bereit steht.

Im Frontend sollte zunächst eine Grundstruktur mit Platzhaltern für die Komponenten erstellt werden. Anschließend gilt es zunächst die Visualisierungen und anschließend Galerie sowie Navigation einzubinden. Utils entstehen automatisch parallel zur Schaffung der Komponenten. Als letztes sollten Filter und Suchen integriert, sowie die Anbindung zum Backend geschaffen werden. Vor dieser Anbindung kann auch hier mit den vorliegenden [JSON-Dateien](https://github.com/lucascranach/importer/tree/master/docs/20201009) gearbeitet werden. Allgemein sollte sich bei der Implementierung des Frontends an dem [Projekt-Board](https://github.com/BenPag/cranach/projects/3) bzw. den [Projekt-Meilensteinen](https://github.com/BenPag/cranach/milestones) orientiert werden.