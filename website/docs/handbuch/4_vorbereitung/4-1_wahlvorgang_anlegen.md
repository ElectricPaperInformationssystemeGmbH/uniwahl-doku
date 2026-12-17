---
title: "Einen Wahlvorgang anlegen"
---

## Feststellung der Gremien {#feststellung-der-gremien}

Zu Beginn der Vorbereitung werden die Organe festgelegt, für die eine Wahl stattfindet. Durch Gründung, Umbenennung, Zusammenlegung und Auflösung von Fachbereichen können seit der letzten Wahl Änderungen eingetreten sein.

## Aufstellung des Wahlverzeichnisses {#aufstellung-des-wahlverzeichnisses}

- Die Wahlleitung hat alle Wahlberechtigten in ein Wahlverzeichnis einzutragen.
- Der Hauptwahlausschuss stellt das Wahlverzeichnis fest.
- Aufgrund der Zahl der wahlberechtigten Personen wird die Anzahl der Sitze in den Gremien, deren Mitgliederzahl variabel ist (z.B. Studentische Gremien), festgelegt.
- Die Wahlleitung weist auf die Wahl durch eine öffentliche Wahlausschreibung hin.

:::tip

**Tipp:** Wenn Sie die erforderlichen Personendaten (von der Personalabteilung und dem Immatrikulationsamt) anfordern, sollten Sie diese gleich in dem später für das Wahlverzeichnis benötigten Format erstellen lassen.

:::

## So beginnen Sie einen neuen Wahlvorgang {#so-beginnen-sie-einen-neuen-wahlvorgang}

Vor jeder neuen Wahl muss ein neuer Wahlvorgang (= Datei mit Erweiterung „.whl“) eröffnet werden. Dazu haben Sie verschiedene Möglichkeiten.

### Neue Wahl: {#neue-wahl}

Sie beginnen einen neuen Wahlvorgang:

|  |  |
|---|---|
| ![](./img/20260304100506.png) | Betätigen Sie die Schaltfläche *Neue Wahl* in der Werkzeugleiste. Nun wird ein neuer Wahlvorgang angelegt. |
| ![](./img/20260304102447.png) | In der Menüleiste unter *Datei* findet sich der Befehl *Neue Wahl*, welcher alternativ auch durch `Strg+N` ausgeführt werden kann. Dadurch wird ein neuer Wahlvorgang angelegt. |

### Oder: Bestehender Wahlvorgang {#oder-bestehender-wahlvorgang}

Sie bearbeiten einen schon angelegten Wahlvorgang, indem Sie die entsprechende Datei (z.B. von der letzten Wahl) laden und bearbeiten:

