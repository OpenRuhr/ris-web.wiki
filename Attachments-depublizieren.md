## Das Script depublish.py

Führe das Script ohne Parameter auf der Kommandozeile aus, um einen kurzen Hilfetext angezeigt zu bekommen.

Das Script erwartet drei Parameter.

`attachment_id`

Die numerische ID des Anhangs (attachment), das entfernt werden soll.

`reason_code`

* COPYRIGHT: Steht für einen Fall, in dem ein Rechteinhaber die Entfernung veranlasst hat
* COPYRIGHT_RISK: Dies ist für Fälle, in denen wir vorsorglich entfernen, um nicht belangt werden zu können

`reason_text`

Dieser Parameter soll eine ausführliche Begründung enthalten, die auch den Nutzern angezeigt wird. Beispiel: "Das Dokument enthält auf Seite 14 einen vollständig kopierten Zeitungsartikel.". Außerdem ist im Idealfall auch enthalten, welcher Inhalt sich in dem Dokument befindet (z.B. bei Zeitungsartikeln: Zeitung, Ausgabe, Titel des Artikels, Autor).

Auf der Kommandozeile muss dieser Parameter in Anführungszeichen gesetzt werden.