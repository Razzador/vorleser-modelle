# Vorleser-Modelle

Eine dauerhafte Kopie der Sprachmodelle und Stimmen, auf die die Vorleser-App
sich verlässt. **Hier wird nichts entwickelt** — hier wird aufbewahrt.

## Wozu

Nicht gegen Verfälschung: Jede Adresse in `quellen.json` ist auf einen Commit
festgeschrieben, und ein Commit bei Hugging Face ist unveränderlich. Wer das
Quell-Repository morgen ändert, ändert nicht, was wir laden.

Sondern **gegen Verschwinden**. Das ist kein ausgedachtes Risiko: Das
ONNX-Werkzeug, das Kyutai in ihrer eigenen README als Community-Umsetzung
verlinkt (`KevinAHM/pocket-tts-onnx-export`), antwortet heute mit 404. Dateien
können denselben Weg gehen. Was hier als Anhang einer Veröffentlichung liegt,
kann niemand mehr löschen.

## Was hier liegt

| | Woher | Lizenz |
|---|---|---|
| Sprachmodelle Deutsch und Englisch, ONNX | `KevinAHM/pocket-tts-onnx`, Commit `58a6d00c` | CC BY 4.0 |
| Je 27 fertige Stimmzustände für beide Sprachen | `kyutai/pocket-tts-without-voice-cloning`, Commit `a7056f50` | CC BY 4.0 |

Der Ablauf `spiegeln.yml` holt sie, rechnet SHA-256 je Datei und legt alles als
Anhänge einer Veröffentlichung ab. Bei jedem weiteren Lauf vergleicht er gegen
den vorigen Spiegel und schlägt Alarm, wenn sich etwas geändert hat.

### Das deutsche Modell wird hier gebaut

`umbau-deutsch.yml` setzt Kyutais deutsche Gewichte vom 1.10.2026 in die
ONNX-Graphen des April-Exports — aus öffentlichen Quellen, ohne jedes Geheimnis.
Nötig ist das, weil der verbreitete deutsche Export die **alten** Gewichte trägt
und zu Kyutais heutigen Stimmdateien nicht passt; heraus käme Kauderwelsch.

**Erst messen, dann ablegen:** Am Ende spricht der App-Kern mit dem echten
Jürgen-Profil, Whisper hört zu, und unter 70 % erkannter Wörter wird nichts
veröffentlicht. Der Ablauf ist in zwei Aufträge geteilt — der erste führt
fremden Code aus (den App-Kern) und hat deshalb **keine Rechte**, der zweite legt
nur ab und fasst keinen fremden Code an.

### Was hier NICHT liegt

Die **Stimm-Encoder-Gewichte** von Kyutai — die liegen hinter einer Zustimmung
(`kyutai/pocket-tts`) und werden hier nicht weitergegeben. Zum Klonen genügt
KevinAHMs Encoder, der hier liegt und frei ist.

Und **die übrigen Sprachen** (Französisch, Spanisch, Italienisch, Portugiesisch,
Niederländisch und die Community-Modelle). Sie kommen noch von ihrer Quelle. Wer
eine davon aufnimmt, trägt sie in `quellen.json` ein — und, wenn die App sie
prüfen soll, ihre Summen in `Pruefsummen.kt` der App.

## Herkunft und Rechte

Alles hier steht unter **CC BY 4.0** und darf genutzt werden, auch kommerziell,
solange die Quelle genannt wird. Diese Nennung ist:

- **Pocket TTS** von [Kyutai](https://kyutai.org) — die Modellgewichte, CC BY 4.0.
  Projekt: <https://github.com/kyutai-labs/pocket-tts> (Code: MIT).
- **ONNX-Umwandlung** von [KevinAHM](https://huggingface.co/KevinAHM/pocket-tts-onnx),
  CC BY 4.0.
- **Stimmen** aus [`kyutai/tts-voices`](https://huggingface.co/kyutai/tts-voices);
  das Recht hängt dort am Herkunftsordner: `voice-donations` und `voice-zero`
  sind CC0, `vctk` und `alba-mackenna` CC BY 4.0, `ears` und `expresso` sind
  CC BY-NC und damit **nicht** kommerziell nutzbar. Die sprachenreinen Stimmen
  (estelle, giovanni, lola, juergen, rafael, daan) tragen keine dokumentierte
  Herkunft und gelten deshalb als ungeklärt.

**Änderungen gegenüber den Quellen:** An den hier gespiegelten Dateien wurde
nichts geändert — sie sind Byte für Byte die der Quelle, nachweisbar über die
Prüfsummen. Geändert ist allein das deutsche Modell in `Smashed-Cloud`, das
nicht hier liegt: Dort sind Kyutais neuere Gewichte in KevinAHMs älteren
ONNX-Graphen gesetzt worden, Name für Name, Form für Form.
