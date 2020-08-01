## Allgemein
Für die Filterung wurden sowohl externe Libraries, als auch Javascript-eigene Methoden miteinbezogen. Es wurde ein Performancetest durchgeführt für Arrays verschiedener Größen, wobei die Datenstruktur stets den Originaldaten (paintings.json) entsprach. Folgende Methoden/Libraries wurden getestet: 
* Array.filter
* Array.some
* Array.forEach
* for-Schleife

Der Mengentest wurde für verschiedene Datenmengen wiederholt und zeigt die jeweilige Dauer (mittels performance.now) im Graphen abhängig von der Menge an Datensätze an. Die Tests wurden im selben Browser mit dem selben Rechner und einer blanken HTML-Seite 20-fach durchgeführt. Die angezeigten Werte stellen das Mittel da. Der Filter sollte bestimmen, ob eine ID > 500000 ist.

## Mengentest

### Array.filter
Die Funktion filter wird auf einem Array angewendet, wobei eine Filterfunktion übergeben wird. Im Mengentest war der gemessene Aufruf `data.filter((d) => d.id > 500000);`. Es ist festzuhalten, dass tbd.

![](https://raw.githubusercontent.com/BenPag/cranach/feature/%23130-filterconcept/docs/performancetest/vergleich.PNG?token=AFM2WI4GZGPGANO3XMXJ3CK7F2MN2)

### Array.some
Die Funktion some wird auf einem Array angewendet, wobei eine Filterfunktion übergeben wird. Im Mengentest war der gemessene Aufruf `data.some((d) => d.id > 500000);`. Es ist festzuhalten, dass tbd.

![](https://via.placeholder.com/728x500.png?text=Diagramm%20folgt)

### Array.forEach
Die Funktion some wird auf einem Array angewendet, wobei eine Filterfunktion übergeben wird. Im Mengentest war der gemessene Aufruf: 
```data.forEach((d) => {
                    if (d.id > 500000) {
                        res.push(d);
                    }
                });```
 Es ist festzuhalten, dass tbd.

![](https://via.placeholder.com/728x500.png?text=Diagramm%20folgt)

### for-Schleife
![](https://via.placeholder.com/728x500.png?text=Diagramm%20folgt)

### Vergleich und Auswahl der Filtermethode
tbd

## Material/Quellen
* [HTML mit Mengentests](https://github.com/BenPag/cranach/blob/feature/%23130-filterconcept/docs/performancetest/performance.html)
* [Andygup.net: Gegenüberstellung von Filter in Arrays](http://www.andygup.net/fastest-way-to-find-an-item-in-a-javascript-array/)  
* [medium.com: Slice vs. filter](https://medium.com/@justintulk/javascript-performance-array-slice-vs-array-filter-4573d726aacb)