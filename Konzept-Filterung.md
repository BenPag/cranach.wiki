## Allgemein
Für die Filterung wurden sowohl externe Libraries, als auch Javascript-eigene Methoden miteinbezogen. Es wurde ein Performancetest durchgeführt für Arrays verschiedener Größen, wobei die Datenstruktur stets den Originaldaten (paintings.json) entsprach. Folgende Methoden/Libraries wurden getestet: 
* Array.filter
* Array.some
* Array.forEach
* for-Schleife

Der Mengentest wurde für verschiedene Datenmengen wiederholt und zeigt die jeweilige Dauer (mittels performance.now) im Graphen an. Die Tests wurden im selben Browser mit dem selben Rechner und einer blanken HTML-Seite durchgeführt.

## Mengentest

### Array.filter
![](https://via.placeholder.com/728x500.png?text=Diagramm%20folgt)

### Array.some
![](https://via.placeholder.com/728x500.png?text=Diagramm%20folgt)

### Array.forEach
![](https://via.placeholder.com/728x500.png?text=Diagramm%20folgt)

### for-Schleife
![](https://via.placeholder.com/728x500.png?text=Diagramm%20folgt)

### Vergleich und Auswahl der Filtermethode
tbd

## Material/Quellen
* [HTML mit Mengentests](https://github.com/BenPag/cranach/blob/feature/%23130-filterconcept/docs/performancetest/performance.html)
* [Andygup.net: Gegenüberstellung von Filter in Arrays](http://www.andygup.net/fastest-way-to-find-an-item-in-a-javascript-array/)  
* [medium.com: Slice vs. filter](https://medium.com/@justintulk/javascript-performance-array-slice-vs-array-filter-4573d726aacb)