Es wurden nur geringfügige Vorgaben für ein Design gegeben. Die anfänglichen Anforderungen waren, dass ein Zeitstrahl genutzt werden soll um die verschiedenen Arten von Werken miteinander in Bezug zu bringen und ihren umgebenden Kontext hervorzuheben. Zudem sollte das Design an das bestehende Cranach Digital Archive angepasst werden, welches sich jedoch momentan ebenfalls unter einem Wandel befindet. Auf Basis dieser und weiterer Anforderungen, welche durch Interviews und Recherchen gewonnen wurden, wurden Konzepte für benötigte Elementstrukturen ausgearbeitet und mithilfe von PoC's / einem Prototypen evaluiert / gefestigt. So entwickelte sich das Konzept stetig weiter, wobei die einzelnen Version [hier](https://github.com/BenPag/cranach/tree/master/prototype) eingesehen werden können. Gründe für das jeweilige Redesign können zudem in den Dokumenten der Sprint-Woche, der Interviews und der User Tests nachgelesen werden (Reihenfolge: [Allgemeine Interviews](https://github.com/BenPag/cranach/wiki/Allgemeine-Interviews), [Sprint Tage](https://github.com/BenPag/cranach/wiki/Design-Sprint), [User Tests](https://github.com/BenPag/cranach/wiki/User-Tests)). Folglich werden die ermittelten Bestandteile der Anwendung genannt, sowie ihre Bedeutung und Interaktionen beschrieben und diese anhand des endgültigen Konzept-Prototypen (v1.0) dargestellt. Für die Darstellung wichtiger Informationen werden zudem jeweils die zugehörigen Attribute der [CDA-Datenstrukturen](https://github.com/BenPag/cranach/wiki/Datenstrukturen-der-CDA-API) genannt.

<kbd>
  <img src="images/prototyp-1.png">
</kbd>

# Allgemeines
Da sich das Cranach Digital Archive momentan im Wandel befindet und das Design dieser Anwendung auf das Archiv abgestimmt werden soll, können Designentscheidungen wie Farbwahlen oder die Wahl von Formen und Icons noch nicht endgültig getätigt werden. Diese Entscheidungen müssen bei der Implementierung stattfinden, wobei der momentane Prototyp als Grundlage gelten kann. Allgemein ist jedoch ein ansprechendes und elegantes Design gewünscht, welches auf modernen Designprinzipien aufbaut.
Für das CDA ist ein dunkles Design angedacht, sodass dies auch bei der Cranach Timeline der Fall sein sollte. Da Texte jedoch besser auf einem hellen Hintergrund gelesen werden können, sollte die Möglichkeit bestehen, auf eine helle Alternative zu wechseln. Zudem äußerten viele Nutzer in den User Tests den Wunsch nach einem sehr bildhaften Produkt, da sie zu lange Texte als abschreckend empfanden. So sollten anstatt von Überschriften oder zur Ergänzung jener auch entsprechende Icons oder Bildelemente verwendet werden, welche auf den ersten Blick bereits die Bedeutung klarstellen. Solche Bildelemente sollten zudem Kontextspezifisch eingebunden werden bzw. der dargestellten Epoche entsprechen. Als Icon für den Auftraggeber eines Werks gilt beispielsweise nicht der Geldscheins oder das $- / €-Zeichen, sondern ein mit Münzen gefüllter Geldbeutel als kontextspezifisch. Aufgrund der Masse der Daten gilt zudem die Übersichtlichkeit als wichtigster Aspekt. Überflüssige Elemente sind somit zu vermeiden, da sie lediglich von dem wichtigen Inhalt ablenken und diesem den Platz rauben. Diese Übersichtlichkeit soll zudem eine explorative als auch gezielte Suche / Erkundung der Werke ermöglichen.

# Zeitstrahl
Im Kern der Anwendung liegt der Zeitstrahl, welcher die Werke zu den jeweiligen Entstehungsdaten zuordnet. Er stellt für einen Nutzer den Einstieg in diese Anwendung dar und sollte demnach ihr Interesse wecken. Neben den Werken selbst muss ein allgemeiner Kontext angereichert werden, welcher zusätzliche Hintergrundinformationen über diese Entstehungszeit bereit hält. Navigationselemente müssen sofort verstanden werden und gewohnte Muster aufgreifen. Aus diesen Gründen ist der angedachte Zeitstrahl selbst in verschiedene Unterbereiche eingeteilt, wobei jeder Abschnitt eigene Zeitstrahlaspekte darstellt.

<kbd>
  <img src="images/zeitstrahl.png">
</kbd>

