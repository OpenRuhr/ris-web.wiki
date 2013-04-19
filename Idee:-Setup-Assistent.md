Skizze für ein geführtes Setup an der Kommandozeile.

### 1. Ortsname erfragen

Der Name wird im Hintergrund bei https://www.destatis.de/gv/ eingegeben. Das Ergebnis wird ausgegeben.

### 2. Auswahl des richtigen amtlichen Gemeindeschlüssels (AGS) aus der Liste

Mit dem richtigen AGS wird die OpenStreetMap Overpass API nach der admninistrativen Grenze abgefragt. Es sollte nur eine Relation geben. (Durch die destatis-Suche wissen wir das Bundesland. Das brauchen wir auch, um die Bounding Box der Overpass Abfrage vernünftig eingrenzen zu können. Sonst dauert die Antwort ewig.)

Anhand der Grenz-Relation-ID kann das Grenz-Polygon erzeugt werden.

Anhand des Bundeslands bzw. des Regierungsbezirks kann der richtige Geofabrik-Download herunter geladen werden.

Damit sollte der OSM-Import automatisch durchgeführt werden können.

### 3. Fertig?