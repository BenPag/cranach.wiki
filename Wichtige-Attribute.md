Nicht jedes Attribut der [CDA-Datenstrukturen](https://github.com/BenPag/cranach/wiki/Datenstrukturen-der-CDA-API) muss dargestellt werden. Ziel der Anwendung ist die Einführung in das Thema Lucas Cranach sowie das Wecken des Interesses der Nutzer und die Schaffung eines ersten Überblicks. Weitere und tiefere Informationen werden erst auf Nachfrage über die Weiterleitung zum [Cranach Digital Archive](http://lucascranach.org) geboten. Somit gilt es die Attribute zu ermitteln, welche auf den ersten Blick für unterschiedliche [Stakeholder](https://github.com/BenPag/cranach/wiki/Vollst%C3%A4ndige-Auflistung-der-Stakeholder) den meisten Mehrwert bringen. Hier werden nun die wichtigsten Informationen zu einem Werk aufgelistet, sowie deren korrespondierenden Attribute der CDA-Datenstruktur aufgezeigt.

Wird als CDA-Attribut **???** angegeben, so sind die Attribute zum aktuellen Zeitpunkt noch nicht bekannt. Sie sollen jedoch laut dem Project Owner in der überarbeiteten Struktur vorhanden sein. Bei der Implementierung muss dies erneut mit Prof. Christian Noss abgesprochen werden.

# Hauptattribute für eine Darstellung

* **ID / Inventory Number:** Einzigartige IDs des Werks, aus den Attributen **objectId** und **inventoryNumber** der CDA-Datenstruktur. Vorwiegend für technische Implementierungen, jedoch auch für die Anzeige und Filter oder Suche geeignet.

* **Kategorie:** Die Kategorie des Werks, aus dem Attribut **classification.classification** der CDA-Datenstruktur.

* **Titel:** Der Titel des Werks, aus dem Attribut **titles** der CDA-Datenstruktur.

* **Bild:** Eine graphische Repräsentation des Werks, aus dem Attribut **images** der CDA-Datenstruktur.

* **Medium:** Das Material oder Medium des Werks, aus dem Attribut **medium** der CDA-Datenstruktur. Bei Grafiken oft im Attribut-**objectName**.

* **Aufenthaltsort:** Der momentane Aufenthaltsort des Werks, aus dem Attribut **locations** oder **repository** der CDA-Datenstruktur.

* **Auftraggeber:** Der ursprüngliche Auftraggeber des Werks, aus dem Attribut **???** der CDA-Datenstruktur.

* **Künstler:** Der Ersteller des Werks, aus den Attributen **involvedPersons** und **involvedPersonsNames** der CDA-Datenstruktur. Das Attribut **role** der Person muss Künstler / Artist sein. Es können mehrere Künstler vorhanden sein.

* **Entstehungszeit:** Die Daten, von wann bin wann ein Werk entstanden ist bzw. hätte entstehen können, aus dem Attribut **dating** der CDA-Datenstruktur.

* **Größe:** Die Dimensionen eines Werks, aus dem Attribut **structuredDimension** der CDA-Datenstruktur. Das Attribut **structuredDimension** ist leider oft fehlerhaft, was bedeutet, die Breite oder Höhe ist 0, so dass in diesen Fällen auf das Attribut **dimensions** zurückgegriffen werden muss. Dadurch werden die Dimensionen aus dem Text extrahiert.

* **Besitzer:** Der momentane Besitzer des Werks, aus dem Attribut **owner** der CDA-Datenstruktur.

# Weitere potentielle Attribute

Diese Attribute stellen optionale Werte dar, welche jedoch nur selten oder in einzelnen Datensätzen und Kategorien vorhanden sind oder nur für sehr spezifische Personen interressant sein könnten:

* **Top-100:** Gehört ein Werk zu den Top-100? Aus dem Attribut **isBestOf** der CDA-Datenstrukturen. Nur bei Gemälden vorhanden.

* **Auflage:** Die Auflage eines Werks, aus dem Attribut **classification.condition** der CDA-Datenstruktur. Nur bei Graphics / Drucken vorhanden.

* **Beschreibung:** Eine Beschreibung des Werks, aus den Attributen **description** und **additionalTextInformation** der CDA-Datenstruktur. Gehört zu den näheren Informationen, welche ggf. besser nur im CDA angezeigt weden.

* **Signatur:** Die Signatur des Werks, aus dem Attribut **signature** der CDA-Datenstruktur.

* **Inschrift:** Die Inschrift des Werks, aus dem Attribut **inscription** der CDA-Datenstruktur.

* **Markierungen:** Weitere spezielle Markierungen auf einem Werk, aus dem Attribut **markings** der CDA-Datenstruktur.