## <a name="werke"></a>Visualisierung der Werke
### Bedeutung und Darstellung
Die Visualisierung der Werke bildet den Hauptaspekt des Zeitstrahls. Im Gegensatz zum CDA werden die Werke nicht nur in ihren eigenen Kategorien präsentiert, sondern alle Kategorien in einer Visualisierung dargestellt. So werden Vergleiche zwischen diesen, sowie allgemeine Rückschlüsse über die jeweilige Zeitspanne ermöglicht. Da ein Zeitstrahl wenig Fläche bietet und mehrere tausend Werke vorhanden sind, gilt es hier die vorhandene Fläche bestmöglich auszunutzen um eine übersichtliche Darstellung zu gewährleisten. So wurde sich für die Darstellung in einem Scatterplot entschieden, wobei die X-Achse die Jahreszahlen darstellt. Jedes Werk ist nun ein kleines Quadrat in dieser Visualisierung, wobei Werke die in einem Jahr entstanden sind, übereinander angeordnet werden und so einem Balken-Diagramm ähneln bzw. aussehen wie die Ausschläge eines Equalizers. Hohe Ausschläge stellen somit ein sehr produktives Jahr dar. Da die Entstehungszeiten der Werke selten (nie) eindeutig sind und vorwiegend als Zeitspanne angegeben wurden, muss ein Werk in dieser Darstellung in jedem Jahr dieser Zeitspanne auftauchen (Daten können aus dem Attribut **dating** der CDA Datenstruktur entnommen werden). Wichtig ist hier zudem, dass die Werke einer Kategorie jeweils gruppiert sind, also sich vertrikale Abschnitte ergeben (Für die Reihenfolge der vertikalen Anordnung in einer Kategorie kann das Attribut **sortingNumber** der CDA Datenstruktur als Vorlage dienen). So ist ersichtlich, in welchen Jahren sich Cranach auf welche Arten von Werken fokussiert hat, bzw. ob dies überhaupt der Fall war. Dies ergibt jedoch auch, dass die Visualisierung stark von der verfügbaren vertikalen Fläche (Höhe) abhängt und diese im Design bedacht werden muss. Die Zuordnung eines Werks wird zudem durch die Einfärbung des Datenpunktes in der jeweiligen Kategoriefarbe unterstützt. Um diese Zuordnung nachvollziehen zu können, sollte sie in einer Legende erläutert werden. Die Größe der Datenpunkte muss in Abhängigkeit von der verfügbaren Fläche gewählt werden, sodass sich diese nicht überschneiden. Durch diese Art der Visualisierung wird bereits eine Informationsanreicherung geschaffen, da die Werke so miteinander in Bezug gebracht werden können und zuvor unbemerkte Muster / Pattern sichtbar gemacht werden könnten.

### Interaktionen

#### Datenpunkte
* **Hover:** Bei einer Hover-Aktion soll der jeweilige Datenpunkt durch einen Größenzuwachs und das Ausgrauen der Punkte anderer Kategorien hervorgehoben werden. Zudem soll eine Informationskarte zu dem jeweiligen Werk erscheinen. Als wichtige Informationen wurden hier folgende Eigenschaften identifiziert:
	* **Titel:** Der Titel des Werks (aus dem Attribut **titles** der CDA Datenstruktur)
	* **Bild:** Ein Bild des Werks (aus dem Attribut **images** der CDA Datenstruktur)
	* **Medium:** Das Material / Medium des Werks (aus dem Attribut **medium** der CDA Datenstruktur)
	* **Aufenthaltsort:** Der momentane Aufenthaltsort des Werks (aus dem Attribut **locations** oder **provenance** der CDA Datenstruktur)
	* **Auftraggeber:** Der ursprüngliche Auftraggeber eines Werks (aus dem Attribut **???** der CDA Datenstruktur)