|  |  |
|---|---|
| ![](./img/20260304103342.png) | Betätigen Sie diese Taste in der Werkzeugleiste (oder im Menü: `Datei / Öffnen)` und laden Sie einen vorhandenen Wahlvorgang. Überschreiben Sie ggf. den bisher geladenen Wahlvorgang. |
| ![](./img/20260304113301.png) | Speichern Sie den zu bearbeitenden Wahlvorgang sofort unter einem neuen Namen: Rufen Sie im Menü: `Datei /Speichern unter...` auf und wählen Sie einen passenden Namen. |
| ![](./img/20260304113411.png) | Mit dieser Taste im *Wahl-*Dialog löschen Sie alle Kandidat:innen des alten Wahlvorgangs. Dabei bleiben alle früheren Einstellungen erhalten: Gremien und Wahlbereiche, Wahlordnung, Textbausteine, Layouts usw. |

:::info

**Hinweis:** Vergessen Sie nicht, den neuen Vorgang sofort unter einem neuen Namen zu speichern.

:::

:::warning

**Achtung:** Durch regelmäßig erforderliche Änderungen der zugrunde liegenden Datei-Formate (.whl, .lay, .tv, .ord, .wvz) im Zusammenhang mit neuen Funktionen kann es vorkommen, dass sich neue Dateien mit älteren uniWAHL-Programmständen nicht mehr öffnen lassen (XML-Versionierung). Sie sollten daher die uniWAHL-Programmversion an allen Arbeitsplätzen einheitlich auf dem neuesten Stand halten.<br /><br />![](./img/20260409100145.png)

:::

### Oder: Wahlimport {#oder-wahlimport}

Sie importieren eine Struktur wie eine bereits bestehende Kandidierendenliste im Menü *Datei / Importiere Wahl*. Hier werden Sie durch einen Assistenten geführt, der das Einlesen der Gremienstruktur aus einer XLSX-Datei ermöglicht. Insbesondere bei hohen Kandidierendenzahlen, wenn alle Wahlvorschläge bereits vorliegen, ist dieses Verfahren zu empfehlen, da so komplexere Strukturen sehr schnell per Import aufgebaut werden können.

![Abb. : Wahl importieren](./img/20260304114601.png)

*Abb. : Wahl importieren*

Im nächsten Schritt müssen Sie den Spalten der Importdatei die Schlüsselfelder zuordnen, die für den Import benötigt werden.
|  |  |
|---|---|
| Strukturdaten XLSX-Dateipfad | Wählen Sie hier eine Datei aus, die alle Kandidierenden enthält, z.B. den Export einer Nominierung oder selbst erstellte Kandidierendenliste. |
| WHL-Datei | Optional: Wählen Sie hier eine bestehende Wahlvorgangsdatei, wenn Sie aus dieser Wahlordnung, Texte, Layouts etc. in das neue Projekt übernehmen wollen. |
|  |  |

Klicken Sie auf `Weiter` .

![Abb. : Spaltenzuordnung](./img/20260304114621.png)

*Abb. : Spaltenzuordnung*

Pflichtfelder sind:

- ohne WHL-Datei: „Gremium“ und „Gruppe“,
- mit WHL-Datei: „Gremium“ und eine der Spalten „Gruppe“ oder „Wahlbereichkürzel“.

![Abb. : Erforderliche Felder für den Wahlimport](./img/20260304114641.png)

*Abb. : Erforderliche Felder für den Wahlimport*

**Zusätzliche Spalten übernehmen**

Die Überschriften der Importdatei dürfen auch Leerzeichen, Schrägstriche, Doppelpunkte oder Pluszeichen enthalten. Für eine zusätzliche Spalte gilt der Name, den Sie in der Zuordnung der Personendaten links eintragen; ohne Eintrag gilt die Überschrift. Daraus bildet uniWAHL den internen Namen wie bei „Neues Feld“ (→ [Personendaten konfigurieren](./4-8_personendaten.md#neues-feld)). Angezeigt wird der ursprüngliche Text.

Vor dem Einlesen nennt ein Hinweis alle umgeformten Namen, zum Beispiel:

> Interne Feldnamen dürfen keine Leerzeichen und Sonderzeichen enthalten. Diese Felder heißen deshalb intern anders: „Rufname (optional)“ → „Rufname_optional“. Angezeigt wird weiterhin der ursprüngliche Text. Gibt es ein Feld in der WHL-Datei schon, bleibt dessen angezeigter Text.

In diesen Fällen bleibt der Assistent auf der Zuordnung stehen. Ändern Sie dann den Namen in der linken Spalte:

| Ursache | Meldung |
|---|---|
| Zwei Zeilen ergeben dasselbe Feld. | Zwei Zeilen der Zuordnung ergeben dasselbe Feld „Rufname_optional“: „Rufname (optional)“ und „Rufname/optional“. Bitte tragen Sie in der linken Spalte unterschiedliche Namen ein. |
| Der Name einer festen Zeile ist schon vergeben. | Der Feldname „Vorname“ ist in der Zuordnung schon vergeben. Bitte tragen Sie in der linken Spalte einen anderen Namen ein. |
| Es bleibt kein Name übrig. | Aus „???“ lässt sich kein Feldname bilden. Bitte tragen Sie in der linken Spalte einen Namen mit Buchstaben oder Ziffern ein. |

Anschließend werden die in der Datei erkannten Wahlbereiche angezeigt. In der Tabelle lassen sich nun die Sitze eingeben; klicken Sie dann auf `Weiter`. Im vierten Schritt meldet uniWAHL, dass die neue Wahl erzeugt wurde: „Bestätigen Sie 'FERTIG', um die Wahl jetzt zu öffnen.“ Mit `Fertig` wird das neue Wahlprojekt geöffnet.

![Abb. : Importierte Wahlbereiche / Gruppen inklusive weiterer Daten zur Nachkontrolle](./img/20260304114702.png)

*Abb. : Importierte Wahlbereiche / Gruppen inklusive weiterer Daten zur Nachkontrolle*
