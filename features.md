# Features – QuizParty Arena

✅ = umgesetzt  ⬜ = geplant / noch nicht fertig

1. ✅ **Raum erstellen:** Die Spielleitung (Host) eröffnet mit einem Klick einen Quiz-Raum mit zufälligem 6-stelligem Spielcode (z. B. `A1B2C3`).
2. ✅ **Beitritt per Spielcode:** Mitspieler geben auf der Startseite den Code und ihren Spitznamen ein.
3. ✅ **Beitritt per QR-Code:** Im Warteraum wird ein QR-Code angezeigt (am Server erzeugt), der automatisch die WLAN-Adresse des Computers enthält – so können Handys direkt beitreten.
4. ✅ **Beitritt über mobiles Netz:** Optional kann eine Tunnel-URL (z. B. von `localtunnel`) eingetragen werden; der QR-Code wird dann auf diese Adresse umgestellt.
5. ✅ **Prüfung des Spitznamens:** Leere Namen und doppelte Namen im selben Raum werden abgelehnt.
6. ⬜ **Maskottchen-Auswahl:** Spieler können ein Emoji-Maskottchen auswählen. Die Auswahl funktioniert in der Oberfläche, wird aber noch nicht vom Server gespeichert und anderen Spielern angezeigt.
7. ✅ **Live-Warteraum:** Die Liste der Spieler aktualisiert sich in Echtzeit, sobald jemand beitritt oder geht.
8. ✅ **Nur der Host startet:** Nur die Spielleitung sieht den Start-Button und darf das Quiz starten. Nach dem Start kann niemand mehr beitreten.
9. ✅ **Fragerunde:** Pro Spiel werden 7 Multiple-Choice-Fragen mit je 4 Antworten gestellt, alle Spieler sehen die Frage gleichzeitig.
10. ✅ **Countdown-Timer:** Jede Frage hat 15 Sekunden Zeit, der Timer läuft sichtbar herunter.
11. ✅ **Punkte nach Geschwindigkeit:** Für eine richtige Antwort gibt es bis zu 1000 Punkte – je schneller, desto mehr.
12. ✅ **Eine Antwort pro Frage:** Nach dem Klick werden die Buttons gesperrt; der Server verhindert doppelte oder ungültige Antworten.
13. ✅ **Animiertes Meme-Feedback:** Nach jeder Antwort erscheint ein animiertes Meme – das Dab-Einhorn bei richtig, bei falsch ein zufälliges von drei Memes (Monster-Einhorn, Wolf im Regen, verpeiltes Einhorn).
14. ✅ **Automatisches Weiterschalten:** Die Frage endet, sobald alle geantwortet haben oder die Zeit abgelaufen ist; nach 2,5 Sekunden kommt automatisch die nächste Frage.
15. ✅ **Siegerehrung:** Am Ende zeigt ein Podest die Plätze 1 bis 3, darunter eine Rangliste aller Spieler mit Punkten.
16. ✅ **Verbindungsabbruch:** Verlässt ein Spieler das Spiel, wird die Liste aktualisiert und das Spiel läuft weiter. Verlässt der Host das Spiel, wird der Raum geschlossen und alle werden informiert.
17. ✅ **Aufräumen:** Räume werden 30 Sekunden nach Spielende automatisch gelöscht.
18. ✅ **Fragen leicht erweiterbar:** Alle Fragen liegen in `quizData.json` und können ohne Programmierkenntnisse ergänzt werden.
