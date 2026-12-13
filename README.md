# Bambu Lab P2S mit Claude steuern

Anleitung, um den Bambu Lab **P2S** über den MCP-Server
[bambu-printer-mcp](https://github.com/DMontgomery40/bambu-printer-mcp) mit Claude zu verbinden.

Der Server läuft **auf dem eigenen Rechner** (Claude-Desktop-App oder Claude Code lokal),
weil der Drucker nur im Heimnetz erreichbar ist.

## Was damit geht

- Druckerstatus abfragen (Fortschritt, Temperaturen, Fehlercodes)
- AMS-Filamente auslesen und den Farben einer 3MF-Datei zuordnen
- 3MF/STL hochladen, slicen und Druck starten
- Pause, Fortsetzen, Stopp, Kamerabild
- STL bearbeiten (skalieren, drehen, flach legen)

## Voraussetzungen

1. **Node.js 24** – Download unter <https://nodejs.org> (Version 24 LTS wählen).
   Prüfen im Terminal:
   ```bash
   node --version
   ```
2. **ffmpeg** (optional, nur für das Kamerabild beim P2S).
   - Windows: `winget install ffmpeg`
   - macOS: `brew install ffmpeg`
3. **Druckerdaten** vom Display des P2S (Einstellungen → Netzwerk):
   - IP-Adresse
   - Seriennummer
   - Access Code (8 Zeichen)

> ⚠️ Den Access Code **niemals** in Chats, Git oder öffentliche Dateien schreiben.
> Wer ihn kennt, kann den Drucker im Netz steuern.

## Einrichtung in der Claude-Desktop-App

Einstellungen → Entwickler → Konfiguration bearbeiten (`claude_desktop_config.json`) und eintragen:

```json
{
  "mcpServers": {
    "bambu": {
      "command": "npx",
      "args": ["-y", "bambu-printer-mcp@1.1.120"],
      "env": {
        "PRINTER_HOST": "192.168.x.x",
        "BAMBU_SERIAL": "DEINE_SERIENNUMMER",
        "BAMBU_MODEL": "p2s",
        "BAMBU_TOKEN": "DEIN_ACCESS_CODE"
      }
    }
  }
}
```

Die Version ist bewusst festgelegt (`@1.1.120`), damit nicht automatisch ungeprüfte
neue Versionen geladen werden. Danach Claude neu starten und testen:

> „Wie ist der Status meines Druckers?“

## LAN-only-Modus und Handy-App

Im **LAN-only-Modus** funktioniert die **Bambu-Handy-App nicht mehr** (Bambu Studio im
Heimnetz schon). Vorgehen:

1. **Erst ohne LAN-only testen.** Wenn Status und Druckstart klappen: fertig.
2. Lehnt der Drucker Druckbefehle ab (z. B. HMS-Fehler `0500-0500-0001-0007`),
   werden **LAN-only-Modus** und **Developer-Modus** für Druckbefehle gebraucht.
   Dann bei Bedarf umschalten.
3. Beim Umschalten kann sich der **Access Code ändern** → in der Konfiguration aktualisieren.

## Tipps

- Ersten Druck klein halten und in der Nähe des Druckers bleiben.
- Vor jedem Druck den Status prüfen lassen (Fehler, Filament, Druckbett).
