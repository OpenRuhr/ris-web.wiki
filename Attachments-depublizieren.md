

## Das Script depublish_attachment.py

Führe das Script ohne Parameter auf der Kommandozeile aus, um einen kurzen Hilfetext angezeigt zu bekommen.

Das Script erwartet drei Parameter.

1. `-id`: Die ID des Attachments
2. `-c`: Den Code für den Grund, warum das Attachment entfernt wird
3. `-m`: Eine ausführliche Erläuterung

### Mögliche Codes:

* COPYRIGHT: Steht für einen Fall, in dem ein Rechteinhaber die Entfernung veranlasst hat
* COPYRIGHT_RISK: Dies ist für Fälle, in denen wir vorsorglich entfernen, um nicht belangt werden zu können
* NONPUBLIC_DOCUMENT: Für Dokumente, die im RIS der Stadt Köln irrtümlich als öffentlich gekennzeichnet wurden
* PRIVACY: Wenn das Dokument das Recht eines Individuums auf Informationelle Selbstbestimmung verletzt, also unerwünscht private Daten einer Person freigibt.

### Beispiel-Aufruf

    python scripts/depublish_attachment.py -id 515f2d4bc9791e3320c0ef14 -c COPYRIGHT_RISK -m "Lange Geschichte..."