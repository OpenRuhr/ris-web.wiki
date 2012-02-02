Dokumente in der Suche werden automatisch verschlagwortet. Die Schlagworte sollen schnell Aufschluss darüber geben, worum es in einem Dokument geht. Sie sollen darüber hinaus in Tagcloud-Ansichten einen Überblick über häufiger vorhandene Themen in der gesammten Smamlung oder innerhalb von Auszügen bieten.

## Wie funktioniert die automatische Verschlagwortung?

1. Der gesamte Text eines Dokuments (einschließlich Volltext von Anhängen) wird beim Solr-Import als Grundlage herangezogen. Dazu werden mehrere Solr-Felder in das Feld `schlagwort` kopiert (siehe dazu Datei schema.xml).
2. Der Text wird in einzelne Wörter zerlegt, die Wörter werden in Kleinschreibung umgewandelt.
3. Die einzelnen Wörter aus diesen Feldinhalten werden dann zunächst durch den **Synonym-Filter** geschickt. Hierbei werden Schreibweisen bestimmter Begriffe verändert. Details weiter unten.
4. Danach werden **Stoppworte** herausgefiltert. Das sind alle jene Wörter, die nicht als Schlagworte in Frage kommen. Details weiter unten.

## Der Synonym-Filter

Der Synonymfilter wird durch die Datei `synonyms_terms.txt` konfiguriert. Dies ist eine einfache Textdatei im UTF-8-Zeichensatz.

Es wird jeweils ein Begriffs-Paare je Zeile notiert. Links vom Zeichen `=>` steht die unerwünschte, rechts davon die erwünschte Schreibweise.

**Auszug:**

    bebauungsplanes => bebauungsplan
    beschlussvorschlages => beschlussvorschlag
    die grünen => grüne
    die linke => dielinke
    die linke.köln => dielinke

## Der Stoppwort-Filter

Der Stoppwort-Filter ist ebenfalls eine reine Text-Datei (UTF-8-kodiert). In dieser Datei ist je Zeile ein Stoppwort enthalten. Leerzeichen am Anfang oder am Ende spielen keine Rolle.

**Auszug:**

    a
    aber
    abgedeckt
    abgegeben
    abgelehnt
    abgerissen
    abgerufen
    abgeschlossen
    abhilfe
    ablaufschemas
    ablesbar
    abstimmung
