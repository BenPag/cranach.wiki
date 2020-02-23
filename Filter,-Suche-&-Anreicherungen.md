Filtermöglichkeiten und Suchen gilt es an das CDA anzupassen. Diese sind jedoch zu Teilen stark auf Kunstexperten angepasst. Da in diesem Projekt jedoch auch speziell Kunstlaien berücksichtigt werden müssen, gilt es nun diese Filter zu überdenken und auf die neue Zielgruppe anzupassen. Hier werden nun die ermittelten Filter und Suchen angesprochen, sowie deren Nutzen hervorgehoben und zugehörige Attribute der CDA-Datenstruktur genannt.

## Filter

### Entstehungszeit:
Die Visualisierung stellt bereits eine Zoom-Funktionalität bereit, jedoch könnte ein Nutzer bereits genaue Vorstellungen von dem gewünschten Zeitraum haben. Deshalb muss die Zeitspanne ebenfalls über einen Zeit-Filter ausgewählt werden können, welcher die Eingabe der Anfangs- und Endzeit dieser Zeitspanne in einem Textfeld oder Date-Picker ermöglicht. Zudem sollte auch der vertikale Abschnitt (Y-Achse) über entsprechende Felder definiert werden können. 

Dieser Filter kann auf das **dating**-Attribut der CDA-Datenstruktur zugreifen.

### Kategorie:
Die Kategorien sollen bereits über die Legende der Visualisierung versteckt / wieder angezeigt werden können. Hierfür sollte jedoch zusätzlich ein Filter angeboten werden, da die Interaktion mit der Legende für einen Großteil derr Nutzer nicht direkt ersichtlich sein wird. Über diese Filter können Nutzer ihre Auswahl dann ebenfalls auf die gewünschten Kategorien begrenzen und so eine gezieltere Suche / Erkundung in der Visualisierung vollziehen. Filter können hier als Switch für jede Kategorie dargestellt werden.

Dieser Filter kann auf das **classification.classification**-Attribut der CDA-Datenstruktur zugreifen.

### Künstler / Zuschreibung:
Dieser Filter ermöglicht die Eingrenzung auf Werke bestimmter Künstler. Hierdurch kann ein Nutzer herausfinden, welcher Künstler zu welcher Zeit aktiv war, welche Art von Werken dieser vorwiegend erzeugte und wieviele allgemein von diesem erstellt wurden. Das CDA bietet bereits solch einen Filter in Form einer Liste mit Checkboxen an, welcher als Vorlage genutzt werden kann (siehe [Cranach Digital Archive](http://lucascranach.org/gallery)).

Dieser Filter kann auf das **involvedPersons**-Attribut der CDA-Datenstruktur zugreifen. In diesem Array besitzen Künstler eine entsprechende Rolle (alle möglichen Ausprägungen sind [hier](https://github.com/BenPag/cranach/wiki/Datenstrukturen-der-CDA-API) aufgelistet), wobei mehrere Künstler pro Kunstwerk genannt werden können. Namensalternativen können zudem über die Kombination mit dem **involvedPersonsNames** Attribut gewonnen werden.

### Auftraggeber:
Der Auftraggeber wurde als eine der wichtigsten Informationen eines Werks identifiziert. Über diesen Filter können nun alle Werke identifiziert werden, welche für eine Person geschaffen wurden, was wiederum Aufschlüsse über dessen Vorlieben oder Hintergründe ermöglicht. Ähnlich dem Filter der Zuschreibung kann auch dieser als Liste von Checkboxen umgesetzt werden.

Dieser Filter kann auf das **???**-Attribut der CDA-Datenstruktur zugreifen.

### Aufenthaltsort / Sammlung / Besitzer:
Der momentane Aufenthaltsort könnte aus unterschiedlichen Gründen interessant sein, jedoch besonders aufgrund der Besuchbarkeit eines Werks (befindet es sich in Privatbesitz oder einer öffentlichen Sammlung) und welche Werke zusammen betrachtet werden können. Der Aufenthaltsort sollte hierbei über unterschiedliche Detailgrade gefiltert werden können, was auch in mehrere Filter aufgeteilt werden kann. Der erste Grad sollte hierbei das Land des Aufenthaltsortes sein. Auf zweiter Ebene sollte die Stadt gewählt werden können und auf letzter Ebene die Sammlung. Als Vorlage kann hier wiederum das [CDA]() genutzt werden, welches ebenfalls die Auswahlen "Privatbesitz", "Verloren" und "Unbekannter Standort" ermöglicht.

Dieser Filter kann auf die Attribute **provenance**, **exhibitionHistory**, **locations** und **repository** der CDA-Datenstruktur zugreifen.

Weiterhin könnte unter diesem Aspekt ein Filter für den aktuellen Besitzer eines Werks sinnvoll sein, da dieser von dem Aufenthaltsort variieren kann (das Werk wurde beispielsweise an eine Austellung verliehen).

Dieser Filter kann auf das **owner**-Attribute der CDA-Datenstruktur zugreifen.

### Größe (bis zu Breite und Höhe):

### Inhalt:

### Funktion:

## Suche

* Volltext

* Titel

* Medium

* Aufenthaltsort / Besitzer / Sammlung

* Künstler

* Auftraggeber

* ID / objectName / InventoryNumber

* Inhalt (description, additionalTextInformation)

## Anreicherung