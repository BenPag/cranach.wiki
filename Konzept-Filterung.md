## Allgemein
Für die Filterung wurden sowohl externe Libraries, als auch Javascript-eigene Methoden miteinbezogen. Es wurde ein Performancetest durchgeführt für Arrays verschiedener Größen, wobei die Datenstruktur stets den Originaldaten (paintings.json) entsprach. Folgende Methoden/Libraries wurden getestet: 
* [Array.filter](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
* [Array.some](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Array/some)
* [Array.forEach](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Array/foreach)
* [for](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Statements/for)

Der Mengentest wurde für verschiedene Datenmengen wiederholt und zeigt die jeweilige Dauer (mittels performance.now) im Graphen abhängig von der Menge an Datensätze an. Die Tests wurden im selben Browser mit dem selben Rechner und einer blanken HTML-Seite 20-fach durchgeführt. Die angezeigten Werte stellen das Mittel da. Der Filter sollte bestimmen, ob eine ID > 500000 ist.

## Mengentest

### Array.filter
Die Funktion filter wird auf einem Array angewendet, wobei eine Filterfunktion übergeben wird. Der im Mengentest gemessene Aufruf lautet
```javascript
data.filter((d) => d.id > 500000);
```
Es ist festzuhalten, dass tbd.

### Array.some
Die Funktion some wird auf einem Array angewendet, wobei eine Filterfunktion übergeben wird. Der im Mengentest gemessene Aufruf lautet
```javascript
data.some((d) => d.id > 500000);
```
Es ist festzuhalten, dass tbd.

### Array.forEach
Die Funktion forEach wird auf einem Array angewendet, wobei eine Funktion für jedes Element übergeben wird. Der im Mengentest gemessene Aufruf lautet
```javascript
data.forEach((d) => {
    if (d.id > 500000) {
        res.push(d);
    }
});
```
Es ist festzuhalten, dass tbd.

### for-Schleife
Es wird durch das Array iteriert, wobei in jeder Iteration das Element per Indexierung geladen werden muss. Der im Mengentest gemessene Aufruf lautet
```javascript
data.forEach((d) => {
    if (d.id > 500000) {
        res.push(d);
    }
});
```
Es ist festzuhalten, dass tbd.

### Vergleich und Auswahl der Filtermethode
tbd 

![](https://raw.githubusercontent.com/BenPag/cranach/feature/%23130-filterconcept/docs/performancetest/vergleich.PNG?token=AFM2WI4GZGPGANO3XMXJ3CK7F2MN2)


## Material/Quellen
* [HTML mit Mengentests](https://github.com/BenPag/cranach/blob/feature/%23130-filterconcept/docs/performancetest/performance.html)
* [Andygup.net: Gegenüberstellung von Filter in Arrays](http://www.andygup.net/fastest-way-to-find-an-item-in-a-javascript-array/)  
* [medium.com: Slice vs. filter](https://medium.com/@justintulk/javascript-performance-array-slice-vs-array-filter-4573d726aacb)