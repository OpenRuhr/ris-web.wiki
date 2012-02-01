Dies ist eine Sammlung von SQL-Statements, die man immer wieder mal gebrauchen könnte.

### Anzahl der PDF-Seiten

Ermittelt die Anzahl der PDF-Seiten aus den Daten in _attachments_ und _attachment_thumbnails_.

    SELECT SUM(t1.numpages) FROM (
        SELECT (MAX(page)+1) AS numpages
        FROM attachments a
        LEFT JOIN attachment_thumbnails t ON a.attachment_id=t.attachment_id
        WHERE attachment_mimetype="application/pdf" and height=300
        GROUP BY a.attachment_id
    ) t1
