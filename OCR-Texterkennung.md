Dies ist eine Notizensammlung zum Thema OCR / Texterkennung in gescannten Dokumenten. Aktuell (Stand März 2012) ist bei Offenes Köln noch keine OCR im Einsatz. Es hat jedoch ein paar Versuche mit Tesseract-OCR gegeben, die vielversprechend sind.

Mehr zu den Versuchen im Blog:

http://blog.offeneskoeln.de/post/17758808220/gescannte-dokumente-fur-die-suche-erschliessen

## Offene Fragen

* Reicht die Qualität aus, um die Suche zu verbessern?
* Wie kann man die Ergebnisse noch verbessern? Kann man tesseract noch speziell trainieren, damit es die verwendeten Ausdrücke besser erkennt?
* Wie soll die OCR-Funktionalität integriert werden? Prinzipiell sollte sie dann ausgeführt werden, wenn neue Dokumente ins System geladen werden, als vom Scraper initiiert. Aber die OCR-Funktion ist von so universellem Interesse, dass ein eigenes Open-Source-Projekt mit Webservice gerechtfertigt wäre.

## Was benötigt wird

Wenn Selbermachen die Lösung sein soll:

* Knowhow zum Trainieren von Tesseract
* Ein Automatisierungsscript, dass verschiedene Funktionen in einem Schritt durchführt: (1) Mehrseitige Bilddokumente (i.d.R. PDFs, aber nicht ausschließlich) in Grafiken (z.B. TIF, PNG) umwandeln, (2) Bilder durch Texterkennung verarbeiten, (3) Texte zusammenfügen

Alternativ:

* Ein freier OCR Webservice

In jedem Fall:

* Testdokumente, die manuell erfasst wurden, zum Quantifizieren der Qualität der verwendeten Texterkennung und zum Vergleichen


## Tesseract kompilieren auf Ubuntu

Nach mehreren Versuchen scheint es so, dass Tesseract nur mit der neusten Version aus SVN lauffähig ist (ausprobiert von Marian im Feb 2012). Einige dependencies müssen zuvor installiert werden:

    sudo apt-get install libleptonica-dev autoconf automake \
        libtool libpng12-dev libjpeg62-dev libtiff4-dev \
        zlib1g-dev subversion g++

Danach:

    svn checkout http://tesseract-ocr.googlecode.com/svn/trunk/ tesseract-ocr
    cd tesseract-ocr
    ./autogen.sh && ./configure && make && sudo make install
    cd ~/tesseract-ocr/
    tesseract phototest.tif phototest -l deu
    cat phototest.txt

Es werden einige nicht benötigte Sprachdateien installiert, die aus Platzgründen danach entfernt werden können.