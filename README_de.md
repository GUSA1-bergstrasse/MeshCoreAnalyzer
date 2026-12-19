# MeshCore Repeater Packet Analyzer – Benutzerhandbuch

*English version: [README.md](README.md)*

**Warum dieses Projekt?** Web-basierte MeshCore-Analyzer sind eine prima Möglichkeit, das gesamte
Netz eines Landes zu untersuchen. Dieses Projekt verfolgt ein anderes Ziel: die **lokale** Analyse der
Repeater direkt in Ihrer Nähe, ohne Paket- oder Repeater-Daten ins Internet zu senden. Mit MeshCore
bauen wir ein verteiltes, ausfallsicheres Netz auf – daher sollte es auch Werkzeuge geben, die es
unabhängig von zentraler Web-Infrastruktur analysieren. Es ist eine
Art Schweizer Taschenmesser für Ihre eigenen MeshCore-Repeater – es hilft Ihnen, deren
Einstellungen fein abzustimmen und die richtigen Entscheidungen zu treffen, zum Beispiel bei der
Wahl einer Forward-Filter-Firmware.

Der Analyzer verbindet sich mit Ihrem MeshCore-Companion-Funkgerät, hört jedes Paket mit, das das
Gerät empfängt, und zeigt, welche Repeater in der Nähe wie viel Verkehr transportieren: nach
Flood-Scope (Region), Nachrichtentyp und Kanal. Außerdem findet er Pakete, die über einen Repeater
im Kreis laufen (Schleifen), und zeigt die Repeater und ihre Routen auf einer Karte.

Die Bedienoberfläche ist englisch; Beschriftungen von Schaltflächen und Feldern stehen deshalb in
diesem Handbuch im englischen Original.

> **Hinweis:** Alle Bildschirmfotos in diesem Handbuch zeigen erfundene Beispieldaten. Die Repeater,
> ihre Namen, IDs, Positionen und Verkehrszahlen sind frei erfunden und gehören zu keinem realen
> MeshCore-Netz.

### Nutzerstimmen

![Testimonials_02](images/Testimonials_02.jpg) ![Testimonials_01](images/Testimonials_01.jpg)

## Inhalt