* **Click:** Ein Klick auf den Datenpunkt soll die [Gallerie](#gallerie) der zugehörigen Kategorie öffnen und zu der Informationskarte des Werks "scrollen".

#### <a name="graph-werke"></a>Graph / Zeitstrahl
Sämtliche Aktionen in dieser Grafik müssen mit der [Grafik der Ereignisse](#ereignisse) synchronisiert werden.

* **Zoom:** Auswahl eines Teilbereiches der Visualisierung durch eine Drag-Aktion. Hierdurch wird ein Zoom auf den markierten Bereich angestoßen, welcher sowohl X- als auch Y-Achse betrifft. Durch diesen Zoom nimmt auch die Größe der Datenpunkte zu, sodass der Visualisierte Bereich bestmöglich ausgenutzt wird und die Datenpunkte leichter ausgewählt werden können. Ist die Größe eines Datenpunktes ausreichend, so wird das Bild des zugehörigen Werks dargestellt (mit einer Umrandung in der jeweiligen Kategoriefarbe).
* **Move:** Wurde der Bereich der Visualisierung eingegrenzt (Zoom), so muss es dem Nutzer möglich sein, diesen Sichtbereich mithilfe einer Pan-Aktion zu verschieben (X- als auch Y-Achse). Damit sich die Aktionen nicht behindern, muss eine Möglichkeit geschaffen werden, zwischen diesen zu wechseln (z.B. ein Switch). Alternativ können zudem Pfeiltasten für solch eine Aktion angeboten werden.

#### <a name="legende-werke"></a>Legende
* **Hover:** Wird der Mauszeiger über eine Kategorie in der Legende bewegt, so sollte die entsprechende Kategorie in der Visualisierung hervorgehoben werden (z.B. durch das Ausgrauen der anderen Datenpunkte). Hierdurch wird eine Interaktionsmöglichkeit mit dieser Legende ersichtlich und die Fokussierung einer Kategorie ermöglicht.
* **Click:** Wird auf eine Kategorie in der Legende geklickt, so wird diese Kategorie aus der Visualisierung entfernt und der Legendenpunkt ausgegraut. Bei wiederholtem Klick erscheint diese Kategorie wieder. So können gezielte Eingrenzungen vorgenommen werden um die Übersichtlichkeit der Visualisierung durch das entfernen unbenötigter Informationen zu steigern.

## <a name="ereignisse"></a>Visualisierung der Ereignisse
### Bedeutung und Darstellung
Dieser Abschnitt widmet sich der Anreicherung des allgemeinen Kontextes der Werke. Hier werden in Form von Linien-Diagrammen die wichtigsten Ereignisse der Hauptakteure und des allgemeinen Geschehens visualisiert. Als Hauptakteure gelten hier Lucas Cranach der Ältere, da dessen Werke im Fokus stehen, Lucas Cranach der Jüngere, da er die Arbeit seines Vaters fortsetzte und Martin Luther, da er in starkem Bezug zu Lucas Cranach dem Älteren stand. Jeder dieser Akteure stellt einen eigenen Zeitstrahl dar, wobei ihre Lebensereignisse jeweils einen Punkt auf dieser "Lebenslinie" darstellen. Wichtig ist, dass diese Visualisierung mit dem zuvor genannten Zeitstrahl synchronisiert wird, also sämtliche Eingrenzungen der X-Achse / Zeit ebenfalls übernommen werden. Da auch die horizontale Skalierung und Position der Jahreswerte abgeglichen wird, benötigt diese Darstellung keine weitere (dargestellte) Zeitachse. Alle für diese Visualisierung benötigten Daten wurden bereits in Zusammenarbeit mit Gunnar Heydenreich gesammelt und sind [hier](https://github.com/BenPag/cranach/tree/master/prototype/v1.0/src/utils) aufzufinden.

Eine mögliche Ergänzungen ist hier [Hans Cranach](http://lucascranach.org/lucas-cranach#b1), der erste Sohn Cranach des Älteren, welcher früh verstarb, jedoch auch in der Werkstatt des Vaters eine Lehre begann. Weiterhin könnte das Leben von [Albrecht von Brandenburg](https://de.wikipedia.org/wiki/Albrecht_von_Brandenburg) interessant sein, welcher als Luthers "Gegenspieler" gilt. Hier ist historisch besonders interessant, dass Cranach der Ältere parallel Aufträge von Martin Luther und Albrecht von Brandenburg erhielt.

### Interaktionen

#### Datenpunkte

* **Hover:** Wird der Mauszeiger über einen Datenpunkt bewegt, so werden alle Ereignisse anderer "Lebenslinien" ausgegraut um den aktuellen hervorzuheben. Zudem erscheint eine Karte, welche die Jahreszahl des Ereignisses, sowie einen kurzen Text zu diesem Ereignis darstellt.

#### Graph / Zeitstrahl
Sämtliche Aktionen in dieser Grafik müssen mit der [Grafik der Werke](#werke) synchronisiert werden. Zudem sind die Interaktionen identisch zu denen des [Graphen der Werke](#graph-werke), nur dass hier lediglich die X-Achse / Horizontale betroffen ist.

#### Legende
Auch die Interaktion mit der Legende dieser Visualisierung ist identisch zu der zuvor genannten [Legende](#legende-werke), nur dass hier die "Lebenslinien" betroffen sind.

## Zeitspannen-Auswahl
Bildhaft damit kontext und interesse

# Navigation

# <a name="gallerie"></a>Gallerie
sortingNumber