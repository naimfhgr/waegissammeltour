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
| **Pause** | `Esc` oder Pause-Button | Pause-Button oben rechts | Pausiert das Spiel | Pausiert das Spiel |

### Spielmechanik & Regeln
* **Grüner Strom:** Der Akku (100 Einheiten) entlädt sich beim Fahren und Rollen. Einsammelbare **Blitze mit Recycling-Kreis** laden den Akku sofort wieder auf 100 % auf.
* **Landungen & Stunts:** Eine parallele Landung zum Hang bringt Münz-Bonus; eine schiefe Landung (> 29°) kostet 12 % Akku. Saltos und weite Sprünge geben Zusatzpunkte.
* **Fahrtende:** Wenn der Akku leer ist und Wägi ausrollt, oder wenn der obere Korbrand den Boden berührt.
* **Garage:** Gesammelte Münzen bleiben erhalten und können in **4 Upgrades à 8 Stufen** (Motor, Räder, Federung, Akku), neue Regionen sowie **3 Wägi-Varianten** (*Silber*, *Grün*, *Rot*) investiert werden.

---

## 🗺️ Die drei Regionen & 18 Freshies

Jede Region ist endlos generiert, steigt in der Schwierigkeit und besitzt ein eigenes Sammelalbum mit sechs regionalen Freshies. Ein volles Album schaltet Cumulus-Punkte frei.

| Region | Gelände & Besonderheiten | Freshies (6 pro Album) |
| :--- | :--- | :--- |
| **1. Feld (Seeland)** | Wellen und Kuppen, Wiesenboden (100 % Grip) | Rüebli-Röbi, Salat-Sali, Härdöpfel-Hansli, Zibele-Zita, Lauch-Lisi, Chabis-Chäppi |
| **2. Alp (Berner Oberland)** | Steile Felshänge und Schanzen, Felsboden (80 % Grip) | Milch-Meieli, Chäs-Chläusli, Anke-Anneli, Jogi-Jöggeli, Nidle-Nelli, Quark-Kari |
| **3. Stadt (Zürich)** | Treppen mit 1,1 m Stufen, Pflaster (95 % Grip), grosse Blitz-Abstände | Brot-Bruno, Gipfeli-Gigi, Zöpfli-Züsi, Nussgipfel-Nöldi, Weggli-Wädi, Bürli-Bärti |

---

## 🎨 Visueller & auditiver Stil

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
git clone [https://github.com/naimfhgr/](https://github.com/naimfhgr/)<DEIN-REPO-NAME>.git
cd <DEIN-REPO-NAME>
# index.html direkt im Browser öffnen oder einen lokalen Server starten, z. B.:
npx serve .
