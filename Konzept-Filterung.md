## Allgemein
Für die Filterung wurden sowohl externe Libraries, als auch Javascript-eigene Methoden miteinbezogen. Es wurde ein Performancetest durchgeführt für Arrays verschiedener Größen, wobei die Datenstruktur stets den Originaldaten (paintings.json) entsprach. Folgende Methoden/Libraries wurden getestet: 
* Array.filter
* Array.some
* Iterieren mit Array.forEach
* Iterieren als for-Schleife

Um sowohl die Performance einzelner Filter als auch die Performance von verschiedenen Filtern in Kombination zu testen, wurden zwei Tests durchgeführt. Der Mengentest wurde für verschiedene Datenmengen wiederholt und zeigt die jeweilige Dauer (mittels performance.now) im Graphen an. Der Kombinationstest führt verschiedene Filter nacheinander aus und vergleicht die Laufzeiten je nach Filterkombination für eine Filtermethode. Die Tests wurden im selben Browser mit dem selben Rechner und einer blanken HTML-Seite durchgeführt.

## Mengentest

## Kombinationstest

## Quellen
[Andygup.net: Gegenüberstellung von Filter in Arrays](http://www.andygup.net/fastest-way-to-find-an-item-in-a-javascript-array/)  
[medium.com: Slice vs. filter](https://medium.com/@justintulk/javascript-performance-array-slice-vs-array-filter-4573d726aacb)