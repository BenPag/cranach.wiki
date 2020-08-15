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

Ähnlich wie im Filterkonzept wird ein Suchbefehl für verschieden große Datenmengen ausgeführt im selben Browser und unter den selben Voraussetzungen. Netzwerkbasierte Engines wurden zu ähnlicher Uhrzeit mit ähnlicher Netzbelastung getestet. Es handelt sich um einen Mengentest. Der Suchbegriff nach welchem in den Tests gesucht wurde war '1700'. Die indizierten Felder sind `startDate`, `endDate`, `title` und `artists`. Die Ergebnismenge wird in dem Array `res` gespeichert.

### Array.filter

Ähnlich wie im Filterkonzept wird eine Filterfunktion übergeben. Diese Filterfunktion prüft den Suchbegriff gegen alle indexierbaren Felder, falls eins zutrifft, wird der Eintrag zurückgegeben. Es findet keine Gewichtung statt, falls ein Suchbegriff mehrfach in einem Eintrag gefunden wird.

```javascript
res = data.filter((d) => {
    d.startDate.toString().includes('1700') || d.endDate.toString().includes('1700') || d.title.includes('1700') || d.artists.includes('1700')
});
```

### Lunr.js

Lunr.js ist eine JavaScript-Library, die sowohl über NPM als auch über CDN genutzt werden kann. Zu Beginn muss ein Index erstellt werden, der sowohl einen unique identifier (in dem Fall das Feld `id`), als auch die zu durchsuchenden Felder übergeben bekommt. Daraufhin kann auf diesem Index gesucht werden, mit der Ergebnismenge als Rückgabewert.

```javascript
const index = lunr(function () {
    this.ref('id');
    this.field('endDate');
    this.field('startDate');
    this.field('title');
    this.field('artists');

    data.forEach(function (doc) {
        this.add(doc)
    }, this);
});
res = index.search('1700');
```

### Elasticlunr.js

Elasticlunr.js ist eine Erweiterung von lunr.js, die sich durch weitere Konfigurationsmöglichkeiten auszeichnet. Indexierung und Suche laufen syntaktisch beinahe ähnlich ab.

```javascript
const index = elasticlunr(function () {
    this.setRef('id')
    this.addField('endDate')
    this.addField('startDate')
    this.addField('title')
    this.addField('artists')

    data.forEach(function (doc) {
    this.addDoc(doc)
    }, this)
});
res = index.search('1700');
```

### Algolia

Algolia ist ein extern gehosteter Suchdienst, der als API adressierbar ist. Dabei werden die Daten auf Algolia-Server geladen und dort verarbeitet. Die Suchen werden über HTTP-Requests durchgeführt. Algolia bietet zwar einen JavaScript-Client an, agiert allerdings eher als SaaS. Bei Initialisierung wird der Client erstellt.
```javascript
const client = algoliasearch('Application_Name', 'API_Key');
const index = client.initIndex('Index_Name');
```
Die Indexierung erfolgt über eine asynchrone Ersetzungsmethode. Alternativ lassen sich auch einzelne Elemente mittels einer ID hinzufügen oder löschen. Anders als bei bisherigen Technologien arbeitet auch die Suchmethode ansynchron mit async/await, da im Hintergrund stets ein HTTP-Request stattfindet.
```javascript
await index.replaceAllObjects(data);
res = await index.search('1700');
```

### Solr

Solr ist eine self-hosted open source Search Engine, die ein breites Spektrum an Konfiguration mit sich bringt. Für die Tests wurde sie auf localhost aufgesetzt, daher sind die Performancetests unter Vorbehalt zu berücksichtigen. Nach Download von Solr lässt sich ein Server mit `bin\solr.cmd start -e cloud`aufsetzen und starten. Unter `http://localhost:8983/solr/` ist die Konfiguration zu finden. Die Indexierung erfolgt über HTTP:
```javascript
const xmlHttp = new XMLHttpRequest();
xmlHttp.open( "POST", 'http://localhost:8983/solr/cranach/update', false );
xmlHttp.setRequestHeader("Content-Type", "application/json;charset=UTF-8");
xmlHttp.send(data);
```
Die einzelnen Suchabfragen werden ebenfalls über HTTP abgewickelt.
```javascript
const xmlHttp = new XMLHttpRequest();
xmlHttp.open( "GET", 'http://localhost:8983/solr/cranach2/select?q=*%3A1700', false );
xmlHttp.setRequestHeader("Content-Type", "application/json;charset=UTF-8");
res = xmlHttp.send();
```

### ElasticSearch

