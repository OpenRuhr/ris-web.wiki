Hier werden größere Änderungen an der Applikation dokumentiert. Es gibt auch noch ein gesondertes Changelog für Änderungen an der Webservice API.

## Version 2.0

* MongoDB ersetzt MySQL
* Dateianhänge werden in MongoDB gespeichert, nicht mehr im Dateisystem
* ElasticSearch ersetzt Solr
* Flask ersetzt web.py
* Dokumenten-Detailseiten sind von Suchmaschinen indizierbar
* XML Sitemaps für Dokumenten-Detailseiten-URLs
* MapQuest/OSM Nominatim Geocoding ersetzt Yahoo! Placefinder
* Script `count_current_visitors.py` wird nicht mehr angeboten
* Exportscript für Datenbank-Dumps (`generate_data_dump.py`)
* Es wird keine Straßenliste als Textdatei mehr benötigt
* Das Auffinden von Straßennamen in Texten passiert einmalig, nicht bei jedem Suchindex-Update