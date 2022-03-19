## MVC Pattern

Das Projekt ist nach dem MVC Pattern aufgebaut, siehe [hier](https://www.datenbanken-verstehen.de/lexikon/model-view-controller-pattern/).

In unserem Fall sieht das wie folgt aus:

### Model

Die Models befinden sich im `models` Ordner. Sie repräsentieren Tabellen auf der Datenbank und definieren, die Logik für diese Modelle.

### View

Die Views befinden sich im `templates` Ordner. Es handelt sich dabei hauptsächlich um HTML-Dateien, die die Darstellung der einzelnen Seiten enthalten.

### Controller

Die Controller befinden sich im `controllers` Ordner. Sie enthalten die Methoden, die für spezifische Routen aufgerufen werden. Die Routen werden in Dateien im `routes` Ordner registriert.

## Weitere Ordner

### Migrations

Der Ordner `migrations` enthält die Migrationen. Siehe [Datenbank](https://github.com/Kanti-SH-Freifach-Informatik/unnamed-project/wiki/Datenbank)