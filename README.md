# 📨 RemindMe-Links

Kleine Seite für RemindMe (GitHub Pages, Zweig `main`, Ordner `/`). Damit lässt sich in RemindMe eine Aufgabe oder
Liste per Link verschicken, zum Beispiel über WhatsApp.

- **Der Inhalt steckt allein im Link hinter dem „#“.** Diesen Teil schickt ein Browser nie an den Server, GitHub sieht
  ihn also nicht. Hier wird nichts gespeichert.
- Die Seite lädt nichts von außen: keine Schriften, kein Zähler, keine Werbung.
- Wer RemindMe hat, landet beim Antippen direkt in der App. Ohne RemindMe lässt sich alles lesen oder als Text kopieren.

| Datei | Zweck |
|---|---|
| `r/index.html` | Zeigt den Link an (Lesen, Kopieren, In RemindMe übernehmen) |
| `index.html` | Kurzer Hinweis, was hier liegt |
| `.well-known/assetlinks.json` | Erlaubt RemindMe, die Links direkt zu öffnen (Fingerabdruck des Signaturschlüssels) |
| `.nojekyll` | Damit GitHub Pages den Ordner `.well-known` mit veröffentlicht |

Die Vorlage liegt im RemindMe-Repo unter `tools/link-seite/` und wird dort gleich gehalten. Beschreibung und
Link-Format: `docs/link-seite.md` im RemindMe-Repo.
