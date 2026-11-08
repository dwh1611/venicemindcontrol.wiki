# Funktionen

**Deutsch** · [English](Features)

## Tastenkürzel
Die ersten neun sichtbaren Buttons des offenen Reiters zeigen eine Ziffer.

| Tasten | Aktion |
|---|---|
| `Strg/Cmd+Enter` | Senden |
| `Alt+1…9` | Nummerierten Button drücken |
| `Alt+←` / `Alt+→` | Vorheriger / nächster Reiter |
| `Alt+Z` | Letzte Zeile der Queue entfernen |
| `Alt+X` | Queue leeren |
| `Alt+F` | Verlauf durchsuchen |
| `Alt+T` | Uhr fokussieren |

Die Kürzel funktionieren, wenn das Panel den Fokus hat.

## Favoriten
Queue füllen, Namen eingeben und **★ QUEUE SPEICHERN** klicken. Der Favorit erscheint über den Reitern, und ein Klick reiht alle Zeilen mit der **aktuellen** Spielzeit wieder ein. Mit **FAV** an einem Verlaufseintrag wird dieser zum Favoriten.

## Verlauf
Suchfeld, Anpinnen (★) hält Einträge oben, dazu die letzten 100 gesendeten Texte plus alle angepinnten. **UNGEPINNTE LEEREN** entfernt den Rest.

## Sitzungs-Export
**EXPORT .md** schreibt ein lesbares Protokoll, **EXPORT .json** eine Datendatei mit Verlauf, Queue, Uhr, HUD-Stand und Favoriten.

## Spielstände
Benannte Stände von Uhr, Queue und Verlauf pro Mind. Laden ersetzt den aktuellen Stand; der vorherige wird zuvor als Stand „⟲ vor dem Laden“ gesichert.

## Relay zwischen zwei Minds
Zwei Mind-Chats in zwei Tabs öffnen, einen Tab anklicken und ihn als **A** wählen (Button *AKTIVEN TAB NUTZEN*), dann den anderen als **B**. **A → B** kopiert die letzte Antwort von A in die Chatbox von B, **B → A** umgekehrt.
- Die Zeile wird mit dem Profil des **empfangenden** Minds gebaut: `[PRÄFIX · HH:MM · RELAY · Absender] Antwort`. Ein Profil kann `kind` und `who` über das optionale Feld `relay` festlegen ([Profil-Format](Profile-Format-DE#relay-relay-optional)).
- Die `⏱`-Statuszeile fällt standardmäßig weg.
- Die Zeile wird nur **eingefügt**. Senden ist ein eigener Schalter, standardmäßig aus.
- Dieselbe Antwort zweimal weiterzugeben braucht einen zweiten Klick, damit nichts versehentlich doppelt gesendet wird.

## Auto-Forward
Optional, im Bereich Relay. Das Panel beobachtet beide Tabs und gibt jede **neue, fertige** Antwort selbstständig weiter, **ersetzt** den Inhalt der Chatbox und sendet.
- Richtung: A → B, B → A oder hin und her.
- *Max. Weitergaben* (Standard 5) und *Antwort fertig nach* (Standard 4 s): Eine Antwort gilt als fertig, wenn sie so lange unverändert bleibt. Platzhalter wie „Loading“ oder „Thinking“ werden nie weitergegeben.
- Antworten, die beim Start schon in den Chats stehen, werden nicht weitergegeben. Die erste Nachricht schickst du selbst in einem Tab.
- Oben bleibt eine rote **STOPP**-Leiste, solange es läuft. Es stoppt außerdem von selbst bei der Höchstzahl, wenn ein Tab geschlossen oder neu zugeordnet wird und nach 3 Minuten ohne neue Antwort.
- Das Panel muss offen bleiben, und Chrome kann Tabs im Hintergrund bremsen.

## Regeln im Panel (v1.2)
Optional, im Profil deklariert (siehe [Profil-Format](Profile-Format-DE#regeln-im-panel-v12)):
- **Würfel und Zufallstabellen:** `roll` mit Modifikator und Zielwert, gewichtete Tabellen, Wurfliste und Seed für wiederholbare Würfe.
- **Geplante Ereignisse:** `at`/`in`/`daily` werden eingereiht, wenn die Spielzeit sie passiert. Sie werden nie automatisch gesendet.
- **Spielzustand:** Zahl- und Listenvariablen, von Aktionen geändert, mit Grenzen. Eine Zustandszeile wird an Nachrichten angehängt (abschaltbar). Sichtbar in HUD, Spielständen und Export.
- **Buttons aus Listen:** `itemsFrom` baut Buttons aus einer Variable oder einer Liste der Statuszeile.

## Bedingte Buttons
Profile können Reiter, Blöcke und Buttons abhängig von den HUD-Werten ein- und ausblenden. Siehe [Profil-Format](Profile-Format-DE#bedingungen-when).

## Profil-Editor
Unter **PROFILE** gibt es **NEUES PROFIL (EDITOR)**, **BEARB.** für eigene und **KOPIE** für eingebaute Profile.
- Fehler erscheinen beim Tippen; ein JSON-Syntaxfehler zeigt Zeile und Spalte, ein Klick springt dorthin.
- **VORSCHAU** zeigt den Entwurf im Panel, ohne etwas zu speichern.
- **SPEICHERN** legt ihn als eigenes Profil ab.
- Eine Kopie eines eingebauten Profils passt noch zu keinem Mind: `mindIds` oder `titleMatch` setzen oder sie im Panel einem Mind zuordnen.

## Beispielprofile
Fertige Profile zum Kopieren: minimal, houseguest, survival, netrunner, zwei Minds (Relay) und ein Abenteuer mit allen v1.2-Regeln. Siehe den [Ordner examples](https://github.com/dwh1611/venicemindcontrol/tree/main/examples).
