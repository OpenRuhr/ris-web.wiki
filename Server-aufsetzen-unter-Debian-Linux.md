**ACHTUNG: Diese Seite ist Work in Progress. Hier wird die Installation der aktuellsten Software-Version (September 2013) beschrieben.**

TODO: Hier fehlen Informationen zu Systemvoraussetzungen (Linux-Distribution, Pakete). Wir gehen von einem aktuellen Debian aus.

Als Basis dient uns eine quasi-nackte Installation, bei der im Installationsvorgang lediglich die Auswahl **Standard-Systemwerkzeuge** aktiviert wurde.

    # Erst mal die Paketbeschreibungen aktualisieren
    sudo apt-get update
    # Wir brauchen sudo, damit wir nicht als root arbeiten müssen.
    sudo apt-get install sudo

## Scrape-A-RIS installieren

Der Scraper, mit dem Daten aus bestimmten Ratsinformationssystemen gelesen werden, ist im Repository [Scrape-A-RIS](https://github.com/marians/scrape-a-ris) zu finden. Dort gibt es auch eine [Anleitung zur Instalation/Konfiguration](https://github.com/marians/scrape-a-ris/wiki/Installation), die Du zunächst befolgen solltest, bevor es hier weiter geht.

## Offenes Köln von Github clonen

Du wechselst in das Verzeichnis, in dem die laufende Software liegen soll und führst diesen Befehl aus:

    >>> git clone https://github.com/marians/offeneskoeln.git

Damit wird im aktuellen Verzeichnis das Unterverzeichnis "offeneskoeln" angelegt. Wir wechseln in das neu angelegte Verzeichnis.

    >>> cd offeneskoeln

## Python-Umgebung aufsetzen

Falls virtualenv für Python noch nicht installiert ist, installieren wir es erst mal:

    >>> sudo pip install virtualenv

Weitere Python-Module installieren wir so:

    >>> pip install -r requirements.txt

**Hinweis:** Wenn Du das System als **Entwicklungsumgebung** aufsetzt, solltest Du nicht die obigen beiden git-Kommandos verwenden. Clone stattdessen Deine eigenen Forks der beiden Repositories. (Ausführlicher: Erstelle Dir zunächst Forks der beiden Repositories auf github. Clone diese dann mit Lese- und Schreibrecht.)

## TODO: Python-Scripte konfigurieren

## TODO: Applicationserver aufsetzen

## TODO: Elasticsearch installieren

## TODO: Import von Daten in Elasticsearch

## TODO: Thumbnails generieren

## TODO: OpenStreetMap Daten importieren

