Filtermöglichkeiten und Suchen müssen an das [Cranach Digital Archive](http://lucascranach.org) angepasst werden, um hier eine einheitliche Struktur zu schaffen und dem Nutzer viele Möglichkeiten zur Eingrenzung der Werke zu bieten. Die Suchfunktion und Filtermöglichkeiten sind jedoch zu Teilen stark auf Kunstexperten angepasst. Da in diesem Projekt auch speziell Kunstlaien berücksichtigt werden müssen, sollten diese Filter daher überdacht und auf die neue Zielgruppe angepasst werden. Im Folgenden werden die ermittelten Filter und Suchen angesprochen, sowie deren Nutzen hervorgehoben und zugehörige Attribute der CDA-Datenstruktur genannt.

Wird als CDA-Attribut **???** angegeben, so ist das jeweilige Attribut momentan noch nicht bekannt. Dies soll jedoch in der überarbeiteten Struktur nicht mehr der Fall sein. Diese muss bei der Implementierung erneut mit der Project Owner Prof. Christian Noss abzusprechen.

# Filter

Filter ermöglichen eine gezielte Eingrenzung der Werke. Sie geben meist Auswahlmöglichkeiten vor, welche gerade für Laien einen einfacheren Einstieg in die Thematik ermöglichen. Nachfolgend werden alle Filtermöglichkeiten genannt, welche sowohl für Laien, als auch für Experten sinnvoll sind. Filter, welche mithilfe von mehreren Checkboxen umgesetzt werden, sollten hierbei eine Mehrfachauswahl anbieten.

## Entstehungszeit

Die Visualisierung stellt bereits eine Zoom-Funktionalität bereit, jedoch könnte ein Nutzer bereits genaue Vorstellungen von dem gewünschten Zeitraum haben. Deshalb muss die Zeitspanne ebenfalls über einen Zeit-Filter ausgewählt werden können, welcher die Eingabe der Anfangs- und Endzeit dieser Zeitspanne in einem Textfeld oder Date-Picker ermöglicht. Zudem sollte auch der vertikale Abschnitt (Y-Achse) über entsprechende Felder definiert werden können. 

Dieser Filter kann auf das **dating**-Attribut der CDA-Datenstruktur zugreifen.

## Kategorie

Die Kategorien sollen bereits über die Legende der Visualisierung versteckt und wieder angezeigt werden können. Hierfür sollte jedoch zusätzlich ein Filter angeboten werden, da die Interaktion mit der Legende für einen Großteil der Nutzer nicht direkt ersichtlich sein wird. Über diese Filter können Nutzer ihre Auswahl dann ebenfalls auf die gewünschten Kategorien begrenzen und so eine gezieltere Suche in der Visualisierung ausführen. Filter können hier als Switch für jede Kategorie dargestellt werden.

Dieser Filter kann auf das **classification.classification**-Attribut der CDA-Datenstruktur zugreifen.

## Medium

Das Medium eines Werks bestimmt die stilistischen Rahmenbedingungen und Möglichkeiten bei dessen Erstellung. Zudem kann ein Filter hier Aufschluss darüber geben, welches Medium zu welcher Zeit vorwiegend genutzt wurde und warum dies der Fall war. Hier gilt es die meist genutzten Materialien zu finden und aufzulisten. Dabei kann eine Aufteilung in verschiedene Detailgrade wiederum sinnvoll sein.

Mögliche Werte sind hier unter anderem:

* Holz
	* Holzschnitt
	* Fichtenholz
	* Tannenholz
	* Lindenholz
	* Buchenholz
	* Eichenholz
	* ...
* Papier
* Pergament
* Leinwand
* Kupferstich
* Radierung
* Eisenradierung

Für Gemälde kann dieser Filter auf das **medium**-Attribut der CDA-Datenstruktur zugreifen. Bei Grafiken ist dieses Attribut nur selten befüllt. Sollte es leer sein, steht der Wert meist in dem **objectName**-Attribut.

## Künstler / Zuschreibung

Dieser Filter ermöglicht die Eingrenzung auf Werke bestimmter Künstler. Hierdurch kann ein Nutzer herausfinden, welcher Künstler zu welcher Zeit aktiv war, wie viele Werke er erschaffte und welche Art von Werken er vorwiegend erstellte. Das CDA bietet bereits einen Filter dieser Art in Form einer [Liste mit Checkboxen](http://lucascranach.org/gallery) an, welcher als Vorlage genutzt werden kann. Dieser Filter kann auf das **involvedPersons**-Attribut der CDA-Datenstruktur zugreifen. In diesem Array besitzen Künstler eine entsprechende Rolle, wobei mehrere Künstler pro Kunstwerk genannt werden können. Alle möglichen Ausprägungen des Arrays sind [hier](https://github.com/BenPag/cranach/wiki/Datenstrukturen-der-CDA-API) aufgelistet. Namensalternativen können zudem über die Kombination mit dem **involvedPersonsNames** Attribut gewonnen werden.

## Auftraggeber

Der Auftraggeber wurde als eine der wichtigsten Informationen eines Werks identifiziert. Über diesen Filter können nun alle Werke identifiziert werden, welche für eine Person geschaffen wurden, was wiederum Rückschlüsse zu dessen Vorlieben oder Hintergründen ermöglicht. Zudem wird hierdurch ersichtlich, für welche Personen Cranach hauptsächlich oder parallel gearbeitet hat und wie dies seine Werke prägte. Als Beispiel hierfür gelten die parallelen Aufträge von Martin Luther und Albrecht von Brandenburg, die grundsätzlich konkurrierende Ansätze verfolgten und als "Gegenspieler" voneinander gelten. Eine gezielte Untersuchung der Werke kann hier zeigen, ob die sich widersprechenden Ansätze in den Werken deutbar sind, oder ob Cranach eine eigene Agenda verfolgte und einen Auftraggeber gegenüber dem anderen präferierte. Ähnlich dem Filter der Zuschreibung kann auch dieser Filter als Liste von Checkboxen umgesetzt werden.

Dieser Filter kann auf das **???**-Attribut der CDA-Datenstruktur zugreifen.

## Aufenthaltsort, Sammlung & Besitzer

Der momentane Aufenthaltsort kann aus verschiedenen Gründen interessant sein, insbesondere aufgrund der Besuchbarkeit eines Werks. Dies bedeutet, es ist relevant, ob ein Werk sich in einer öffentlichen Sammlung, einem Museum oder einem Privatbesitz befindet und welche Werke zusammen betrachtet werden können sowie an welchem Ort eine besonders große Menge an Werken aufzufinden ist. Der Aufenthaltsort sollte hierbei über unterschiedliche Detailgrade gefiltert werden können, was auch in mehreren Filtern umgesetzt werden kann. Der erste Grad sollte hierbei das Land des Aufenthaltsortes sein. Auf zweiter Ebene sollte die Stadt gewählt werden können und auf letzter Ebene die Sammlung. Als Vorlage kann wiederum das [CDA](http://lucascranach.org/gallery) genutzt werden, welches ebenfalls die Auswahlen "Privatbesitz", "Verloren" und "Unbekannter Standort" ermöglicht.

Dieser Filter kann auf die Attribute **provenance**, **exhibitionHistory**, **locations** und **repository** der CDA-Datenstruktur zugreifen.

Weiterhin könnte unter diesem Aspekt ein Filter für den aktuellen Besitzer eines Werks sinnvoll sein, da dieser von dem Aufenthaltsort variieren kann, wenn das Werk beispielsweise als Leihgabe an eine Ausstellung vergeben wurde.

Dieser Filter kann auf das **owner**-Attribute der CDA-Datenstruktur zugreifen.

## Form & Größe

Im CDA findet sich die Filteroption nach der Form eines Werks. Dies kann eine Aussage über dessen Bedeutung und Anwendungskontext bieten. Weiterhin beschränken unterschiedliche Formen die Möglichkeiten eines Künstlers, schon alleine aufgrund der verfügbaren Fläche. Dieser Filter ist jedoch nur im Bezug auf Gemälde sinnvoll. Da diese Anwendung jedoch alle Typen von Werken einbezieht, besitzt ein Filter nach Formen weniger aussagekraft. Dennoch kann er angeboten werden. Als Grundlage dient hier der entsprechende Filter des [CDAs](http://lucascranach.org/gallery).

Dieser Filter kann auf die Attribute **additionalTextInformation**, **description**, **titles** und **provenance** der CDA-Datenstruktur zugreifen, da hier die Formen eines Weks im Fließtext erwähnt werden kann.

Die Form ist jedoch nicht das einzige physische Attribut, welches Einfluss auf ein Werk haben kann. Aus den selben Gründen sollte auch die Größe eines Werks gefiltert werden können. Im Gegensatz zu der Form, spielt die Größe auch bei Werken die keine Gemälde sind eine große Rolle bei ihrer Schaffung. In dem Filter sollten die maximale Breite und Höhe von angezeigten Werken über entsprechende Textfelder eingegeben werden können.

Dieser Filter kann auf das **structuredDimension**-Attribute der CDA-Datenstruktur zugreifen. Ist in diesem die Breite oder Höhe 0 (nicht vorhanden), so kann das **dimensions**-Attribut genutzt werden. 

## Inhalt

Nutzer wollen gegebenenfalls nach Werken zu einem bestimmten Thema suchen. Ist dies der Fall, sollten Filter für den Inhalt eines Werks vorhanden sein, insbesondere in Bezug auf häufige Kategorien und Abbildungen. Diese Kategorien können dem entsprechenden Filter des [CDAs](http://lucascranach.org/gallery) entnommen werden. Sie sind nur auf Gemälde bezogen, daher kann es vorkommen, dass andere Kategorien für Werke eines anderen Typs entscheidender sind. Eine Ermittlung kann in Zusammenarbeit mit Prof. Dr. Gunnar Heydenreich oder durch die automatisierte Auswertungen der Datensätze geschehen.

Der Filter kann auf die Attribute **additionalTextInformation**, **description**, **titles** und **provenance** der CDA-Datenstruktur zugreifen, da hier der Inhalt eines Werks im Fließtext erwähnt werden kann.

## Funktion

Werke werden zu unterschiedlichen Zwecken und für die Verwendung in variierenden Kontexten geschaffen. So kann ein Werk beispielsweise lediglich als Studie oder als Gedächtnismal geschaffen worden sein. Ebenso könnte es eine Kopie eines Originalwerks sein, was wiederum dessen Aussage verändert. Dieser Zweck eines Werks wird bereits durch dessen Form angedeutet, kann jedoch nicht endgültig dadurch bestimmt werden, weshalb auch hier ein entsprechender Filter angeboten werden sollte. Auch dieser wurde bereits im [CDA](http://lucascranach.org/gallery) implementiert und kann so übernommen werden. Zudem müssen gegebenenfalls für Werke anderer Typen weitere Funktionen ermittelt und angeboten werden. Dies kann über eine automatisierte Auswertung der Datensätze oder in Absprache mit Prof. Dr. Gunnar Heydenreich geschehen.

Der Filter kann auf die Attribute **additionalTextInformation**, **description**, **titles** und **provenance** der CDA-Datenstruktur zugreifen, da hier der Zweck eines Werks im Fließtext erwähnt werden kann.

## Top 100

Als Nutzer kann man die Menge der Datenpunkte schnell überwältigend und abschreckend wirken. Daher sollte eine Möglichkeit bestehen, die Auswahl schnell auf die prägnantesten Werke zu reduzieren. Gerade als Kunstlaie bietet dies einen einfacheren Zugang zu der Thematik.

Der Filter kann auf das **isBestOf**-Attribut der CDA-Datenstruktur zugreifen und die Werke mit dem Wert "false" herausfiltern.

## Untersuchungstechniken & Bestandteile

Das CDA bietet bereits zwei Filter zu Untersuchungstechniken und den Bestandteilen eines Werks. Diese sind jedoch vorwiegend auf Kunstexperten ausgelegt, da sie ohne Vorkenntnisse keinerlei Mehrwert darstellen. Sie können übernommen werden, besitzen innerhalb der Filter jedoch eine geringere Priorität.

Die Filter können auf die Attribute **additionalTextInformation**, **description**, **titles** und **provenance** der CDA-Datenstruktur zugreifen, da hier Hinweise im Fließtext erwähnt werden können. Die Art des Bestandteils wird jedoch auch oft in anderen Attributen erwähnt, so dass hier alle Felder, die Fließtext beinhalten, überprüft werden sollten.

# Suche

Aufgrund der Masse an Daten und ihren möglichen Ausprägungen können nicht alle Alternativen für einen Filter aufgelistet werden. Aus diesem Grund sollten für den Großteil dieser Filter Suchfelder angeboten werden, welche eine noch gezieltere und flexiblere Suche ermöglichen, sowie die Kombination mehrerer Suchfelder und Suchbegriffe. Ebenso gibt es viele Felder in dem Datensatz, welche keine ersichtlichen Gemeinsamkeiten teilen, jedoch auch einen Mehrwert für die Durchsuchung bieten. Dies sind vorwiegend Attribute, die einen Fließtext beinhalten.

Im Folgenden werden alle als wichtig erachteten Suchfelder aufgelistet. Begründungen werden hierbei jedoch nur bei neuen Attributen gegeben, da für die anderen Attribute die Begründungen aus den Filtern gelten.

## Volltext

Eine Volltext-Suche wird in jeder Anwendung mit einer Suche angeboten. Ist sich ein Nutzer unschlüssig darüber, in welchem Attribut er nach einem Schlüsselwort suchen soll, so kann er eine Volltextsuche nutzen.

Diese Suchoperation sollte die zugehörigen Attribute aller anderen Suchfelder einbeziehen.

## Titel

Kennt ein Nutzer ansatzweise den Titel eines Werks, so sollte er dieses über eine dedizierte Suche finden können. Häufig findet sich in dem Titel zudem ein Teil des Inhalts, der Funktion oder der Form eines Werks, was dieses Suchfeld darüber hinaus erforderlich macht.

Diese Suchoperation kann auf das **titles**-Attribute der CDA-Datenstruktur zugreifen.

## Medium

Beim Medium kann neben den im Filter aufgelisteten Alternativen Freitext vorhanden sein. Somit ist auch hier eine Suche sinnvoll.

Für Gemälde kann diese Suche auf das **medium**-Attribut der CDA-Datenstruktur zugreifen. Bei Grafiken ist das Attribut nur selten befüllt. Falls es leer sein sollte, steht der Wert meist im **objectName**-Attribut.

## Aufenthaltsort, Besitzer & Sammlung

Die Auflistung des Filters wird sehr viele Punkte beinhalten. Weiß ein Nutzer genau, wonach er sucht, so kann es schneller sein, diese Suche nicht über den Filter, sondern über ein dediziertes Suchfeld durchzuführen. Für den Aufenthaltsort sollten zwei Felder angeboten werden, wobei eines für das Land und eines für die Stadt vorgesehen ist. Auch für den Besitzer sowie die jeweilige Sammlung sollte jeweils ein Feld vorhanden sein.

Diese Suchoperationen können auf die Attribute **provenance**, **exhibitionHistory**, **locations**, **repository** und **owner** der CDA-Datenstruktur zugreifen.

## Künstler, Zuschreibung & Auftraggeber

Auch hier könnte ein Nutzer bereits wissen, von welchem Künstler oder für welchen Auftraggeber die angezeigten Werke sein sollen.

Diese Suchoperationen können auf die Attribute **involvedPersons**, **involvedPersonsNames** oder **???** der CDA-Datenstruktur zugreifen.

## Inhalt

Bei der Filterfunktion für den Inhalt können lediglich übergreifende Kategorien und häufig auftretende Motive angeboten werden. Über dieses Suchfeld kann ein Nutzer nun eigene Suchbegriffe eingeben und somit speziellere Suchen vollziehen.

Diese Suchoperation kann auf die Attribute **additionalTextInformation**, **description**, **titles** und **provenance** der CDA-Datenstruktur zugreifen, da hierbei der Inhalt eines Werks im Fließtext erwähnt werden kann.

## Signatur & Inschrift & Markierungen

Diese Felder sind für Kunstlaien voraussichtlich von geringerem Interesse. Kunsthistoriker oder Restauratoren hingegen besitzen ein Hintergrundwissen, durch welches diese Felder für sie an Relevanz gewinnen. Werden die Informationen zur Signatur, der Inschrift und den Markierungen auf den Informationskarten als Anzeigeoption ausgesucht und angeboten, so sollten auch entsprechende Suchfelder vorhanden sein.

Diese Suchoperationen können auf die entsprechenden Attribute **signature**, **inscription** und **markings** der CDA-Datenstruktur zugreifen, da hierbei der Inhalt eines Werks im Fließtext erwähnt werden kann.

## ID & Inventarnummer

Die CDA-ID und die Inventarnummer werden im CDA zu jedem Werk angezeigt. Ebenso gelten sie als Alternativen für die Anzeige auf den Informationskarten. Ist eine dieser Nummern bekannt, so sollte ein Nutzer direkt nach dem entsprechenden Werk suchen können. Wie in der Suche des aktuellen [CDAs](http://lucascranach.org/gallery) kann die Suche dieser Attribute zu einem Suchfeld zusammengefasst werden.

Diese Suchoperationen können auf die entsprechenden Attribute **signature**, **inscription** und **markings** der CDA-Datenstruktur zugreifen, da hierbei der Inhalt eines Werks im Fließtext erwähnt werden kann.