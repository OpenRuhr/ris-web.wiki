Hier wird alles gesammelt, was Du als Entwickler wissen solltest und was Dir die Arbeit erleichtern könnte.

## Lokales Entwickeln

Dies ist eine Work-in-Progress Dokumentation dazu, wie Du lokal an der Webapplikation arbeiten kannst.

### Voraussetzungen

* git Client zum Aus- und Einchecken der Sourcen
* Python Umgebung. Auf dem offeneskoeln.de Server läuft der Code unter der Python-Version 2.5.2, es können aber auch andere Versionen wie z.B. 2.7 funktionieren.
* MySQL Server. Auf dem Server läuft Version 5.0.51a.
* Java Runtime Environment
* Festplatten-Platz: Etwa 650 MB für die MySQL-Datenbank und 400 MB für den Solr Index.

### Git Repository clonen
Du führst in dem Ordner, in dem Du Deinen lokalen Clone ablegen möchtest, dieses Kommando aus:

    git clone https://<dein_github_benutzername>@github.com/marians/offeneskoeln.git

### Vorbereitung der Datenbank
1. Richte eine neue Datenbank mit dem Namen `offeneskoeln` ein.
2. Lege einen Nutzer mit dem Namen `offeneskoeln` an
3. Gib dem neuen Nutzer bis auf `GRANT_PRIV` alle Rechte für die neue Datenbank, von localhost aus.
4. Importiere das Datenbank-Schema `db/webapp.sql` aus Deinem lokalen Clone in die neue Datenbank. Damit wird die Session-Tabelle `webapp_sessiondata` angelegt.
5. Importiere das Datenbank-Schema `db/geo.sql`. Damit werden die Geodaten-Tabellen angelegt.
6. Importiere das Datenbank-Schema des Scrapers von [https://github.com/marians/cologne-ris-scraper/blob/master/setup_mysql.sql](https://github.com/marians/cologne-ris-scraper/blob/master/setup_mysql.sql). Damit werden die eigentlichen RIS-Datentabellen angelegt.
7. Lade und importiere den aktuellsten Daten-Dump von http://offeneskoeln.de/daten/

### Benötigte Python-Module installieren
Am einfachsten geht das mit easy_install ([setuptools](http://pypi.python.org/pypi/setuptools)).

* `sudo easy_install webpy`

_**TODO: Tatsächlich benötigte Module auflisten.**_

### web.py patchen (optional)
web.py hat ein Problem, das sich nur bemerkbar macht, wenn man die Applikation unter FastCGI und mit URL-Rewriting betreibt. Hierbei wird der Pfad von HTTP-Cookies falsch gesetzt, was dazu führt, dass das Session-Management nicht funktioniert.

**_TODO: Link zum Patch_**

### Solr installieren
Solr ist das Such-Framework hinter der Offenes Köln API. Die auf dem Server vererwendete Version ist 3.4.

1. Lade Solr 3.4 von http://mirror.netcologne.de/apache.org/lucene/solr/3.4.0/ herunter, z.B. so:

        wget http://mirror.netcologne.de/apache.org/lucene/solr/3.4.0/apache-solr-3.4.0.zip

2. Entpacke das heruntergeladene Paket an einem Ort Deiner Wahl.

        unzip apache-solr-3.4.0.zip
        cd apache-solr-3.4.0

3. Wechsele in das "conf"-Verzeichnis unter "example/solr".

        cd example/solr/conf

4. Kopiere aus Deinem lokalen Clone die Dateien `solr-conf/*` in dieses Verzeichnis. Alternativ kannst Du auch symbolische Links setzen. Dabei überschreibst Du bereits vorhandene Dateien wie `schema.xml`.

        ln -s pfad/zum/clone/solr-conf/* .

5. Wechsele zwei Ebenen nach oben ins "example" Verzeichnis.

        cd ../..

6. Starte Solr über dieses Kommando:

        java -server -jar start.jar

Du solltest nach erfolgreichem Start auf der Konsole diesen Hinweis sehen:

        [...] INFO::Started SocketConnector@0.0.0.0:8983

Damit läuft Solr auf Port 8983.

### Daten mit Solr indexieren
Damit die Suche funktionieren kann, muss ein Suchindex aufgebaut werden.

_**TODO: Diesen schritt dokumentieren**_

### Webapp Konfiguration anpassen
Achtung: Aktuell liegt der Webapp-Code noch nicht im Repository. Diese Doku beschreibt an dieser Stelle nur, wie es demnächst laufen wird.

Bearbeite in Deinem lokalen Clone die Datei `webapp/config.py` und achte darauf, dass diese Einstellungen passend zu Deiner Umgebung gesetzt sind:

        BASE_URL = 'http://localhost:8080/'
        BASE_PATH = '/pfad/zum/lokalen/clone/webapp'
        SOLR_URL = 'http://localhost:8983/solr'
        web.config.debug = False
        cache = False

### JavaScript-Verweise im Haupt-Template anpassen
In der Produktionsumbegung sind aus Gründen der Performance mehrere JavaScript-Dateien zu einer compact_XXX.js zusammengefasst. Für die Entwicklung musst du die Originale wieder einkommentieren. Bearbeite dafür die Datei `webapp/templates/layout.html`. Anstelle einer Zeile wie dieser hier...

      <script type="text/javascript" src="/static/js/compact_201201302117.js"></script>

...brauchst Du dies:

      <script type="text/javascript" src="/static/js/leaflet_0.3.min.js"></script>
      <script type="text/javascript" src="/static/js/jquery.ajaxq.js"></script>
      <script type="text/javascript" src="/static/js/script.js"></script>

### Webapp starten

1. Wechsele in der Konsole in den `webapp` Ordner, den Du via git ausgecheckt hast.
2. Führe das Kommando `python ./dispatch.py` aus.
3. Öffne die URL [http://localhost:8080/](http://localhost:8080/) im Browser.