ElasticSearch ist eine OpenSource Suchplattform, die sowohl in der Cloud als auch lokal gehostet werden kann. In diesem Beispiel wird Elastic, wie auch Solr, lokal gehostet. Indexing und Suche werden über HTTP abgewickelt. Nachfolgend der Sourcecode der Indexierung und der Suche.
```javascript
const xmlHttp = new XMLHttpRequest();
xmlHttp.open( "POST", 'http://localhost:9300/cranach/', false );
xmlHttp.setRequestHeader("Content-Type", "application/json;charset=UTF-8");
xmlHttp.send(data);
```
```javascript
const xmlHttp = new XMLHttpRequest();
xmlHttp.open( "GET", 'http://localhost:9300/cranach/_search', false );
xmlHttp.setRequestHeader("Content-Type", "application/json;charset=UTF-8");
res = xmlHttp.send({"query": { "match_all": "1700" } });
```

### Search-index

Search-index ist eine auf Filterfunktionen basierende Suchlibrary, die besonders schlank ist. Sie arbeitet mit Datenbank-ähnlichen Befehlen und bietet logische Verkettungen wie AND oder OR. Da die neusten Versionen allesamt nicht stabil laufen und häufig unbehandelte Exceptions werfen, wird Search-index nicht weiter in Betracht gezogen. Näheres dazu ist in der ADR zu finden.

### Fuse.js

Fuse.js ist eine leichtgewichtige Search Engine, die "fuzzy string matching" nutzt. Das bedeutet, dass Suchergebnisse nicht exakt, sondern nur approximativ verglichen werden, was zum einen Tippfehler auffangen, aber auch (laut den Entwicklern) die Geschwindigkeit erhöhen soll. Im Test wurde hierbei sehr viele _false positives_ zurückgegeben (750 statt 50).

```javascript
const fuse = new Fuse(data, {
    keys: ['startDate', 'endDate', 'title', 'artists']
});
res = fuse.search('1700');
```

