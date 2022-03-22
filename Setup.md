## Virtuelle Umgebung

Installiere Python 3 von [hier](https://www.python.org/downloads/), falls du Python noch nicht installiert hast.

Als erstes muss eine virtuelle Umgebung erstellt werden:

    python -m venv .venv

### Mac

Erstelle den Ordner `.vscode` und darin die Datei `settings.json`. Die Datei sollte folgenden Inhalt haben:

    {
      "python.terminal.activateEnvInCurrentTerminal": true,
      "python.defaultInterpreterPath": "./.venv/bin/python",
      "files.associations": {
        "html": "jinja-html"
      }
    }

Öffne ein Terminal innerhalb von Visual Studio Code über `Terminal > Neues Terminal` und starte
die virtuelle Umgebung wie folgt:

    source ./.venv/bin/activate

### Windows

Erstelle den Ordner `.vscode` und darin die Datei `settings.json`. Die Datei sollte folgenden Inhalt haben:

    {
      "python.terminal.activateEnvInCurrentTerminal": true,
      "python.defaultInterpreterPath": "./.venv/Scripts/python",
      "files.associations": {
        "html": "jinja-html"
      }
    }

Öffne ein Terminal innerhalb von Visual Studio Code über `Terminal > Neues Terminal` und starte
die virtuelle Umgebung wie folgt:

    ./.venv/Scripts/Activate.ps1

Falls dieser Befehl nicht funktioniert, weil die Ausführung von Skripts deaktiviert ist, öffne das Programm 
Powershell als Administrator und gib folgenden Befehl ein:

    Set-ExecutionPolicy Unrestricted -Force

Starte danach Visual Studio Code neu und versuch nocheinmal die virtuelle Umgebung zu aktivieren.

### Installation der Dependencies

Sobald die virtuelle Umgebung aktiviert ist, installiere alle Dependencies mit

    pip install -r requirements.txt

## Datenbank Migrationen

Führe folgenden Befehl aus, um eine SQLite Datenbank zu erstellen, mit allen nötigen Feldern:

    flask db upgrade

## Server

Starte den Flask-Server mit 

    flask run