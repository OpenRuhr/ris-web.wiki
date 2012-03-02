Diese Seite soll detailliert darüber informieren, wie die Sortierung nach "Relevanz" bei der Suche auf offeneskoeln.de funktioniert.

## Bedeutung

Relevanz steht für die Wichtigkeit eines Treffers in Bezug auf die Suchabfrage. Anders ausgedrückt, soll sie beschreiben, wie gut ein Dokument zur Suche des Nutzers passt.

Im Sinne der Suchfunktion ist die Relevanz eine Fließkomma-Zahl, wobei 0 für die kleinste mögliche Relevanz steht. Nach oben ist der Wert nicht begrenzt.

Die Sortierung nach Relevanz ist eine absteigende Sortierung nach dem Relevanzwert, der bewirken soll, dass Nutzer am Anfang des Suchergebnisses die Treffer vorfinden, die am besten zur Suche passen.

## Nicht-technische Zusammenfassung

Je nachdem, wie oft und in welchen Feldern innerhalb eines Dokuments der gesuchte Begriff vorkommt, ist die Relevanz höher. Vorkommnisse im Feld "title" (Dokumententitel) werden dabei stärker bewertet als die im Volltext des Dokuments.

## Berechnung der Relevanz bei der Suchabfrage

Die Relevanz eines Dokuments wird immer passend zu einer Suchabfrage berechnet (Dies gilt zumindest aktuell, Stand März 2012 und könnte sich eines Tages ändern. Mehr dazu unten.). Sobald alle Dokumente, die zur Suchabfrage passen, ermittelt wurden, wird für diese Dokumente die Relevanz in Bezug auf die Suchabfrage ermittelt.

Die Suche hinter offenes Köln basiert auf Apache Solr. Die Ermittlung der Relevanz geschieht momentan (Stand März 2012) weitgehend nach Solr-Standard.

Die Debugging-Ausgabe von Solr gibt beispielhaft Aufschluss über die Berechnung der Relevanz für das [Dokument 4972/2011](http://offeneskoeln.de/dokumente/4972-2011/) bei einer Suche nach "fahrrad". 

        1   3.8882058 = (MATCH) max of:
        2       3.8882058 = (MATCH) weight(title:fahrrad^3.0 in 848), product of:
        3           0.99999994 = queryWeight(title:fahrrad^3.0), product of:
        4               3.0 = boost
        5               7.776412 = idf(docFreq=11, maxDocs=10523)
        6               0.04286467 = queryNorm
        7           3.888206 = (MATCH) fieldWeight(title:fahrrad in 848), product of:
        8               1.0 = tf(termFreq(title:fahrrad)=1)
        9               7.776412 = idf(docFreq=11, maxDocs=10523)
       10               0.5 = fieldNorm(field=title, doc=848)
       11       0.079817794 = (MATCH) weight(text:fahrrad in 848), product of:
       12           0.20528094 = queryWeight(text:fahrrad), product of:
       13               4.7890477 = idf(docFreq=237, maxDocs=10523)
       14               0.04286467 = queryNorm
       15           0.38882223 = (MATCH) fieldWeight(text:fahrrad in 848), product of:
       16               1.7320508 = tf(termFreq(text:fahrrad)=3)
       17               4.7890477 = idf(docFreq=237, maxDocs=10523)
       18               0.046875 = fieldNorm(field=text, doc=848)

Um diese Zusammensetzung zu erklären, gehen wir Zeile für Zeile auf die einzelnen Komponenten ein.

In Zeile 1 ist der resultierende Relevanzwert des Treffers von 3.8882058 zu sehen. Dieser ist der höhere der beiden Werte aus den Zeilen 2 und 11, also der aus Zeile 2.

Zeile 2 ist der Relevanzwert aufgrund des Vorkommnisses des Begriffs "fahrrad" im Titel des Dokuments. Der Wert ist das Produkt aus den Werten in Zeile 3 und 7.

Zeile 3 ist das Produkt aus den Zeilen 4, 5 und 6.

Zeile 4 zeigt den konfigurierten "Boost" für das Titel-Feld an.

Zeile 5 und 9 ist die IDF bzw. "inverse document frequency". Dieser Wert sorgt dafür, dass Vorkommnisse von selteneren Begriffen höher gewichtet werden als solche von häufig vorkommenden Begriffen.

Zeile 6 und 14 enthält die queryNorm. Das ist ein Faktor, der für alle Dokumente im Ergebnis einer Suchabfrage identisch ist und somit keinen Einfluss auf die relative Relevanz hat. er ist dazu da, die Multiplikatoren in einem bestimmten Bereich zu halten, um die Fließkomma-Genauigkeit zu erhalten.

Zeile 7 ist das Produkt aus den Zeilen 8, 9 und 10.

Zeile 8 bzw die "tf" oder "term frequency" ist die Häufigkeit des gesuchten Begriffs im Feld "title".

Zeile 10 zeigt den Wert für fieldNorm. Dieser Wert wiederum wird auf Basis einer etwas komplexeren Funktion ermittelt. Zum einen wird hier die Anzahl der Treffer im Feld (siehe tf in Zeile 8) in Bezug zur Gesamtzahl der Begriffe im Feld gesetzt. Das Beispieldokument hat den Titel "Parkordnung für Fahrräder und motorisierte Zweiräder". Daraus werden nach Grundformreduktion etc. die vier Begriffe "parkordnung", "fahrrad", "motorisiert", und "zweirad" in den Index übernommen. Die Anzahl der Begriffe im Feld ist also 4. Der resultierende Wert von fieldNorm=0.5 ergibt sich aus der Anzahl der Vorkommnisse (1) geteilt durch die Wurzel aus der Anzahl der Begriffe (4).

Zeile 11: Während sich die Zeilen 2 bis 10 mit dem Feld "title" beschäftigten, kommt in Zeile 11 bis 18 nun das Feld "text" an die Reihe. In diesem Feld befindet sich der gesamte Text eines Dokuments, einschließlich dem Volltext der Anhänge des Dokuments. Der Wert in Zeile 11 ist das Produkt aus den Zeilen 12 und 15.

Zeile 12 entspricht prinzipiell Zeile 3, nur dass hier kein Boost konfiguriert ist. Es handelt sich also wieder um das Produkt aus "inverse document frequency" und der Konstante queryNorm.

Zeile 15 entspricht prinzipiell Zeile 7.

## Probleme der Relevanz-Berechnung und mögliche zukünftige Relevanz-Kriterien

Aktuell (Stand März 2012) wird die Relevanz, wie oben beschrieben, ausschließlich in Bezug auf die jeweilige Suchabfrage berechnet. Es gibt jedoch Gründe, absolute Relevanz-Kriterien für die Berechnung zu bedenken und mit einzubeziehen, um eher das nach vorne zu holen, was tatsächlich wichtig ist. Beispielsweise darf angenommen werden, dass aktuelle Dokumente wichtiger sind als solche, die vier Jahre alt sind.

Dazu gibt es einen Blog-Beitrag mit Ideen, welche Kriterien einfließen könnten:

http://blog.offeneskoeln.de/post/17371169122/spreu-vom-weizen-trennen-relevanz-sortierung