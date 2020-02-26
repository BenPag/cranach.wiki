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

#### CDA-Fetcher
Der CDA-Fetcher ist für sämtliche Anfragen an das CDA zuständig. Beim Start des Backends und in regelmäßigen Abständen greift es auf die CDA-Schnittstelle zu, um den Datensatz der Anwendung auf dem neusten Stand zu halten. Sollte die CDA-Schnittstelle auch Hooks anbieten (noch unbekannt da diese noch nicht veröffentlicht wurde), so können stattdessen diese genutzt werden.

Nach jeder Abfrage werden die erhaltenen Daten an den Data-Processor weitergeleitet.

#### <a name="processor"></a>Data-Processor
Der Data-Processor ist für die Anpassung der Datenstrukturen zuständig. Er reduziert die Daten zu jedem Werk auf eine als notwendig erachtete Sub-Menge. Hierzu zählen die [zur Darstellung benötigten Daten](https://github.com/BenPag/cranach/wiki/Wichtige-Attribute), sowie jene für [Suchen und Filter](https://github.com/BenPag/cranach/wiki/Filter-&-Suche) (siehe [Ressourcen](#ressourcen)). Weiterhin sollten fehlerhafte Ausprägungen soweit möglich ausgebessert werden (Hinweise hierfür werden in der Dokumentation der [CDA-Datenstrukturen](https://github.com/BenPag/cranach/wiki/Datenstrukturen-der-CDA-API) und der [Filter / Suchen](https://github.com/BenPag/cranach/wiki/Filter-&-Suche) gegeben). Letztlich sollte der Data-Processor eine Optimierung der Werke für Suchen und Filter vollziehen. Hierfür kann er beispielsweise ein weiteres Attribut **properties** hinzufügen, welches in einem Array für jeden Filter die zutreffenden Auswahlmöglichkeiten beinhaltet. So müssten Filter lediglich dieses Attribut kontrollieren.

Nach der Umstrukturierung und Anreicherung der Daten werden diese mithilfe des DB-Adapters in die Datenbank eingespeist.

#### DB-Adapter
In den meisten Anwendungen wird ein Adapter für die verwendete Datenbank benötigt, welcher eine reduzierte und an den Anwendungskontext optimierte Funktionsmenge für den Datenbankzugriff bereitstellt. Dieser Adapter wird sowohl für das Setzen, als auch für die Suche der gespeicherten Daten genutzt. Er sollte sowohl für Routen als auch für den Data-Processor erreichbar sein.

### <a name="ressourcen"></a>Ressourcen
Folgend werden alle für das Konzept benötigten Ressourcen aufgelistet und ihr Zweck sowie ihre Strukur beschrieben. Diese Auflistung ist noch sehr kurz, da noch keine Werk spezifischen Operationen benötigt werden. Weitere Ressourcen sind jedoch für einige Funktionen des [Ausblicks](https://github.com/BenPag/cranach/wiki/Weitere-Funktionen-&-Anreicherungen) benötigt und sollten dann bedacht und integriert werden.

#### <u>/ works (GET)</u>
Über diese Ressource kann ein Nutzer alle überarbeiteten Werke erhalten. Da Werke stets dem CDA entnommen werden und keine manuelle Bearbeitung angedacht ist, reicht hier eine GET-Operation. 

##### _Response:_
```json
[
  	{ 
  		// Objekt pro Werk
	}
]
```
Werk-Objekte setzen sich hierbei aus den [wichtigen Attributen für eine Dastellung](https://github.com/BenPag/cranach/wiki/Wichtige-Attribute), den für [Suchen](https://github.com/BenPag/cranach/wiki/Filter-&-Suche) benötigten Attributen sowie dem **properties**-Attribut (siehe [hier](#processor)) zusammen, welches auf Filter optimierte Strings enthält.

##### _Query-Parameter:_
* **category:** Die Ausgabe kann auf eine Kategorie beschränkt werden. Bei Performance-Problemen können so die Kategorien nacheinander geladen und visualisiert werden damit der Nutzer ein schnelles Feedback erhält. Ist dieser Parameter nicht angegeben, so werden alle Kategorien angefragt.
* **Limit / Offset:** Eine Pagination um die Visualisierung schrittweise Laden zu können und so ein schnelleres Feedback zu ermöglichen. Das Limit definiert hierbei die maximale Anzahl an Werken und das Offset ab welchem Index hierbei begonnen werden soll. Kann für maximale Optimierung mit dem **category**-Parameter verbunden werden.

Zusätzlich könnten hier weitere Filter-und Such-Begriffe übergeben werden, jedoch  sollten Filter und Suchen vorwiegend im Frontend statt finden, da die Übertragungsrate /-zeit eine Performance beeinträchtigen könnte.

##### _Status-Codes:_
* **200:** Werke wurden gefunden und die Anfrage war erfolgreich.
* **404:** Die über den **category**-Parameter angegebene Kategorie wurde nicht gefunden oder das Offset liegt außerhalb des vorhandenen Index-Bereiches.


#### <u>/ events (GET / POST / PUT / DELETE)</u>
Diese Ressource stellt die Ereignisse der allgemeinen Kontextanreicherung dar. Hierbei wird ein Array zurückgegeben, welches alle Ereignisse beinhaltet. Neben der GET-Operation werden hier auch eine POST-, PUT- und DELETE- Operationen angeboten. Da ein gewöhnlicher Nutzer jedoch keine Daten verändern darf, können POST, PUT und DELETE nur mit einem Administrationsschlüssel ausgeführt werden.

##### _Response:_
```json
[
	{
		"x": "Datum des Ereignisses",
		"title": "Beschreibung des Ereignisses",
		"type": "Kategorie des Events / Name des Akteurs",
	}
]
```

##### _Query-Parameter:_
* **type:** Die Ausgabe kann auf einen Typ von Ereignissen beschränkt werden. Bei Performance-Problemen können so die Kategorien nacheinander geladen und visualisiert werden damit der Nutzer ein schnelles Feedback erhält. Ist dieser Parameter nicht angegeben, so werden alle Kategorien angefragt.
* **api_key:** Angabe des Administrationsschlüssels.

##### _Status-Codes:_
* **200:** Ereignisse wurden gefunden und die Anfrage war erfolgreich.
* **401:** Der angegeben Administrationsschlüssel ist inkorrekt bei einer POST-, PUT- oder DELETE Operation.
* **404:** Es wurden keine Ereignisse gefunden bzw. der Typ ist invalide.

#### <u>/ preview_images (GET / POST / PUT / DELETE)</u>
Vorschaubilder, welche für eine Bildleiste genutzt werden können (z.B. für die Zeitspannen-Auswahl als Hintergrund). Neben der GET-Operation werden hier auch eine POST-, PUT- und DELETE- Operationen angeboten. Da ein gewöhnlicher Nutzer jedoch keine Daten verändern darf, können POST, PUT und DELETE nur mit einem Administrationsschlüssel im ausgeführt werden.

##### _Response:_
```json
[
  {
    "from": "Anfangsdatum der Erstellung",
    "to": "Anfangsdatum der Erstellung",
    "title": "Titel des Werks",
    "images": { } // Objekt wie im images-Attribut der CDA-Datenstruktur,
  }
]
```

##### _Query-Parameter:_
* **api_key:** Angabe des Administrationsschlüssels.

##### _Status-Codes:_
* **200:** Bilder wurden gefunden und die Anfrage war erfolgreich.
* **401:** Der angegeben Administrationsschlüssel ist inkorrekt bei einer POST-, PUT- oder DELETE Operation.
* **404:** Es wurden keine Bilder gefunden (sollte jedoch nie auftreten).

#### <u>/ metadata (GET)</u>
Für eine Visualisierung benötigte Metadaten. Hierzu zählen die Angabe der maxamimal abzubildenden Zeitspanne, sowie Daten zu vorhandenen Kategorien und Ereignissen. Da diese von dem Datensatz abhängig sind, wird auch hier nur eine GET-Operation benötigt.

##### _Response:_
```json
[
  {
    "minDate": "Minimum Datum des Datensatzes und der Ereignisse",
    "maxDate": "Maximum Datum des Datensatzes und der Ereignisse",
    "categories": [
		{
			"name": "Kategoriename / Identifikator",
				// Kann für das dynamische Laden der Kategorien genutzt werden
			"color": "Farbe der Kategorie",
			"workAmount": 100
				// Anzahl der Werke in dieser Kategorie (z.B. für Pagination)
		}
	],
    "events": [
    	{
			"name": "Kategoriename / Identifikator",
			"color": "Farbe der Ereignisse",
		}
    ]
  }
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
<p align="center">
	<kbd>
  		<img width="70%" src="images/frontend.png">
	</kbd>
</p>

### Bestandteile

### Technologiestack
