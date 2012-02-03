Hier wird alles gesammelt, was Du als Entwickler wissen solltest und was Dir die Arbeit erleichtern könnte.

## Lokales Entwickeln

Dies ist eine Work-in-Progress Dokumentation dazu, wie Du lokal an der Webapplikation arbeiten kannst.

Voraussetzungen:
* git Client zum Aus- und Einchecken der Sourcen
* Python Umgebung. Auf dem offeneskoeln.de Server läuft der Code unter der Python-Version 2.5.2, es können aber auch andere Versionen wie z.B. 2.7 funktionieren.
* MySQL Server. Auf dem Server läuft Version 5.0.51a.

### Vorbereitung der Datenbank
1. Richte eine neue Datenbank mit dem Namen `offeneskoeln` ein.
2. Lege einen Nutzer mit dem Namen `offeneskoeln` an
3. Gib dem neuen Nutzer bis auf `GRANT_PRIV` alle Rechte für die neue Datenbank, von localhost aus.
4. Importiere das Datenbank-Schema `db/webapp.sql` in die neue Datenbank. Damit wird die Session-Tabelle `webapp_sessiondata` angelegt.
5. Importiere das Datenbank-Schema `db/geo.sql`. Damit werden die Geodaten-Tabellen angelegt.
6. Importiere das Datenbank-Schema des Scrapers von [https://github.com/marians/cologne-ris-scraper/blob/master/setup_mysql.sql](https://github.com/marians/cologne-ris-scraper/blob/master/setup_mysql.sql). Damit werden die eigentlichen RIS-Datentabellen angelegt.
7. Lade und importiere den aktuellsten Daten-Dump von http://offeneskoeln.de/daten/

### Benötigte Python-Module installieren
Am einfachsten geht das mit easy_install ([setuptools](http://pypi.python.org/pypi/setuptools)).

* `sudo easy_install webpy`

### web.py patchen (optional)
web.py hat ein Problem, das sich nur bemerkbar macht, wenn man die Applikation unter FastCGI und mit URL-Rewriting betreibt. Hierbei wird der Pfad von HTTP-Cookies falsch gesetzt, was dazu führt, dass das Session-Management nicht funktioniert.
TODO: Link zum Patch

### Webapp-Code auschecken
Achtung: Aktuell liegt der Webapp-Code noch nicht im Repository. Diese Doku beschreibt an dieser Stelle nur, wie es demnächst laufen wird.

1. Wechsele im Terminal in das Verzeichnis, in dem Du den webapp Unterordner anlegen möchtest.
2. Checke den Unterordner `webapp` dort hin aus.

### Cloudmade API Key erstellen
Die Kacheln für die Kartendarstellung werden von Cloudmade ausgeliefert. Der API-Schlüssel, der auf offeneskoeln.de zum Einsatz kommt, funktioniert nicht, wenn man die Seite unter `localhost` aufruft. Der musst Du Dir zum Entwickeln einen eigenen API-Key erstellen.

1. Gehe auf [cloudmade.com](http://cloudmade.com/) und klicke oben rechts auf "Sign In" oder logge Dich ein, falls Du schon einen Account hast.
2. Klicke auf der Seite "My Account" auf "Get API Key".
3. Fülle das Formular folgendermaßen aus:
   * *What will your new app be called?* `Offenes Köln Entwicklung`
   * *URL of a webpage that has information about your app*: `http://localhot:8080/`
   * *How will you use CloudMade's APIs*: `Local development for http://offeneskoeln.de/`
   * *Pricing Plan*: `Free`
   * *Promote My App*: Nicht ankreuzen
4. 

### JavaScript-Verweise im Haupt-Template anpassen
In der Produktionsumbegung sind aus Gründen der Performance mehrere JavaScript-Dateien zu einer compact_XXX.js zusammengefasst. Für die Entwicklung musst du die Originale wieder einkommentieren. Bearbeite dafür die Datei `webapp/templates/layout.html`. Dieser Block...

      <!--
      <script type="text/javascript" src="/static/js/leaflet_0.3.min.js"></script>
      <script type="text/javascript" src="/static/js/jquery.ajaxq.js"></script>
      <script type="text/javascript" src="/static/js/script.js"></script>
      -->
      <script type="text/javascript" src="/static/js/compact_201201302117.js"></script>

...soll bei Dir fürs Entwickeln so aussehen:

      <script type="text/javascript" src="/static/js/leaflet_0.3.min.js"></script>
      <script type="text/javascript" src="/static/js/jquery.ajaxq.js"></script>
      <script type="text/javascript" src="/static/js/script.js"></script>
      <!--
      <script type="text/javascript" src="/static/js/compact_201201302117.js"></script>
      -->


### Webapp starten

1. Wechsele in der Konsole in den `webapp` Ordner, den Du via git ausgecheckt hast.
2. Führe das Kommando `python ./dispatch.py` aus.
3. Öffne die URL [http://localhost:8080/](http://localhost:8080/) im Browser.