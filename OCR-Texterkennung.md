Dies ist eine Notizensammlung zum Thema OCR / Texterkennung in gescannten Dokumenten. Aktuell (Stand März 2012) ist bei Offenes Köln noch keine OCR im Einsatz. Es hat jedoch ein paar Versuche mit Tesseract-OCR gegeben, die vielversprechend sind.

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