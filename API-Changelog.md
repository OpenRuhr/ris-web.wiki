Dokumentation der Änderungen an der Webservice API

## Release 2.0 (April/Mai 2013):

### Methode /api/documents

* Die Eigenschaften `document.title` und `document.date`, vormals Listen (bzw. Arrays), sind nun Strings.

### Methode /api/locations

* Die Durchschnitts-Koordinaten (Feld `response.averages`) werden nicht mehr ausgegeben. Wer diese benötigt, muss sie im Client selbst berechnen.