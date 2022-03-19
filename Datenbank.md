Beim Entwickler läuft lokal eine SQLite Datenbank. Jedesmal, wenn das Datenbankmodell geändert wird, wird dafür eine Datei im [Migration Ordner](https://github.com/Kanti-SH-Freifach-Informatik/unnamed-project/tree/main/migrations/versions) erstellt. Somit können Änderungen auf anderen Computern einfach nachvollzogen werden. 

## Erstellen einer Migration

Eine neue Migrationsdatei wird mit dem Befehl `flask db migrate` erstellt. Die Migration sollte vorher noch überprüft werden, ob sie korrekt und vollständig ist.

## Übernehmen von Migrationen

Neue Migrationen werden mit `flask db upgrade` durchgeführt.

## Rückgängigmachen von Migrationen

Migrationen können mit `flask db downgrade` wieder rückgängig gemacht werden.

## Vollständige Dokumentation

Siehe [Flask-Migrate](https://flask-migrate.readthedocs.io/en/latest/)