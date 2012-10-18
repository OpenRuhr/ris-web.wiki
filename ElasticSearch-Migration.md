Hier werden Spezifikationen zur geplanten Migration von Solr und MySQL zu ElasticSearch gesammelt.

## Schema

### Sitzung (`session`)

Hier werden die Inhalte der MySQL-Tabellen `sessions`, `agendaitems`, `sessions2attachments`, `agendaitems2attachments`, `agendaitems2requests`, `agendaitems2submissions`, `attendance` abgelegt.

### Person (`person`)

Inhalte der Tabelle `people`.

### Gremium (`committee`)

Inhalte der Tabelle `committees`.

### Dokumente (`document`)

Daten der Tabellen `attachments`, `attachment_exclusions`, `attachment_thumbnails`, `requests`, `requests2attachments`, `submissions`, `submissions2attachments`