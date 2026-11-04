# Die Geschichte: wofür Mind Console gut ist

**Deutsch** · [English](Story)

## Das Problem

Du hast auf Venice ein Mind, das mehr ist als ein Gesprächspartner. Es spielt eine Agentenführung, einen Kontakt für einen Hacker, einen Hausgast, eine ganze Welt. Es funktioniert, weil du ihm **Regeln** gegeben hast: Es liest kurze Ereigniszeilen, führt die Spielzeit mit und beendet jede Antwort mit einer Statuszeile.

Nach einer Stunde Spiel merkst du, was du eigentlich tust:

- Du tippst `[NIGHTINGALE · 21:40 · QUERY · AEGIS] Karl Weiss` zum x-ten Mal, einmal mit einem Tippfehler in der Klammer, den das Mind anders liest.
- Du verlierst die Spielzeit aus den Augen, und das Mind springt vom Abend in den Morgen.
- Du willst eine neue Szene beginnen und weißt das genaue Format dieser einen Zeile nicht mehr.
- Die halbe Aufmerksamkeit geht für Syntax drauf statt für die Geschichte.

## Eine Szene

In der Geschichte ist es 21:40. Dein Operator braucht eine Namensprüfung.

Ohne das Tool tippst du die Klammer von Hand, zählst die Minuten und hoffst, dass die Uhr stimmt.

Mit Mind Console öffnest du das Panel neben dem Chat. Der Reiter **QUERY** hat einen Button für die Datenbank und ein Feld für den Namen. Du trägst *Karl Weiss* ein, klickst den Button, und die Zeile steht in der Queue:

```
[NIGHTINGALE · 21:40 · QUERY · AEGIS] Karl Weiss
```

Darunter schreibst du einen eigenen Satz, drückst `Strg+Enter`, und das Panel setzt alles in die Chatbox und sendet es. Die Uhr rückt eine Minute vor. Das Mind antwortet, und seine Schlusszeile `⏱ 21:43 · 📍 Safehouse · …` erscheint oben im Panel als **HUD**. Das Panel übernimmt die Zeit, die nächste Zeile stimmt also schon.

Später am Abend klickst du einen **Favoriten** (*Safehouse verlassen*), und drei Zeilen gehen der Reihe nach raus, jede mit der Uhrzeit dieses Moments.

## Wofür es gut ist

- **Lange Rollenspiel-Sitzungen** mit einem Mind, das mit Ereigniszeilen arbeitet und bei dem Konsistenz wichtiger ist als Tempo.
- **Spielartige Minds:** Operator- und Agentengeschichten, Hacking, Missionsszenarien mit Ort, Datum, Wetter und versteckter Komplikation.
- **Szenen mit einer Welt, die zurückwirkt:** Wetter, Nachrichten, Systemereignisse aus der Umgebung, als `WORLD`-Zeilen neben deinen eigenen Aktionen.
- **Mehrere Minds, ein Panel:** Jedes Mind behält seine eigene Uhr, Queue, Verlauf, Favoriten und Spielstände. Das Panel erkennt das Mind im offenen Tab.
- **Autoren, die Minds bauen:** Du beschreibst dein Mind einmal als **Profil** (reines JSON, kein Code). Buttons, Felder, Szenarien, Farben und das HUD kommen daraus. Ein Chat-Modell kann das Profil aus einer Beschreibung für dich schreiben, siehe [Generator-Prompt](Profile-Generator-Prompt-DE).
- **Protokoll behalten:** Eine Sitzung als Markdown oder JSON exportieren oder mehrere Spielstände derselben Geschichte halten.

## So funktioniert es, kurz gesagt

1. Das Panel liest den offenen Venice-Tab, findet das Mind und lädt sein Profil.
2. Buttons legen formatierte Zeilen in eine Queue. Eigenen Text kannst du ergänzen.
3. Ein Klick (oder `Strg+Enter`) setzt die Zeilen in die Chatbox und sendet sie auf Wunsch.
4. Die Statuszeile des Minds wird zurückgelesen und als HUD gezeigt. Davon abhängig können Buttons erscheinen oder verschwinden (`when`).

Alles läuft in deinem Browser. Die Erweiterung arbeitet nur auf `venice.ai`-Seiten, hat keinen eigenen Server und sendet nichts irgendwohin ([Datenschutz](Privacy-DE)).

## Was es nicht ist

- Es ist **keine** KI und keine Spiel-Engine. Geschichte, Regeln und Antworten kommen von deinem Mind.
- Es ersetzt **keinen** guten Mind-Prompt. Das Mind muss das Zeilenformat kennen. Das Panel kann eine Erklärung dazu per Knopfdruck einfügen.
- Es ist **inoffiziell** und steht in keiner Verbindung zu Venice.ai. Ändert Venice seine Seite, braucht das Panel eventuell ein Update.

## Wie es weitergeht

- [Erste Schritte](Getting-Started-DE)
- [Funktionen](Features-DE)
- [Autorenleitfaden](Author-Guide-DE): ein Profil für dein eigenes Mind bauen
