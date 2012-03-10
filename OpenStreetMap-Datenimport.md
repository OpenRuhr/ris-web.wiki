Offenes Köln greift auf bestimmte Daten des OpenStreetMap Projekts zurück. Diese werden in die Datenbank von Offenes Köln importiert. Hier wird beschrieben, wie der Import funktioniert.

## Voraussetzungen
* [multipoligon.py](https://github.com/werner2101/python-osm/blob/master/src/osm/multipolygon.py) aus dem [python-osm](https://github.com/werner2101/python-osm/) Paket
* osmosis
* osmfilter
* osm-node-import.py Script
* Die [geo_* Tabellen](https://github.com/marians/offeneskoeln/blob/master/db/geo.sql) müssen in der Datenbank vorhanden sein.

## Ablauf

### Stadtgrenze als Datei ablegen

        multipolygon.py -r 62578 -m koeln-kreisgrenze.poly

### Aktuelle OSM-Daten herunter laden

        # Neue Datei herunterladen (falls vorhanden)
        wget -N http://download.geofabrik.de/osm/europe/germany/nordrhein-westfalen/koeln-regbez.osm.bz2
        
        bunzip2 --keep koeln-regbez.osm.bz2

### Daten filtern

        # Daten einschraenken auf Stadt- bzw. Kreisgrenze
        osmosis --read-xml file="koeln-regbez.osm" \
            --bounding-polygon file="koeln-kreisgrenze.poly"  \
            --write-xml file="koeln-gefiltert-auf-kreisgrenze.osm"

        # Eingeschraenkte Koeln-Datei filtern auf Strassen
        osmfilter koeln-gefiltert-auf-kreisgrenze.osm \
            --keep="highway=primary =secondary =tertiary =residential =unclassified =road =living-street =pedestrian" \
            --drop-author --drop-version > koeln-nur-strassen.osm

        # große, entpackte osm-Datei wieder löschen
        rm koeln-regbez.osm

### Import

        python osm-node-import.py koeln-nur-strassen.osm