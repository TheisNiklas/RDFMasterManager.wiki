### Code Conventions
Variablen Namen in Englisch mit snake_case. Kommentierung ebenfalls in Englisch.

### Software Architektur Funktionen

# Frontend

# Backend
## RdfStore
**{[id: int]: string} getObjects():** Gibt ein Dictionary aller Objekte der Datenbasis zurück.

**{[id: int]: string} getSubjects():** Gibt ein Dictionary aller Subjekte der Datenbasis zurück.

**{[id: int]: string} getPredicates():** Gibt ein Dictionary aller Prädikate der Datenbasis zurück.

**Triple[] getTriples(QueryTriple[] queryList):** Führt Query-Abfrage aus und gibt die gefilterte Teilmenge der Datenbasis zurück. Query-Bestandteile sind als Liste von Triplen in _queryList_ gegeben.

**Triple[] getLastQueryResult():** Liefert das Ergebnis der letzten Query-Abfrage.

**importTriples(ImportDataType dataType):** Importiert die Daten einer Datei des gegebenen Import-Datentyps _dataType_. Anschließend wird die aktuelle Datenbasis durch die importierten Triples ersetzt.

**addTriples(ImportDataType dataType):** Importiert die Daten einer Datei des gegebenen Import-Datentyps _dataType_. Anschließend wird die aktuelle Datenbasis mit den importierten Triples ergänzt.

**registerImport(string dataType, IImport import):** Fügt Export-Datentyp _dataType_ der Enumeration _ImportDataType_ hinzu und erstellt einen Verweis auf die Klasse _import_.

**exportTriples(ExportDataType dataType, bool exportAll):** Exportiert Daten der Datenbasis in den gewünschten Datentyp _dataType_ und startet den Download. Über den Boolean _exportAll_ wird festgelegt, ob das Ergebnis der letzten Abfrage (_exportAll_ = 0) oder die gesamte Datenbasis exportiert wird (_exportAll_ = 1).

**saveDatabase():** Exportieren der gesamten Datenbasis in nativem Dateiformat.

**registerExport(string dataType, IExport export):** Fügt Export-Datentyp _dataType_ der Enumeration _ExportDataType_ hinzu und erstellt einen Verweis auf die Klasse _export_.

**addElement(string subject, string predicate, string object):** Fügt ein neues Triple mit den Werten (_subject_, _predicate_, _object_) der Datenbank hinzu. Ggf. Erweiterung der Dictionaries.

**deleteElementInDictionary(int id):** Entfernt das Element mit der gegebenen Id aus dem Dictionary und alle betroffenen Triples aus der Datenbasis.

**deleteElement(Triple triple):** Entfernt das gegebene Triple aus der Datenbasis.

**changeElement(Triple triple, string subject, string predicate, string object):** Ändert das gegebene Triple _triple_ der Datenbasis. Die veränderten Werte sind in _subject_, _predicate_ und _object_ gegeben. Ist ein string leer so bleibt der Wert innerhalb des Triples unverändert.

**changeInDictionary(int id, string text):** Ändert den Namen eines Elementes innerhalb des Dictionaries. Ersetzt wird der Text des Elementes mit der Id _id_ durch _text_.

## ITrippleTextMapper
Interface zur Umwandlung der Triples zur textuellen Darstellung in ein gewünschtes Format. Für jedes mögliche Format wird eine Klasse des Interfaces implementiert.

**object mapTriples(Triple[] tripleList):** Die Methode führt die Umwandlung der Triples in das textuelle Format durch.

## SettingsManager

**dict getSettings():** Methode zur Bestimmung der aktuellen Settings (Metadaten aus Datenbasis)

**updateSettings():** Aktualisiert die Settings

## QueryManager

**Triple[] query(String subject, String predicate, String object, String joinVariant):** Führt Query mit den entsprechenden Parametern und der ausgewählten Join Variante durch und gibt die Ergebnisliste zurück.

## RdfOperations

**addElement(String subject, String predicate, String object):** Fügt ein neues Tripel der Datenbasis hinzu.

**deleteElementInDictionary(int id):** Löscht das Element mit dieser id aus der Datenbasis. Alle Tripel mit diesem Element werden gelöscht.

**deleteElement(Triple triple):** Löscht nur das angegebene Tripel aus der Datenbasis.

**deleteAll():** Methode löscht die gesamte Datenbasis.

**changeElement(Triple triple, String subject, String predicate, String object):** Ändert das übergebene Tripel auf die neuen Werte. Die Strings subject, predicate und object enthalten dabei die neuen Daten für das Tripel.

**changeInDictionary(int id, String text):** Ändert den Text der folgenden ID. Somit wird die ID im Dictionary dem neuen String "text" zugeordnet.

## IImport
Interface für Import Klassen. Pro möglichen Import-Datentyp wird eine Klasse basierend auf dem Interface erstellt.

**importFromFile(File file, Bool replace):** Interface Methode, der das File, sowie die Option zum Ersetzen oder Ergänzen der Datenbasis (replace) übergeben werden. Entweder wird die vorhandene Datenbasis durch die neue ersetzt, oder die neue Datenbasis wird an die vorhandene angehängt.

## IExport
Interface für Export Klassen. Pro möglichen Export-Datentyp wird eine Klasse basierend auf dem Interface erstellt.

**exportTriples(Triple[] tripleList):** Interface Methode, der eine Liste mit den zu exportierenden Tripeln übergeben wird und die übergebene Datenbasis ans File System weitergibt.

## BitvectorOperations

**int rank1(int[] bitVector, int index):** Methode zur Berechnung der Funktion rank_1. Als Rückgabe wird die Anzahl der 1sen bis zum gegebenen Index innerhalb des _bitVector_ bestimmt.

**int select1(int[] bitVector, int value):** Methode zur Berechnung der Funktion select_1. Die Methode gibt den Index der kten 1 im _bitVector_ zurück. k wird durch den Parameter _value_ übergeben.

## RDFCSA
Implementierung der Datenstruktur/Datenbasis.

_dictionary_: Zuordnung von IDs und Texten der Subjekte, Prädikate und Objekte.

_bitVector_: RDFCSA-spezifischer Bitvektor

_psi_: RDFCSA-spezifisches Compressed Suffix Array

## QueryTriple
Klasse zur Speicherung der Triples einer Query. Enthalten sind Objekte der Klasse QueryElement für subject, predicate und object.

## QueryElement
Klasse zur Speicherung eines Elements in einer Query. Über das Attribut _bounded_ wird angegeben ob das Element gebunden oder ungebunden ist. Das Attribut _id_ gibt die Id in dem zugehörigen Dictionary an.

## Triple
Klasse zur Verwaltung von Triplen, bestehend aus subject, predicate und object. In den jeweiligen Attributen ist die Id des Elements im Dictionary gespeichert.