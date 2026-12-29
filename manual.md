# Manual – So benutzt du QuizParty Arena

## 1. Server starten

1. Projektordner in VS Code öffnen.
2. Im Terminal einmalig `npm install` ausführen.
3. Mit `npm start` den Server starten. Im Terminal erscheint:
   `✅ Quiz Server läuft auf http://localhost:3000`
4. Im Browser **http://localhost:3000** öffnen.

## 2. Als Spielleitung (Host) einen Raum eröffnen

1. Optional oben links unter „Dein Spitzname“ einen Namen eingeben.
2. Rechts auf **„Raum als Host eröffnen 👑“** klicken.
3. Du landest im **Warteraum**. Dort siehst du:
   - den **6-stelligen Spielcode** (z. B. `A1B2C3`),
   - einen **QR-Code** zum Beitreten,
   - die Liste aller Spieler, die schon im Raum sind.

## 3. Als Spieler beitreten

**Variante A – mit Spielcode:**
1. http://localhost:3000 öffnen (auf einem anderen Gerät oder in einem zweiten Browser-Tab).
2. Spielcode und Spitznamen eingeben, optional ein Maskottchen wählen.
3. Auf **„Jetzt Beitreten ➔“** klicken.

**Variante B – mit QR-Code:**
1. Mit der Handy-Kamera den QR-Code im Warteraum scannen.
2. Der Spielcode ist dann schon ausgefüllt – nur noch Spitznamen eingeben und beitreten.
3. Handy und Computer müssen dafür im **selben WLAN** sein.

**Ohne WLAN (mobiles Netz):** Im Warteraum eine Tunnel-URL eintragen (z. B. von `npx localtunnel --port 3000`) und auf **„QR-Code Update“** klicken.

Mögliche Fehlermeldungen:
- „Dieser Spielcode existiert nicht.“ → Code prüfen.
- „Dieser Username ist bereits vergeben.“ → anderen Namen wählen.
- „Das Quiz hat bereits begonnen.“ → Beitritt ist nur vor dem Start möglich.

## 4. Quiz starten

Nur die Spielleitung sieht den Button **„🚀 QUIZ JETZT STARTEN“**. Ein Klick startet das Spiel für alle gleichzeitig.

## 5. Fragen beantworten

- Es gibt **7 Fragen** mit je **4 Antworten** (farbige Buttons).
- Für jede Frage hast du **15 Sekunden** (Timer oben).
- Klicke auf eine Antwort – du kannst pro Frage **nur einmal** antworten.
- Danach erscheint ein **Meme**: das Dab-Einhorn bei richtig, ein zufälliges anderes Meme bei falsch.
- **Punkte:** Bis zu 1000 Punkte pro richtiger Antwort – je schneller, desto mehr. Falsche Antworten geben 0 Punkte.
- Die nächste Frage kommt automatisch, sobald alle geantwortet haben oder die Zeit abgelaufen ist.

## 6. Siegerehrung

Nach der letzten Frage siehst du:
- ein **Podest** mit Platz 1, 2 und 3,
- darunter die **Rangliste** aller Spieler mit Punkten.

Mit **„🔄 Neues Spiel starten“** kommst du zurück zur Startseite.

## 7. Gut zu wissen

- Schließt die Spielleitung das Fenster, wird das Spiel für alle beendet.
- Schließt ein Spieler das Fenster, läuft das Spiel für die anderen weiter.
- Server beenden: im Terminal **Strg + C** drücken.
