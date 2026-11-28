# noScribe Docker

Audio-Dateien lokal transkribieren mit [noScribe](https://github.com/kaixxx/noScribe), ohne die Anwendung selbst installieren zu müssen.

Dieses Repository enthält eine schlanke Docker-Compose-Konfiguration für das offizielle Image `ghcr.io/kaixxx/noscribe`. Die Transkription läuft vollständig auf dem eigenen Rechner, die Audio-Dateien verlassen ihn also nicht.

## Voraussetzungen

Benötigt wird eine funktionierende Docker-Umgebung inklusive Docker Compose. Auf macOS geht das z. B. mit Homebrew:

```bash
brew install --cask docker
```

## Verwendung

1. Audio-Datei in den Ordner `data` kopieren.
2. Container mit Verweis auf die Datei starten:

   ```bash
   INPUT=interview.mp3 docker compose run --rm noscribe
   ```

3. Das fertige Transkript liegt anschließend ebenfalls im Ordner `data` (standardmäßig als `transkript.html`).

> [!TIP]
> Wer dauerhaft andere Einstellungen braucht, kann die Werte in einer `.env`-Datei hinterlegen oder eine [`compose.override.yaml`](https://docs.docker.com/compose/how-tos/multiple-compose-files/merge/) anlegen.

## Lizenz

Copyright (c) 2026 Niclas Spreng

Lizenziert unter der [MIT License](LICENSE).
