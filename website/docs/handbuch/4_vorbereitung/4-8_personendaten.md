---
title: "Personendaten konfigurieren"
---

Nachdem die Wahlausschreibung erfolgt ist, ist jetzt ein günstiger Zeitpunkt, das Wahlverzeichnis vorzubereiten, aus dem später die Personendaten der Kandidierenden bezogen werden sollen.

Folgende Schritte sind erforderlich:

- Legen Sie fest, welche Personendaten benötigt werden. Mit der Funktion `Personendaten konfigurieren` legen Sie fest, welche Personendaten der Kandidat:innen für die Ausgabedokumente und sonstige Zwecke (Anschrift) verfügbar sein sollen.
- Bereiten Sie das Wahlverzeichnis vor, indem Sie eine Exceldatei mit den Personendaten der Wahlberechtigten erstellen.(→ [Wahlverzeichnis](./4-9_wahlverzeichnis.md))
- Importieren Sie das Wahlverzeichnis in das interne Wahlverzeichnis-Format (*.wvz).

Sie können beliebige Informationen aus den Wahlverzeichnissen in die Wahldokumente übernehmen: Studienfach, Geburtsdatum, Geschlecht usw.

Zusätzlich können Sie frei formulierte Texte mit Angaben zur Person, die nicht im Wahlverzeichnis stehen, eingeben. So könnte die Partei- oder Gewerkschaftszugehörigkeit oder ein Kennwort angegeben werden. Um diese Felder in der Eingabemaske der Person erscheinen zu lassen, müssen Sie diese „konfigurieren“.

## So konfigurieren Sie die Personendaten: {#so-konfigurieren-sie-die-personendaten}

Menü: *Konfiguration / Personendaten*: Öffnet das Dialogfenster „Personendaten bearbeiten“:

![Abb. : Dialog-Fenster zum Konfigurieren der Personendaten](./img/20260309121125.png)

*Abb. : Dialog-Fenster zum Konfigurieren der Personendaten*

### Linke Seite {#linke-seite}

Die linke Liste enthält die zur Verfügung stehenden Feldbezeichner.

&gt; **Neue Feldbezeichner einlesen**: Öffnet Dialog zum Einlesen der Feldbezeichner aus einer Wahlverzeichnis-Datei (.xls, .xlsx). Wählen Sie ein Verzeichnis, dessen Kopfzeile die gewünschten Feldbezeichner enthält. Aus diesem Wahlverzeichnis werden die Feldbezeichner angezeigt, die noch nicht standardmäßig in den Personendaten berücksichtigt sind. Die gelesenen Bezeichner werden zur Liste hinzugefügt.

:::warning

**Hinweis:** Zulässig sind in den Überschriften Buchstaben (auch Umlaute, „ß“ und die meisten Buchstaben anderer Sprachen), Ziffern, Punkt, Bindestrich und Unterstrich. Am Anfang steht ein Buchstabe oder ein Unterstrich. Leerzeichen und andere Zeichen sind nicht zulässig.

