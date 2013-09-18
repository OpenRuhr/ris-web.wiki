**ACHTUNG: Diese Seite ist Work in Progress. Hier wird die Installation der aktuellsten Software-Version (September 2013) beschrieben.**

TODO: Hier fehlen Informationen zu Systemvoraussetzungen (Linux-Distribution, Pakete). Wir gehen von einem aktuellen Debian aus.

## Überblick

Im Verlauf der Installation werden wir die folgenden Software-Komponenten installieren bzw. dafür sorgen,
dass diese bereit stehen:

* Python
* MongoDB
* ElasticSearch
* nginx
* Scrape-A-RIS
* Offenes Köln
* diverse kleinere Pakete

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

Nun legen wir eine virtuelle Umgebung mit dem Namen "venv" an und aktivieren diese.

    >>> virtualenv --no-site-packages venv
    >>> source venv/bin/activate

Weitere Python-Module installieren wir so:

    >>> pip install -r requirements.txt

**Hinweis:** Wenn Du das System als **Entwicklungsumgebung** aufsetzt, solltest Du nicht die obigen beiden git-Kommandos verwenden. Clone stattdessen Deine eigenen Forks der beiden Repositories. (Ausführlicher: Erstelle Dir zunächst Forks der beiden Repositories auf github. Clone diese dann mit Lese- und Schreibrecht.)

## Python-Scripte konfigurieren

Kopiere die mitgelieferte Konfigurationsdatei:

    >>> cp config_dist.py config.py

Dann bearbeite die Datei config.py. Die meisten Konfigurationsoptionen sind in der Beispieldatei gut dokumentiert.

Wenn wir nun den (Entwicklungs-)Server über die Kommandozeile starten,

    >>> python runserver.py

sollten wir einen Fehler von ElasticSearch sehen, dass der Index (z.B. "offeneskoeln-latest") noch nicht existiert. Also machen wir damit weiter.

## TODO: Elasticsearch installieren

    >>> java -version

Falls eine Fehlermeldung erscheint, weil kein JDK installiert ist:

    >>> sudo apt-get update
    >>> sudo apt-get install openjdk-6-jdk

Dann:

    >>> wget https://download.elasticsearch.org/elasticsearch/elasticsearch/elasticsearch-0.90.5.deb
    >>> sudo dpkg -i elasticsearch-0.90.5.deb
    >>> sudo /etc/init.d/elasticsearch restart

## TODO: Import von Daten in Elasticsearch

    >>> python ./scripts/elasticsearch_import.py

## TODO: Python App-Server aufsetzen

    pip install gunicorn
    cp gunicorn_conf-dist.py gunicorn_conf.py
    nano gunicorn_conf.py
    gunicorn -c ./gunicorn_conf.py webapp:app

TODO: Jetzt noch supervisord aufsetzen und konfigurieren.

## TODO: nginx konfigurieren



    sudo cp nginx_conf-dist.txt /etc/nginx/sites-available/offeneskoeln.de
    sudo nano /etc/nginx/sites-available/offeneskoeln.de
    sudo ln -s /etc/nginx/sites-available/offeneskoeln.de /etc/nginx/sites-enabled/offeneskoeln.de

## TODO: Thumbnails generieren

## TODO: OpenStreetMap Daten importieren