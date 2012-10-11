**Diese Seite befindet sich in Arbeit**

Hier wird beschrieben, wie eine lauffähige Server-Umgebung für Offenes Köln mit allen benötigten Software-Paketen unter Debian Linux aufgesetzt wird.

Die aktuelle Stable-Version zum Zeitpunkt der Erstellung dieser Anleitung (Oktober 2012) ist "Squeeze"  (6.0.6). Auf dieser Version baut auch die Anleitung auf.

Als Basis dient uns eine quasi-nackte Installation, bei der im Installationsvorgang lediglich die Auswahl **Standard-Systemwerkzeuge** aktiviert wurde.

    # Erst mal die Paketbeschreibungen aktualisieren
    sudo apt-get update
    # Wir brauchen sudo, damit wir nicht als root arbeiten müssen.
    sudo apt-get install sudo

Nun müssen wir unseren Benutzer als sudoer eintragen. Beispielsweise mit dem Editor nano. Das geht aber nur als root.

    # Einloggen als root
    su
    # und dann root-Passwort eingeben...
    nano /etc/sudoers
    # Jetzt tragen wir eine Zeile "<benutzername> ALL=(ALL) ALL" ein
    # und speichern mit Ctrl+O und schließen mit Ctrl+X
    # Schließlich als root ausloggen mit Ctrl+D

Nun sind wir wieder als normaler Nutzer eingeloggt und installieren weitere Pakete.

    sudo apt-get install build-essential protobuf-compiler libprotobuf-dev libgeos-c1 libtokyocabinet-dev python2.6-dev python2.6-mysqldb python2.6-psycopg2 python2.6-imaging python-pip mysql-server imagemagick poppler-utils apache2 osmosis git tomcat6 tomcat6-admin

Die Abfrage, ob wir wirklich so viele Pakete und noch mehr installieren wollen, bestätigen wir durch Eingabe von "J". Während der Installation werden wir nach dem gewünschten MySQL-root-Passwwort gefragt, dass wir brav zweimal eingeben.

Weitere Python-Module installieren wir so:

    sudo pip install imposm.parser
    sudo pip install solrpy

Wir laden nun den Inhalt der beiden Repositories (nur lesen).

    git clone git://github.com/marians/offeneskoeln.git
    git clone git://github.com/marians/cologne-ris-scraper.git

Nun legen wir die Datenbank und den DB-Nutzer an und erzeugen die Tabellen.

    mysql -u root -p < offeneskoeln/scripts/create_db_and_user.sql
    mysql -u offeneskoeln offeneskoeln < cologne-ris-scraper/setup_mysql.sql
    mysql -u offeneskoeln offeneskoeln < offeneskoeln/db/webapp.sql
    mysql -u offeneskoeln offeneskoeln < offeneskoeln/db/geo.sql

Jetzt importieren wir Inhalte in die Datenbank. Dazu laden wir einen aktuellen Datenbank-Dump herunter. Bitte achte darauf, die URL so anzupassen, dass sie tatsächlich zu einem existierenden und aktuellen Dump passt. Eine Liste der verfügbaren Dumps findest Du unter http://offeneskoeln.de/daten/

    wget http://offeneskoeln.de/daten/offeneskoeln_csv_2012-10-11.tar.gz
    tar xvzf offeneskoeln_csv_2012-10-11.tar.gz
    cd offeneskoeln_csv_2012-10-11/
    mysql -u offeneskoeln offeneskoeln < ../offeneskoeln/db/import_csv_dump.sql
    cd ..
    rm -r offeneskoeln_csv_2012-10-11
    rm offeneskoeln_csv_2012-10-11.tar.gz

Es ist an der Zeit, Apache Solr zu installieren.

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

Nun ersetzen wir die Solr-Konfiguration mit unseren angepassten Dateien. Vorher machen wir Backups der Originale.

    sudo mv /var/lib/tomcat6/solr/conf/solrconfig.xml /var/lib/tomcat6/solr/conf/solrconfig.xml.orig
    sudo mv /var/lib/tomcat6/solr/conf/schema.xml /var/lib/tomcat6/solr/conf/schema.xml.orig
    sudo mv /var/lib/tomcat6/solr/conf/synonyms.txt /var/lib/tomcat6/solr/conf/synonyms.txt.orig
    sudo cp offeneskoeln/solr-conf/schema.xml /var/lib/tomcat6/solr/conf/
    sudo cp offeneskoeln/solr-conf/solrconfig_dist.xml /var/lib/tomcat6/solr/conf/solrconfig.xml
    sudo cp offeneskoeln/solr-conf/stopwords_de.txt /var/lib/tomcat6/solr/conf/
    sudo cp offeneskoeln/solr-conf/stopwords_terms.txt /var/lib/tomcat6/solr/conf/
    sudo cp offeneskoeln/solr-conf/synonyms_terms.txt /var/lib/tomcat6/solr/conf/
    sudo cp offeneskoeln/solr-conf/synonyms.txt /var/lib/tomcat6/solr/conf/

Wir benötigen ein Verzeichnis, in dem der Solr-Index abgelegt wird.

    sudo mkdir /var/offeneskoeln-solr3.4.0-data
    sudo chown tomcat6:tomcat6 /var/offeneskoeln-solr3.4.0-data

Die Datei solrconfig.xml passen wir an.

    sudo nano /var/lib/tomcat6/solr/conf/solrconfig.xml
    # Wir ändern:
    #    <dataDir>${solr.data.dir:/var/offeneskoeln-solr3.4.0-data}</dataDir>
    # dann wieder Speichern mit Ctrl+O und Beenden mit Ctrl+X

Dann starten wir ein weiteres Mal Tomcat neu.

    sudo /etc/init.d/tomcat6 restart

Als nächstes passen wir die Konfiguration unserer lokalen Python-Scripte an.

    cp offeneskoeln/scripts/config_dist.py offeneskoeln/scripts/config.py
    nano offeneskoeln/scripts/config.py
    # Vermutlich wirst Du mindestens diese beiden Einträge anpassen müssen:
    # OK_HOME = '/home/offeneskoeln/offeneskoeln'
    # SOLR_URL = 'http://127.0.0.1:8080/solr'
    # TIMEOUT_CMD = OK_HOME + '/timeout.pl'

Nun füttern wir Solr mit Inhalten für die Suche. Eine Warnung vorweg: Das dauert einige Zeit, aber wir können uns währenddessen weiter beschäftigen.

    python offeneskoeln/scripts/solr_import.py

Auf einer anderen Konsole können wir schon mal den Apache Webserver vorbereiten.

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
    sudo cp /home/offeneskoeln/offeneskoeln/webapp/config_dist.py config.py
    sudo ln -s /home/offeneskoeln/offeneskoeln/webapp/static/css static/
    sudo ln -s /home/offeneskoeln/offeneskoeln/webapp/static/img static/
    sudo ln -s /home/offeneskoeln/offeneskoeln/webapp/static/js static/
    sudo ln -s /home/offeneskoeln/offeneskoeln/webapp/templates .
    sudo ln -s /home/offeneskoeln/offeneskoeln/webapp/date_range.py .
    sudo ln -s /home/offeneskoeln/offeneskoeln/webapp/date_range.py .
    sudo ln -s /home/offeneskoeln/offeneskoeln/webapp/dispatch.py .
    sudo ln -s /home/offeneskoeln/offeneskoeln/webapp/robots.txt .

