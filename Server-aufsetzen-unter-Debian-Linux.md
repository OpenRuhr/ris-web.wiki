**ACHTUNG: Die Informationen auf dieser Seite entsprechen nicht mehr dem aktuellen Stand. Eine Aktualisierung für die aktuell in Arbeit befindliche Version 2 steht kurz bevor.**

Hier wird beschrieben, wie eine lauffähige Server-Umgebung für Offenes Köln mit allen benötigten Software-Paketen unter Debian Linux aufgesetzt wird.

**Du kannst diese Anleitung in einem Video nachvollziehen. <http://vimeo.com/51297701>**

Die aktuelle Stable-Version zum Zeitpunkt der Erstellung dieser Anleitung (Oktober 2012) ist "Squeeze"  (6.0.6). Auf dieser Version baut auch die Anleitung auf.

Als Basis dient uns eine quasi-nackte Installation, bei der im Installationsvorgang lediglich die Auswahl **Standard-Systemwerkzeuge** aktiviert wurde.

    # Erst mal die Paketbeschreibungen aktualisieren
    sudo apt-get update
    # Wir brauchen sudo, damit wir nicht als root arbeiten müssen.
    sudo apt-get install sudo

Nun müssen wir unseren Benutzer als **sudoer** eintragen. Beispielsweise mit dem Editor nano. Das geht aber nur als root.

    # Einloggen als root
    su
    # und dann root-Passwort eingeben...
    nano /etc/sudoers
    # Jetzt tragen wir eine Zeile "<benutzername> ALL=(ALL) ALL" ein
    # und speichern mit Ctrl+O und schließen mit Ctrl+X
    # Schließlich als root ausloggen mit Ctrl+D

Nun sind wir wieder als **normaler Nutzer** eingeloggt und **installieren weitere Pakete**.

    sudo apt-get install build-essential protobuf-compiler libprotobuf-dev libgeos-c1 libtokyocabinet-dev python2.6-dev python2.6-mysqldb python2.6-psycopg2 python2.6-imaging python-pip python-numpy python-matplotlib mysql-server imagemagick poppler-utils apache2 osmosis git tomcat6 tomcat6-admin libapache2-mod-fcgid unzip

Die Abfrage, ob wir wirklich so viele Pakete und noch mehr installieren wollen, bestätigen wir durch Eingabe von "J". Während der Installation werden wir nach dem gewünschten MySQL-root-Passwwort gefragt, dass wir brav zweimal eingeben.

Weitere **Python-Module** installieren wir so:

    sudo pip install imposm.parser
    sudo pip install solrpy
    sudo pip install web.py
    sudo pip install flup

Wir laden nun den Inhalt der beiden **Repositories** (nur lesen).

    git clone git://github.com/marians/offeneskoeln.git
    git clone git://github.com/marians/cologne-ris-scraper.git

**Hinweis:** Wenn Du das System als **Entwicklungsumgebung** aufsetzt, solltest Du nicht die obigen beiden git-Kommandos verwenden. Clone stattdessen Deine eigenen Forks der beiden Repositories. (Ausführlicher: Erstelle Dir zunächst Forks der beiden Repositories auf github. Clone diese dann mit Lese- und Schreibrecht.)

Nun legen wir die **Datenbank** und den DB-Nutzer an und erzeugen die Tabellen.

    mysql -u root -p < offeneskoeln/scripts/create_db_and_user.sql
    mysql -u offeneskoeln offeneskoeln < cologne-ris-scraper/setup_mysql.sql
    mysql -u offeneskoeln offeneskoeln < offeneskoeln/db/webapp.sql
    mysql -u offeneskoeln offeneskoeln < offeneskoeln/db/geo.sql

Jetzt **importieren wir Inhalte** in die Datenbank. Dazu laden wir einen aktuellen Datenbank-Dump herunter.

Bitte achte darauf, die URL so anzupassen, dass sie tatsächlich zu einem existierenden und aktuellen Dump passt. Eine Liste der verfügbaren Dumps findest Du unter http://offeneskoeln.de/daten/

    wget http://offeneskoeln.de/daten/offeneskoeln_csv_2012-10-11.tar.gz
    tar xvzf offeneskoeln_csv_2012-10-11.tar.gz
    cd offeneskoeln_csv_2012-10-11/
    mysql -u offeneskoeln --default-character-set=utf8 offeneskoeln < ../offeneskoeln/db/import_csv_dump.sql
    cd ..
    rm -r offeneskoeln_csv_2012-10-11
    rm offeneskoeln_csv_2012-10-11.tar.gz