- [MeshCore Repeater Packet Analyzer – Benutzerhandbuch](#meshcore-repeater-packet-analyzer--benutzerhandbuch)
    - [Nutzerstimmen](#nutzerstimmen)
  - [Inhalt](#inhalt)
  - [1. Erste Schritte](#1-erste-schritte)
    - [Voraussetzungen](#voraussetzungen)
    - [Installation](#installation)
    - [Aktualisieren und deinstallieren](#aktualisieren-und-deinstallieren)
    - [Linux-Hinweise](#linux-hinweise)
    - [Programm starten](#programm-starten)
    - [Mit dem Companion verbinden](#mit-dem-companion-verbinden)
  - [2. Das Hauptfenster](#2-das-hauptfenster)
  - [3. Übersicht](#3-übersicht)
  - [4. Repeater-Details](#4-repeater-details)
    - [Zeitverlauf](#zeitverlauf)
    - [Paketfluss](#paketfluss)
  - [5. Schleifen](#5-schleifen)
  - [6. Karte](#6-karte)
    - [Routen](#routen)
  - [7. Live-Ablaufverfolgung](#7-live-ablaufverfolgung)
  - [8. Einstellungen](#8-einstellungen)
  - [9. Was der Analyzer sendet](#9-was-der-analyzer-sendet)
  - [10. Gespeicherte Daten und Zurücksetzen](#10-gespeicherte-daten-und-zurücksetzen)
  - [11. Linux-Hinweise](#11-linux-hinweise)
  - [12. Fehlerbehebung](#12-fehlerbehebung)
  - [13. Lizenz](#13-lizenz)
  - [14. Keine Gewährleistung](#14-keine-gewährleistung)
  - [15. Hinweis zum KI-Einsatz](#15-hinweis-zum-ki-einsatz)

## 1. Erste Schritte

### Voraussetzungen

- Windows 10 oder 11 (64 Bit) oder ein Linux-Desktop (x86-64, zum Beispiel Ubuntu oder Fedora mit
  GNOME oder KDE). macOS wird nicht unterstützt.
- Ein MeshCore-Companion-Funkgerät, angeschlossen per **USB** oder mit **Bluetooth-LE**-Firmware
  (der PC braucht dann einen Bluetooth-LE-Adapter).
- Internet nur für den Kartenhintergrund und zum Aktualisieren der Community-Kataloge; alles andere
  funktioniert offline.

### Installation

1. Öffnen Sie die Seite **Releases** dieses GitHub-Repositorys (Link „Releases“ rechts auf der
   Repository-Seite) und laden Sie die Datei des neuesten Releases für Ihr System herunter:
   `MeshCoreAnalyzer-<Version>-windows-x64.zip` (Windows) oder
   `MeshCoreAnalyzer-<Version>-linux-x64.tar.gz` (Linux).
2. Entpacken Sie sie in einen Ordner Ihrer Wahl. Unter Windows zum Beispiel `C:\Tools`; dabei
   entsteht der Programmordner `C:\Tools\MeshCoreAnalyzer`. Ein Ordner unterhalb Ihres
   Benutzerprofils funktioniert ohne Administratorrechte. Unter Linux:
   `tar -xzf MeshCoreAnalyzer-<Version>-linux-x64.tar.gz`.

Weiteres muss nicht installiert werden: Der Ordner enthält das Programm und eine eigene
Java-Laufzeitumgebung.

### Aktualisieren und deinstallieren

- **Aktualisieren:** Löschen Sie den alten Programmordner und entpacken Sie das neuere Release (oder
  entpacken Sie es in einen neuen Ordner). Ihre Daten und Einstellungen bleiben erhalten, da sie
  getrennt gespeichert werden (siehe
  [Gespeicherte Daten und Zurücksetzen](#10-gespeicherte-daten-und-zurücksetzen)).
- **Deinstallieren:** Löschen Sie den Programmordner. Um auch Ihre Daten zu entfernen, löschen Sie
  zusätzlich den Datenordner (Windows: `%APPDATA%\MeshCoreAnalyzer\`, Linux:
  `~/.local/share/meshcore-analyzer/`).

### Linux-Hinweise

Unter Linux sind eventuell einige einmalige Einrichtungsschritte nötig (Berechtigung für die serielle
Schnittstelle, Bluetooth-Dienst, Schriften). Siehe [Linux-Hinweise](#11-linux-hinweise) weiter unten.

### Programm starten

Windows: Starten Sie `MeshCoreAnalyzer.exe` im entpackten Ordner. Das Programm ist nicht signiert;
Windows SmartScreen kann deshalb beim ersten Start warnen („Weitere Informationen“ → „Trotzdem
ausführen“). Linux: Starten Sie `bin/MeshCoreAnalyzer` im entpackten Ordner.

### Mit dem Companion verbinden

Bei jedem Start fragt der Dialog **Connect to companion**, wie das Funkgerät erreicht wird. Ihre
letzte Wahl ist vorausgewählt; verbunden wird erst, wenn Sie auf **Connect** klicken.

- **USB:** Wählen Sie die serielle Schnittstelle (zum Beispiel `COM5` unter Windows oder `ttyACM0`
  unter Linux). Klicken Sie auf **Refresh**, wenn Sie das Gerät erst nach dem Öffnen des Dialogs
  angeschlossen haben. Meldet Linux „No permission for /dev/...“, muss Ihr Benutzer der Gruppe
  `dialout` angehören (danach ab- und wieder anmelden).
- **Bluetooth:** Der Analyzer sucht 5 Sekunden lang nach MeshCore-Geräten (**Scan again** wiederholt
  die Suche) und zeigt Name, Adresse, Signal und ob das Gerät bereits gekoppelt ist.

**Erste Bluetooth-Verbindung:** Ihr Computer muss einmalig mit dem Gerät gekoppelt werden. Der
Kopplungsassistent öffnet die Bluetooth-Einstellungen des Systems (**Open Bluetooth settings**);
unter Windows wählen Sie dort *Gerät hinzufügen → Bluetooth*. Wählen Sie das Funkgerät und geben
Sie die PIN ein, die auf seinem Display steht (oder `123456` bei Geräten ohne Display). Klicken Sie
danach auf **Retry**. Lässt sich kein Einstellungsprogramm öffnen (manche Linux-Desktops), erklärt
der Assistent die Kopplung mit `bluetoothctl`. Die Kopplung bleibt erhalten; spätere Verbindungen
brauchen keine PIN. Der Analyzer sieht und speichert die PIN nie.

Bricht die Verbindung ab, verbindet sich der Analyzer selbstständig wieder mit demselben Gerät.

## 2. Das Hauptfenster

Die **Statusleiste** oben ist immer sichtbar:

| Element | Bedeutung |
|---------|-----------|
| Verbindungsstatus | `Connected · <Port oder Gerät>`, `Connecting…`, `Reconnecting: …`, `Disconnected`, `Pairing needed – click to pair` oder `Error: …` |
| Zähler | Empfangene Pakete insgesamt, seit Beginn der aktuellen Sitzung und nicht dekodierbare Pakete |
| **Change connection…** / **Connect…** | Wechsel zwischen USB und Bluetooth oder zu einem anderen Gerät, ohne Neustart |
| **Settings** | Öffnet die [Einstellungen](#8-einstellungen) |
| **Reset data** | Löscht empfangene Pakete und Statistiken, siehe [Gespeicherte Daten und Zurücksetzen](#10-gespeicherte-daten-und-zurücksetzen) |
| **Help** | Zeigt die MeshCore-Nachrichtentypen, welche Knotenart (Companion, Repeater, Room-Server) sie jeweils sendet und was ein Paket über seinen Absender verrät |

Unter der Statusleiste erscheint jeweils eine der folgenden Ansichten. Jede Ansicht hat eine
Schaltfläche **← Back**, die zur vorherigen zurückführt.

## 3. Übersicht

Die Übersicht ist die Startansicht. Sie listet die Repeater in der Nähe Ihres Companions auf,
standardmäßig die in direkter Reichweite (0 Hops) und einen Hop dahinter; ändern lässt sich das mit
„Show repeaters up to (hops)“ in den Einstellungen. Die Liste aktualisiert sich laufend, während
Pakete eintreffen.

![Übersicht mit Statusleiste, Filterfeld und Repeater-Tabelle](images/overview.png)

| Spalte | Inhalt |
|--------|--------|
| (erste Spalte) | Grünes Häkchen: keine Schleifen gesehen. Rote Warnung mit Zahl: Schleifen gesehen – ein Klick öffnet die [Schleifenliste](#5-schleifen) |
| Name, Id | Name des Repeaters und die ersten 8 Zeichen seines öffentlichen Schlüssels |
| Hops away | Geringste Hop-Zahl aller bekannten Wege zum Repeater |
| Distance | Luftlinie zu Ihrem Companion; nur sichtbar, wenn dessen eigene Position bekannt ist |
| Signal | SNR und RSSI aus dem letzten Scan; bei Repeatern ohne Antwort der Durchschnitt der direkt von ihnen empfangenen Pakete, in Grau (siehe unten); `-`, wenn es keinen gibt |
| Total packets | Pakete, die über diesen Repeater liefen; `(+N ambiguous)` zählt Pakete, die auch zu einem anderen Repeater gehören könnten |
| Max hops unscoped / scoped | Längster Weg (in Hops, dieser Repeater eingeschlossen) eines Flood-Pakets ohne / mit Regions-Scope |
| Loops | Anzahl der Pakete mit Schleife |

Standardreihenfolge: nächste zuerst, dann stärkstes Signal, dann meiste Pakete. Ein Klick auf eine
Spaltenüberschrift sortiert anders. **Ein Klick auf eine Zeile** (oder die Eingabetaste) öffnet die
[Repeater-Details](#4-repeater-details).

**Filter:** Geben Sie in das Feld *Filter by name or ID* Text ein, um nur Repeater zu zeigen, deren
Name den Text enthält oder deren ID mit ihm beginnt (Groß-/Kleinschreibung spielt keine Rolle).
Leeren Sie das Feld, um wieder alle Repeater zu sehen.

**Scan nearby** bittet die Repeater in direkter Reichweite, sich zu melden; sie antworten mit ihrem
Signal. Nach dem Verbinden geschieht das einmal automatisch. Repeater antworten höchstens 4-mal in
2 Minuten. So gefundene Repeater zeigen ihre ID, bis ihr Name bekannt ist.

**Graue Signalwerte:** Ein Repeater, der nicht auf den Scan geantwortet hat, bekommt trotzdem ein
Signal, wenn der Companion Flood-Pakete direkt von ihm empfangen hat (er war der letzte Repeater im
Paketweg; Pakete mit 1-Byte-Pfad-Hashes und Pakete, die zu mehreren Repeatern passen könnten, werden
nicht verwendet). Die Zelle zeigt den Durchschnitt in Grau; der Tooltip nennt die Paketanzahl. Das
Funkgerät meldet keinen RSSI unter −127 dBm; liegt ein Messwert auf dieser Untergrenze, steht vor
dem RSSI ein `≤`, z. B. `-11.4 dB / ≤ -127 dBm`: der wahre Durchschnitt ist kleiner oder gleich.
Eine Scan-Antwort hat immer Vorrang und wird normal dargestellt.

**Map** öffnet die [Karte](#6-karte). **Trace** öffnet die [Live-Ablaufverfolgung](#7-live-ablaufverfolgung).

## 4. Repeater-Details

Die Detailseite eines Repeaters zeigt:

![Detailseite eines Repeaters mit Regionen, Flood-Hop-Limits und den drei Listen](images/details.png)

- **Kopfbereich:** Name und ID, Pakete gesamt, Schleifen (**Show loops** öffnet die Schleifenliste),
  Entfernung und maximale Hops. **Lookup node in EU Meshcore Analyzer** öffnet die Seite des
  Repeaters auf meshcore-analyzer.eu im Browser.
- **Regions reported:** die Regionen, die der Repeater nach eigener Auskunft kennt, mit dem Zeitpunkt
  der Antwort. **Refresh regions** fragt erneut; die Schaltfläche erscheint nur bei Repeatern in
  direkter Reichweite oder höchstens zwei Hops entfernt mit bekannter Route.
- **Flood hop limits (estimated from traffic):** die längsten Flood-Wege, die über diesen Repeater
  gesehen wurden. Das eingestellte Limit des Repeaters ist mindestens so groß.
- **Drei Listen:** *Flood scopes* (Regionen, `Unknown scope`, `No scope`), *Message types* und
  *Channels* (Name, falls bekannt, sonst `hash 0xNN`), jeweils mit Anzahl und Anteil.

**Nach Scope filtern:** Ein Klick auf eine Zeile in *Flood scopes* beschränkt *Message types* und
*Channels* auf diesen Scope; ihre Überschriften nennen ihn dann, z. B. `Channels – de-he`. Ein
erneuter Klick auf die Zeile hebt den Filter auf.

### Zeitverlauf

![Zeitverlauf eines Repeaters: Pakete pro Stunde, nach Nachrichtentyp gestapelt, mit Farblegende](images/timeline.png)

**Show timeline** (neben *Show loops*) öffnet ein Balkendiagramm der Pakete, die dieser Repeater im
Zeitverlauf verarbeitet hat. Jeder Balken ist ein Intervall – **1 hour**, **4 hours**, **12 hours**
oder **1 day** (Ortszeit, Standard 1 Stunde) – und seine Höhe ist die Anzahl der Pakete. Jeder Balken
ist aus farbigen Segmenten gestapelt, eines je Nachrichtentyp, der häufigste Typ unten; eine kompakte
Legende aus Chips unter dem Diagramm benennt die Farben. Das Diagramm
umfasst den gesamten gespeicherten Mitschnitt, Intervalle ohne Pakete erscheinen als leere Balken,
lange Mitschnitte lassen sich seitlich scrollen.

Die Auswahlfelder **Scope**, **Message type** und **Channel** listen die Einträge der drei Listen der
Detailseite. Jedes nimmt einen Wert oder *All*; mehrere Filter wirken zusammen, ein Paket wird also
nur gezählt, wenn es alle erfüllt (Pakete ohne Channel entfallen, sobald ein Channel gewählt ist,
direkt gerouteten Pakete passen auf keinen Scope). Mit der Maus auf einem Balken erscheinen
Zeitspanne, genaue Anzahl und die Anzahl je Nachrichtentyp. Beim Intervall 1 hour ist nur jede vierte Stunde an der Zeitachse
beschriftet (jeder Balken hat weiterhin einen Teilstrich). Während der Aufzeichnung aktualisiert
sich das Diagramm; Intervall und
Filter bleiben bis zum Verlassen der Seite erhalten.

### Paketfluss

![Paketfluss eines Repeaters: Flusslinien mit Pfeilen zum Repeater und Heatmap auf der Karte](images/flow.jpg)

**Packet flow** (neben *Show timeline*) öffnet eine Karte, woher die Pakete dieses Repeaters kamen.
Der Repeater ist der schwarze Punkt; jeder Repeater, der passende Pakete in seine Richtung
weitergeleitet hat, steht an seiner bekannten Position, verbunden durch Pfeile, die auf den Repeater
zeigen und die Paketanzahl tragen (Maus auf einen Pfeil oder Repeater zeigt sie an). Eine
durchscheinende Heatmap wird dort kräftiger, wo mehr Pakete flossen; ihre Skala ist relativ zum
stärksten gerade gezeigten Fluss und ändert sich daher mit den Filtern.

Die Filter **Scope**, **Message type** und **Channel** wirken wie im Zeitverlauf. Die Knöpfe
**Window** begrenzen den Fluss auf die letzten 24 Stunden, 6 Stunden oder die letzte Stunde vor dem
neuesten Paket des Repeaters (Standard *All*). Jedes Paket wird entlang seines Weges zurückverfolgt,
solange jeder Hop eindeutig erkannt ist und eine bekannte Position hat; die Seite nennt, wie viele
Pakete nur teilweise verfolgt werden konnten. Navigation und Offline-Verhalten entsprechen der
[Karte](#6-karte); der Knopf **◎** unter den Zoom-Knöpfen setzt Zoom und Position auf den Repeater
und seinen Fluss zurück.

## 5. Schleifen

Eine Schleife ist ein Paket, in dessen Weg derselbe Repeater mehrmals vorkommt. Die Schleifenliste
zeigt, neueste zuerst, jedes solche Paket mit Zeit, Nachrichtentyp, Hop-Zahl und vollständigem Weg;
der Repeater ist überall hervorgehoben, wo er vorkommt.

Die Spalte **Kind** gibt an, wie sicher die Schleife ist:

| Kind | Bedeutung |
|------|-----------|
| Loop | Der Weg enthält den Repeater eindeutig zweimal |
| Probable loop | Erst sicher, nachdem zu weit entfernte Repeater ausgeschlossen wurden (siehe „Longest radio hop“) |
| Possible loop | Die kurzen Weg-IDs könnten auch zu anderen Repeatern gehören |

Weg-Einträge, die zu mehreren Repeatern passen, sind mit `?` markiert. Als Schleife zählen nur
Pakete, die mindestens die „Minimum path hash size“ verwenden (siehe
[Einstellungen](#8-einstellungen)).

## 6. Karte

**Map** in der Übersicht zeigt die Repeater der Übersicht mit bekannter Position auf einer
Straßenkarte, zusammen mit Ihrem Companion (orange Raute). Repeater ohne Position stehen rechts in
einer Liste.

![Karte mit Repeatern, Routenlinien, einer angehefteten Routenbeschriftung sowie den Zoom- und Zentrieren-Schaltflächen](images/map.jpg)

- **Verschieben und zoomen:** Karte ziehen; zoomen mit dem Mausrad, per Doppelklick oder mit den
  Schaltflächen **+** / **−** unten links. Die Schaltfläche **◎** darunter zentriert die Karte auf
  die eigene Position des Companions in Straßenebene; solange diese unbekannt ist, ist sie deaktiviert.
- **Repeater-Menü:** Ein Klick auf einen Repeater bietet *Show routes of …* (siehe unten) und
  *Open details*.
- **Companion-Menü:** Ein Klick auf die orange Raute bietet *Show routes of Companion* (siehe unten).

### Routen

Eine Routenlinie verbindet zwei Repeater, die in einem Paketweg direkt nebeneinander vorkamen.

- **All routes** zeigt alle Routen. Linien erscheinen nur, wenn beide Repeater im sichtbaren Bereich
  liegen; Hineinzoomen macht die Karte also übersichtlicher.
- **Einzelne Repeater:** Im Menü eines Repeaters schaltet *Show routes of …* seine Routen ein oder
  aus. Sind alle Routen eingeschaltet, blendet das Ausschalten eines Repeaters seine Linien aus, und
  das Kästchen *All routes* erscheint teilweise angehakt; ein Klick darauf schaltet dann alles aus.
- **Zahlen:** Fahren Sie mit der Maus über eine Linie, um die Paketzahl je Richtung zu sehen; ein
  Klick heftet die Zahlen als Beschriftung an, ein weiterer Klick entfernt sie.

Standardmäßig werden nur **stabile Routen** gezeigt: Routen, die durch mindestens ein Paket bestätigt
sind, dessen Weg beide Repeater eindeutig erkennen ließ. Ihre Zahlen enthalten auch unsichere Pakete
und weisen deren Anteil aus, z. B. `55 (5 uncertain)`. Eine Route, die nur aus unsicheren Paketen
bekannt ist, gibt es womöglich gar nicht; sie erscheint als **gestrichelte** Linie nur, wenn
**Include ambiguous routes** angehakt ist. Schalten Sie einen Repeater ohne Route ein, zeigt die
Karte *No routes known for …*.

**Routen vom Companion:** *Show routes of Companion* im Menü des Companions zeichnet eine Linie vom
Companion zu jedem Repeater, von dem er direkt Pakete empfangen hat (dieselbe Regel wie beim grauen
Signal in der Übersicht), in einem dunkleren Orange als die violetten Repeater-Routen. Mit der Maus
über einer Linie erscheint die Paketanzahl; ein Klick heftet die Beschriftung an, z. B.
`Alpha→Companion 12`. Der Schalter ist unabhängig von *All routes*, folgt *Include ambiguous routes*
auf dieselbe Weise (unbestätigte Linien sind gestrichelt), und die Karte zeigt *No routes known for
Companion*, wenn es nichts zu zeichnen gibt.

Der Kartenhintergrund kommt von OpenStreetMap und braucht Internet. Offline bleibt der Hintergrund
grau, Repeater und Routen werden aber weiter angezeigt.

**Ohne verbundenen Companion** zeigt die Karte die Repeater trotzdem: Der Analyzer merkt sich die
zuletzt bekannte Position jedes Repeaters seiner Liste und lädt sie beim Start. Positionen eines
verbundenen Companions (oder eines signierten Adverts) haben immer Vorrang und aktualisieren den
Speicher. Fahren Sie über einen Repeater, dessen Position nur gemerkt ist, sehen Sie *Last known
position (remembered), last confirmed <Datum>*. Ein Repeater, den der Companion nicht mehr listet,
verliert seine gemerkte Position. Die eigene Position Ihres Companions wird nur gespeichert, wenn Sie
in den Einstellungen *Remember the companion's own position* einschalten (siehe
[Einstellungen](#8-einstellungen)).

## 7. Live-Ablaufverfolgung

**Trace** in der Übersicht zeigt, wer gerade sendet und auf welchen Wegen dessen Pakete Ihren
Companion erreichen – etwa um herauszufinden, woher anonyme Anfragen kommen. Alles auf dieser Seite
wird nur im Arbeitsspeicher gehalten und nie auf der Festplatte gespeichert.

> **Bitte verantwortungsvoll nutzen.** Die Live-Ablaufverfolgung zeigt, wer sendet und wie viel
> Verkehr er verursacht – Informationen über echte Menschen in Ihrer Community. Nutzen Sie sie, um
> das Mesh zu analysieren und zu helfen, nicht um jemanden bloßzustellen oder zu beschuldigen.
> Verursacht ein Knoten Probleme, sprechen Sie mit seinem Betreiber: Eine freundliche Nachricht
> bewirkt meist mehr als öffentliche Kritik, und ein Mesh funktioniert nur so gut wie seine
> Community.

Beim ersten Klick auf **Trace** werden Sie gebeten, dem zuzustimmen: Das Häkchen bei *I agree…*
gibt **Continue** frei, **Cancel** schließt das Fenster, ohne die Seite zu öffnen. Ihre Zustimmung
wird mit Ihren Einstellungen gespeichert, Sie werden also nur einmal gefragt.

Die Verfolgung beginnt beim Öffnen der Seite mit einer leeren Liste; es zählen nur Pakete, die ab dann
empfangen werden, nicht die gespeicherten. **← Back** verwirft die Verfolgung. Mit dem Häkchen **Keep
running in background** läuft sie weiter, während Sie andere Ansichten nutzen; **Trace** zeigt dann
wieder dieselbe Verfolgung. Beim Beenden der Anwendung wird sie immer verworfen.

**Absender.** Die Seite listet die 10 Absender mit den meisten Paketen; weitere werden als
`+n more senders` zusammengefasst. Zu jedem Absender zeigt sie:

| Teil | Inhalt |
|------|--------|
| ID und Art | `full key` (erste 8 Zeichen des öffentlichen Schlüssels), `short ID` (1-Byte-Absender-Hash oder 8-Byte-Schlüsselpräfix einer Erkennungsantwort), `name only (no key)` (Name aus einer lesbaren Gruppennachricht) oder `unidentified` |
| Name | Der bekannte Name eines vollen Schlüssels; bei einer kurzen ID die möglichen Knoten mit ihrer Art, z. B. `maybe: Alice (companion), Hill (repeater)` |
| Pakete, zuletzt gehört | Anzahl passender Pakete und Zeit des neuesten |
| Typ-Chips | Pakete je Nachrichtentyp, eingefärbt wie in der Zeitleiste |
| Wege | Die 5 häufigsten Wege mit ihrer Paketanzahl, Hops benannt, wo eindeutig; `direct (no hops)` für direkt gehörte Pakete; `+n more paths`, wenn es mehr gibt |
| meshcore-analyzer.eu ↗ | Nur bei vollem Schlüssel: öffnet die Seite des Knotens auf meshcore-analyzer.eu |

Welche Nachrichtentypen ihren Absender erkennen lassen und welche Knotenart welchen Typ sendet,
erklärt **Help** in der Statusleiste. Die Vorschläge für kurze IDs folgen diesen Regeln: Anfragen
(Requests) kommen nur von Companions, daher werden dafür nur Companions vorgeschlagen. Die
vorgeschlagenen Namen stammen aus Repeater-Adverts, den Kontakten Ihres Companions (alle
Knotenarten) und während der Verfolgung gehörten Adverts. Absendernamen von Gruppennachrichten sind
für Katalogkanäle, Ihre Hashtag-Kanäle und die Kanäle Ihres Companions lesbar; sie sind nicht
geprüft, denn jeder im Kanal kann einen beliebigen Namen eintragen.

**Filter.** **Repeater** (ein Repeater in Reichweite irgendwo im Weg), **Scope**, **Type** und
**Channel** grenzen die Liste ein. Sie wirken zusammen, verwenden dieselben Bezeichnungen wie die
Repeater-Details und verwerfen nie verfolgte Pakete – wird ein Filter entfernt, erscheint wieder die
vollständige Liste. **Keep last** legt fest, wie viele der neuesten Pakete behalten werden: 1.000,
5.000 (Standard), 10.000 oder 25.000. Ist die Grenze erreicht, fallen die ältesten Pakete weg, und
die Seite weist darauf hin.

**Kopieren.** Rechtsklick auf einen Absender und **Copy entry**, oder Absender auswählen und Strg+C,
kopiert ihn als Text (mit vollem Schlüssel und Lookup-Adresse). Ein erneuter Klick auf den
ausgewählten Absender, Esc oder ein Klick unter die Liste hebt die Auswahl auf.

Die Statuszeile zeigt, wie lange die Verfolgung läuft, wie viele Pakete gehalten werden und wie viele
zu den Filtern passen, und meldet, wenn kein Funkgerät verbunden ist.

## 8. Einstellungen

| Abschnitt | Einstellung | Standard | Wirkung |
|-----------|-------------|----------|---------|
| Overview | Show repeaters up to (hops) | 1 | Wie weit ein Repeater entfernt sein darf, um gelistet zu werden |
| Capture | Maximum stored packets | 10.000 | Bei Erreichen werden die ältesten Pakete gelöscht; die Statistiken umfassen dann nur die behaltenen |
| Region Names | Liste von Regionsnamen | leer | Namen, mit denen der Analyzer Pakete mit Scope beschriften kann, zusätzlich zu den Angaben der Repeater |
| Channel Names | Liste von Hashtag-Kanälen | leer | Eigene Kanäle (z. B. `#mein-kanal`), damit deren Pakete benannt werden |
| Region Lookup | Ask nearby repeaters for their regions | an | Sendet kleine, begrenzte Anfragen; automatisch nur an Repeater 0 Hops entfernt (siehe [unten](#9-was-der-analyzer-sendet)) |
| Map | Remember the companion's own position | aus | Speichert die Position, die Ihr Companion von sich meldet, damit die Karte Companion und seine Routen auch ohne Verbindung zeigt; Ausschalten löscht sie |
| Loop Detection | Longest radio hop (km) | 25 | Weiter voneinander entfernte Repeater gelten nicht als derselbe Weg-Eintrag; 0 schaltet das aus |
| Loop Detection | Minimum path hash size (bytes) | 2 | Nur Pakete mit mindestens dieser Weg-ID-Größe können Schleifen zeigen |
| Community Catalogs | Update catalogs now | – | Lädt die neuesten öffentlichen Kanal- und Regionskataloge herunter |

**Namen von Regionen und Kanälen:** Pakete enthalten nur kurze Codes. Der Analyzer benennt sie aus
den Antworten der Repeater, Ihren Listen in den Einstellungen und den mitgelieferten
Community-Katalogen. Nur im Katalog gefundene Regionen erscheinen als `name (catalog)`. Pakete
behalten die Beschriftung, mit der sie empfangen wurden; Änderungen an den Listen wirken nur auf neue
Pakete.

## 9. Was der Analyzer sendet

Der Analyzer hört überwiegend nur zu. Er sendet lediglich:

- **eine kurze Erkennungsanfrage** nach jedem Verbinden und bei jedem Klick auf **Scan nearby**;
- **Regionsanfragen**, automatisch nur an Repeater **0 Hops entfernt** (direkte Reichweite:
  gespeicherte Route ohne Repeater dazwischen), direkt gesendet und nie geflutet; höchstens
  eine alle 30 Sekunden, je Repeater einmal pro Tag. Repeater bis zu zwei Hops entfernt werden nur
  per **Refresh regions** gefragt. Abschaltbar mit „Ask nearby repeaters for their regions“.

Nachrichteninhalte werden nie gespeichert. Nur die
[Live-Ablaufverfolgung](#7-live-ablaufverfolgung) entschlüsselt Gruppennachrichten bekannter Kanäle
im Arbeitsspeicher, um den Absendernamen zu lesen; der Text selbst wird sofort verworfen.

**Internet:** Der Analyzer lädt nie empfangene Pakete oder Repeater-Daten hoch. Er lädt nur
Kartenkacheln von OpenStreetMap für den Kartenhintergrund herunter und, wenn Sie auf **Update
catalogs now** klicken, die Community-Kataloge. **Lookup node in EU Meshcore Analyzer** öffnet eine
Webseite nur, wenn Sie darauf klicken.

## 10. Gespeicherte Daten und Zurücksetzen

Alle Daten liegen im Datenordner (Windows: `%APPDATA%\MeshCoreAnalyzer\`, Linux:
`~/.local/share/meshcore-analyzer/`; Daten früherer Linux-Versionen aus `~/.meshcore-analyzer`
werden einmalig automatisch dorthin verschoben): empfangene Pakete (ohne Nachrichteninhalte), die
bekannten Repeater, die zuletzt bekannten Repeater-Positionen (`positions.bin`), Ihre Einstellungen,
heruntergeladene Kataloge und zwischengespeicherte Kartenkacheln. Die Statistiken werden bei jedem
Start aus den gespeicherten Paketen neu aufgebaut und bleiben so über Neustarts erhalten. Die
[Live-Ablaufverfolgung](#7-live-ablaufverfolgung) speichert nichts.

**Reset data** in der Statusleiste löscht die empfangenen Pakete und Statistiken; Repeater, gemerkte
Positionen und Einstellungen bleiben erhalten. Mit dem Häkchen *Also reset repeater data* werden
zusätzlich gelernte Regionen, Entfernungen, Namen und die gemerkten Positionen (auch die des
Companions) vergessen.

## 11. Linux-Hinweise

- **USB:** Ihr Benutzer muss der Gruppe `dialout` angehören (`uucp` unter Arch):
  `sudo usermod -aG dialout $USER`, danach ab- und wieder anmelden.
- **Bluetooth:** Der Dienst `bluetooth` muss laufen (`systemctl status bluetooth`), und ein Adapter
  muss vorhanden und eingeschaltet sein; sonst wird Bluetooth als nicht verfügbar angezeigt, und USB
  funktioniert weiter.
- **Instabiles Bluetooth:** Viele Distributionen schalten Bluetooth-Adapter aggressiv in den
  Energiesparmodus (USB-Autosuspend, Adapter-Energiesparen); das kann zu Verbindungsabbrüchen,
  fehlgeschlagenen Suchläufen oder einem nicht gefundenen Gerät führen. Ist Bluetooth instabil,
  schalten Sie das Energiesparen für den Adapter ab (zum Beispiel USB-Autosuspend über den
  Kernel-Parameter `usbcore.autosuspend=-1` oder eine TLP-/udev-Regel sowie die `btusb`-Option
  `enable_autosuspend=0`) und starten Sie den Dienst `bluetooth` neu. Mehr Infos unter [Aggressive power saving for Bluetooth adapters on Linux](https://search.brave.com/search?q=what+do+we+do+on+linux+to+stop+aggressive+powersaving+for+bluetooth+adapters).
- **Andere Bluetooth-Apps (Meshy):** Ein Funkgerät nimmt nur eine Bluetooth-Verbindung an. Läuft die
  App Meshy, auch im Hintergrund (Einstellung *Run in Background*), zeigt der Verbindungsdialog bei
  Bluetooth eine Warnung; trennen Sie das Funkgerät in Meshy oder beenden Sie Meshy vollständig.
- **Emoji in Namen:** Installieren Sie die einfarbige Schrift Symbola (Farb-Emoji-Schriften werden
  nicht gezeichnet): `sudo apt install fonts-symbola` (Ubuntu) oder
  `sudo dnf install gdouros-symbola-fonts` (Fedora).
- **`/tmp` mit `noexec` eingehängt:** Kann das Programm seine nativen Bibliotheken nicht entpacken,
  starten Sie es mit einem anderen Temp-Ordner, zum Beispiel
  `JAVA_TOOL_OPTIONS=-Djava.io.tmpdir=$HOME/.cache/meshcore-tmp` (Ordner vorher anlegen).
- Ohne `xdg-open` (kein Standardbrowser) werden Links in einem Dialog mit der Schaltfläche **Copy**
  angezeigt.

Die meisten modernen Distributionen bringen die folgenden Systempakete bereits mit; installieren Sie
sie nur, wenn sich das Programmfenster nicht öffnet oder Bluetooth fehlt (Namen für Ubuntu /
Fedora):

| Zweck | Ubuntu | Fedora |
|-------|--------|--------|
| Programmfenster (GTK 3, Eingabe, Audio, OpenGL) | `libgtk-3-0 libxtst6 libasound2t64 libgl1-mesa-dri` | `gtk3 libXtst alsa-lib mesa-dri-drivers` |
| Bluetooth (BlueZ) | `bluez libdbus-1-3` | `bluez dbus-libs` |
| Emoji in Namen von Funkgeräten und Repeatern | `fonts-symbola` | `gdouros-symbola-fonts` |

## 12. Fehlerbehebung

| Problem | Lösung |
|---------|--------|
| Keine serielle Schnittstelle in der Liste | Gerät anschließen, dann **Refresh** klicken. |
| Bluetooth-Gerät wird nicht gefunden | Prüfen, ob das Gerät Bluetooth-Firmware hat und nicht mit einem Telefon oder anderen Rechner verbunden ist (ein verbundenes Gerät wird nicht gefunden); **Scan again** klicken. |
| Status zeigt „Pairing needed“ | Darauf klicken und die [Kopplungsschritte](#mit-dem-companion-verbinden) ausführen. |
| Übersicht bleibt leer | Auf Verkehr warten; „Show repeaters up to (hops)“ in den Einstellungen prüfen. |
| Ein Repeater zeigt nur seine ID | Der Name erscheint, sobald der Companion ihn als Kontakt kennt oder eines seiner Adverts empfangen wird. |
| Kartenhintergrund ist grau | Keine Internetverbindung; Repeater und Routen funktionieren trotzdem. |
| Wenige oder keine Routen auf der Karte | **Include ambiguous routes** anhaken oder herauszoomen, damit beide Repeater sichtbar sind. |

## 13. Lizenz

Der MeshCore Repeater Packet Analyzer darf **ausschließlich für private, nicht-kommerzielle Zwecke**
verwendet werden.

Grund dafür ist die Bluetooth-Unterstützung: Sie beruht auf der Bibliothek SimpleBLE
(SimpleJavaBLE), die unter der Business Source License 1.1 (BUSL-1.1) steht und nur eine
nicht-kommerzielle Nutzung erlaubt. Jede kommerzielle Nutzung erfordert eine kommerzielle
SimpleBLE-Lizenz.

Die Lizenzen aller enthaltenen Fremdkomponenten liegen im Ordner `legal` der Distribution (unter Linux `lib/legal`);
`legal\THIRD-PARTY-NOTICES.txt` gibt einen Überblick. Kartendaten © OpenStreetMap-Mitwirkende.

## 14. Keine Gewährleistung

Dieses Projekt wird **ohne jegliche Gewährleistung** bereitgestellt, sei es ausdrücklich oder stillschweigend, einschließlich, aber nicht beschränkt auf die Gewährleistung der Handelsüblichkeit, der Eignung für einen bestimmten Zweck und der Nichtverletzung von Rechten Dritter. Die Autoren und Inhaber des Urheberrechts sind nicht haftbar für irgendwelche Ansprüche, Schäden oder sonstige Haftung, die aus der Software oder deren Verwendung entstehen. Du verwendest es auf eigenes Risiko.   

## 15. Hinweis zum KI-Einsatz

Diese Anwendung und ihre Dokumentation wurden mithilfe von KI-Programmierassistenten entwickelt. Der
Autor hat die Anforderungen festgelegt, die Entwurfsentscheidungen
getroffen und die Ergebnisse geprüft und getestet, einschließlich einer Kontrolle der Anwendung von
Hand. Große Teile des Quellcodes, der automatisierten Tests, dieses Handbuchs, seiner englischen
Fassung und der Bildschirmfotos sind mit KI-Unterstützung entstanden.

---

Made with ❤️ by 🦁GUSA_1🚫 @ #bergstrasse
