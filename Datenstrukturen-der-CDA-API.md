Vom Project Owner wurden bereits Rohfassungen der vorhandenen Datenstrukturen bereitgestellt, welche nachfolgend aufgelistet sind. Hier sollten jedoch zunächst nur die Strukturen der Paintings und Graphics analysiert werden. Grundsätzlich ähneln sich diese Strukturen sehr stark, mit Ausnahme weniger Attribute oder deren Ausprägungen. Zudem ist ersichtlich, dass sich einiges an den Datenstrukturen noch ändern wird, da teilweise starke Unregelmäßigkeiten aufzufinden sind. Alle Datenstrukturen können auch [hier](https://github.com/lucascranach/importer/tree/master/docs/json) eingesehen werden.

Bei den folgenden Strukturen werden jeweils der Attributname, dessen Typ und seine Bedeutung genannt. Ist ein Typ optional, so ist der Typ mit einem **?** markiert. Beinhaltet das Attribut mit hoher Wahrscheinlichkeit einen Enum Wert, so ist auch dies gekennzeichnet und es werden alle momentan auffindbaren Ausprägungen genannt. Ist ein Attribut für eine Anreicherung von weiteren Informationen geeignet, wird dies kenntlich gemacht. Da beide Strukturen sowohl auf Englisch als auch auf Deutsch vorhanden sind, werden jeweils die Unterschiede und Gemeinsamkeiten der Ausprägungen hervorgehoben.

# Paintings

Hierbei fehlen momentan die Links zu den Bilddateien. Diese werden jedoch noch angereichert, so wie sie bei den Graphics vorhanden sind. Allgemein ist die Struktur der Graphics aktueller, so dass davon ausgegangen werden kann, dass die Paintings dieser Struktur angepasst werden.

## Struktur

### langCode: String / Enum
- “de”,“en”

### involvedPersons: Array
- Alle beteiligten Personen, gut für Anreicherung von Personendetails
* **id: String?**
  - Nie vorhanden
* **role: String / Enum**
  - “Künstler”, “Artist” / Es können mehrere Personen Künstler sein
* **name: String?**
* **prefix: String?**
  - Präfix sehr unterschiedlich, z.B. Nachahmer, Werkstatt von etc.
* **suffix: String**
  - Suffix sehr unterschiedlich, z.B. Umkreis von Lucas Cranach d. J. oder sogar nur ?
* **nameType: String? / Enum?**
  - “Primärer Name”, “Andere Suchform”, “Falsche Namensform”, “Alternativer Name”, auch bei Sprache “en”
* **alternativeName: String?**
* **remarks: String?**
  - Verweise / Zitate / Ergänzungen z.B. “[Heydenreich 1998 A, 182]” / Ein String mit Leerzeichen getrennt
* **date: String?**
  - z.B. “1721-1835”, “1880” / Nur zweimal
* **isUnknown: Boolean**

### involvedPersonsNames: Array
- Auflistung der Personen, hier jeweils alle Namensvariationen / Kann auch leer sein, gut für Anreicherung von Personendetails
* **constituentId: String**
* **details: Array**
  - Unterschiedliche Namen
  * **name: String**
  * **nameType: String? / Enum?**
    - “Primärer Name”, “Andere Suchform”, “Falsche Namensform”, “Alternativer Name”, auch bei Sprache “en”
### titles: Array
- Alle Titel des Gemäldes / Ggf. gut für weitere Anreicherung anhand unterschiedlicher Titel
* **type: String**
  - Immer “Titel”
* **title: String**
* **remarks: String?**
  - Verweise / Zitate / Ergänzungen z.B. “[Heydenreich 1998 A, 182]” / Ein String mit Leerzeichen getrennt
### classification: Object
* **classification: String / Enum**
  - “Malerei”, “Gemälde”, auch bei Sprache “en”
### objectName: String
- Nicht einzigartig und nicht verständlich, z.B. “FR-none” oder “FR233-21”
### inventoryNumber: String
- Scheint einzigartig zu sein aber nicht verständlich, z.B. “CH_SORW_1925-1b”
### objectId: Number
- Scheint einzigartig zu sein aber nicht verständlich, z.B. 345908
### dimensions: String?
- Größe des Gemäldes, jedoch als Text, z.B. “Maße Bildträger: 60,3 x 45,5 x 0,45-0,55 cm (Format nahezu original)” oder “Durchmesser Bildträger: 14,5 cm” oder “Bildmaße: 51,75 x 36,51 x 5,8 cm  (20 3/8 x 14 3/8 x 2 Zoll)” oder “keine Maßangaben bekannt” etc. . Kann zudem Referenz enthalten “[[http://www.collectierijksmuseumtwenthe.nl/ventura/engine.php?Cmd=see&P_site=812&P_self=357&PMax=Bladeren&PSkip=0](http://www.collectierijksmuseumtwenthe.nl/ventura/engine.php?Cmd=see&P_site=812&P_self=357&PMax=Bladeren&PSkip=0); accessed 6 Jan 2015]”.
### dating: Object
- Datierungsinformationen
* **dated: String?**
  - z.B. “um 1526” oder “about 1526” oder “um 1526-1560” oder “1526” oder “nach 1526” oder “vor 1526”
* **begin: Number?**
  - 0 wenn nicht vorhanden
* **end: Number?**
  - 0 wenn nicht vorhanden
* **remarks: String?**
  - Verweise / Zitate / Ergänzungen z.B. “[Heydenreich 1998 A, 182]” / Ein String mit Leerzeichen getrennt
* **historicEventInformations: Array?**
  - Verschiedene Events (eigentlich nur Belege für Datierung)
  * **eventType: String / Enum**
    - “Datierung”, “Dating”
  * **text: String**
    - Text wie dated, Werte können jedoch variieren (dated = Mittelwert bzw. genauste Angabe)
  * **begin: Number?**
  * **end: Number?**
  * **remarks: String?**
    - Verweise / Zitate ? z.B. “[Heydenreich 1998 A, 182]” / Ein String mit Leerzeichen getrennt
### description: String?
- Beschreibung des Bildes (manchmal auch Zitate)
### provenance: String?
- Herkunft / Aufenthaltsorte, meist mit Referenzen / Gedacht für Anzeige des Texts / Quellen, z.B.
  - Auktionshaus G. Neumans, Paris, 1927 
  - Verkauf Viktor Bloch, Lucerne (Schweiz), H. Gilhofer & H. Ranschburg, 30 Nov. 1934, Nr. 54 (Lucas Cranach d. J.)
  - verkauft bei Christie's, Paris, 25.06.2019, Auktion 17586, Los 2 [Christie's online database: [https://www.christies.com/lotfinder/paintings/ecole-allemande-du-xvie-siecle-suiveur-de-6214241-details.aspx](https://www.christies.com/lotfinder/paintings/ecole-allemande-du-xvie-siecle-suiveur-de-6214241-details.aspx)] (accessed 13.09.2019)
### medium: String?
- Beschreibung Medium, meist mit Referenz oder Verlinkung, z.B. “Malerei auf Holz [[http://collections.allentownartmuseum.org/results.php?module=objects&type=browse&id=19&term=Cranach%2C+Lucas%2C+the+elder+%28probably+studio%29&page=1](http://collections.allentownartmuseum.org/results.php?module=objects&type=browse&id=19&term=Cranach%2C+Lucas%2C+the+elder+%28probably+studio%29&page=1); accessed 18-07-2019]” oder “Malerei auf Nadelholz [Exhib. Cat. Innsbruck 2018, 250, No. 3]”
### signature: String?
- Beschreibung / Positionierung der Signatur, z.B. “Auf dem Baumstamm bezeichnet: Monogramm "WK" (übermalt, nur sichtbar in der Infrarot-Reflektografie) und datiert "1550", in schwarzer Farbe” oft auch “keine”
### inscription: String?
- Beschreibung / Position der Inschrift, z.B. “Unterhalb der Signatur: "D LUTER"”
### markings: String?
- Markierungen / Stempel, z.B.
  - Auf der Rückseite:
    - oberhalb der unteren Einschubleiste sind die ineinander gesetzten Initialen „AD“ in Schwarz 
    - oberhalb der oberen Einschubleiste Siegelwachsabdrücke [unveröffentlichter Untersuchungsbericht G. Heydenreich, 2014]”
### relatedWorks: String?
- Verwandte Werke / Meist nicht vorhanden / Unterschiedliche Angaben, z.B. Links wie “Mit einem offenen Buch und später datiert: http://lucascranach.org/DE_SMF_2320 http://lucascranach.org/DE_SML_kK21 http://lucascranach.org/DE_KNH_NONE-001 http://lucascranach.org/DE_PPB-DM_NONE-DM006 http://lucascranach.org/DE_SBB_fol-12-Iv” oder anhand des **objectName**-Attributs “FR51” oder **inventoryNumber**
  - CH_KMB_177a
  - DE_smbGG_637
  - US_MLMNY_B3-114-Fb 
  - Auktionshaus Dorotheum Wien, 16. April 2008, Lot 287”  oder nur Text und Beschreibungen
### exhibitionHistory: String?
- Meist Ort + Datum + Austellungsnummer in einer Auflistung, z.B. “Wroclaw 2017, Nr. 21” oder “Maastricht 2003 Utrecht 2013 Utrecht 2015 Utrecht 2016 Utrecht 2017”
### bibliography: String?
- Nur zu 5 Gemälden vorhanden /  Ist es original?, z.B. “Original Rahmen/ Original frame” oder “Not original/Nicht original”
### references: Array?
- Direkte Referenzen zu anderen Werken / Häufig nicht vorhanden / Perfekt für Anreicherungen von Verstrebungen
* **text: String / Enum**
  - Beziehung, “Inhaltlich verwandt mit”, “gehört zu”, “Teil eines Werkes”, “Gehört thematisch zu”, “Version”, auch bei Sprache “en”
* **inventoryNumber: String**
  - Scheint einzigartig zu sein aber nicht verständlich, z.B. “CH_SORW_1925-1b”
* **remark: String?**
  - Zahl oder mehrere Zahlen durch # getrennt, z.B. “79” oder “79#08”, manchmal auch Erläuterung “00#gelten bei Friedländer als verwandt#associated at FR1979” / Schlecht für Anreicherung (fehlende Struktur)
### secondaryReferences: Array?
- Genauso wie references, möglicherweise ohne direkte Verbindung (Referenz von einer Referenz?)
### additionalTextInformation: Array?
- Weitere Bildhintergründe / -Beschreibungen
* **type: String / Enum**
  - Art der Information, “Beschreibung/ Interpretation/ Kommentare”, “(not assigned)”, “Autor” bzw. englische Äquivalente “Description/ Interpretation/ Comments” und “Author” bei Sprache “en”
* **text: String**
  - Inhalt / Momentan nur einmal nicht vorhanden
* **date: String?**
  - Datum des Kommentars / Der Aussage, immer dd.mm.yyyy “09.11.2011”
* **year: Number?**
  - Jahreszahl wie 2011 oder null
* **author: String?**
  - Autor der Aussage
### publications: Array?
- Publikationen, in welchen dieses Werk thematisiert wurde / Kann für eine Anreicherung gut genutzt werden
* **title: String**
  - Momentan nur einmal nicht vorhanden
* **pageNumber: String?**
  - Seitenzahl als String z.B. “26” oder Bereiche “26-150” / Nicht immer gegeben
* **referenceId: String**
  - Referenz (Auf die literaturreference.json) z.B. “256” / Immer da wenn title vorhanden ist, mit einer Ausnahme
### keywords: Array?
- Momentan nie vorhanden
### locations: Array?
- Standorte des Werks
* **type: String / Enum**
  - immer “Standort Cranach Objekt” wenn Sprache “de” bzw. englisches Äquivalent “Location Cranach Object” wenn Sprache “en”
* **term: String**
  - Name der Stadt, z.B. “New York”
* **path: String?**
  - Momentan nie vorhanden
### repository: String
- Genauerer Aufbewahrungsort als bei locations, entweder “Privatbesitz” oder Name des Museums bzw. des Ausstellungsortes “Vizcaya Museum & Gardens, Miami” / Meist vorhanden / Sehr geeignet für Anreicherung des Aufbewahrungsortes falls noch gewollt
### owner: String?
- Wie repository, nur aktueller Besitzer kann vom Aufenthaltsort variieren / Meist vorhanden
### sortingNumber: String
- Gewünschte Sortierung nach Ebenen oder Kategorien (Untersortierungen, Gewichtung links nach rechts), Maximal 3 Ebenen z.B. “1530”, “1530-008”, “1530-008”, “1530-008-01” / Sehr wichtig für die Darstellung / Anreicherung der Sortierung
### catalogWorkReferences: Array?
- Aktuelle und vorherige Referenzen / Inventare / Selten vorhanden
* **description: String**
  - Inventar Verhältnisse, z.B. “Inventar Zweibrücken 1800”, “Inventory Zweibrücken 1800” oder “Inventar Nummer des Eigentümers”, “Inventory Number of the Owner” oder “Alte Inventarnummer”, “Old inventory number”
* **referenceNumber: String**
  - Einzigartige Referenz als String, variiert sehr stark je nach Inventar-Ort, z.B.  “1116”, “Verz. Aschaffenburg 1814, No. 68”, “No. 7329”, “1913-299” / Kann ggf. hilfreich für Anreicherung sein (wenn Filter möglich)
* **remarks: String?**
  - Verweise / Zitate / Ergänzungen z.B. “[Heydenreich 1998 A, 182]” / Ein String mit Leerzeichen getrennt.
### structuredDimension: Object
- Strukturiertere Version von dimensions
* **element: String? / Enum?**
  - Wenn vorhanden immer “Maßstab CDA” / Oft vorhanden / Scheint weniger interessant zu sein
* **width: String?**
  - Breite in cm, z.B. “12.50”, jedoch auch oft “0.00” oder null (stimmt teilweise nicht mit dimensions überein und scheint davon die Höhe anzugeben bzw. bei dimensions ist der zweite Wert die Breite und der Erste die Höhe)
* **height: String?**
  - Höhe in cm, z.B. “67,50” (ansonsten wie bei width)
### isBestOf: Boolean
- Gehört das Gemälde zu den “Top 100”?

# Graphics

Graphics gibt es in zwei unterschiedlich benannten JSON-Dateien, "Real" und "Virtual". "Virtual" steht hierbei für die Druckvorlagen, wobei "Real" die gedruckten Grafiken darstellt. Bei den Strukturen von "Real" und "Virtual" sind leichte Unterschiede der Enum-Werte zu finden. Diese werden dennoch mit den vermerkten Unterschieden im Folgenden erwähnt. Für eine Visualisierung werden vorwiegend die "Virtual"-Versionen interessant sein, da die Verbindung zu den "Real"-Versionen bereits im [CDA](lucascranach.org) geschaffen wurde und so Dopplungen vermieden werden. Zudem beinhalten die "Real"-Versionen meist keine Bildreferenzen, so dass eine Darstellung nicht möglich wäre. Da jedoch einige der Attribute nur in einem der beiden Datensätze vorhanden sind, muss zunächst eine Zusammenführung zu vollständigen Datensätzen vorgenommen werden. Zu diesem Zweck sollten die "Virtual"-Werke als Grundlage genommen werden. Fehlen hier Attribute, so sollten diese aus dem entsprechenden Werk der "Real"-Version entnommen und angereichert werden.

## Unterschiede zu Paintings:

* Root-Attribute secondaryReferences und isBestOf fehlen.
* Neue Root-Attribute conditionLevel, isVirtual und images.
* Enum-Felder besitzen andere Ausprägungen.
* Einige verschachtelten Objekte besitzen variierende / zusätzliche Attribute.

## Struktur

### langCode: String / Enum
- “de”,“en”
### involvedPersons: Array
- Alle beteiligten Personen, gut für Anreicherung von Personendetails
* **id: String?**
* **role: String? / Enum?**
  - Bei Real: “Inventor”, “Drucker”
    - Bei Sprache “en” “Inventor”, “Publisher”, “printer”
  - Bei Virtual: “Inventor”, “Drucker”, “Künstler”, “Formschneider”
    - Bei Sprache “en” “Inventor”, “Publisher”, “printer”, “printmaker”, “Artist”, “Drucker”
* **name: String?**
* **prefix: String?**
  - Präfix sehr unterschiedlich, z.B. Nachahmer, Werkstatt von etc.
* **suffix: String**
  - Suffix sehr unterschiedlich, z.B. Umkreis von Lucas Cranach d. J. oder sogar nur ?
* **nameType: String? / Enum?**
  - “Primärer Name”, “Andere Suchform”, “Falsche Namensform”, “Alternativer Name”, auch bei Sprache “en”
* **alternativeName: String?**
* **remarks: String?**
  - Verweise / Zitate / Ergänzungen z.B. “[Heydenreich 1998 A, 182]” / Ein String mit Leerzeichen getrennt
* **date: String?**
  - z.B. “1721-1835”, “1880”
* **isUnknown: Boolean**
### involvedPersonsNames: Array
- Auflistung der Personen, hier jeweils alle Namensvariationen / Kann auch leer sein, gut für Anreicherung von Personendetails
* **constituentId: String**
* **details: Array**
  - Unterschiedliche Namen
* **name: String**
* **nameType: String? / Enum?**
  - “Primärer Name”, “Andere Suchform”, “Falsche Namensform”, “Alternativer Name”, auch bei Sprache “en”
### titles: Array
- Alle Titel des Gemäldes / Ggf. gut für weitere Anreicherung anhand unterschiedlicher Titel
* **type:  String / Enum**
  - “Titel” (Virtual auch: “Beschreibender Titel”, “Titel (vermutlich falsch)”)
* **title:  String**
* **remarks: String?**
  - Verweise / Zitate / Ergänzungen z.B. “[Heydenreich 1998 A, 182]” / Ein String mit Leerzeichen getrennt
### classification: Object
* **classification: String / Enum**
  - “Druckgrafik”, auch bei Sprache “en”
* **condition: String?**
  - Zustand, Variation bzw. Auflage / Oft ähnlich wie “I. Zustand” oder “II. Zustand”, jedoch auch viel anderes / Sehr selten bei Virtual
### conditionLevel: Number?
- Zustand eines Drucks / Momentaner Maximalwert 3 / Fast nie vorhanden (fast immer Wert = 0)
### objectName: String?
- Nicht einzigartig, bei Real: “Kupferstich”, “Holzschnitt”, “Druckgraphik”, “Eisenradierung” oder Name wie “H132” (identisch bei Sprache “en”) / Bei Virtual können Namen mit Links versehen worden sein “Kupferstich: [http://vocab.getty.edu/aat/300041341](http://vocab.getty.edu/aat/300041341)”
### inventoryNumber: String
- Scheint einzigartig zu sein aber nicht verständlich, z.B. “DE_SMBKSK_66-1898”
### objectId: Number
- Scheint einzigartig zu sein aber nicht verständlich, z.B. 345908
### isVirtual: Boolean
- Angabe ob die Grafik virtuell oder reell ist.
### dimensions: String?
- Größe des Gemäldes, jedoch als Text, z.B. “Blatt: 24,5 × 17 cm Platte: 23,3 × 16,1 cm” oder “Blatt: 27,6 x 38,8 cm Platte a (links): 27,6 x 9,7 cm Platte b (Mitte): 27,6 x 19,3 cm Platte c (rechts): 27,6 x 9,8 cm”. Kann zudem Referenz enthalten “Blattmaß: 35,1 x 22,6 cm [[http://www.smb-digital.de/eMuseumPlus?service=ExternalInterface&module=collection&objectId=1056187](http://www.smb-digital.de/eMuseumPlus?service=ExternalInterface&module=collection&objectId=1056187)] (accessed 10.01.2018)”.
- Bei “en” dann oft “sheet” etc. und bei Virtual “Darstellungsmaß”
### dating: Object
- Datierungsinformationen
* **dated: String?**
  - z.B. “um 1526” oder “about 1526” oder “um 1526-1560” oder “1526” oder “nach 1526” oder “vor 1526”
* **begin: Number?**
  - 0 wenn nicht vorhanden
* **end: Number?**
  - 0 wenn nicht vorhanden
* **remarks: String?**
  - Verweise / Zitate / Ergänzungen z.B. “[Heydenreich 1998 A, 182]” / Ein String mit Leerzeichen getrennt
* **historicEventInformations: Array?**
  - Verschiedene Events (eigentlich nur Belege für Datierung)
  * **eventType: String / Enum**
    - “Datierung”, “Dating”
  * **text: String**
    - Text wie dated, Werte können jedoch variieren (dated = Mittelwert bzw. genauste Angabe)
  * **begin: Number?**
  * **end: Number?**
  * **remarks: String?**
    - Verweise / Zitate ? z.B. “[Heydenreich 1998 A, 182]” / Ein String mit Leerzeichen getrennt
### description: String?
- Beschreibung des Bildes (manchmal auch Zitate)
### provenance: String?
- Herkunft / Aufenthaltsorte, meist mit Referenzen / Gedacht für Anzeige des Texts / Quellen, z.B.
  - Auktionshaus G. Neumans, Paris, 1927 
  - Verkauf Viktor Bloch, Lucerne (Schweiz), H. Gilhofer & H. Ranschburg, 30 Nov. 1934, Nr. 54 (Lucas Cranach d. J.)
  - verkauft bei Christie's, Paris, 25.06.2019, Auktion 17586, Los 2 [Christie's online database: [https://www.christies.com/lotfinder/paintings/ecole-allemande-du-xvie-siecle-suiveur-de-6214241-details.aspx](https://www.christies.com/lotfinder/paintings/ecole-allemande-du-xvie-siecle-suiveur-de-6214241-details.aspx)] (accessed 13.09.2019)”
- Könnte für Anreicherungen nützlich sein (wenn Informationen filterbar sind)
### medium: String?
- Beschreibung Medium, oft mit Referenz, z.B. “Druck auf Papier [cda 2018]” oder “Holzschnitt und Typendruck”
### signature: String?
- Beschreibung / Positionierung der Signatur, z.B. “In der rechten, unteren Ecke bezeichnet: Schlangensignet mit aufstehenden Flügeln” oft auch “keine”
### inscription: String?
- Beschreibung / Position der Inschrift, z.B. “Mittig: "VVITTEBERGÆ / EXCVDEBAT GABRI- / el Schnellboltz. / ANNO / 1563." Spruchband auf Säule links: "CARITAS"; Spruchband auf Säule rechts: "SPES."”
### markings: String?
- Markierungen / Stempel, z.B. “Verso: unten Mittig: Stempel des Metropolitan Museum of Art [[https://www.metmuseum.org/art/collection/search/625311?offset=60&rpp=20&pg=4&pos=65&ft=cranach](https://www.metmuseum.org/art/collection/search/625311?offset=60&rpp=20&pg=4&pos=65&ft=cranach)] (accessed 10.04.2018)”
### relatedWorks: String?
- Verwandte Werke / Meist vorhanden da Teil einer Reihe oder unterschiedlicher Versionen / Unterschiedliche Angaben, z.B. Links wie “Inv.-Nr. 45-40: Blattmaß 39,4 x 27,9 cm [Ausst.-Kat. Kunst der Reformationszeit, Nr. B 76 ohne Abb.]” oder anhand des **objectName**-Attributs “FR51” oder **inventoryNumber**
  - CH_KMB_177a
  - DE_smbGG_637
  - US_MLMNY_B3-114-Fb
  - Auktionshaus Dorotheum Wien, 16. April 2008, Lot 287”

oder nur Text und Beschreibungen
### exhibitionHistory: String?
- Meist Ort + Datum + Austellungsnummer in einer Auflistung, z.B.
  - “Basel 1974, Nr. 63 (Faksimile)
  - Frankfurt 2007, Nr. 6
  - Brussels 2010, Nr. 9
  - Düsseldorf 2017, Nr. 5”
### bibliography: String?
- Nie vorhanden
### references: Array?
- Direkte Referenzen zu anderen Werken / Perfekt für Anreicherungen von Verstrebungen
* **reprints: Array?**
  * **text: String / Enum**
    - Beziehung, immer “Abzug A”, auch bei Sprache “en”
  * **inventoryNumber: String**
    - Scheint einzigartig zu sein aber nicht verständlich, z.B. “CH_SORW_1925-1b”
  * **remark: String?**
    - Referenzen, z.B. “Hollstein VI.107.132c” oder Erläuterung “I. Zustand# 1st state” / Schlecht für Anreicherung (fehlende Struktur)
* **relatedWorks: Array?**
  - Bei Real nie vorhanden, bei Virtual häufig vorhanden (dann für Anreicherung ggf. nützlich)
  * **text: String / Enum**
    - Beziehung, immer “Teil eines Werkes”, auch bei Sprache “en”
  * **inventoryNumber: String**
    - Scheint einzigartig zu sein aber nicht verständlich, z.B. “CH_SORW_1925-1b”
  * **remark: String?**
    - Nie vorhanden
### additionalTextInformation: Array?
- Weitere Bildhintergründe / -Beschreibungen / Selten vorhanden
* **type: String / Enum**
  - Art der Information, “Beschreibung/ Interpretation/ Kommentare”, “(not assigned)” bzw. englische Äquivalente “Description/ Interpretation/ Comments” bei Sprache “en”
* **text: String**
  - Inhalt / Momentan nur einmal nicht vorhanden
* **date: String?**
  - Nie vorhanden
* **year: Number?**
  - Jahreszahl wie 2011 oder null
* **author: String?**
  - Nie vorhanden
### publications: Array?
- Publikationen, in welchen dieses Werk thematisiert wurde / Kann für eine Anreicherung gut genutzt werden / Selten vorhanden
* **title: String?**
  - Bei Real immer vorhanden, bei Virtual teilweise nicht
* **pageNumber: String?**
  - Seitenzahl als String z.B. “26” oder Bereiche “26-150” / Nicht immer gegeben
* **referenceId: String**
  - Referenz (Auf die literaturreference.json) z.B. “256”
### keywords: Array?
- Momentan nie vorhanden
### locations: Array?
- Standorte des Werks / Bei Real fast immer vorhanden, bei Virtual nur einmal
* **type: String / Enum**
  - immer “Standort Cranach Objekt” wenn Sprache “de” bzw. englisches Äquivalent “Location Cranach Object” wenn Sprache “en”
* **term: String**
  - Name der Stadt, z.B. “New York”
* **path: String?**
  - Momentan nie vorhanden
### repository: String
- Genauerer Aufbewahrungsort als bei locations, entweder “Privatbesitz” oder Name des Museums bzw. des Ausstellungsortes “Vizcaya Museum & Gardens, Miami” / Meist vorhanden / Sehr geeignet für Anreicherung des Aufbewahrungsortes falls noch gewollt / Bei Real meistens vorhanden, bei Virtual nie
### owner: String?
- Wie repository, nur aktueller Besitzer kann vom Aufenthaltsort variieren / Bei Real oft vorhanden, bei Virtual nie
### sortingNumber: String?
- Nie vorhanden (einmal “NONE”)
### catalogWorkReferences: Array?
- Aktuelle und vorherige Referenzen / Inventare / Bei Real selten vorhanden, bei Virtual fast immer
* **description: String**
  - Bei Real “Bartsch”, “Hollstein” oder “GND”, “VD 16”
* **referenceNumber: String?**
  - Einzigartige Referenz als String, variiert sehr stark, z.B.  “VI.28-29.30”, “Z 250”, “R1691” / Bei Virtual jedoch immer undefined
* **remarks: String?**
  - Fast immer leer (außer 5 Mal)
### structuredDimension: Object
- Strukturiertere Version von dimensions
* **element: String? / Enum?**
  - Wenn vorhanden immer “Maßstab CDA” / Oft vorhanden / Scheint weniger interessant zu sein
* **width: String?**
  - Bei Real nie vorhanden (“0.00” oder null), bei Virtual 2 Mal (ansonsten “0.00” oder null)
* **height: String?**
  - Bei Real ca zur Hälfte vorhanden, bei Virtual meist (ansonsten wie bei width)
### images: Array?
- Bilder zu diesem Werk / Bei Real sehr selten vorhanden.
* **infos: Object**
* **maxDimensions: Object**
  * **width: Number**
    - In Pixel
  * **height: Number**
    - In Pixel
* **sizes: Object**
  * **xs: Object**
      * **dimensions: Object**
        * **width: Number**
          - Immer 200
        * **height: Number**
          - Variabel
      * **src: String**
        - Link
  * **s: Object**
    * **dimensions: Object**
      * **width: Number**
        - Immer 300
      * **height: Number**
        - Variabel
    * **src: String**
      - Link
  * **m: Object**
    * **dimensions: Object**
      * **width: Number**
        - Immer 800
      * **height: Number**
        - Variabel
    * **src: String**
      - Link
  * **l: Object**
    * **dimensions: Object**
      * **width: Number**
        - Immer 1200
      * **height: Number**
        - Variabel
    * **src: String**
      - Link
  * **xl: Object**
    * **dimensions: Object**
      * **width: Number**
        - Variabel
      * **height: Number**
        - Variabel
    * **src: String**
      - Link