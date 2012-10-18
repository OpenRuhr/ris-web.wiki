Hier werden Spezifikationen zur geplanten Migration von Solr und MySQL zu ElasticSearch gesammelt.

# Schema

## Sitzung (`session`)

Hier werden die Inhalte der MySQL-Tabellen `sessions`, `agendaitems`, `sessions2attachments`, `agendaitems2attachments`, `agendaitems2requests`, `agendaitems2submissions`, `attendance` abgelegt.

    {
        'reference': 'BV7/0025/2012',
        'numeric_id': 9073,
        'date': '2012-02-28',
        'time_start': '17:00:00',
        'time_end': '20:50:00',
        'address': 'Bezirksrathaus Porz, Matthias-Chlasta Saal (Raum 311), Friedrich-Ebert-Ufer 64 - 70, 51143 Köln',
        'title': 'Sitzung 28. Februar 2012, Bezirksvertretung 7 (Porz)',
        'description': 'Sitzung der Bezirksvertretung Porz',
        'committee': {
            'id': 26,
            'title': 'Bezirksvertretung 7 (Porz)',
        },
        'attendants': [
            {
                'id': 168,
                'name': 'Christian Joisten',
                'function': 'Fraktionsvorsitzender in der Bezirksvertretung',
                'organisation': 'SPD'
            }
        ],
        'agendaitems': [
            {
                'id': 121039,
                'public': true,
                'identifier': '6.1.10',
                'title': 'Antrag der SPD-Fraktion: Sachstandsbericht Ausbau Frankfurter Straße',
                'result': 'BESCHLOSSEN_UNVERAENDERT'
            }
        ]
    }

## Person (`person`)

Inhalte der Tabelle `people`.

## Gremium (`committee`)

Inhalte der Tabelle `committees`.

## Dokumente (`document`)

Daten der Tabellen `attachments`, `attachment_exclusions`, `attachment_thumbnails`, `requests`, `requests2attachments`, `submissions`, `submissions2attachments`