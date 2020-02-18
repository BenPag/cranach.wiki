Vom Project-Owner wurden bereits Rohfassungen der vorhandenen Datenstrukturen bereitgestellt, welche folgend aufgelistet sind. Hier sollten jedoch zunächst nur die Strukturen der Paintings und Graphics analysiert werden. Grundsätzlich sind sich diese Strukturen sehr ähnlich, mit Ausnahme weniger Attribute oder deren Ausprägung.

Bei den folgenden Strukturen werden jeweils der Attributname, dessen Typ und dessen Bedeutung genannt. Ist ein Typ Optional, so ist der Typ mit einem ? markiert. Beinhaltet das Attribut mit hoher Wahrscheinlichkeit einen Enum Wert, so ist auch dieses gekennzeichnet und es werden alle momentan auffindbaren Ausprägungen genannt. Ist ein Attribut für eine Anreicherung von weiteren Informationen geeignet, so wird auch dies genannt.

# Paintings:

* **langCode: String / Enum** -> “de”,“en”
* **involvedPersons: Array** -> Alle beteiligten Personen => gut für Anreicherung von Personendetails
  * **id: String?** -> Nie vorhanden
  * **role: String / Enum** -> “Künstler”, “Artist” / Es können mehrere Personen Künstler sein ! 
  * **name: String?**
  * **prefix: String?** -> Präfix sehr unterschiedlich, z.B. Nachahmer, Werkstatt von etc.
  * **suffix: String** -> Suffix sehr unterschiedlich, z.B. Umkreis von Lucas Cranach d. J. oder sogar nur ?
  * **nameType: String? / Enum?** -> “Primärer Name”, “Andere Suchform”, “Falsche Namensform”, “Alternativer Name”, auch bei Sprache “en”
  * **alternativeName: String?**
  * **remarks: String?** -> Verweise / Zitate / Ergänzungen z.B. “[Heydenreich 1998 A, 182]” / Ein String mit Leerzeichen getrennt
  * **date: String?** -> z.B. “1721-1835”, “1880” / Nur zweimal
  * **isUnknown: Boolean**
* **involvedPersonsNames: Array** -> Auflistung der Personen, hier jeweils alle Namensvariationen / Kann auch leer sein => gut für Anreicherung von Personendetails
  * **constituentId: String**
  * **details: Array** -> Unterschiedliche Namen
    * **name: String**
    * **nameType: String? / Enum?** -> “Primärer Name”, “Andere Suchform”, “Falsche Namensform”, “Alternativer 
