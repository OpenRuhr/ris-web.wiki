Diese Seite soll detailliert darüber informieren, wie die Sortierung nach "Relevanz" bei der Suche auf offeneskoeln.de funktioniert.

## Bedeutung

Relevanz steht für die Wichtigkeit eines Treffers in Bezug auf die Suchabfrage. Anders ausgedrückt, soll sie beschreiben, wie gut ein Dokument zur Suche des Nutzers passt.

Im Sinne der Suchfunktion ist die Relevanz eine Fließkomma-Zahl, wobei 0 für die kleinste mögliche Relevanz steht. Nach oben ist der Wert nicht begrenzt.

## Nicht-technische Zusammenfassung

Je nachdem, wie oft und in welchen Feldern innerhalb eines Dokuments der gesuchte Begriff vorkommt, ist die Relevanz höher. Vorkommnisse im Feld "title" (Dokumententitel) werden dabei stärker bewertet als die im Volltext des Dokuments.

## Berechnung der Relevanz

Die Relevanz eines Dokuments wird immer passend zu einer Suchabfrage berechnet. Sobald alle Dokumente, die zur Suchabfrage passen, ermittelt wurden, wird für diese Dokumente die Relevanz in Bezug auf die Suchabfrage ermittelt.

Die Suche hinter offenes Köln basiert auf Apache Solr. Die Ermittlung der Relevanz geschieht momentan (Stand März 2012) weitgehend nach Solr-Standard.

Die Debugging-Ausgabe von Solr gibt beispielhaft Aufschluss über die Berechnung der Relevanz für ein Dokument bei einer Suche nach "fahrrad". 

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

Um diese Zusammensetzung erklären, muss man die einzelnen Komponenten etwas näher erläutern.

In der ersten Zeile ist aDas Dokument hat resultierend einen Relevanzwert von 3.8882058.

* boost: Dies ist ein konfigurierter Multiplikator, der je Feld angewandt wird. Hier ist ein Boost von 3.0 für das Feld "title" festgelegt. Die anderen Felder haben keinen Boost.
* idf:
* queryNorm: 




* Es werden alle Eigenschaften eines Dokuments herangezogen, die den gesuchten Begriff enthalten. Also zum Beispiel der Titel, der Typ und der Inhalt des Dokuments.
* Für jedes Feld, in dem der gesuchte Begriff enthalten ist, wird die Treffer-Dichte ermittelt. 