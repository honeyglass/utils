# Sicherheit

utils folgt den gemeinsamen Regeln der Organisation honeyglass gegen Supply-Chain-Angriffe; sie
stehen in der [SECURITY.de.md von honeyglass/actions](https://github.com/honeyglass/actions/blob/main/SECURITY.de.md).

## Eine Schwachstelle melden

Öffne für eine Schwachstelle kein Issue. Melde sie privat, über
[das Formular dieses Repositorys](https://github.com/honeyglass/utils/security/advisories/new).
Bis der Fix veröffentlicht ist, sehen nur du und die Leute, die das Repository pflegen, die Meldung.

## Was utils ergänzt

| Regel | Schützt vor | Gesetzt in |
| :--- | :--- | :--- |
| Das Paket hat keine Abhängigkeiten, nur Werkzeuge für seine Entwicklung | einem Paket in deinem Baum, das du nie ausgewählt hast | `package.json` |
| `pnpm test` scheitert, wenn das committete `dist/ts/` von einem frischen Build von `ts/` abweicht | Code in `dist/`, den dein Projekt ausführt, der aber nicht im Quellcode steht, den ein Reviewer liest | `package.json`, Skript `test` |
| `pnpm test` scheitert, wenn das Repository eine `.gitattributes`-Datei versioniert | einem Download von GitHub, dessen Dateien von denen im Repository abweichen | `package.json`, Skript `test` |

## Bevor du installierst

utils liegt nicht auf npm. Installiere es von GitHub, festgelegt auf einen vollen Commit-SHA mit 40
Zeichen von `main`, wie die [README](README.md#installation) zeigt: Ein Branch oder ein Tag lässt
sich auf anderen Code verschieben, ein Commit-SHA nicht. Die beiden Prüfungen oben gelten für
Commits auf `main`; ein Admin der Organisation kann sie umgehen.
