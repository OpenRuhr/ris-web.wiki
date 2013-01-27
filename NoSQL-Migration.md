Zum Liebäugeln mit einer Migrations der Datenbank zu einer NoSQL-Variante wie MongoDB oder ElasticSearch hier ein paar konzeptionelle Überlegungen. MondoDB ist der bevorzugte Speicher, ElasticSearch die bevorzugte Suchmaschine (solange MongoDB dies noch nicht beherrscht).

# Schema

## Vorlage/Drucksache (`submission`)

Dieser Objekttyp bzw. diese Collection sammeln die Inhalte der bisherigen Tabellen `submissions` sowie `requests` und der dazugehörigen `attachments`, `attachment_exclusions`, `attachment_thumbnails`, `requests2attachments` und `submissions2attachments`.

    {
        numeric_id: 20488,
        identifier: "5148/2009",
        date: "2009-12-07",
        submission_type: "Beschlussvorlage Rat / Hauptausschuss",
        subject: "Bestellung einer Schriftführerin und ihrer Stellvertreterin",
        attachments: [
            {
                numeric_id: 209443,
                role: "Beschlussvorlage Rat",
                mimetype: "application/pdf",
                filename: "5148_2009_Beschlussvorlage_Rat.pdf",
                size: 31589,
                sha1_checksum: "e7d06fab2587e83a62a85d7913e577739ca06674",
                content: "Vorlage-Nr. 5148/2009 Der Oberbürgermeister [...]",
                last_modified: "2009-12-09T13:21:56Z",
                thumbnails: [
                    {
                        filename: "209443-150-0.jpg",
                        page: 0,
                        width: 106,
                        height: 150
                    },
                    {
                        filename: "209443-150-1.jpg",
                        page: 1,
                        width: 106,
                        height: 150
                    },
                ]
            }
        ]
    }

## Sitzung (`session`)

Hier werden die Inhalte der MySQL-Tabellen `sessions`, `agendaitems`, `sessions2attachments`, `agendaitems2attachments`, `agendaitems2requests`, `agendaitems2submissions`, `attendance` abgelegt.

    {
        'identifier': 'BV7/0025/2012',
        'numeric_id': 9073,
        'date': {
            'start': '2012-02-28T17:00:00Z',
            'end': '2012-02-28T20:50:00Z'
        },
        'address': 'Bezirksrathaus Porz, Matthias-Chlasta Saal (Raum 311), Friedrich-Ebert-Ufer 64 - 70, 51143 Köln',
        'title': 'Sitzung 28. Februar 2012, Bezirksvertretung 7 (Porz)',
        'description': 'Sitzung der Bezirksvertretung Porz',
        'committee': {
            'numeric_id': 26,
            'title': 'Bezirksvertretung 7 (Porz)',
        },
        'attendants': [
            {
                'numeric_id': 168,
                'name': 'Christian Joisten',
                'function': 'Fraktionsvorsitzender in der Bezirksvertretung',
                'organisation': 'SPD'
            }
        ],
        'agendaitems': [
            {
                'numeric_id': 121039,
                'public': true,
                'identifier': '6.1.10',
                'title': 'Antrag der SPD-Fraktion: Sachstandsbericht Ausbau Frankfurter Straße',
                'result': 'BESCHLOSSEN_UNVERAENDERT',
                'documents': ['AN/0019/2012'],
                'attachments': [
                    {
                        'id': 350893,
                        'role': 'Abstimmung [PDF, 8 KB]'
                    }
                ]
            }
        ],
        'attachments': [
            {
                'numeric_id': 349093,
                'role': 'Einladung Bezirksbürgermeister [PDF, 53 KB]',
                'mimetype': 'application/pdf',
                'filename': 'Bezirksvertretung_7_(Porz)_28_Februar_2012_Einladung_Bezirksbuergermeister.pdf',
                'size': 54619,
                'sha1_checksum': '4f8d0d5819aa02b78b7813b0ef2890c4d9759aa8',
                'content': 'Der Bezirksbürgermeister [...]',
                'last_modified': '2012-03-19 14:47:25',
                'thumbnails': [
                    {
                        'page': '0',
                        'width': '150',
                        'height': '106',
                        'filename': '349093-150-0.jpg'
                    }
                ]
            }
        ]
    }

## Person (`person`)

Inhalte der Tabelle `people`.

    {
        'numeric_id': 112,
        'name': 'Katrin Barion',
        'organization': 'GRÜNE'
    }

## Gremium (`committee`)

Inhalte der Tabelle `committees`.

    {
        'numeric_id': 14,
        'title': 'Sportausschuss'
    }
