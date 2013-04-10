Dokumentation der Änderungen an der Webservice API

## Release 2.0 (April/Mai 2013):

### Methode /api/documents

* Die Eigenschaften `document.title` und `document.date`, vormals Listen (bzw. Arrays), sind nun Strings.

### Methode /api/locations

* Die Ergebnisliste ist nun nicht mehr in `result.streets`, sondern direkt in results zu finden. Das Element `result.streets` entfällt.
* Die Durchschnitts-Koordinaten (Feld `response.averages`) werden nicht mehr ausgegeben.