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

## Bedingte Buttons
Profile können Reiter, Blöcke und Buttons abhängig von den HUD-Werten ein- und ausblenden. Siehe [Profil-Format](Profile-Format-DE#bedingungen-when).

## Profil-Editor
Unter **PROFILE** gibt es **NEUES PROFIL (EDITOR)**, **BEARB.** für eigene und **KOPIE** für eingebaute Profile.
- Fehler erscheinen beim Tippen; ein JSON-Syntaxfehler zeigt Zeile und Spalte, ein Klick springt dorthin.
- **VORSCHAU** zeigt den Entwurf im Panel, ohne etwas zu speichern.
- **SPEICHERN** legt ihn als eigenes Profil ab.
- Eine Kopie eines eingebauten Profils passt noch zu keinem Mind: `mindIds` oder `titleMatch` setzen oder sie im Panel einem Mind zuordnen.