Anders als bei [„Neues Feld“](#neues-feld) formt uniWAHL die Überschriften beim Einlesen **nicht** um, weil der Import des Wahlverzeichnisses die Spalten unter genau diesem Namen sucht. Prüfen und ändern Sie daher bitte die erste Zeile Ihrer Wahlverzeichnis-Datei.<br /><br />![](./img/20260520133838.png)

Leere Überschriften werden übergangen. Ist eine andere Überschrift nicht zulässig, wird **kein** Feldbezeichner übernommen, und uniWAHL nennt die betroffene Überschrift, zum Beispiel:

> Es wurden keine Feldbezeichner übernommen. Diese Überschrift ist als Feldbezeichner nicht zulässig: „Rufname(optional)“.

Ändern Sie dann die erste Zeile der Datei und lesen Sie die Datei erneut ein.

:::

&gt; **Bezeichner löschen**: Die in der Liste selektierten Bezeichner werden gelöscht.

### Mitte {#mitte}

In der Mitte stehen nur die beiden Tasten zum Übernehmen und Entfernen:

&gt; **Auswählen -&gt;**: Mit dieser Taste werden die links selektierten Bezeichner in die Auswahl (rechts) übernommen.

&gt; **&lt;- Aus Auswahl löschen:** Mit dieser Taste werden die in der Auswahl selektierten Bezeichner aus der Auswahl gelöscht.

### Rechte Seite {#rechte-seite}

Die ausgewählten Felder stehen rechts in der Liste „Ausgewählte Felder:“.

&gt; **Feldbezeichner bearbeiten**: Öffnet einen Dialog zum Bearbeiten der Feldbezeichner. Links steht unter „Felder (intern)“ der interne Name, rechts unter „Texte im Tabellenkopf“ der angezeigte Text. Nur der rechte Text lässt sich ändern. Ändern Sie in der rechten Spalte „Texte im Tabellenkopf“ den Begriff und beenden mit „OK“. Es werden dabei die **internen** Bezeichner **nicht** geändert, sondern nur die „Ausgabetexte”, die in den Tabellenköpfen der Ausgabedokumente (Bekanntmachungen, Stimmzettel) erscheinen.

![](./img/20260309122418.png)
Abb.: Feldbezeichner bearbeiten – Spalten „Felder (intern)“ und „Texte im Tabellenkopf“

&gt; **E-Mail hinzufügen / bearbeiten:** Die E-Mail-Adresse wird als Attribut hinzugefügt und später in Standardform vorgeschlagen.

&gt; **Neues Feld**: Öffnet einen Dialog für die Definition eines neuen Feldbezeichners. Die Vorgabe „Zusatz“ kann beliebig geändert werden. Der Name darf auch Leerzeichen und Sonderzeichen enthalten.

#### Neues Feld: interner Name und angezeigter Text {#neues-feld}

Jedes neue Feld hat einen internen Namen und einen angezeigten Text. Den internen Namen bildet uniWAHL aus Ihrer Eingabe. Er besteht aus Buchstaben (auch Umlaute, „ß“ und die meisten Buchstaben anderer Sprachen), Ziffern, Punkt, Bindestrich und Unterstrich; am Anfang steht ein Buchstabe oder ein Unterstrich. Angezeigt wird der Text, den Sie eingegeben haben, im Formular und in den Dokumenten.

| Ihre Eingabe (angezeigter Text) | Interner Name |
|---|---|
| Rufname (optional) | `Rufname_optional` |
| Titel & Grad | `Titel_Grad` |
| Straße/Nr. | `Straße_Nr.` |
| 2.Vorname | `_2.Vorname` |
| E-Mail | `E-Mail` (unverändert) |
| Prénom | `Prénom` (unverändert) |

Hat uniWAHL den Namen umgeformt, erscheint ein Hinweis, zum Beispiel:

> Das Feld heißt intern „Rufname_optional“. Angezeigt wird „Rufname (optional)“. Der interne Name darf keine Leerzeichen und Sonderzeichen enthalten. Den angezeigten Text können Sie unter „Feldbezeichner bearbeiten“ ändern.

In diesen Fällen wird die Eingabe abgewiesen:

- **Das Feld ist schon ausgewählt.** Groß- und Kleinschreibung zählt dabei nicht.

  > Die Eingabe „Rufname/optional“ ergibt den internen Namen „Rufname_optional“. Das Feld „Rufname_optional“ befindet sich schon in Ihrer Auswahl. Bitte geben Sie einen anderen Namen ein.

- **Das Feld steht nur in der linken Liste.** Auch hier zählt Groß- und Kleinschreibung nicht.

  > Das Feld „Raum“ steht schon in der Liste der Feldbezeichner. Übernehmen Sie es dort mit „Auswählen“ oder geben Sie einen anderen Namen ein.

- **Es bleibt kein Name übrig.**

  > Aus „???“ lässt sich kein Feldname bilden. Bitte geben Sie einen Namen mit Buchstaben oder Ziffern ein.

### Änderungen mit „OK“ speichern {#aenderungen-mit-ok-speichern}

Enthält eine der beiden Listen einen nicht zulässigen Feldbezeichner, etwa aus einem älteren Layout, bleibt das Fenster nach „OK“ offen. Ihre übrigen Änderungen bleiben erhalten, sind aber noch nicht gespeichert. Die Meldung nennt den betroffenen Feldbezeichner und die zulässigen Zeichen. Sie beginnt so:

> Die Änderungen sind noch nicht gespeichert. Dieser Feldbezeichner ist nicht zulässig: …

Entfernen Sie das Feld aus beiden Listen und legen Sie es mit [„Neues Feld“](#neues-feld) neu an.

## So werden die speziellen Personendaten in den Ausgabedokumenten mit angezeigt: {#so-werden-die-speziellen-personendaten-in-den-ausgabedokumenten-mit-angezeigt}

Dazu rufen Sie die Dialogfenster für das Layout der Wahldokumente über das Menü `Konfiguration / Layout der Dokumente` auf, Registerkarte „Wahlvorschläge“ usw.

Näheres dazu finden Sie in Kapitel *[Layout der Wahldokumente](../7_wahldokumente/7-4_layout.md)*.

## E-Mail-Adresse zu den Attributen hinzufügen {#e-mail-adresse-zu-den-attributen-hinzufuegen}

Wenn die E-Mail-Adressen der Personen nicht im Wahl-Verzeichnis enthalten sind, kann ein Vorschlag für die Adresse aus dem Namen und dem Provider gebildet werden, da die Angehörigen einer Institution/Bereichs häufig eine E-Mail-Adresse mit Standard-Syntax besitzen.

- Öffnen Sie den Dialog zum Konfigurieren der Personendaten: Menü Konfiguration/Personendaten.
- Betätigen Sie: ![](./img/20260312111427.png)
Wählen Sie die Syntax aus zwei Möglichkeiten und tragen Sie den Provider-Namen in das Textfeld ein.
- Mit „OK“ wird „E-Mail“ zu den Attributen hinzugefügt.

![Abb. : Syntax für E-Mail-Adressen konfigurieren](./img/20260309122501.png)

*Abb. : Syntax für E-Mail-Adressen konfigurieren*

***Providernamen als Textbaustein eingeben***

Alternativ kann der Providername auch als Textbaustein eingegeben werden:

Öffnen Sie den Dialog „Texte bearbeiten/Allgemein“ über den Knopf „Texte“ in der Werkzeugleiste (Tooltip „Textbausteine“) oder über das Menü `Konfiguration / Textbausteine`:

![Abb. : Textbaustein „Mail-Provider: Steht hinter dem @“](./img/20260309122531.png)

*Abb. : Textbaustein „Mail-Provider: Steht hinter dem @“*

***Personendaten eingeben***

Wenn Sie nun auf eine kandidierende Person klicken, sehen sie, dass die Personendaten jetzt ein Eingabefeld für die E-Mail-Adresse enthalten:

![Abb. : Eingabefeld „E-Mail“](./img/20260309122558.png)

*Abb. : Eingabefeld „E-Mail“*

Als Vorgabe wird die aus dem Kandidat:innennamen und dem Namen des Providers gebildete Adresse angezeigt, wobei Umlaute etc. ersetzt wurden. Durch die blaue Farbe wird angezeigt, dass es sich um einen Vorschlag handelt. Dieser kann editiert werden. Durch Betätigen der „OK“-Taste wird diese Angabe gespeichert.

:::tip

**Tipp:**<br /><br />Wenn z.B. Studierende den Zusatz @stud.xxx oder Mitarbeiter:innen der Verwaltung @verw.yyy haben, sollte man die Kandidat:innen gruppenweise eingeben und beim Wechsel der Gruppe den Textbaustein anpassen.

:::