Es ist an der Zeit, **Apache Solr** zu installieren.

    wget http://apache.mirror.clusters.cc/lucene/solr/3.4.0/apache-solr-3.4.0.tgz
    tar xvzf apache-solr-3.4.0.tgz
    rm apache-solr-3.4.0.tgz
    sudo cp -v apache-solr-3.4.0/dist/apache-solr-3.4.0.war /var/lib/tomcat6/webapps/solr.war
    sudo cp -vrf apache-solr-3.4.0/example/solr /var/lib/tomcat6/
    sudo cp -vr apache-solr-3.4.0/contrib /var/lib/tomcat6/solr
    sudo mkdir /var/lib/tomcat6/solr/lib
    sudo cp -v apache-solr-3.4.0/dist/*.jar /var/lib/tomcat6/solr/lib/
    sudo chown tomcat6:tomcat6 /var/lib/tomcat6/webapps/solr.war
    sudo chown -R tomcat6:tomcat6 /var/lib/tomcat6/solr
    sudo /etc/init.d/tomcat6 restart

Um zu testen, ob Tomcat mit Solr richtig läuft, kannst Du in einem Browser auf die entsprechende URL mit Port 8080 zugreifen. Für die IP-Adresse 192.168.0.108 würde die URL http://192.168.0.108:8080/solr/ lauten.

Nun ersetzen wir die **Solr-Konfiguration** mit den angepassten Dateien aus unserem Repository. Vorher machen wir Backups der Originale.

    sudo mv /var/lib/tomcat6/solr/conf/solrconfig.xml /var/lib/tomcat6/solr/conf/solrconfig.xml.orig
    sudo mv /var/lib/tomcat6/solr/conf/schema.xml /var/lib/tomcat6/solr/conf/schema.xml.orig
    sudo mv /var/lib/tomcat6/solr/conf/synonyms.txt /var/lib/tomcat6/solr/conf/synonyms.txt.orig
    sudo cp offeneskoeln/solr-conf/schema.xml /var/lib/tomcat6/solr/conf/
    sudo cp offeneskoeln/solr-conf/solrconfig_dist.xml /var/lib/tomcat6/solr/conf/solrconfig.xml
    sudo cp offeneskoeln/solr-conf/stopwords_de.txt /var/lib/tomcat6/solr/conf/
    sudo cp offeneskoeln/solr-conf/stopwords_terms.txt /var/lib/tomcat6/solr/conf/
    sudo cp offeneskoeln/solr-conf/synonyms_terms.txt /var/lib/tomcat6/solr/conf/
    sudo cp offeneskoeln/solr-conf/synonyms.txt /var/lib/tomcat6/solr/conf/

Wir benötigen ein Verzeichnis, in dem der **Solr-Index** abgelegt wird.

    sudo mkdir /var/offeneskoeln-solr3.4.0-data
    sudo chown tomcat6:tomcat6 /var/offeneskoeln-solr3.4.0-data

Die Datei **solrconfig.xml** passen wir an.

    sudo nano /var/lib/tomcat6/solr/conf/solrconfig.xml
    # Wir ändern:
    #    <dataDir>${solr.data.dir:/var/offeneskoeln-solr3.4.0-data}</dataDir>
    # dann wieder Speichern mit Ctrl+O und Beenden mit Ctrl+X

Dann starten wir ein weiteres Mal Tomcat neu.

    sudo /etc/init.d/tomcat6 restart

Als nächstes passen wir die **Konfiguration unserer lokalen Python-Scripte** an.

    cp offeneskoeln/scripts/config_dist.py offeneskoeln/scripts/config.py
    nano offeneskoeln/scripts/config.py
    # Vermutlich wirst Du mindestens diese Einträge anpassen müssen:
    # OK_HOME = '/home/offeneskoeln/offeneskoeln'
    # SOLR_URL = 'http://127.0.0.1:8080/solr'
    # TIMEOUT_CMD = OK_HOME + '/timeout.pl'

Nun **füttern wir Solr mit Inhalten** für die Suche. Eine Warnung vorweg: Das dauert einige Zeit (etwa zwei Stunden, je nach System), aber wir können uns währenddessen weiter beschäftigen.

    python offeneskoeln/scripts/solr_import.py

Wer nicht über 23.000 Dokumente importieren will, sondern nur einige zum Testen, kann übrigens mit dem Kommandozeilen-Parameter -s angeben, dass z.B. nur jedes zehnte Dokument importiert werden soll. Hier ist jede Zahl gültig, die größer als null ist.

    python offeneskoeln/scripts/solr_import.py -s 10

Auf einer anderen Konsole können wir schon mal den **Apache Webserver** vorbereiten.

    # !!! Achtung! Wir räumen unwiderruflich alles aus dem Web-root, was da ist. !!!
    # Falls Du da was wertvolles liegen hast, mach Dir lieber ein Unterverzeichnis
    # für einen virtuellen Host!
    cd /var/www
    sudo rm -r *
    # Jetzt legen wir einige Verzeichnisse uns symbolische Links an
    sudo mkdir attachments
    sudo mkdir static
    sudo mkdir static/thumbs
    sudo mkdir daten
    sudo ln -s /home/offeneskoeln/offeneskoeln/webapp/static/css static/
    sudo ln -s /home/offeneskoeln/offeneskoeln/webapp/static/img static/
    sudo ln -s /home/offeneskoeln/offeneskoeln/webapp/static/js static/
    sudo ln -s /home/offeneskoeln/offeneskoeln/webapp/templates .
    sudo cp /home/offeneskoeln/offeneskoeln/webapp/config_dist.py config.py
    sudo cp /home/offeneskoeln/offeneskoeln/webapp/date_range.py .
    sudo cp /home/offeneskoeln/offeneskoeln/webapp/dispatch.py .
    sudo cp /home/offeneskoeln/offeneskoeln/webapp/robots.txt .
    sudo chown -R offeneskoeln:www-data *

Auch hier passen wir die **config.py** an die lokalen Gegebenheiten an.

    sudo nano config.py
    # BASE_URL = 'http://localhost/'
    # BASE_PATH = '/home/offeneskoeln/offeneskoeln/webapp'
    # SOLR_URL = 'http://localhost:8080/solr'
    # Für eine Placefinder App ID gehe zu http://developer.yahoo.com/geo/placefinder/
    # PLACEFINDER_APP_ID = 'xxxxxxxx'
    # SESSION_SECRET_KEY = 'xxxxxxxx'

Da muss noch das **Rewrite-Modul** aktiviert werden.

    sudo a2enmod rewrite

Apache muss lernen, unsere Python-Webapp auszuführen. Dazu konfigurieren wir das **mod_fcgid** Modul.

    sudo nano /etc/apache2/mods-available/fcgid.conf
    # Wir fügen diese beiden Zeilen hinzu:
    # SocketPath /tmp/fcgidsock
    # SharememPath /tmp/fcgid_shm

Danach bearbeiten wir die weitere Konfiguration des Servers, hier im default virtual host.

    sudo nano /etc/apache2/sites-enabled/000-default

Wir fügen darin folgende Einträge hinzu:

    <Directory /var/www/attachments>
    RewriteEngine Off
    </Directory>
    <Directory /var/www>
    Options FollowSymLinks +ExecCGI
    <IfModule mod_fcgid.c>
    AddHandler fcgid-script .py
    </IfModule>
    AllowOverride None
    RewriteEngine On
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteRule ^(.*)$ dispatch.py/$1 [PT,QSA]
    <IfModule mod_deflate.c>
        AddOutputFilterByType DEFLATE text/html text/plain text/xml application/json text/css text/javascript application/javascript
    </IfModule>
    </Directory>
    <Location /static>
        <IfModule mod_expires.c>
            ExpiresActive On
            ExpiresDefault "access plus 7 days"
        </IfModule>
    </Location>
    <Location /attachments>
        <IfModule mod_expires.c>
            ExpiresActive On
            ExpiresDefault "access plus 7 days"
        </IfModule>
    </Location>

Danach muss Apache neu gestartet werden.

    sudo /etc/init.d/apache2 restart

Noch fehlen uns die **Dateianhänge der Dokumente** (Attachments). Die können wir so vom Server herunter laden (Achtung: Bis zu 14 GB Datentransfer):

    cd /var/www/attachments
    wget -r -np -N -nH -nv -I /attachments --cut-dirs=1 http://offeneskoeln.de/attachments/

Jetzt, da wir Attachments haben, können wir die **Vorschaubilder** (Thumbnails) dafür erzeugen. Dafür brauchen wir noch ein bisschen Software.

    cd /home/offeneskoeln/offeneskoeln
    wget https://raw.github.com/pshved/timeout/master/timeout
    mv timeout timeout.pl
    chmod u+x timeout.pl
    
Es lohnt sich, jetzt noch mal zu schauen, ob wir den Pfad zu timeout.pl auch richtig in scripts/config.py (TIMEOUT_CMD) eingetragen haben. Dann können wir die Thumbnail-Erzeugung starten.

    python scripts/generate_thumbs.py

Wenn auch das soweit tut, können wir als nächstes testen, ob der **OpenStreetMap-Datenimport** funktioniert.

    cd /home/offeneskoeln
    pip install git+git://github.com/werner2101/python-osm.git
    cd ../offeneskoeln/scripts/osm-import/
    python -m osm.multipolygon -r 62578 -m koeln.poly
    wget -N http://download.geofabrik.de/openstreetmap/europe/germany/nordrhein-westfalen/koeln-regbez.osm.bz2
    bunzip2 koeln-regbez.osm.bz2
    osmosis --read-xml file="koeln-regbez.osm" --bounding-polygon file="koeln.poly"  --write-xml file="koeln.osm"
    # Die folgende Zeile dient zum Download und kompilieren von osmfilter
    wget -O - http://m.m.i24.cc/osmfilter.c |cc -x c - -O3 -o osmfilter
    ./osmfilter koeln.osm \
        --keep="highway=primary =secondary =tertiary =residential =unclassified =road =living-street =pedestrian" \
        --drop-author --drop-version > koeln-streets.osm
    ln -s ../config.py .
    python osm-import.py koeln-streets.osm
    rm koeln-regbez.osm
    rm koeln.osm
    rm koeln-streets.osm

Und das war's!

Notiz: Jetzt könnte man noch die bislang noch nicht getesteten Scripte testen.