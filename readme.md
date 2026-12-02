# QuizParty Arena – Interaktives Live-Quiz (Gruppe B)

**Autor:innen:** Amelie Dopplinger, Eva Fink, Mahmoud Ibrahim, Emily Nguyen

**Kurs:** Strukturierte Programmierung (BWI-BB-1-WS2026-STPRO-DE), FH Technikum Wien

## Projektbeschreibung

QuizParty Arena ist ein Mehrspieler-Quiz im Browser, ähnlich wie Kahoot.
Eine Person eröffnet als Spielleitung (Host) einen Raum, die anderen treten mit einem
6-stelligen Spielcode oder per QR-Code bei – auch mit dem Handy.
Alle bekommen gleichzeitig dieselbe Frage, wer schneller richtig antwortet, bekommt mehr Punkte.
Am Ende gibt es eine Siegerehrung mit Podest und Rangliste.

**Technik:** Node.js, Express, Socket.IO (Echtzeit-Kommunikation), npm-Paket `qrcode`.

## Starten in Visual Studio Code

1. Den Projektordner in VS Code öffnen (**Datei → Ordner öffnen…**).
2. Terminal öffnen (**Terminal → Neues Terminal**) und einmalig die Pakete installieren:
   ```
   npm install
   ```
3. Server starten:
   ```
   npm start
   ```
4. Im Browser **http://localhost:3000** öffnen.

> Wichtig: Die `index.html` **nicht** per Doppelklick oder mit „Live Server“ öffnen.
> Das Quiz braucht den Node-Server, sonst bleibt es beim Startbildschirm hängen.

## Mit mehreren Spielern testen

- Am selben Computer: einen zweiten Browser-Tab (oder ein privates Fenster) mit
  http://localhost:3000 öffnen und mit dem Spielcode beitreten.
- Mit dem Handy: Handy und Computer müssen im selben WLAN sein. Den QR-Code im
  Warteraum scannen. Falls das nicht klappt, die Firewall für Node.js erlauben.

## Projektstruktur

| Datei | Inhalt |
|---|---|
| `server.js` | Server, Spiellogik, Räume, Punkte |
| `readData.js` | liest die Fragen aus `quizData.json` |
| `quizData.json` | Fragen (`correct` = Index der richtigen Antwort, beginnt bei 0) |
| `public/index.html` | Webseite inkl. Client-Code (HTML, CSS, JavaScript) |
| `public/*.png` | Meme-Bilder für das Feedback nach jeder Antwort |
| `features.md` | Liste aller Funktionen |
| `agents.md` | Anleitung für KI-Coding-Agenten |
