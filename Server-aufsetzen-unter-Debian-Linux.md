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

Ein weiteres Python-Modul installieren wir so:

    sudo pip install imposm.parser

Nun legen wir die Datenbanken und den DB-Nutzer an.

    mysql -u root -p << scripts/create_db_and_user.sql

