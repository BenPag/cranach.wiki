## Allgemein

Wie die Filterung wird auch die Suche vor der Umsetzung konzeptioniert, um die performanteste und für das Projekt am besten geeignete Technologie/Methode zu ermitteln. Die eigentliche Technologieauswahl findet in der [ADR](https://github.com/BenPag/cranach/blob/develop/docs/adr/0005-searching.md) statt, dieses Konzept soll die Auswahl begründen und stützen.

## Technologien

Folgende Methoden und Technologien wurden berücksichtigt und untersucht:
- [Array.filter](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
- [Lunr.js](https://lunrjs.com/)
- [Elasticlunr.js](http://elasticlunr.com/)
- [Algolia](https://www.algolia.com/doc/)
- [Solr](https://lucene.apache.org/solr/)
- [ElasticSearch](https://www.elastic.co/de/elasticsearch/)  
- [Search-index](https://www.npmjs.com/package/search-index)
- [Fuse.js](https://fusejs.io/)

Eine genaue Beschreibung, sowie die einzelnen Vor- und Nachteile sind in der ADR dokumentiert.

## Performancetest

Ähnlich wie im Filterkonzept wird ein Suchbefehl für verschieden große Datenmengen ausgeführt im selben Browser und unter den selben Voraussetzungen. Es handelt sich um einen Mengentest.

### Array.filter

### Lunr.js

### Elasticlunr.js

### Algolia

### Solr

### ElasticSearch

### Search-index

### Fuse.js

### Vergleich und Auswahl der Filtermethode
Die Messung wurde mit [performance.now()](https://developer.mozilla.org/en-US/docs/Web/API/Performance/now) ausgeführt. [Aus Sicherheitsgründen](https://spectreattack.com/) runden verschiedene Browser die Ergebnisse. Da Firefox auf 1ms rundet (was für diese Tests zu ungenau ist), wurde Chrome genutzt. In dem unten stehenden Diagramm ist zu erkennen, dass hier Ergebnismengen browserseitig geclustered und gerundet wurden, wodurch unnatürliche Sprünge zu erkennen sind.  

tbd Diagramm

## Caching/Zwischenspeicherung

tbd 

## Zusammenspiel von Suche und Filter

tbd 

## Visuelle Umsetzung der Suche

tbd 

## Zusammenfassung

tbd 

## Material/Quellen

tbd 