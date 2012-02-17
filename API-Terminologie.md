Die Offenes Köln API soll eine nachvollziehbare und wohlüberlegte Terminologie verwenden. Hier wird sie grade entwickelt.

_Die Angaben beziehen sich auf das Release am 28. Februar, sind also noch nicht gültig._

### agendaitem
Ein Tagesordnungspunkt einer Sitzung

### attachment
Anlage bzw. Anhang eines Dokuments, z.B. eine PDF-Datei.

### committee
Ein Gremium

### consultation
Beratung eines Themas in einer Sitzung.

### document
Vorlage (Antrag, Mitteilung, Beschlussvorlage, ...)

### id
TODO. Bislang ist noch nicht klar, ob es den Begriff "id" in der API noch geben wird, da verschiedene IDs für verschiedene Dinge im Umlauf sind.

### lat
Latitude bzw. Breitengrad-Komponente einer Geo-Koordinate

### lon
Longitude bzw. Längengrad-Komponente einer Geo-Koordinate

### location
Ein Geo-Koordinatenpaar aus lat und long

### output
Bestimmt, welche Eigenschaften beim Aufruf einer API-Methode ausgegeben werden sollen. Welche Eigenschaften hier angegeben werden können, ist den Beschreibungen der jeweiligen API-Methode zu entnehmen.

### q
Freier Suchbegriff bzw. Suchbegriffe

### radius
Radius um einen Punkt (eine location), immer in Metern

### reference
Die Kennung eines Dokuments (document), z.B: `AN/1234/2011`. Üblicherweise ist dies eindeutig, d.h. zu den meisten Werten gibt es nur ein Dokument. In der Praxis (Kölner Ratsinformationssystem) gibt es jedoch auch Fälle, wo mehrere Dokumente dieselbe Kennung haben. Warum das so ist, bleibt ein Rätsel.

### street
Straße, Platze oder Weg

### term
Stichwort

### usersession
HTTP-Sitzung eines Nutzers, nicht zu verwechseln mit `session`

### thumbnail
Vorschaubild für einen Dokumenten-Anhang
