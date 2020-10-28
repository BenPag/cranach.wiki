Im Laufe der Konzeptphase wurden einige Funktionen und Anreicherungen identifiziert, welche einen hohen Mehrwert für unterschiedliche [Stakeholder](https://github.com/BenPag/cranach/wiki/Vollst%C3%A4ndige-Auflistung-der-Stakeholder) bieten. Durch die Eingrenzung auf die Anreicherung des allgemeinen Kontextes und die Fokussierung der Visualisierung, um deren Potential vollständig auszuschöpfen wurden jedoch einige dieser Funktionen und Anreicherungen zunächst nicht im Konzept aufgenommen. Im Folgenden werden alle verworfenen Möglichkeiten aufgelistet. Wurde der momentane Rahmen vollständig implementiert, so sollten diese erneut betrachtet und gegebenenfalls nach und nach in die Anwendung aufgenommen werden. Hierbei spiegelt sich eine Priorisierung sowie ein Aufbau aufeinander in der Reihenfolge der Funktionalitäten wider.

# Templates

Einige der ermittelten [Stakeholder](https://github.com/BenPag/cranach/wiki/Vollst%C3%A4ndige-Auflistung-der-Stakeholder) weisen variierende Informationsbedürfnisse auf. Für diese wären Voreinstellungen vorteilhaft. Diese Voreinstellungen sollten zuvor ausgewählte Filter aktivieren, welche nun die Ansicht auf die von dem Nutzer benötigte Sub-Menge reduzieren.

# Sortierung

Bei einem Filter oder einer Suche werden spezifische Werke aus der Ansicht vollständig entfernt. Dennoch können zu viele Werke für eine direkte Orientierung übrig bleiben. In solch einem Fall könnte eine Sortierung der Ergebnisse hilfreich sein. Dies wurde sich ebenfalls in einigen der geführten [Interviews](https://github.com/BenPag/cranach/wiki/Interviews) gewünscht. Sortierungen könnten alphabetisch anhand des Titels, des Künstlers oder des Auftraggebers durchgeführt werden, außerdem kann eine Sortierung nach der Gewichtung, also dem **sortingNumber**-Attribut, oder anderer noch zu identifizierender Faktoren geschehen. Speziell bei der Gewichtung ist eine Orientierung anhand der "Top 100" erwünscht und kann gegebenenfalls durch eine Visualisierung im Gesamtkontext umgesetzt werden.

# Favoriten

Für eine wiederholte Nutzung der Anwendung wünschten sich einige Interviewpartner eine Möglichkeit zum Favorisieren und Speichern einzelner Werke. Diese gespeicherten Favoriten können dadurch schnell wieder geöffnet, inspiziert und anderen präsentiert werden. Dies geht jedoch auch mit einer Art Account-System einher, da die Daten dem Nutzer zugeordnet werden müssen. Eine Alternative wären hier Cookies, welche jedoch bei einigen Internetnutzern unerwünscht sein könnten. Zum Favorisieren bietet sich ein zusätzlicher Button unter den Informationskarten der Galerie an. Favorisierte Werke könnten dann über einen entsprechenden Navigationspunkt in der Navigationsleiste erreicht werden, welcher einen Reiter öffnet, der der Galerie ähnelt.

# Bildvergleich

[Interviews](https://github.com/BenPag/cranach/wiki/Interviews) zeigten, dass für [Stakeholder](https://github.com/BenPag/cranach/wiki/Vollst%C3%A4ndige-Auflistung-der-Stakeholder) wie Restauratoren, Bühnenbildner, Kunstexperten aber auch Kunstlaien eine Vergleichsmöglichkeit unterschiedlicher Werke sinnvoll wäre. Hierbei bietet sich eine Kombination mit der Favoriten-Funktion an, so dass Werke zunächst markiert und in einem späteren Schritt verglichen werden könnten. Eine Gegenüberstellung, vorwiegend bilder-, jedoch auch faktenbasiert, muss hierbei nicht nur auf zwei parallele Werke begrenzt sein.

# Glossar

Diese Anwendung richtet sich zu großen Teilen an Kunstlaien. In den Attributen eines Werks werden häufig Fachworte verwendet, welche von diesen Laien häufig nicht verstanden werden. So bietet sich die Schaffung eines Glossars an, in welchem solche Fachbegriffe erläutert werden. Weiterhin könnten Informationen zu unterschiedlichen Mal- und Produktionstechniken, Materialien oder Pigmentauswahl, Restaurationstechniken und anderen Themen auftauchen. Das Glossar könnte als weiterer Navigationspunkt in der Navigationsleiste auftauchen, welcher einen Reiter öffnet, der der Galerie ähnelt.

# Anreicherung auf der Detailebene

Im Konzept wurde bisher vorwiegend die Anreicherung des allgemeinen Kontexts fokussiert. Im ersten [Brainstorming](https://github.com/BenPag/cranach/wiki/Brainstorming) und den [Interviews](https://github.com/BenPag/cranach/wiki/Interviews) machten sich jedoch weitere Anreicherungsmöglichkeiten erkenntlich, welche gezielt die Informationen zu einzelnen Werken ergänzen sollten. Da Visualisierung und Galerie keinen weiteren Platz für eine Anreicherung dieser Art bieten, wurde hier eine Zwischenebene angedacht. Diese könnte über einen Knopf unterhalb jeder Galerie-Karte für das jeweilige Werk erreichbar sein. In den folgenden Anreicherungen sieht das Projektteam hierbei Potential.

## Wert

Der Wert eines Werks ist für Kunstlaien und Kunstexperten interessant. Hier gilt es eine Möglichkeit zu finden, diesen Wert anzureichern, da diesbezüglich keinerlei Informationen im Datensatz vorhanden sind. 

## Ausstellungsverlauf

Aus den Attributen **exhibitionHistory** und **locations** lässt sich die Austellungs-Historie eines Werks erschließen. Dieser Verlauf könnte mithilfe einer Karte dargestellt und veranschaulicht werden.

## Aktuelle Literatur & Forschung

Zu einigen Werken wurden im Laufe der Zeit neue Erkenntnisse gesammelt, woraufhin diese in aktueller Literatur und Forschungsdokumentationen festgehalten wurden. Solche Schriften sind auch für die Nutzer dieser Anwendung interessant, da sie wichtige Hintergrundinformationen zu dem Werk beinhalten können. Für eine Anreicherung kann hier das **publications**-Attribut genutzt werden, welches auf Einträge der Datenstruktur [literaturereferences](https://raw.githubusercontent.com/lucascranach/importer/master/docs/20201009/cda-literaturereferences-v2.json) verweist. Weiterhin können öffentliche APIs wie [SciGraph](https://www.springernature.com/gp/researchers/scigraph) oder [DBPedia](https://wiki.dbpedia.org/) genutzt werden.

## Hintergrundinformationen zu Motiven

Um ein Werk verstehen zu können, müssen dessen Inhalte bekannt sein. Zu den Inhalten gehören abgebildete Personen, historische Ereignisse oder vergangene Tätigkeiten und Bräuche. Nähere Informationen zu diesen Inhalten könnten über öffentliche APIs wie [DBPedia](https://wiki.dbpedia.org/) oder [Wikimedia](https://wikimedia.de/) angereichert werden, so dass der Kontext des Werks hervorgeht. Weitere öffentliche Schnittstellen könnten [hier](https://github.com/public-apis/public-apis) ermittelt werden.

## Hintergrundinformationen zu beteiligten Personen und Instanzen

Häufig sind mehrere Personen an der Schaffung eines Werks beteiligt oder ein Werk wurde von oder für jemanden geschaffen, den der Nutzer nicht kennt. In solchen Fällen kann auf das **involvedPersons** bzw. **involvedPersonsNames** zugegriffen werden und anhand der Namen dieser Personen dann eine Informationsanreicherung mithilfe von öffentlichen APIs wie [DBPedia](https://wiki.dbpedia.org/) oder [Wikimedia](https://wikimedia.de/) vollzogen werden. In diesem Zusammenhang sind auch Rückschlüsse zur allgemeinen Auftragslage in Bezug auf die Auftraggeber interessant.

Weiterhin werden in dem Attribut **provenance** unterschiedliche Instanzen genannt, welche den geschichtlichen Verlauf des Werks sowie dessen Besitzer dokumentiert. Informationen über diese Parteien könnten für Kunstexperten ebenfalls interessant sein.

## (Ähnliche) Werke anderer Künstler

Um Cranachs Stil einordnen zu können benötigt ein Nutzer Vergleichsmöglichkeiten. Zu diesem Zweck könnten Werke anderer Künstler derselben Zeit präsentiert werden. Prof. Dr. Gunnar Heydenreich hielt diese Idee für sinnvoll, grenzte hierbei jedoch die Auswahl auf Werke von europäischen Künstlern ein. Solche Werke können über beispielsweise über öffentliche Schnittstellen von Museen oder Sammlungen erlangt werden. Eine Auflistung möglicher Schnittstellen ist [hier](https://www.programmableweb.com/category/museums/api) aufrufbar.

## Verschiedene Versionen eines Werks

Für einen genaueren Einblick in die Geschichte einzelner Werke sind verschiedene Versionen dieser interessant. Hierbei kann präsentiert werden, wie das jeweilige Werk zu einem spezifischen Zeitpunkt aussah und wie es sich im Laufe der Zeit weiterentwickelte.

## Restaurationsgeschichte

Gerade für Kunsthistoriker oder Restauratoren ist die Restaurationsgeschichte eines Werks interessant. Für Grafiken finden sich hier Informationen in dem [Restaurationsdatensatz](https://github.com/lucascranach/importer/blob/master/docs/20191122/cda-graphics-restoration-v2.de.json), welcher jedoch in dieser Form auch für Gemälde und andere Kategorien erscheinen soll. Weiterhin werden solche Details häufig in den Attributen **markings**, **additionalTextInformation**, **inscription**, **description**, **dimensions** und **provenance** genannt.

## Verbundene Werke des Datensatzes

Wird ein Werk betrachtet, so könnte interessant sein, welche anderen Werke dieses Datensatzes sich in derselben Sammlung (**repository**-Attribut) oder bei demselben Besitzer (**owner**-Attribut) befinden. Ebenso können Werke thematisch zusammen hängen, so dass Werke mit einem ähnlichen Motiv gemeinsam angezeigt werden könnten. Zusätzlich bietet die CDA-Datenstruktur die Attribute **catalogWorkReferences**, **references** und **secondaryReferences**, welche Verhältnisse zwischen Werken des Datensatzes darstellen.

# Hervorheben neuer Werke

Der Datensatz sollte stets auf dem neusten Stand gehalten werden. Dr. Gunnar Heydenreich wünschte sich an dieser Stelle eine Funktion, welche neu hinzugefügte Werke besonders hervorhebt. Diese ist speziell für Nutzer sinnvoll, welche die Anwendung häufiger besuchen.

# Barrierefreiheit

Barrierefreiheit ist ein Thema, welches auch im Internet mehr an Relevanz gewinnt. Für diese Anwendung sollten Funktionen zur Schaffung der Barrierefreiheit bedacht werden. Dazu zählen beispielsweise Text-to-Speech-Mechanismen, welche einem Nutzer auf Nachfrage den Inhalt einer Galerie-Karte oder einer Hover-Karte vorlesen könnten.

# Karte mit Anlaufstellen

Ein in den [Interviews](https://github.com/BenPag/cranach/wiki/Interviews) häufig geäußerter Wunsch war eine Kartenansicht. Auf dieser sollen die Standorte aller Werke ersichtlich gemacht werden, wobei eine Eingrenzung auf die Standorte der größten Sammlungen und Museen geschehen sollte. Eine mögliche Erweiterung ist hierbei eine Funktion, um eine Urlaubs-Route zu planen, dieses Feature ist jedoch sekundär. 

Wird ein Favoritensystem implementiert, so sollte diese Funktion lediglich für Favoriten vorhanden sein. So ist eine bessere Übersichtlichkeit gegeben und Nutzer können gezielt die Standorte ihrer Favoriten ermitteln und vergleichen.

# Mobile Ansicht

Die mobile Ansicht wurde im bisherigen Konzept vernachlässigt. Die großen Visualisierungen lassen sich nicht auf einer sehr geringen Fläche darstellen. Für eine mobile Ansicht muss demnach ein anderes kontext- und nutzungsspezifisches Konzept geschaffen werden. Eine Möglichkeit bildet hier die Kombination mit dem Favoritensystem. Dabei könnten in der mobilen Ansicht die zuvor in der PC-Ansicht gespeicherten Favoriten schnell abgerufen und eingesehen werden. Ein weiterer Ansatz wäre die reine Darstellung über eine Galerie, so dass die Visualisierung in der mobilen Ansicht entfallen würde. Vor der Implementierung solch einer Version sollten jedoch zunächst unterschiedliche Konzepte prototypisch erprobt werden.

# Lebensbedingungen

Neben den historischen Ereignissen und den Lebensläufen der wichtigsten Akteure können auch allgemeine Lebensbedingungen Cranachs Werke geprägt haben. Dazu zählen unter anderem Krankheiten und Machtverhältnisse sowie gesellschaftliche Konflikte und Spannungen. Hier gilt es eine Möglichkeit zu finden, diese Lebensbedingungen aufzuzeigen, ohne dadurch das bestehende Design zu überfüllen oder Interaktionen zu beeinträchtigen.

# Cranachs unterschiedliche Rollen in der Gesellschaft

Cranach war ein vielseitiger Mann. Er war neben der Kunst auch in der Politik tätig und besaß eine Apotheker-Zulassung. Es könnte für einen Nutzer interessant sein, ob diese Tätigkeiten seine Kunst beeinflussten und wie sich Cranach in den unterschiedlichen Rollen in der Gesellschaft einbrachte.