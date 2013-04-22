**ACHTUNG: Diese Seite beschreibt Funktionen, wie sie vor Version 2 in Gebrauch waren. Sie sollte demnächst aktualisiert werden, sobald Version 2 fertig ist.**

## Das Script depublish_attachment.py

Führe das Script ohne Parameter auf der Kommandozeile aus, um einen kurzen Hilfetext angezeigt zu bekommen.

Das Script erwartet drei Parameter.

`attachment_id`

Die numerische ID des Anhangs (attachment), das entfernt werden soll.

`reason_code`

* COPYRIGHT: Steht für einen Fall, in dem ein Rechteinhaber die Entfernung veranlasst hat
* COPYRIGHT_RISK: Dies ist für Fälle, in denen wir vorsorglich entfernen, um nicht belangt werden zu können
* NONPUBLIC_DOCUMENT: Für Dokumente, die im RIS der Stadt Köln irrtümlich als öffentlich gekennzeichnet wurden
* PRIVACY: Wenn das Dokument das Recht eines Individuums auf Informationelle Selbstbestimmung verletzt, also unerwünscht private Daten einer Person freigibt.

`reason_text`

Dieser Parameter soll eine ausführliche Begründung enthalten, die auch den Nutzern angezeigt wird. Beispiel: "Das Dokument enthält auf Seite 14 einen vollständig kopierten Zeitungsartikel.". Außerdem ist im Idealfall auch enthalten, welcher Inhalt sich in dem Dokument befindet (z.B. bei Zeitungsartikeln: Zeitung, Ausgabe, Titel des Artikels, Autor).

Auf der Kommandozeile muss dieser Parameter in Anführungszeichen gesetzt werden.