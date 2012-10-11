**Diese Seite befindet sich in Arbeit**

Hier wird beschrieben, wie eine lauffähige Server-Umgebung für Offenes Köln mit allen benötigten Software-Paketen unter Debian Linux aufgesetzt wird.

Die aktuelle Stable-Version zum Zeitpunkt der Erstellung dieser Anleitung (Oktober 2012) ist "Squeeze"  (6.0.6). Auf dieser Version baut auch die Anleitung auf.

Als Basis dient uns eine quasi-nackte Installation, bei der im Installationsvorgang lediglich die Auswahl **Standard-Systemwerkzeuge** aktiviert wurde.

    sudo apt-get update
    sudo apt-get install 

sudo
build-essential
protobuf-compiler
libprotobuf-dev
libgeos-c1
libtokyocabinet-dev
python2.6-dev
python2.6-mysqldb
python2.6-psycopg2
python2.6-imaging
python-pip
mysql-server
imagemagick
poppler-utils
apache2
osmosis
git
tomcat6
tomcat6-admin


Kandidaten: automake


Vorgehensweise:

1. sudo und openssh-server installieren
1. Eigenen Benutzer unter /etc/sudoers anlegen (wenn man nicht als  root arbeiten will)
2. sudo apt-get update
3. Pakete installieren
   Dabei Mysql-root-Passwort eingeben

sudo pip install imposm.parser