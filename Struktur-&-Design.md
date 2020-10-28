Für das Design wurden nur geringfügige Vorgaben gegeben. Die anfänglichen Anforderungen waren, dass ein Zeitstrahl genutzt werden soll, um die verschiedenen Arten von Werken miteinander in Bezug zu bringen und ihren umgebenden Kontext hervorzuheben. Zudem sollte das Design an das bestehende [Cranach Digital Archive](http://lucascranach.org/) angepasst werden, welches sich jedoch momentan ebenfalls in einem Wandel befindet und überarbeitet wird. Auf Basis dieser und weiterer [Anforderungen](https://github.com/BenPag/cranach/wiki/Anforderungen), welche durch Interviews und Recherchen gewonnen wurden, wurden Konzepte für benötigte Elementstrukturen ausgearbeitet und mithilfe von Proof of Concepts in Form eines Prototyps evaluiert und gefestigt. So entwickelte sich das Konzept stetig weiter, wobei die einzelnen Version [hier](https://github.com/BenPag/cranach/tree/projekt-1/prototype) eingesehen werden können. Gründe für das jeweilige Redesign können zudem in den Dokumenten der [Sprint-Woche](https://github.com/BenPag/cranach/wiki/Design-Sprint), der [Interviews](https://github.com/BenPag/cranach/wiki/Interviews) und der [User Tests](https://github.com/BenPag/cranach/wiki/User-Test) nachgelesen werden.

Im Folgenden werden die ermittelten Bestandteile der Anwendung genannt, ihre Bedeutung und Interaktionen werden beschrieben und anhand des endgültigen Konzept-Prototyps (v1.0) dargestellt. Für die Darstellung wichtiger Informationen werden zudem jeweils die zugehörigen Attribute der [CDA-Datenstrukturen](https://github.com/BenPag/cranach/wiki/Datenstrukturen-der-CDA-API) genannt.

<kbd>
  <img src="images/prototyp-1.png">
</kbd>

# Allgemeines
Da sich das [Cranach Digital Archive](http://lucascranach.org/) momentan im Wandel befindet und das Design dieser Anwendung auf das CDA abgestimmt werden soll, können Designentscheidungen wie Farbwahlen oder die Wahl von Formen und Icons noch nicht endgültig getätigt werden. Diese Entscheidungen müssen bei der Implementierung stattfinden, wobei der momentane Prototyp als Grundlage gelten kann. Allgemein ist jedoch ein ansprechendes und elegantes Design gewünscht, welches auf modernen Designprinzipien aufbaut.

Für das CDA ist ein dunkles Design angedacht, dies sollte also auch bei der Cranach Timeline der Fall sein. Da Texte jedoch besser auf einem hellen Hintergrund gelesen werden können, sollte die Möglichkeit bestehen, auf eine helle Alternative zu wechseln. Ebenso sollte ein Wechsel zwischen den Sprachen Deutsch und Englisch möglich sein, was gegebenenfalls durch eine sprachliche Orientierung an den Browsereinstellungen umgesetzt werden kann.

Viele Nutzer äußerten in den User Tests den Wunsch nach einem bildhaften Produkt, da sie zu lange Texte als abschreckend empfinden. So sollten anstatt Überschriften oder zur Ergänzung dieser entsprechende Icons oder Bildelemente verwendet werden, welche auf den ersten Blick bereits die Bedeutung klar stellen. Solche Bildelemente sollten zudem kontextspezifisch eingebunden werden bzw. der dargestellten Epoche entsprechen. Als Icon für den Auftraggeber eines Werks gilt beispielsweise nicht der Geldschein oder das $- / €-Zeichen, sondern ein mit Münzen gefüllter Sack als kontextspezifisch.

Aufgrund der Masse der Daten gilt die Übersichtlichkeit als wichtiger Aspekt. Überflüssige Elemente sind aus diesem Grund zu vermeiden, da sie lediglich von dem wichtigen Inhalt ablenken und diesem den Platz rauben. Die Übersichtlichkeit soll sowohl eine explorative, als auch eine gezielte Suche bzw. Erkundung der Werke ermöglichen.

# Zeitstrahl

<kbd>
  <img src="images/zeitstrahl.png">
</kbd>

Im Kern der Anwendung liegt der Zeitstrahl, welcher die Werke den jeweiligen Entstehungsdaten zuordnet. Er stellt für einen Nutzer den Einstieg in die Anwendung dar und sollte demnach in erster Linie das Interesse wecken. Neben den Werken selbst muss der allgemeine Kontext angereichert werden, wodurch zusätzliche Hintergrundinformationen über die Entstehungszeit bereitgestellt werden. Navigationselemente müssen sofort verstanden werden und gewohnte Muster aufgreifen. Aus diesen Gründen ist der angedachte Zeitstrahl selbst in verschiedene Unterbereiche eingeteilt, wobei jeder Abschnitt eigene Zeitstrahlaspekte darstellt.

## <a name="werke"></a>Visualisierung der Werke

<kbd>
  <img src="images/werke.png">
</kbd>

### Bedeutung und Darstellung

Die Visualisierung der Werke bildet den Hauptaspekt des Zeitstrahls. Im Gegensatz zum [CDA](http://lucascranach.org/) werden die Werke nicht nur in ihren eigenen Kategorien präsentiert, stattdessen werden alle Kategorien in einer Visualisierung dargestellt. So werden Vergleiche zwischen diesen, sowie allgemeine Rückschlüsse über die jeweilige Zeitspanne ermöglicht.

Da ein Zeitstrahl wenig Fläche bietet und mehrere tausend Werke vorhanden sind, muss hier die vorhandene Fläche bestmöglich ausgenutzt werden, um eine übersichtliche Darstellung zu gewährleisten. Die Entscheidung fiel auf die Darstellung in einem Scatterplot, wobei die X-Achse die Jahreszahlen darstellt. Jedes Werk ist nun ein kleines Rechteck in dieser Visualisierung, wobei sich Höhe und Breite der jeweils verfügbaren Fläche anpassen, so dass sich diese Rechtecke nicht überschneiden. Werke, die im selben Jahr entstanden sind, werden übereinander angeordnet und ähneln so einem Balkendiagramm oder den Ausschlägen eines Equalizers. Hohe Ausschläge stellen somit ein sehr produktives Jahr dar.

Da die Entstehungszeiten der Werke selten eindeutig sind und in den gegebenen Datensätzen vorwiegend als Zeitspanne angegeben wurden, muss ein Werk in dieser Darstellung in jedem Jahr dieser Zeitspanne auftauchen. Die Daten können aus dem Attribut **dating** der CDA Datenstruktur entnommen werden. Wichtig ist hier zudem, dass die Werke einer Kategorie jeweils gruppiert sind, sich somit also vertikale Abschnitte ergeben. Für die Reihenfolge der vertikalen Anordnung in einer Kategorie kann das Attribut **sortingNumber** der CDA Datenstruktur als Vorlage dienen. So ist ersichtlich, in welchen Jahren sich Cranach auf welche Arten von Werken fokussiert hat oder ob dies überhaupt der Fall war. Dies führt jedoch auch dazu, dass die Visualisierung stark von der verfügbaren vertikalen Fläche bzw. Höhe abhängt und diese im Design bedacht werden muss.

Die Zuordnung eines Werks wird zudem durch die Einfärbung des Datenpunktes in der jeweiligen Farbe, die der Kategorie zugeordnet wurde, unterstützt. Um diese Zuordnung nachvollziehen zu können, sollte sie in einer Legende erläutert werden. Bereits durch diese Art der Visualisierung wird eine Informationsanreicherung geschaffen, da die Werke miteinander in Bezug gesetzt werden und zuvor unbemerkte Muster sichtbar gemacht werden können.

### Interaktionen

#### Datenpunkte

* **Hover:** Bei einer Hover-Aktion soll der jeweilige Datenpunkt durch einen Größenzuwachs und das Ausgrauen der Punkte anderer Werke hervorgehoben werden. So bleiben lediglich die Datenpunkte dieses Werks übrig, wodurch dessen ganze Entstehungszeit ersichtlich wird. Zudem soll eine Informationskarte zu dem jeweiligen Werk erscheinen. Wichtige Informationen sind hier der Titel des Werks, dessen Kategorie und eine graphische Repräsentation des Werks. Damit diese Informationskarte nicht zu überfüllt wirkt, sollten neben diesen wichtigen Daten maximal drei bis vier weitere Attribute angezeigt werden. Da unterschiedliche [Stakeholder](https://github.com/BenPag/cranach/wiki/Vollst%C3%A4ndige-Auflistung-der-Stakeholder) mit ebenso unterschiedlichen Informationswünschen in dieser Anwendung berücksichtigt werden müssen, sollte die Kombination der angezeigten Informationen hierbei von dem Nutzer angepasst werden können, beispielsweise über einen Einstellungsreiter in der [Navigation](#nav). Wichtige Attribute eines Werks sind [hier](https://github.com/BenPag/cranach/wiki/Wichtige-Attribute) definiert. Als Grundeinstellung sollten **Entstehungszeit**, **Künstler** und **Auftraggeber** genutzt werden. Aufgrund der [Stakeholder-Tabelle](https://github.com/BenPag/cranach/wiki/Vollst%C3%A4ndige-Auflistung-der-Stakeholder) können zudem vorgefertigte Templates erstellt werden, welche dem Nutzer die Auswahl erleichtern.

* **Click:** Ein Klick auf den Datenpunkt soll die [Galerie](#galerie) der zugehörigen Kategorie öffnen und zu der Informationskarte des Werks "scrollen".

#### <a name="graph-werke"></a>Zeitstrahl

Sämtliche Aktionen in dieser Grafik müssen mit der [Grafik der Ereignisse](#ereignisse) synchronisiert werden.

* **Zoom:** Auswahl eines Teilbereiches der Visualisierung durch eine Drag-Aktion. Hierdurch wird ein Zoom auf den markierten Bereich ausgeführt, welcher sowohl X- als auch Y-Achse betrifft. Durch diesen Zoom nimmt auch die Größe der Datenpunkte zu, so dass der visualisierte Bereich bestmöglich ausgenutzt wird und die Datenpunkte leichter ausgewählt werden können. Auch über das Mausrad muss solch ein Zoom möglich sein, wobei die Position des Mauszeigers das Zentrum der Aktion definiert. Überschreitet die Größe eines Datenpunktes nach dem Zoom einen spezifischen Punkt, so wird die graphische Repräsentation des zugehörigen Werks dargestellt und in der jeweiligen Kategoriefarbe umrandet, um nach wie vor die Zugehörigkeit zu verdeutlichen.

* **Move:** Wurde der Bereich der Visualisierung durch einen Zoom eingegrenzt, so muss es dem Nutzer möglich sein, diesen Sichtbereich mithilfe einer Pan-Aktion anhand der X- und der Y-Achse zu verschieben. Damit sich die Aktionen nicht behindern, muss eine Möglichkeit geschaffen werden, zwischen diesen zu wechseln, wie beispielsweise ein Switch. Alternativ können zudem Pfeiltasten für diese Aktion dargestellt werden.

#### <a name="legende-werke"></a>Legende
* **Hover:** Wird der Mauszeiger über eine Kategorie in der Legende bewegt, so sollte die entsprechende Kategorie in der Visualisierung hervorgehoben werden. Dies kann beispielsweise durch das Ausgrauen der anderen Datenpunkte geschehen. Hierdurch wird eine Interaktionsmöglichkeit mit dieser Legende ersichtlich und die Fokussierung einer Kategorie ermöglicht.

* **Click:** Wenn auf eine Kategorie in der Legende geklickt wird, wird diese aus der Visuualisierung entfernt und der Legendenpunkt ausgegraut. Bei wiederholtem Klick erscheint diese Kategorie wieder. So können gezielte Eingrenzungen vorgenommen werden, um die Übersichtlichkeit der Visualisierung durch das Entfernen nicht benötigter Informationen zu steigern.

### Bemerkungen

Die größte Herausforderung stellt hier die Performance der Visualisierung dar. Wird diese aktualisiert, so sollte auf Animationen und andere zusätzliche Berechnungen verzichtet werden. Unter diesem Aspekt stellt auch die Anpassung der Datenpunkte bei einem Zoom eine Herausforderung dar. Hier muss bestimmt werden, ab wann Bilder der Werke direkt in diesen Datenpunkten angezeigt werden können und wie das dynamische Laden der Bilder effizient geschehen kann. Zudem dürfen die Datenpunkte Funktionen wie Zoom und Pan nicht beeinträchtigen. Die höchste Priorität hat hierbei die verzugsfreie Anzeige von Änderungen, sowie die Synchronisation mit den anderen Strukturelementen.

Eine weitere Herausforderung ist die Darstellung von interaktiven Möglichkeiten. Ein Nutzer sollte ohne textuelle Hilfestellung alle Interaktionsmöglichkeiten verstehen und nutzen können. Um der Visualisierung so viel Fläche wie möglich zuordnen zu können, sollten solche Hinweise möglichst nicht durch weitere Elemente geschehen, sondern aus bestehenden Elementen und deren Zusammenspiel hervorgehen.

Es kann zudem überlegt werden, ob die Hover-Informationskarten mit den [Galerie-Karten](#galerie) abgestimmt werden, sie also identisch aussehen sollen. Dies hätte den Vorteil eines harmonischeren und abgestimmteren Gesamteindruckes. Da diese Karten jedoch etwas mehr Fläche in Anspruch nehmen, muss hier getestet werden, ob die verfügbare Fläche der Visualisierung ausreichend ist. Die Interaktion mit der Visualisierung darf nicht beeinträchtigt werden.

## <a name="ereignisse"></a>Visualisierung der Ereignisse

<kbd>
  <img src="images/ereignisse.png">
</kbd>

### Bedeutung und Darstellung

Dieser Abschnitt widmet sich der Anreicherung des allgemeinen Kontextes der Werke. Hier werden in Form von Linien-Diagrammen die wichtigsten Ereignisse der Hauptakteure und des allgemeinen Geschehens visualisiert. Als Hauptakteure gelten hierbei Lucas Cranach der Ältere, da dessen Werke im Fokus stehen, Lucas Cranach der Jüngere, da er die Arbeit seines Vaters fortsetzte und Martin Luther, da er in starkem Bezug zu Lucas Cranach dem Älteren stand. Jeder dieser Akteure stellt einen eigenen Zeitstrahl dar, wobei ihre Lebensereignisse jeweils einen Punkt auf dieser "Lebenslinie" darstellen. Wichtig ist, dass diese Visualisierung mit dem zuvor genannten Zeitstrahl synchronisiert wird, also sämtliche Eingrenzungen der X-Achse, auf der die Zeit dargestellt wird, ebenfalls übernommen werden. Da auch die horizontale Skalierung und Position der Jahreswerte abgeglichen wird, benötigt diese Darstellung keine weitere dargestellte Zeitachse. Alle für diese Visualisierung benötigten Daten wurden bereits in Zusammenarbeit mit Prof. Dr. Gunnar Heydenreich gesammelt und sind [hier](https://github.com/BenPag/cranach/tree/projekt-1/prototype/v1.0/src/utils) aufzufinden.

Eine mögliche Ergänzungen ist hier [Hans Cranach](http://lucascranach.org/lucas-cranach#b1), der erste Sohn Cranachs des Älteren, welcher früh verstarb, jedoch auch in der Werkstatt des Vaters eine Lehre begann. Weiterhin könnte das Leben von [Albrecht von Brandenburg](https://de.wikipedia.org/wiki/Albrecht_von_Brandenburg) interessant sein, welcher als Luthers "Gegenspieler" gilt. Hierbei ist historisch besonders interessant, dass Cranach der Ältere parallel Aufträge von Martin Luther und Albrecht von Brandenburg erhielt.

### Interaktionen

#### Datenpunkte

* **Hover:** Wird der Mauszeiger über einen Datenpunkt bewegt, so werden alle Ereignisse anderer "Lebenslinien" ausgegraut um den aktuellen Punkt hervorzuheben. Zudem erscheint eine Karte, welche die Jahreszahl des Ereignisses, sowie einen kurzen Text zu diesem Ereignis darstellt.

#### Graph / Zeitstrahl

Sämtliche Aktionen in dieser Grafik müssen mit der [Grafik der Werke](#werke) synchronisiert werden. Zudem sind die Interaktionen identisch zu denen des [Graphen der Werke](#graph-werke), abgesehen davon, dass hier lediglich die X-Achse betroffen ist.

#### Legende

Auch die Interaktion mit der Legende dieser Visualisierung ist identisch zu der zuvor genannten [Legende](#legende-werke), nur dass hier die "Lebenslinien" betroffen sind.

### Bemerkungen

Die Ereignisse auf diesen Linien können sich überschneiden. Hier muss besonders darauf geachtet werden, dass jedes Ereignis problemlos erreicht und mit diesem interagiert werden kann. Je mehr Akteure und somit Linien hinzukommen, desto mehr vertikale Fläche benötigt diese Darstellung. Da jedoch der Visualisierung der Werke möglichst viel Fläche zugeordnet werden sollte, muss die Anzahl der "Lebenslinien" genau überdacht werden. 

Zur Reduktion der benötigten Fläche dieser Darstellung könnten die einzelnen Linien über einen Mechanismus ausgeklappt und wieder eingeklappt werden. Zudem sollten bei dem genannten Mechanismus zum Ausblenden und Einblenden einer Linie über den Klick des Legenden-Punktes die Größenverhältnisse der sichtbaren Linien dem Container angepasst werden. 

Die allgemeinen historischen Ereignisse sind zudem noch nicht vollständig und müssen in Zusammenarbeit mit Prof. Dr. Gunnar Heydenreich vervollständigt werden.

## Zeitspannen-Auswahl

<kbd>
  <img src="images/slider.png">
</kbd>

### Bedeutung und Darstellung

Dieses Element dient der schnellen und gezielten Auswahl einer Zeitspanne mithilfe eines Schiebereglers, der aus zwei Griffe besteht, wovon einer für "Von Jahreszahl" steht und der andere für "Bis Jahreszahl". Ein Element wie der Schieberegler wurde in vielen der geführten [Interviews](https://github.com/BenPag/cranach/wiki/Interviews) und [User Tests](https://github.com/BenPag/cranach/wiki/User-Test) aufgrund des Bekanntheitsgrades als gewünschtes Interaktionsmittel genannt.

Das Strukturelement besteht abgesehen davon aus einer Bilderfolge, welche sich aus einigen der Top 100 Werken Cranachs zusammensetzt. Im CDA Datensatz ist bei diesen das **isBestOf**-Attribut **true**. Die Auswahl der Bilder sollte bei der Implementierung anhand ihrer Entstehungszeiten von links nach rechts geschehen, so dass sich Cranachs künstlerische Entwicklung darin wiederspiegelt. Hierdurch soll zudem der Kontext dieser Anwendung hervorgehoben und die Oberfläche aufgelockert werden, um das Interesse des Nutzers zu wecken und ihn zur Erkundung der Daten anzuregen.

Diese Bilderreihe gilt als Hintergrund für ein Flächendiagramm, welches die Anzahl von Werken zu den jeweiligen Jahreszahlen darstellt. Im Gegensatz zu den zuvor genannten Visualisierungen bildet dieses Strukturelement stets die gesamte Zeitspanne ab, so dass ein stetiger Überblick erhalten bleibt. Über der Bilderreihe sollten sich zu den beiden Schiebereglern außerdem Anzeigen über den momentan ausgewählten Zeitbereich befinden. Dieser momentane Zeitbereich wird zudem über Änderungen der Bilderreihe unterstützt. Bereiche, die sich außerhalb der Auswahl befinden, sollten hierbei ausgegraut werden.

### Interaktionen

#### Schieberegler

* **Handle Move:** Das Verschieben der einzelnen Griffe führt zur Anpassung des Filters für die Zeitspanne. Zudem passen sich hierdurch die Bilderreihe durch Ausgrauen und die Anzeigen der Jahreszahlen über der Bilderreihe an.

*  **Bar Move:** Wird der farbige Balken zwischen den Griffen bewegt, so kann die gesamte ausgewählte Zeitspanne verschoben werden, wobei die Distanz zwischen den "Von"- und "Bis"- Jahreszahlen identisch bleibt.

#### Bilderreihe

* **Click:** Wird ein Klick auf die Bilderreihe ausgeübt, ohne dass der Mauszeiger bewegt wird, so wird die Jahreszahl und der Griff des Schiebereglers aktualisiert, der sich näher an der Mausposition befindet.

* **Pan:** Wird ein Klick auf die Bilderreihe ausgeübt und der Mauszeiger dazu bewegt, so gilt dies als Interaktion mit dem Balken des Schiebereglers und die ganze Zeitspanne wird verschoben.

### Bemerkungen

Dieses Element wurde als Proof of Concept bereits besonders detailliert umgesetzt und kann, bei weiterer Verwendung von Vue.js und Vuetify, direkt übernommen werden. Der zugehörige Code ist[hier](https://github.com/BenPag/cranach/tree/projekt-1/prototype/sliderPoc) einsehbar.

Für die Bilderreihe der zu nutzende Werke sollten in Zusammenarbeit mit Prof. Dr. Gunnar Heydenreich Werke aus den Top 100 ausgewählt werden. Zusätzlich muss jeweils der anzuzeigende Bildausschnitt geklärt werden.

# <a name="nav"></a>Navigation

<kbd>
	<img src="images/navigation-all.png">
</kbd>

### Bedeutung und Darstellung

Die Navigationsleiste bietet Zugang zu allen Navigationspunkten und Einstellungspunkten. Hierzu zählen die Suche, Filter, ein Reset-Knopf, die [Galerien](#galerie) der unterschiedlichen Kategorien, eine Information und mögliche weitere Navigationspunkten. Sie muss zu jeder Zeit erreichbar sein. Im neuen Design des [CDA](http://lucascranach.org) erscheinen ausgewählte Inhalte und Seiten stets von der rechten Seite, so dass sich die Navigationsleiste auch auf dieser Seite der Anwendung befindet und sich darin gewählte Inhalte ebenfalls von rechts hinein bewegen.

### Interaktionen

* **Hover:** Bei einem Hover sollte der jeweilige Navigationspunkt hervorgehoben werden.

* **Click:** Der aktivierte Navigationspunkt wird farblich oder durch die Veränderung des jeweiligen Icons hervorgehoben. Die auf den Klick folgende Aktion variiert abhängig vom ausgewählten Punkt.

  * **Suche:** Wie auf dem Bild erkennbar öffnet und schließt sich der Suchreiter, in welchem dem Nutzer eine Volltextsuche und weitere gezielte Suchen für unterschiedliche Attribute eines Werks angeboten werden. Alle benötigten Suchen sind [hier](https://github.com/BenPag/cranach/wiki/Filter-&-Suche) einsehbar. Ist ein anderer Reiter der Navigation aktiv, so wird dieser zuvor geschlossen. Sobald Suchfelder befüllt und somit aktiviert werden, ist die Anzahl aktiver Suchen über dem Navigationssymbol einsehbar. Auf diese Weise erhält ein Nutzer stets Feedback darüber, dass seine Anzeige eingegrenzt wurde. Überschreiten die angebotenen Suchen die verfügbare vertikale Fläche, so muss der Reiter vertikal scrollbar sein.

  * **Filter:** Wie auf dem Bild erkennbar öffnet und schließt sich der Filterreiter, in welchem dem Nutzer unterschiedliche Filter, beispielsweise nach Kategorien oder einer Zeitspanne, angeboten werden. Alle benötigten Filter sind [hier](https://github.com/BenPag/cranach/wiki/Filter-&-Suche) einsehbar. Ist ein anderer Reiter der Navigation aktiv, so wird dieser zuvor geschlossen. Sobald Filter genutzt wurden, ist die Anzahl aktiver Filter über dem Navigationssymbol einsehbar. Auf diese Weise erhält ein Nutzer stets Feedback darüber, dass seine Anzeige eingegrenzt wurde. Überschreiten die angebotenen Filter die verfügbare vertikale Fläche, so muss der Reiter vertikal scrollbar sein.

  * **Reset:** Alle Filter und Suchen werden zurückgesetzt.

  * **Kategorien:** Die Navigationsreiter stellen die vorhandenen Kategorien von Werken dar. Für eine Zuordnung müssen sie somit die Kategoriefarbe aufgreifen. Weiterhin stellen sie die momentane Anzahl nicht herausgefilterter Werke dieser Kategorie dar. In der Visualisierung erscheinen Werke in Abhängigkeit von ihrer Entstehungszeit mehrfach, so dass ein Nutzer die genaue Anzahl momentaner Werke über diese Reiter stets erkennen muss. Bei einem Klick öffnet oder schließt sich die [Galerie](#galerie) der jeweiligen Kategorie. 

  * **Information:** Im aktuellen Design erscheint ein Overlay, jedoch sollte auch hier ein Reiter erscheinen, ähnlich den Filtern und der Suche, um ein einheitliches Design zu gewährleisten. Dieser Informationsreiter erläutert Interaktionsmöglichkeiten und die Bedeutung der einzelnen Elemente für den Fall, dass ein Nutzer dies nicht aus dem Kontext schließen kann.

  * <a name="einstellungen"></a>**Einstellungen:** Dieser Navigationspunkt ist im momentanen Design noch nicht vorhanden. Hier soll ein Reiter erscheinen, über welchen sich beispielsweise die Informationskombinationen für [Galerie-Karten](#galerie) und Hover-Informationskarten der Visualisierung vornehmen lassen. Attribute, welche hierfür angeboten werden sollten, können [hier](https://github.com/BenPag/cranach/wiki/Wichtige-Attribute) eingesehen werden. Weiterhin könnten sich an dieser Stelle allgemeine Voreinstellungen der Filter oder Suchen für unterschiedliche [Stakeholder](https://github.com/BenPag/cranach/wiki/Vollst%C3%A4ndige-Auflistung-der-Stakeholder), sowie ein Knopf für den Wechsel zwischen einem hellen und einem dunklen Design befinden.

### Bemerkungen

Es sollte zu jeder Zeit nur ein Navigationspunkt aktiv und geöffnet sein. Wird ein Galeriereiter geöffnet, so sollte sich der bisher aktive Galeriereiter schließen. Die Suche und Filter sollten sich jedoch auch bei geöffneter Galerie nutzen lassen, da sie hier für eine gezielte Suche benötigt werden.

Wichtig ist die stetige Synchronisation mit den Visualisierungen. So wird bei einem Zoom beispielsweise auch der Zeitspannen-Filter angepasst. Eine Verzögerung der Aktualisierung sollte weitestgehend vermieden werden.

# <a name="galerie"></a>Galerie

<kbd>
  <img src="images/galerie.png">
</kbd>

### Bedeutung und Darstellung

Die Galerie ist eine alternative Darstellung der Werke, wobei jeder Reiter nur eine Kategorie abbildet. Während die Visualisierung eine explorative Suche und Erkenntnisgewinnung darstellt, bildet die Galerie die gezielte Suche ab. Hier sind alle Werke einer Kategorie mittels Informationskarten aufgelistet. Diese Informationskarten bestehen aus der graphischen Repräsentation des Werks und weiteren wichtigen zugehörigen Attributen, wobei dem Bild genügend Fläche für eine eindeutige Zuordnung zugesprochen werden muss. Geeignet sind hier mindestens ⅓ bis ½ der Kartenfläche. Welche zusätzlichen Informationen darzustellen sind, soll vom Nutzer [angepasst](#einstellungen) werden können. Allgemein werden hier jedoch aufgrund der vorhandenen Fläche mehr Informationen angezeigt, als es bei den Hover-Karten der Visualisierung der Fall ist. Potentielle Informationen können [hier](https://github.com/BenPag/cranach/wiki/Wichtige-Attribute) nachgeschlagen werden. Als Standard-Einstellung sollten **Titel**, **Aufenthaltsort**, **Auftraggeber**, **Medium**, **Dimensionen**, **Entstehungszeiten** und der **Künstler** angezeigt werden. Alle Attribute sollten zudem über ein Icon visuell greifbar gemacht werden. Unter jeder Informationskarte muss sich zusätzlich eine Verlinkung zu dem [CDA](http://lucascranach.org)-Artikel des jeweiligen Werks befinden. 

Galerie, Informationskarten und Verlinkungen sollten die Verbindung zu der jeweiligen Kategorie darstellen. So wird beispielsweise die Farbe der jeweiligen Kategorie aufgegriffen. Außerdem muss der Galeriereiter aufgrund der Masse an Daten scrollbar sein.

### Interaktionen

* **Hover:** Die Karte sollte hervorgehoben werden. Dies kann über einen Schatten umgesetzt werden, parallel wurde sich jedoch auch eine Animation der graphischen Repräsentation dieser Karte gewünscht, um die Anwendung lebhafter zu gestalten.

* **Attribut Hover:** Wird die Maus über die Überschrift, das Icon oder den Attribut-Text bewegt, so erscheint dessen Inhalt und Bedeutung als Popover. Gerade bei langen Texten wird dies benötigt, da sie nicht in Gänze auf der Karte visualisiert werden können.

* **Bild Click:** Das Bild wird über ein Modal im Vollbild angezeigt.

### Bemerkungen

Die Sortierung der Werke könnte über einen weiteren Navigationspunkt angeboten werden. Als Anhaltspunkt für die anfängliche Sortierung kann hier das **sortingNumber**-Attribut der [CDA-Datenstruktur](https://github.com/BenPag/cranach/wiki/Datenstrukturen-der-CDA-API) verwendet werden.

Spezielle Herausforderungen stellen die graphischen Repräsentationen der Werke dar. Diese zu laden kann zu unerwünschten Verzögerungen führen, so dass eine geeignet Strategie mit Lazy-Loading gefunden werden muss. Weiterhin muss ermittelt werden, welche Bildausschnitte sichtbar sein sollten und wie die Bilder zu integrieren bzw. darzustellen sind.

Neben den Bildern gelten auch die Texte als Herausforderung. Durch die stark variierenden Ausprägungen einzelner Attribute der CDA-Struktur kann es vorkommen, das diese zu lang für eine vollständige Darstellung innerhalb der Karte sind. So muss ermittelt werden, wie viel von diesen Texten dargestellt werden kann, ohne das Design der Karten und Galerie zu stören.

Letztlich gilt auch hier die Synchronisation mit anderen Strukturelementen als essentiell.