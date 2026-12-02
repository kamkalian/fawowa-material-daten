# Materialdatenbank für Fahrradwagen Community – Daten

Offene Daten der **Materialdatenbank für Fahrradwagen Community**: Baustoffe für den Fahrradwohnwagen-Bau mit
Flächengewicht, Stärke, Wärmewerten, Herstellern und Bezugsquellen.

- **Datenbank ansehen:** <https://materials.fawowa-tools.de> (Deutsch und Englisch)
- **Fehler melden oder Material vorschlagen:** über die Schaltflächen auf der Seite
- **Programm (Code):** <https://github.com/kamkalian/fawowa-material-table>

## Inhalt

```
kategorien.json                  Kategorien (Holz, Metall, Schaum und Dämmung, …)
eigenschaften.json               Eigenschaften mit Einheiten und Auswahlmöglichkeiten
materialien/<name>-<id>.json     eine Datei je Material
unterstuetzer.json               Unterstützer, die der Nennung zugestimmt haben (ohne Beträge)
```

Jedes Material hat einen `status`: `veroeffentlicht` (auf der Seite sichtbar) oder `entwurf` (noch nicht freigegeben).
Werte mit dem Vermerk `ungeprüft` stammen aus Angaben von Mitgliedern oder Herstellern und sind noch nicht
nachgemessen. Das Datenformat steht in [docs/DATEN.md](https://github.com/kamkalian/fawowa-material-table/blob/main/docs/DATEN.md).

Die Änderungen kommen überwiegend vom Server der Datenbank (jeder Commit beschreibt die Änderung). Du kannst auch
einen Pull Request mit Korrekturen oder neuen Materialien stellen.

## Lizenz

Die Daten stehen unter der Lizenz **[Creative Commons Namensnennung 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.de)**,
siehe [LICENSE](LICENSE). Du darfst sie frei nutzen, weitergeben und verändern, auch kommerziell, wenn du den Urheber nennst.

**Namensnennung:** „Materialdatenbank Fahrradwagen Community, Kurm Industries“, mit einem Link auf <https://materials.fawowa-tools.de>.

---

## English

Open data of the **Materials database for the bicycle caravan community**: building materials for bicycle caravans with
area weight, thickness, thermal values, manufacturers and sources. Browse it at <https://materials.fawowa-tools.de>.
One JSON file per material in `materialien/`; entries marked `ungeprüft` (unverified) are not yet measured.
Licensed under **CC BY 4.0**, see [LICENSE](LICENSE). Attribution: "Materialdatenbank Fahrradwagen Community, Kurm Industries"
with a link to <https://materials.fawowa-tools.de>.
