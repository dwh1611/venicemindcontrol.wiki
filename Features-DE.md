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

## Vollbild-Konsole (v1.2)
**FULL PAGE** im Panel öffnet dieselbe Konsole in einem eigenen Browser-Tab. So arbeitest du in einem anderen Tab, während das Mind im Hintergrund läuft.
- Eine Tab-Auswahl bestimmt, welchen Mind-Tab die Konsole steuert.
- Ein mitlaufender, formatierter Chat zeigt die Antworten des Minds (Event-Zeilen als Chips, Statuszeile als Leiste). Das Layout wechselt zwischen Chat rechts und Chat unten; Schriftgröße und Trennerposition werden gemerkt.
- Eine Nachrichtenbox unter dem Chat sendet Text direkt an das Mind.

## Antworten vorlesen (v1.3)
Optionaler Abschnitt *ANTWORTEN VORLESEN*, standardmäßig aus. Neue, fertige Antworten werden mit den Stimmen deines Browsers gesprochen.
- Ein Profil kann jedem Mind und jeder Figur (`Name:`-Zeilen) eine eigene Stimme, Geschwindigkeit und Tonhöhe geben ([Profil-Format](Profile-Format-DE#sprachausgabe-speech-optional)). Beim Relay werden beide Minds beobachtet.
- Angeboten werden nur lokale Stimmen, außer du erlaubst Online-Stimmen; diese senden den Text an den Stimmen-Anbieter (siehe [Datenschutz](Privacy-DE)).
- Beim Einschalten werden vorhandene Antworten nicht gelesen. Statuszeilen, Links und Markdown-Zeichen werden übersprungen.

## Oberflächen-Zoom (v1.3)
**A−** und **A+** oben skalieren die ganze Konsole von 70 % bis 180 % in 10-%-Schritten; der Prozent-Button setzt auf 100 % zurück. Die Größe wird gemerkt und gilt im Seitenpanel und auf der Vollbild-Seite.

## Profil-Assistent (v1.3)
**PROFILE → PROFIL-ASSISTENT** lässt das Mind das Profil schreiben:
1. Das Mind im Formular beschreiben (Name, Sprachen, Worum es geht, Aktionen, Ereignisse, Statuswerte, Optik).
2. **AN MIND SENDEN** schreibt den Generator-Auftrag in den Chat des aktiven Venice-Tabs und sendet ihn. Am besten in einem neuen, leeren Chat. Die Mind-ID wird aus der Tab-Adresse gelesen.
3. Das Panel wartet, bis die Antwort des Minds fertig ist, nimmt das JSON heraus und öffnet den **Editor** mit einem Hinweis: prüfen, **VORSCHAU**, **SPEICHERN**. Bei Fehlern im JSON zeigt der Editor sie an.
4. Fehlt die Mind-ID oder steht nur der Platzhalter da, wird sie automatisch in `mindIds` ergänzt, auch wenn du JSON selbst in den Editor einfügst.
**EDITOR JETZT ÖFFNEN** überspringt das Warten und gibt einen leeren Editor zum Einfügen.

## Welt-Funktionen (v1.4)
Optional, im Profil festgelegt (siehe [Profil-Format](Profile-Format-DE#welt-v13)). Das Beispiel `mansion.profile.json` zeigt sie zusammen.
- **Orte und Reisen:** Ein *Gehe zu*-Block bietet nur die Nachbarorte an. Die Reisezeit stellt die Uhr und löst geplante Ereignisse aus. Ein Ort kann ein eigenes Farbschema (Panel und Chat-Seite) haben und optional Ambiente-Ton und -Bild, **standardmäßig aus**, mit Stumm-Taste und Lautstärkeregler.
- **Auswahl:** Nummerierte, gebuchstabte oder aufgezählte Optionen am Ende einer Antwort werden zu Schnellantwort-Buttons. Ohne Optionen wird nichts gezeigt.
- **Zustands-Check:** Weicht die Statuszeile des Minds vom Panel ab (Zahlen, Listen, Ort), erscheint eine Warnung mit **KORREKTUR SENDEN**, die nur eine Zeile einreiht.
- **Vorgeschlagene Änderungen:** Muster in der Antwort (zum Beispiel „du verlierst 3 LP“) werden zu Vorschlägen, die du mit einem Klick übernimmst. Nichts wird still angewendet.
- **Quests:** offen, aktiv, erledigt, gescheitert. Aktionen setzen sie, und sie steuern Bedingungen, Buttons und geplante Ereignisse.
- **Änderungslog und Rückgängig:** Jede Änderung einer Aktion wird protokolliert und lässt sich einzeln zurücknehmen. Eine eingereihte Zeile zu entfernen oder *LEEREN* nimmt ihre Änderungen zurück.
- **Neu würfeln:** Wiederholt die letzte Aktion mit neuem Wurf und ersetzt ihre Wirkungen und ihre eingereihte Zeile.
- **Senden zurück:** Setzt Warteschlange, Uhr, Verlauf und Zustand auf den Stand direkt vor dem letzten Senden zurück. Bereits gesendeter Text bleibt im Venice-Chat; eine Korrekturzeile lässt sich einfügen.
- **Zweig:** An einem Spielstand lädt er ihn und spielt unter neuem Namen weiter. Das Original bleibt unberührt.

## Bedingte Buttons
Profile können Reiter, Blöcke und Buttons abhängig von den HUD-Werten ein- und ausblenden. Siehe [Profil-Format](Profile-Format-DE#bedingungen-when).

## Profil-Editor
Unter **PROFILE** gibt es **NEUES PROFIL (EDITOR)**, **BEARB.** für eigene und **KOPIE** für eingebaute Profile.
- Fehler erscheinen beim Tippen; ein JSON-Syntaxfehler zeigt Zeile und Spalte, ein Klick springt dorthin.
- **VORSCHAU** zeigt den Entwurf im Panel, ohne etwas zu speichern.
- **SPEICHERN** legt ihn als eigenes Profil ab.
- Eine Kopie eines eingebauten Profils passt noch zu keinem Mind: `mindIds` oder `titleMatch` setzen oder sie im Panel einem Mind zuordnen.

## Beispielprofile
Fertige Profile zum Kopieren: minimal, houseguest, survival, netrunner, zwei Minds (Relay) ein Abenteuer mit allen v1.2-Regeln und ein Spukhaus mit den Welt-Funktionen aus v1.4. Siehe den [Ordner examples](https://github.com/dwh1611/venicemindcontrol/tree/main/examples).
