# Kick Off

Um die Ergebnisse der letzten Tage zusammenzufassen, jedem Gruppenmitglied wieder in Erinnerung zu rufen sowie eventuell Verbesserung durch Input von Außenstehenden zu erhalten, wurden _Long Term Goal_ sowie _Storyboard_ im Plenum vorgestellt.

Anschließend teilte sich die Gruppe in zwei Teams für das Prototyping auf. _Benjamin Pagelsdorf_ und _Dennis Dubbert_ übernahmen die Programmierung des Prototypen, während _Dominik Deimel_ und _Anja Bertels_ für alle anderweitig anfallenden Aufgaben, wie die Aufbereitung der Daten und den Entwurf eines Logos, verantwortlich waren.

## Prototyping

Aufgrund der bereits vorhandenen Framework Recherche und der guten Vorerfahrungen fiel die Wahl auf einen funktionsfähigen, implementierten Prototyp anstatt nur eine grafische Oberfläche oder einen Click-Dummy. Die genauen Technologien werden im weiteren Verlauf erläutert.

### Vorbereitung

Zunächst wurden die Daten über das Leben von Lucas Cranach dem Älteren vorbereitet, um sie in dem Zeitstrahl für die wichtigen Ereignisse verwenden zu können. Die Ereignisse wurden von dem [Cranach Digital Archive](http://lucascranach.org/index.php/lucas-cranach) bezogen und mit der _Jahreszahl_ und dem _Titel_ abgespeichert.

Parallel wurde das Git Repository vorbereitet.

### Programmieren

Als JavaScript Framework wurde [Vue.js](https://vuejs.org/) genutzt, während [Vuetify](https://vuetifyjs.com/en/) das Design Framework darstellte. Für die Implementierung des Zeitstrahls wurde die Diagrammbibliothek [Highcharts](https://www.highcharts.com/) genutzt.
Die Daten für den Prototyp werden von der [öffentlichen Schnittstelle](https://metmuseum.github.io/) des Metropolitan Museum of Art bezogen.

Für den eigentlichen Programmierteil wurde der Prototyp in zwei Bereiche “_Visualisierung des Zeitstrahls_” und “_Galerie_” unterteilt, welche von jeweils einem Gruppenmitglied bearbeitet wurden. Bei Problemen oder Rückfragen fand ein Austausch mit allen Gruppenmitgliedern statt. Das Grundgerüst des Zeitstrahls ließ sich sehr schnell implementieren, der Fokus lag anschließend auf dem Feinschliff der visuellen Elemente. Im Anschluss wurden Interaktionsmöglichkeiten wie ein Zoom hinzugefügt und die Filter überarbeitet.

![Galerie Prototyp](https://github.com/BenPag/cranach/blob/master/wiki/imgs/Gallery_2.png)

Die Galerie setzt sich aus mehreren Informationskarten zusammen, die dynamisch an den Bildschirm angepasst werden und zur Datenquelle des Metropolitan Museum of Art weiterleiten.

Abschließend fand die Zusammenführung der beiden Bereiche statt sowie deren Synchronisation miteinander. Das bedeutet, Manipulationen innerhalb des Zeiststrahls spiegeln sich zeitgleich in der Galerie wider.	

### Gestaltung

In Bezug auf das Storyboard vom Vortag wurden einige Designentscheidungen revidiert und neu getroffen. Zum einen wurde die Visualisierung der einzelnen Elemente innerhalb des Zeitstrahls von Kreisen in Quadrate umgeändert. Dies fügt sich besser in das allgemeine Design ein und bietet mehr Fläche, um das jeweilige Element anzusteuern.

Außerdem wurden die Navigationselemente für den Zeitstrahl neu strukturiert. Diese befinden sich nun unterhalb des Zeitstrahls, anstatt daneben und darüber.

![Timeline Prototyp](https://github.com/BenPag/cranach/blob/master/wiki/imgs/Chart_filtered.png)

Die Navigationselemente, die über dem Zeitstrahl angeordnet sind (_Suche, Filter und Legende_), wurden zudem neu angeordnet.
Die Legende sollte ursprünglich durch eine eigene Schaltfläche aufgerufen werden können und die einzelnen Kategorien erläutern. Die anzuzeigenden Kategorien sollten wiederum unter der Filter-Schaltfläche spezifiert werden. Diese Funktionalitäten wurden nun zusammengefasst und unterhalb des Zeitstrahls dargestellt.
Die Filter-Schaltfläche soll trotzdem verschiedene Filteroptionen beinhalten, während die Schaltfläche für die Legende (i) nun allgemeine Informationen zur Nutzung der Anwendung beinhalten soll. Diese Schaltfläche befindet sich außerdem auf der rechten Seite über dem Zeitstrahl, anstatt mittig darüber. Dies hat rein ästhetische Gründe.

Zusätzlich wurde ein Logo entworfen, welches allerdings noch keine Verwendung im Prototyp findet.

![Logo](https://github.com/BenPag/cranach/blob/master/wiki/imgs/Cranach%20Timeline.png)

## Vorbereitung der User Tests

Parallel fand bereits die Vorbereitung auf den vierten Sprint Tag statt. Dazu wurden zunächst verschiedene Durchführungmethoden von User Tests recherchiert, unter anderem das "[Five Act Interview auf Youtube](https://www.youtube.com/watch?v=U9ZG19XTbd4&)". Auf dieser Grundlage wurde ein allgemeines Vorgehen und einige Fragen für die User Tests definiert. Die Termine mit den Usern wurden bereits im Vorhinein abgeklärt und noch ein weiteres Mal überprüft. Hauptsächlich wurde versucht, Befragungen mit tatsächlichen Experten der Domäne wie _Prof. Dr. Gunnar Heydenreich_ und _Prof. Dr. Susanne Wegmann_ zu organisieren, welche allerdings keinen Termin in dem spezifizierten Zeitraum hatten. Aus diesem Grund wurden Personen der Stakeholdergruppe "Kunstinteressierte/Laien" für die User Tests ausgewählt.

Die User für den vierten Tag des Sprints sind:
* Prof. Dr. Martin Eisemann
* Alexander Dobrynin
* Matthias Groß

[Leitfaden User Tests](https://github.com/BenPag/cranach/blob/master/wiki/docs/Cranach%20User%20Tests.pdf)