## Vergleich und Auswahl der Suchmethode
Die Messung wurde mit [performance.now()](https://developer.mozilla.org/en-US/docs/Web/API/Performance/now) ausgeführt. [Aus Sicherheitsgründen](https://spectreattack.com/) runden verschiedene Browser die Ergebnisse. Da Firefox auf 1ms rundet (was für diese Tests zu ungenau ist), wurde Chrome genutzt. In dem unten stehenden Diagramm ist zu erkennen, dass hier Ergebnismengen browserseitig geclustered und gerundet wurden, wodurch unnatürliche Sprünge zu erkennen sind.  
                                                   
### Performancevergleich ohne Indexierung
![Vergleich alle (ohne Indexierung)](https://github.com/BenPag/cranach/raw/feature/%2337-search-concept/docs/performancetest/search/Vergleich_Suche.PNG)

Da Fuse aus dem Vergleich deutlich (negativ) heraussticht, wird im folgenden Diagramm Fuse exkludiert.

![Vergleich alle außer Fuse (ohne Indexierung)](https://github.com/BenPag/cranach/raw/feature/%2337-search-concept/docs/performancetest/search/Vergleich_Suche_ohne_Fuse.PNG)

Während Algolia sich trotz HTTP-Aufrufe kaum abhebt, fallen Solr und ElasticSearch nun auf. Exkludiert man auch diese aus der Ansicht, ergibt sich folgender Vergleich:

![Vergleich alle außer Fuse, Solr, ElasticSearch (ohne Indexierung)](https://github.com/BenPag/cranach/raw/feature/%2337-search-concept/docs/performancetest/search/Vergleich_Suche_ohne_Fuse_Solr_ElasticSearch.PNG)

Daraus lässt sich ableiten, dass grundlegend Array.filter konstant die performanteste Methode zur Suche bleibt, wenn man die Indexierung außer acht lässt.

### Performance mit Indexierung
Da die Indexierung bei allen Technologien (bis auf Array.filter) stets eine Rolle spielt, werden die Methoden inkl. einer initialen Indexierung verglichen.

![Vergleich alle](https://github.com/BenPag/cranach/raw/feature/%2337-search-concept/docs/performancetest/search/Vergleich_Suche_Indexing.PNG)

Hierbei schneiden die drei HTTP-basierten Technologien am langsamsten ab. Wenn man diese (Solr, Algolia und ElasticSearch) nun exkludiert, ergibt sich folgendes Bild:

![Vergleich alle außer HTTP](https://github.com/BenPag/cranach/raw/feature/%2337-search-concept/docs/performancetest/search/Vergleich_Suche_Indexing_ohne_HTTP.PNG)

Fuse und Array.filter scheinen hier ähnlich schnell zu sein, jedoch täuschen dies die Achsendimensionen vor. Wenn man Fuse udn Array.filter direkt vergleicht, sieht man, dass Array.filter ca. 40-fach schneller als Fuse ist, da wie erwähnt kein Indexing nötig ist. 

![Vergleich Fuse und Array.filter](https://github.com/BenPag/cranach/raw/feature/%2337-search-concept/docs/performancetest/search/Vergleich_Suche_Indexing_nur_Fuse_Arrayfilter.PNG)

### Durchschnittsperformance bei 2000 Datensätzen

Die folgende Tabelle zeigt die durchschnittliche Laufzeit der Suchen bei 2000 Datensätzen in ms, um ein Grundverständnis der Laufzeiten zu bekommen. Array.filter benötigt keine Indexierung, daher wurde in beiden Spalten der selbe Wert.

|Technologie|Ohne Indexierung|Mit Indexierung|
|-----------|----------------|---------------|
|Array.filter|0,5 ms|**0,5 ms**|    
|lunr|**0,4 ms**|249,8 ms| 
|Elasticlunr|1,3 ms|217,7 ms| 
|Algolia|0,9 ms|1317,3 ms| 
|Solr|4,1 ms|1041,8 ms| 
|ElasticSearch|4,1 ms|592,5 ms| 
|Fuse.js|18,8 ms|22,4 ms| 

Ohne Indexierung weisen die Suchmethoden zum Großteil ähnliche Ergebnisse vor, mit der Ausnahme von Fuse.js. Die (als Feature deklarierte) "Fuzzy Search" scheint hier eher auszubremsen, aufgrund der unterschiedlichen Datenstrukturen im paintings.json. Diese Methode ist dafür allerdings vergleichsweise schnell in der Indexierung, während die HTTP-basierten Methoden zwischen 0,5s und 1,3s benötigen. Die auf lunr basierenden Methoden sind mit 0,2s vergleichsweise schnell, wobei Array.filter hier klar am schnellsten abschneidet.

Somit wird Array.filter als Suchmethode für die Cranach Timeline verwendet.

## Caching/Zwischenspeicherung

Im Rahmen der Such- und Filterimplementation soll geprüft werden, inwieweit eine Vorfilterung Sinn ergibt. Beispiel: Der Nutzer filtert nach Jahren. In dem Fall könnte das Frontend im Hintergrund Ergebnisse verschiedener Filter vorbereiten, sodass diese bei Klick auf den Filter nur noch angezeigt werden müssen. Eine solche Vorfilterung (asynchron) sollte in der Implementation evaluiert werden.

Eine Zwischenspeicherung von Ergebnissen ist nur bei der Filterung sinnvoll, da die Auswahlmöglichkeiten hier begrenzt sind. Um die Filterergebnisse zwischenzuspeichern, soll der Browsercache genutzt werden. Hierbei muss klar ersichtlich sein, welche Datensätze zu welchen Filterungen gehören. Nach jeder Filterung soll ein JSON mit folgender Struktur erweitert und in den Cache geschrieben werden:
```json
[
    {
        "keys":["date"],
        "values": ["1700", "1900"],
        "results": [Ergebnismenge]
    },
    {
        "keys":["location"],
        "values": ["49.610710", "11.147575"],
        "results": [Ergebnismenge]
    }
]
```

## Zusammenspiel von Suche und Filter

Die Filter und Suche wird frontendseitig unmittelbar nach der Nutzereingabe ausgeführt. Durch die oben angesprochene Laufzeit ist davon auszugehen, dass die Suche und Filterung für den Nutzer kaum bemerkbar scheint. Daher werden Filter und Suche nacheinander ausgeführt und stets mit "AND" verknüpft. Die Filter sollen (wenn aktiv) sichtbar abgegrenzt sein, sodass den Nutzern diese Verknüpfung deutlich wird.

## Visuelle Umsetzung der Suche und Filter

Das Suchfeld wird im Rahmen des Material Design als [MDC Text Field](https://material.io/develop/web/components/input-controls/text-field/) umgesetzt. Filter- und Suchergebnisse grenzen die Visualisierung und damit die Achsenbeschriftungen ein, ähnlich wie das bereits in der Timeline passiert. Wenn ein Zeitfilter gesetzt wird, soll auch die Timeline automatisch eingegrenzt werden. Suche, Timeline und Filter greifen hierbei auf den selben Store zu.

## Zusammenfassung

Diese Konzept hat die folgenden Punkte erarbeitet:

* Als Methode wird in der Suche Array.filter verwendet
* Ergebnisse werden strukturiert gecached, zeitlich analog zu den Intervallen im Importer
* Eine eventuelle asynchrone Vorfilterung wird in der Implementation evaluiert
* Suche und Filter werden mit AND verknüpft
* Es werden stets die Visualisierung und die Timeline optisch angepasst

## Material/Quellen

* [Excel-Sheet der Performancetest](https://github.com/BenPag/cranach/blob/develop/docs/performancetest/search/vergleich.xlsx)
* [HTML mit Performancetest](https://github.com/BenPag/cranach/blob/develop/docs/performancetest/search/performance.html)
* [Andygup.net: Gegenüberstellung von Filter in Arrays](http://www.andygup.net/fastest-way-to-find-an-item-in-a-javascript-array/)  