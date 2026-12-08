# 🛒 Wägis Sammeltour

> **«Regional sammeln, grün fahren.»**  
> Ein physikbasiertes Hill-Climb-Browsergame für die Migros – entwickelt im Rahmen des Moduls *Visualisieren V* (Szenario 3: Migros).

🔗 **Live-Demo:** [visua.naimelamri.ch](https://visua.naimelamri.ch)

---

## 📖 Über das Projekt

**Wägis Sammeltour** greift den Sammelspass von *Nanomania* auf, verzichtet aber komplett auf Plastikfiguren. Der elektrische Einkaufswagen **Wägi** fährt mit grünem Strom durch drei Schweizer Regionen und sammelt verlorene regionale Produkte – die **«Freshies»** – für sein digitales Sammelalbum.

* **Kommunikationsziel:** Regionalität und erneuerbare Energie spielerisch erlebbar machen.
* **Zielgruppe:** Familien mit Kindern von 8 bis 12 Jahren.
* **Spielprinzip:** Zwei-Tasten-Steuerung, kurze Runden, Sammelalben mit Cumulus-Punkten und Upgrade-System.

---

## 🎮 Gameplay & Steuerung

Auf holprigen Strecken zählt nicht nur Vollgas: Über Kuppen hebt Wägi ab und muss in der Luft ausbalanciert werden, um parallel zum Hang zu landen – während gleichzeitig der Akku im Blick behalten werden muss.

| Aktion | Desktop | Mobile / Touch | Am Boden | In der Luft |
| :--- | :--- | :--- | :--- | :--- |
| **Gas** | `→` oder `D` | Rechte Bildschirmhälfte | Beschleunigt (verbraucht Akku) | Kippt Wägi nach hinten (Nase hoch) |
| **Bremse** | `←` oder `A` | Linke Bildschirmhälfte | Bremst / fährt rückwärts | Kippt Wägi nach vorn (Nase runter) |
| **Sprung** | `Leertaste` oder `↑` | Gelber Knopf über der Bremse | Springt (2 % Akku) | – |
| **Pause** | `Esc` oder Pause-Button | Pause-Button oben rechts | Pausiert das Spiel | Pausiert das Spiel |

### Spielmechanik & Regeln
* **Grüner Strom:** Der Akku (100 Einheiten) entlädt sich beim Fahren und Rollen. Einsammelbare **Blitze mit Recycling-Kreis** laden den Akku sofort wieder auf 100 % auf.
* **Landungen & Stunts:** Eine parallele Landung zum Hang bringt Münz-Bonus; eine schiefe Landung kostet je nach Winkel Akku: ab 17° Abweichung 4 %, steigend bis 30 % ab 69°. Saltos und weite Sprünge geben Zusatzpunkte.
* **Hindernisse:** Etwa alle 100–230 m: Bachgräben im Seeland, Holzschanzen mit Schlucht auf der Alp, Solar-Rampen (+5 % Akku) vor parkierten Autos in Zürich. Wer hineinfällt, ein Auto rammt oder feststeckt, startet vor dem Hindernis neu (−15 % Akku).
* **Fahrtende:** Wenn der Akku leer ist und Wägi ausrollt, oder wenn der obere Korbrand den Boden berührt.
* **Garage:** Gesammelte Münzen bleiben erhalten und können in **4 Fahrwerk-Upgrades à 8 Stufen** (Motor, Räder, Federung, Akku), die eigene Sektion **Sprungkraft** (8 Stufen), neue Regionen sowie **3 Wägi-Varianten** (*Silber*, *Grün*, *Rot*) investiert werden.

### Entwicklerwerkzeuge (zum Testen)
Mit **Shift + Ziffer** lässt sich alles direkt freischalten, ohne zu spielen. **Shift + 0** (oder die Adresse mit `#dev`) blendet ein Panel mit denselben Funktionen ein, auch zum Antippen auf dem Handy.

| Taste | Funktion |
| :--- | :--- |
| `Shift + 1` / `2` / `3` | Feld / Alp / Stadt freischalten und wählen |
| `Shift + 4` | Alle drei Wägis freischalten |
| `Shift + 5` | Alle Upgrades des aktuellen Wägis auf Maximum |
| `Shift + 6` | +10 000 Münzen |
| `Shift + 7` | Alle Alben auf 5 von 6 (das nächste neue Freshie füllt das Album) |
| `Shift + 8` | Akku voll (während der Fahrt) |
| `Shift + 9` (2×) | Spielstand zurücksetzen |
| `Shift + 0` | Entwickler-Panel ein/aus |

---

## 🗺️ Die drei Regionen & 18 Freshies

Jede Region ist endlos generiert, steigt in der Schwierigkeit und besitzt ein eigenes Sammelalbum mit sechs regionalen Freshies. Ein volles Album schaltet Cumulus-Punkte frei. Ein Tipp auf ein gefundenes Freshie im Album öffnet seinen Steckbrief mit Charakter und Herkunft.

| Region | Gelände & Besonderheiten | Freshies (6 pro Album) |
| :--- | :--- | :--- |
| **1. Feld (Seeland)** | Wellen und Kuppen, Bachgräben, Wiesenboden (100 % Grip) | Rüebli-Röbi, Salat-Sali, Härdöpfel-Hansli, Zibele-Zita, Lauch-Lisi, Chabis-Chäppi |
| **2. Alp (Berner Oberland)** | Steile Felshänge, Schanzen über Schluchten, Felsboden (80 % Grip) | Milch-Meieli, Chäs-Chläusli, Anke-Anneli, Jogi-Jöggeli, Nidle-Nelli, Quark-Kari |
| **3. Stadt (Zürich)** | Treppen mit 1,25 m Stufen, Solar-Rampen über Autos, Pflaster (95 % Grip), grösste Blitz-Abstände | Brot-Bruno, Gipfeli-Gigi, Zöpfli-Züsi, Nussgipfel-Nöldi, Weggli-Wädi, Bürli-Bärti |

---

## 🎨 Visueller & auditiver Stil

* **Parallax:** Himmel steht still, ferne Berge 0.06, Wahrzeichen-Ebene 0.12, nahe Hügel 0.2, Strecke 1.
* **Wahrzeichen:** Eine eigene Parallax-Ebene zeigt etwa alle 430 m ein Wahrzeichen: Bielersee mit St. Petersinsel und Rebberg mit Kirche Ligerz, Eiger/Mönch/Jungfrau und Gleitschirme über Interlaken, Grossmünster, Fraumünster und Prime Tower.

* **Look & Feel:** Skizzenbuch-Ästhetik auf Wellkarton – kräftige schwarze Konturen, flache Marker-Farben und gezielte Migros-Orange-Akzente als nachhaltiger Gegenentwurf zu glänzendem Plastik.
* **Audio:** Sämtliche Musik (Ukulele & Glockenspiel) und Soundeffekte (Kassen-Piep, Elektromotor, scheppernder Metallkorb) werden ohne externe Audiodateien direkt über die **Web Audio API** generiert.

---

## 🛠️ Tech Stack & Lokales Starten

Das Spiel läuft komplett clientseitig im Browser (Desktop & Mobile):

* **Frontend:** HTML5, CSS3, Vanilla JavaScript
* **Physik-Engine:** [planck.js](https://piqnt.com/planck.js/) (2D-Starrkörperphysik, 60 Hz)
* **Audio:** Web Audio API (prozedurale Klangerzeugung)
* **Typografie:** Fredoka & Nunito (Google Fonts)
* **Speicherstand:** Browser `localStorage`

### Lokal ausführen
```bash
git clone https://github.com/naimfhgr/waegissammeltour.git
cd waegissammeltour
# einen lokalen Server starten, z. B.:
npx serve .
```
