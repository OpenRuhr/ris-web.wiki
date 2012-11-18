**Hier geht es darum, wie man Offenes Köln für andere Städte und deren Parlamente nutzbar machen kann.**

## Zielsetzung

Viele Städte haben Ratsinformationssysteme (RIS), und die Menschen in diesen Städten haben ein Bedürfnis and Transparenz und an handlichem Zugriff auf Informationen aus der Lokalpolitik.

Diese vielen Städte könnten von einer gemeinsamen Code-Basis profitieren, die das Auslesen von Informationen aus dem RIS erleichtert, die Informationen in einem standardisierten Format ablegt und eine Webanwendung und Webservice API zum leichteren Zugriff zur Verfügung stellt.

Hier sollen Ideen und Anforderungen gesammelt werden, wie ein solches Vorhaben zum Erfolg geführt werden könnte.

## Datenmodell

Folgende Objekte und Objekteigenschaften sind zu unterstützen:

### Gebietskörperschaft

Dies ist die Verwaltungseinheit, der das System zugeordnet ist, zum Beispiel die Stadt Köln oder die Städteregion Aachen.

### Gremium

Ein Gremium ist beispielsweise der Stadtrat, eine Bezirksvertretung oder ein Ausschuss.

### Person

Eine Person ist eine natürliche Person. Personen sind Mitglieder in Gremien.

### Sitzung

Eine Sitzung ist ein Termin, zu dem sich die Mitglieder eines Gremiums versammeln.

### Tagesordnung

Eine Tagesordnung gehört zu jeder Sitzung. Sie besteht aus einzelnen Tagesordnungspunkten, die öffentlich oder nicht-öffenltich sein können.

### Tagesordnungspunkt

Ein Tagesordnungspunkt hat eine Nummer (z.B. 3.1.2) sowie ein Thema. Einem Tagesordnungspunkt ist üblicherweise außerdem eine Vorlage zugeordnet. Weiterhin ist dem Tagesordnungspunkt nach Stattfinden der Sitzung auch ein oder mehrere Abstimmungsergebnisse zugeordnet, ein Wortprotokoll-Auszug sowie ein Ergebnis (z.B. beschlossen, endgültig abgelehnt, zurückgestellt, Kenntnis genommen etc.)

### Vorlage

## Notizen

* Namensgebung: Es braucht einen guten Namen sowohl für das Projekt an sich als auch für die Software-Komponenten und evtl. für das Datenformat bzw. das einheitliche Protokoll.
* Geografische Ausbreitung: Es wird zunächst Deutschland berücksichtigt.
* Arten von Parlamenten: Das System soll so konzipiert werden, dass es die typischerweise anfallenden Daten von Ratsinformationen aus Städten, kreisfreien Städten und Landkreisen abbildet.
