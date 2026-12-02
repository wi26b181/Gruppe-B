# agents.md – Anleitung für KI-Coding-Agenten

Diese Datei erklärt KI-Agenten (z. B. Claude Code, GitHub Copilot, Cursor), wie sie in diesem Projekt arbeiten sollen.

## Projekt in einem Satz

Mehrspieler-Live-Quiz im Browser mit Node.js, Express und Socket.IO. Details: siehe `readme.md`, Funktionen: siehe `features.md`.

## Starten und Testen

- Pakete installieren: `npm install`
- Server starten: `npm start` → http://localhost:3000
- Es gibt keine automatischen Tests. Änderungen manuell testen: einen Raum als Host eröffnen, in einem zweiten Tab (oder privaten Fenster) beitreten und ein komplettes Spiel durchspielen.

## Wichtige Dateien

- `server.js` – gesamte Spiellogik (Räume, Fragen, Timer, Punkte, Rangliste)
- `public/index.html` – gesamte Oberfläche inkl. CSS und Client-JavaScript in einer Datei
- `quizData.json` – Fragen im Format `{ "text": "...", "answers": ["A","B","C","D"], "correct": 1 }` (`correct` beginnt bei 0)
- `readData.js` – liest `quizData.json` ein

## Regeln

1. **Sprache:** Alle Texte in der Oberfläche und alle Code-Kommentare auf Deutsch schreiben.
2. **Der Server entscheidet:** Punkte, richtige Antworten und der Spielablauf werden nur in `server.js` berechnet, nie im Browser.
3. **Socket-Events nicht umbenennen,** ohne Server und Client gemeinsam anzupassen. Verwendete Events:
   - Client → Server: `create-room`, `join-room`, `start-game`, `submit-answer`
   - Server → Client: `room-created`, `joined-room`, `players-updated`, `game-started`, `new-question`, `answer-result`, `question-finished`, `game-finished`, `error-message`
4. **Kleine Änderungen:** Nur das ändern, worum gebeten wurde. Keine neuen Frameworks (kein React o. Ä.) und keine neuen npm-Pakete ohne Rückfrage.
5. **Einfacher Code:** Das ist ein Projekt aus dem ersten Semester – lesbarer, gut kommentierter Code ist wichtiger als besonders kurzer Code.
6. **Keine Geheimnisse und kein `node_modules`** ins Repository einchecken.
7. Nach jeder Änderung prüfen, dass `npm start` ohne Fehler läuft und ein Spiel bis zur Siegerehrung funktioniert.
