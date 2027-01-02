# Massagesessel-App

Testversion einer Android-App für den Massagesessel. Hier liegen nur die App-Datei und die Angaben zur neuesten Version, die die App beim Update liest.

[Version 2.4.2 laden](https://raw.githubusercontent.com/marco-mh/sessel-app/main/massagesessel-app-2.4.2.apk)

## Was ist neu

### Version 2.4.2 vom 02.01.2027

**Behoben**

- Ein Programm, das du kurz nach einer Massage startest, wartet jetzt, bis der Sessel aufrecht steht, und startet dann von selbst.

### Version 2.4.1 vom 02.01.2027

**Neu**

- „Massage bauen“ fragt jetzt auch nach der Position: Normalposition, Zero 1 oder Zero 2.
- „Benutzerdefiniert“ zeigt jetzt auch die Programme, die du mit „Merken“ gespeichert hast.

**Behoben**

- Eine eigene Massage startet jetzt auch, wenn der Sessel kurz nach der letzten Massage noch liegt.
- „Mein Bereich“, „Gespeichert“: Eigene Massagen lassen sich jetzt dort löschen, mit Rückfrage.

### Version 2.4.0 vom 02.01.2027

**Neu**

- „Massage bauen“: Du kannst mehrere Techniken wählen, bis zu 5. Der Sessel macht sie nacheinander in der Reihenfolge, in der du sie antippst, die Zeit wird gleich aufgeteilt.
- „Massage bauen“ fragt jetzt auch, ob die Fußrollen an sein sollen.
- Nach einer gebauten Massage fragt die App, ob du sie speichern möchtest. Beim Gast nicht.
- Gebaute Massagen und eigene Profile: Der Sessel hält kurz an, die App stellt alles ein, erst dann beginnt die Massage.
- Sanft, Mittel und Stark stellen auch die Fußrollen ein: Stufe 1, 2 und 3. Sind die Fußrollen aus, bleiben sie aus.
- Wartung unter Einstellung, „Sessel“: 8 Aufgaben mit Schritten zum Abhaken, Material und was du nicht benutzen darfst, Erinnerung und ein Protokoll mit Datum, Name und Notiz.

**Sprachbefehle ergänzt**

- „Erst kneten, dann Shiatsu und 4D“, „Bau mir eine Massage mit Klopfen und Schultergriff“
- „Zeig mir die Wartung“, „Womit reinige ich den Sessel?“, „Wartungsprotokoll“

### Version 2.3.2 vom 02.01.2027

**Neu**

- Vorschläge richten sich stärker nach dir: Bewertungen zählen mehr, je mehr es sind, und Programme mit „Merken“ zählen einen halben Stern extra. Das gilt jetzt auch für den Vorschlag nach dem Gesundheitscheck. Die App sagt dazu, wenn dir etwas schon gut gefallen hat.
- Gesundheitswerte mit Erklärung: was üblich ist, was den Wert beeinflusst, wie er im Vergleich zu deinen letzten Messungen liegt und wann du ärztlich nachfragen solltest.
- „Massage bauen“ auf der Seite „Manuell“ oder per Sprache: Die App fragt Dauer, Stelle, Technik, Stärke, Luft und Wärme ab, erklärt 4D und Shiatsu und startet die Massage. Du kannst sie auch als Profil speichern.
- Vor jeder Massage sagt die App an, dass der Sessel jetzt deinen Rücken vermisst, mit 18 wechselnden Texten. Ruhig liegen hilft ihm dabei.
- Ist deine Gesichtserkennung an, öffnet sich dein Bereich nur noch mit deinem Gesicht, nicht mehr durch Antippen. Erkennt dich die Kamera nicht, hilft eine PIN mit 4 Ziffern. Die App fragt beim nächsten Anmelden danach.

**Sprachbefehle ergänzt**

- „Bau mir eine schöne Massage“, auch gleich mit Wünschen: „Bau mir eine sanfte Massage für den Nacken, 20 Minuten mit Wärme“. Dazu „Was ist 4D?“, „Erklär mir Shiatsu“, „Was ist Akupunktur?“
- „Wie waren noch mal meine Gesundheitswerte?“, „Was bedeutet mein Puls?“, „Ist mein Blutsauerstoff normal?“, „Erklär mir die Ermüdung“
- „Starte mein Lieblingsprogramm“, „Such mir einfach ein Programm“: schlägt vor, was du am besten bewertet oder gemerkt hast
- „Körper strecken“, „Heute war ein langer Tag im Büro“, „Ich habe mich wenig bewegt“
- „Stell die Zeit dann auf 10 Minuten“, „Timer 20 Minuten“, „Nur eine Stufe runter“ (4D, während der Massage)
- „Spiele das Album … von …“, „Ja, können wir machen“, „Erklär mir noch mal die aktuelle Massage“
- „Welches ist mein Lieblingsprogramm?“, „Welches Programm habe ich am meisten benutzt?“, „Welches ist das bestbewertete Programm?“
- „Zeig mir meine gespeicherten Programme“, „Gehe zu meinem Bereich“, „Gehe zu den Benutzereinstellungen“
- „Stelle die Displayfarbe auf Grün“, „Mach ein Foto von mir“ (öffnet die Kamera für die Gesichtserkennung)

**Geändert**

- Der Weg zum Schlüssel von ElevenLabs ist an das neue Menü dort angepasst. In der Anleitung unter „Ansagen und Stimme“ öffnet „API-Schlüssel holen“ direkt die richtige Seite.

**Behoben**

- Die Musik sprang schon während des Gesundheitschecks an. Jetzt startet sie erst, wenn die Massage beginnt.
- „Bein“ in eigenen Profilen hatte keine Wirkung. Jetzt schaltet es die Luft an den Beinen ein.

### Version 2.3.1 vom 01.01.2027

**Neu**

- Der Name des Benutzers steht oben auf jeder Seite. Antippen öffnet „Mein Bereich“.
- Rotes „Abmelden“ in „Mein Bereich“ führt zurück zur Benutzerauswahl. Es ersetzt „Wechseln“.
- Solange die Kamera ein Gesicht sucht, zeigt rechts ein blinkender Pfeil zur Kamera.
- Ein erkanntes Gesicht meldet jetzt direkt an, ohne Nachfrage. Falsche Person: „Abmelden“.
- Nicht verstandene Sätze stehen wieder in einer Datei für alle, im Ordner „Massagesessel“, „Protokolle“.

**Sprachbefehle ergänzt**

- „Abmelden“, „Melde mich ab“

### Version 2.3.0 vom 01.01.2027

**Neu**

- Einstellungen des Benutzers direkt erreichbar: auf Home den Namen antippen, dann „Einstellungen“ oben rechts.
- „Ordner öffnen“ in den Einstellungen eines Benutzers zeigt seinen Ordner mit Fotos, Statistik, Protokollen und Backup.
- Nach einer Massage kommt die Benutzerauswahl schon nach 5 Minuten ohne Eingabe. Sonst gilt weiter die Zeit unter „Neu anmelden nach“.

### Version 2.2.0 vom 01.01.2027

**Neu**

- Gesichtserkennung bei der Anmeldung: Die App schaut kurz durch die Frontkamera und fragt zum Beispiel „Bist du Anna?“. Antippen oder „Ja“ sagen. Von selbst meldet sie niemanden an.
- Fotos dafür: Einstellung, „Benutzer“, „Bearbeiten“, „Foto aufnehmen“ oder „Bild wählen“. Bis zu 4 Fotos je Benutzer. Erkennung und Fotos bleiben auf dem Tablet, auch nicht im Backup.
- An und aus: Einstellung, „Benutzer“, „Gesichtserkennung“, beim Bearbeiten auch für eine Person allein. Den Gesundheitsverlauf findest du unter „Mein Bereich“ und auf der Seite „Gesundheit“. Die App-Datei ist durch die Erkennung etwa 5 MB größer.
- Ordner „Massagesessel“ auf dem Tablet unter „Documents“: je Benutzer „Gesichtserkennung“, „Statistik“ (Tabellen für Excel), „Protokolle“ und „Backup“, dazu ein Backup mit allen zusammen. Die App prüft ihn bei jedem Start und legt Fehlendes neu an. Das Backup auf dem Tablet ist damit von selbst eingerichtet und einmal am Tag an.

### Version 2.1.0 vom 01.01.2027

**Neu**

- Anmeldung: Beim Öffnen der App und nach dem Standby liegt ein milchiger Bildschirm über allem. Davor stehen die Frage nach der Steckdose, der Ladebalken und die Auswahl, wer entspannen möchte. Ohne Benutzer oder Gast geht es nicht in die App.
- Gast: für Besuch, mit Standardwerten. Statistik, Bewertung und Gesundheitswerte werden nicht gespeichert.
- Nach 30 Minuten ohne Eingabe und ohne Massage kommt wieder die Auswahl. Die Zeit stellst du unter Einstellung, „Benutzer“ ein.
- Eine laufende Massage wird nie gesperrt. Startet die App währenddessen neu, stehen „Massage stoppen“ und „Pause“ neben der Auswahl.
- Begrüßung mit Namen, auch in den anderen Ansagen ab und zu. Abschalten: Einstellung, „Benutzer“, „Mit Namen ansprechen“.

**Sprachbefehle ergänzt**

- „Gast“, „Neuer Benutzer“ und „Benutzer wechseln“. Bei der Anmeldung reicht auch nur der Name.

**Geändert**

- Wechselt jemand während der Massage den Benutzer, zählt die Massage weiter für den, der sie gestartet hat.
- Im Fenster der Bewertung steht jetzt, für wen sie gespeichert wird.
- Die Einstellung „Beim Einschalten fragen“ gibt es nicht mehr, die App fragt jetzt immer.

### Version 2.0.0 vom 01.01.2027

**Neu**

- Tablet an und Steckdose aus: Die App fragt, ob sie den Massagesessel anschalten soll, zeigt den Fortschritt und fragt danach nach dem Benutzer. Braucht Home Assistant.
- Bewertung: Nach der Massage fragt die App, wie es war. 1 bis 5 Sterne antippen oder antworten, zum Beispiel „super“ oder „4 Sterne“. Besser bewertete Programme schlägt sie dann zuerst vor. Deine Sterne stehen auch in der Programmliste und in den Kacheln.
- Anleitung mit Bildern: Einstellung, „Anleitung“ antippen oder „Zeig mir die Anleitung“ sagen. Jede Seite ist erklärt, mit Suche und Sprachbeispielen. Das Fragezeichen an jeder Rubrik der Einstellung und „Wie funktioniert das Backup?“ öffnen die passende Stelle. Die frühere „Hilfe“ heißt „Erlaubnisse prüfen“ (Einstellung, „Tablet“).
- Zurück: In jedem Fenster gibt es einen Knopf „Zurück“, und die Zurück-Geste von Android schließt erst das Fenster und geht dann auf Home.
- Backup: Einstellung, „Backup“ sichert alles von selbst auf ein NAS im Heimnetz, in einen Ordner auf dem Tablet oder beides. Wie oft, wie viele Backups bleiben und ab wann die App erinnert, stellst du selbst ein. Mit Home Assistant wartet sie, bis das NAS läuft. Wiederherstellen ergänzt, was fehlt, und löscht nichts.
- Alle Daten bleiben ohne Zeitgrenze erhalten, mit täglicher Sicherung auf dem Tablet. Unter Mein Bereich, „Verlauf“ steht jede Massage und jede Messung, Monat für Monat zurück. Sicherung teilen und einlesen: Einstellung, „Benutzer“.
- Mein Bereich: Massagen, Gesamtzeit, Programme mit Anzahl und Zeit, Gesundheitswerte und Gespeichertes, für jeden Benutzer getrennt. Auf Home den Namen antippen.
- Benutzer: Jeder bekommt seine eigene Stimme, Farbe, Profile und Gesundheitswerte. Anlegen unter Einstellung, „Benutzer“.
- Beim Einschalten fragt die App, wer heute entspannen möchte. Antippen oder „Ich bin …“ sagen. Lässt sich abschalten.
- Während der Massage auf Home „Merken“ antippen: 4D, Luft, Rollen und Wärme gelten dann bei jedem Start dieses Programms.
- Benutzerdefiniert: Ein Profil kann jetzt bis zu 5 Schritte nacheinander haben, jeder mit eigener Technik, Dauer, Wärme, 4D, Tempo und Luft, zusammen bis 40 Minuten. Die Stärke stellst du mit Sanft, Mittel oder Stark auf einmal ein. Starten geht auch bei ausgeschaltetem Sessel und mit „Starte mein Profil …“.
- Seite Manuell: „Als Profil speichern“ übernimmt die jetzige Einstellung in ein neues Profil.
- Seite Gesundheit: „Verlauf“ zeigt Blutsauerstoff und Puls über die letzten Messungen.
- Einstellung, „Stimme“: Statt Elke kann eine Stimme von ElevenLabs sprechen. Kerstin ist schon eingetragen, jede andere geht per Link. Schlüssel eintragen, anhören, alle Sätze einmal laden. Danach geht es ohne Internet. Wie es geht, steht in der Anleitung unter „Ansagen und Stimme“.

**Sprachbefehle ergänzt**

- „Vielleicht doch was für die Füße“, auch für Nacken, Rücken, Beine und andere Stellen.
- „Mach es sanfter“, „Mach es etwas stärker“, „Alle Programme sanft“ und „Entspannungsmusik“.
- „Zeigt mir was anderes“ gilt wie „Zeig mir was anderes“.
- „Schalte die Steckdose vom Sessel ein“ und einfach „Einschalten“ (beides nur mit Home Assistant).

### Version 1.0.4 vom 31.12.2026

**Neu**

- Einstellung, „Anzeige“: „Weicher Seitenwechsel“ lässt sich an- und abschalten.

**Behoben**

- Die Seiten blendeten nicht ein, wenn am Tablet Animationen abgeschaltet sind. Das Einblenden dauert jetzt auch etwas länger.

### Version 1.0.3 vom 31.12.2026

**Behoben**

- In 1.0.2 war der Inhalt der Seiten verschoben und die Programmliste unten abgeschnitten.

### Version 1.0.2 vom 31.12.2026

**Neu**

- In Apple Music weitersprechen: Findet die App eine Playlist nicht und öffnet Apple Music, bleibt das Mikrofon an. Sag einfach den Künstler. Läuft die Musik, kommt die App von selbst zurück. „Zurück“ geht auch.
- Fehlerprotokoll unter Einstellung, „Updates und Protokoll“: einschalten, Fehler nachstellen, als Datei teilen.
- Die Hilfe zeigt unter „Ansagen“, wie die letzten drei Ansagen abgespielt wurden.
- Einstellung, „Ansagen und Töne“: Das Rauschen vor den Ansagen lässt sich abschalten. Fehlen dann am Anfang Wörter, schalte es wieder ein.

**Sprachbefehle ergänzt**

- Freie Antworten auf einen Vorschlag, zum Beispiel „Ja, schalte Wärme und Modus sanft ein“. Die Reihenfolge der Wörter ist jetzt egal.
- „Schlag mir irgendwas vor“, „Kannst du mir was vorschlagen?“
- „Spiele Rock“, „Spiel mal was von …“: sucht den Namen direkt in Apple Music.
- „Gehen zu Musik“ und ein falsch verstandenes „Gesundheitscheck“.

**Geändert**

- Läuft Musik, spielt sie während einer Ansage leiser weiter, statt anzuhalten. Nur wenn Elke etwas fragt, macht die Musik danach Pause, bis du geantwortet hast.
- Einstellung: Jede Rubrik lässt sich aus- und einklappen. Zugeklappt steht der Stand darunter, zum Beispiel „Verbunden“.
- Steckdose vom Sessel aus: Der Bildschirm geht jetzt nach wenigen Sekunden aus, wenn Home Assistant angemeldet ist, sonst nach etwa einer halben Minute. Bisher dauerte es bis zu zwei Minuten.
- Beim Wechsel blenden die Seiten weich ein.

**Behoben**

- Ansagen über Bluetooth waren mit Apple Music kaum zu hören. Android meldet dem Lautsprecher jetzt auch bei Ansagen, dass Ton läuft.

### Version 1.0.1 vom 31.12.2026

**Neu**

- Einstellung, Anzeige: „Zurück auf Home“ ein- und ausschalten und die Wartezeit selbst wählen, von 5 Sekunden bis 10 Minuten.
- Einstellung, „Vorlauf vor Ansagen“: 2 bis 5 Sekunden, mit Hörprobe beim Antippen.
- Die Hilfe zeigt unter „Apple Music“, über welchen Weg die letzte Playlist gestartet ist.

**Geändert**

- Zurück auf Home geht es erst nach 20 Sekunden ohne Bedienung.
- Ist eine neue Version seit einer Stunde online und noch nicht geladen, öffnet die App von selbst ein Fenster. „Später“ verschiebt es um eine Stunde.
- Die App sieht alle 10 Minuten nach Updates. Vorher zeigt Einstellung, Updates, dass eine neue Version da ist.

**Behoben**

- Kurze Ansagen waren kaum zu hören. Das Rauschen davor dauert jetzt 3 Sekunden, bis die Lautsprecher vom Sessel wach sind.
- „Spiele Playlist …“ brach mit „Apple Music gibt diese Liste nicht heraus“ ab. Die App schickt den Namen jetzt direkt an Apple Music.
- „Playlist hinzufügen“ fehlte auf der Seite Musik.

### Version 1.0.0 vom 31.12.2026

**Neu**

- Home zeigt in einem Feld oben, in welche Position der Sessel gerade fährt: Normalposition, Zero I oder Zero II.
- Passiert auf einer anderen Seite 10 Sekunden lang nichts, schaltet die App zurück auf Home.
- Playlists hinzufügen: In Apple Music die Playlist öffnen, „Teilen“ antippen und Massagesessel-App wählen. Sie steht danach auf der Seite Musik und lässt sich per Sprache starten.
- Mit dem Benachrichtigungszugriff startet die App Playlists im Hintergrund, Apple Music kommt dabei nicht nach vorn. Klappt das nicht, öffnet die App sie dort. Nach dem Tippen auf Wiedergabe kommt die App zurück.

**Geändert**

- Massageende: 20 Sekunden lang bleibt alles, wie es ist. Dann sagt Elke das Ende an, und erst danach fährt der Sessel hoch und das Licht wechselt.

**Behoben**

- Am Anfang einer Ansage fehlten die ersten Buchstaben. Vor jeder Ansage weckt jetzt wieder ein kurzes Rauschen die Lautsprecher vom Sessel.

### Version 0.18 vom 31.12.2026

**Neu**

- Das Fenster „Was ist neu“ hat eine eigene Rubrik für Sprachbefehle.
- Die Liste „Nicht verstanden“ zeigt beim Teilen, mit welcher Version ein Satz gesammelt wurde.
- Die Seite Musik zeigt Titel, Interpret, Cover und Position von Apple Music auf dem Tablet.
- Playlists aus Apple Music lassen sich auf der Seite Musik und per Sprache starten, sofern Apple Music sie freigibt. Den Stand zeigt die Hilfe unter „Apple Music“.

**Sprachbefehle ergänzt**

- „Halte die Massage an“, „Stoppt die Massage“: beendet die Massage
- „Ja, schalte die Massage ein“, „Ja, du könntest die Massage starten“: nimmt den Vorschlag von Elke an
- „Wärme und sanften Modus einschalten“: Wärme und Stärke in einem Satz
- „Fahre Position 0“: fährt in die Normalposition
- „Fahre alles hoch“, „Fahre alles runter“: bewegt die Liege 10 Sekunden lang
- „Gehe zu Speichern“: öffnet die Seite Speicher
- „Danke“: Elke antwortet, auch ohne ihren Namen

**Geändert**

- Elke sagt den Beginn der Massage erst an, wenn der Körperscan fertig ist. Auch die Musik beginnt erst dann.

**Behoben**

- Der Gesundheitscheck zählte in der App als Massage: Die App sprang auf Home und Elke sagte nach dem Ergebnis das Ende einer Massage an.

### Version 0.17 vom 30.12.2026

**Neu**

- Nach jedem Update zeigt die App einmal, was neu ist, was sich geändert hat und welche Fehler behoben sind.
- Einstellung, Updates, „Was ist neu“ zeigt das für alle bisherigen Versionen.

**Geändert**

- Das Update-Fenster zeigt vor dem Laden dieselbe Übersicht, auch wenn du Versionen übersprungen hast.
- „GitHub-Seite“ liegt jetzt im Update-Fenster.

### Version 0.16 vom 30.12.2026

**Sprachbefehle ergänzt**

- „Starten“, „Kannst du anfangen“: nimmt den offenen Vorschlag von Elke an
- „Ja, schalte die Wärme ein und den sanften Modus“: Wärme und Stärke in einem Satz
- „Ich will heute einfach entspannen“: Elke schlägt ein Programm vor
- „Fahre Position 1“, „Fahre im Zero 1“: fährt in Zero 1
- „Fahre Position 2“, „Fahre im Zero 2“: fährt in Zero 2
- „Fußrollen wieder auf Stufe 3“: stellt die Fußrollen ein
- „Die Luft an den Beinen wird nicht abgeschaltet“: schaltet die Luft unten aus
- „Bernstein“, „Lila“, „Blau“, „Pink“: schaltet das Licht ein, auch als „Bernsteinlicht“
- „Geht zu Musik“: wechselt die Seite, geht mit jeder Seite
- „Super“, „Klasse“, „Perfekt“: Elke freut sich über das Lob

### Version 0.15 vom 30.12.2026

**Sprachbefehle ergänzt**

- „Schalte Bernstein ein“, „Bernstein einschalten“, „Schalte Licht Bernstein ein“: schaltet das Licht ein
- Das geht mit Lila, Bernstein, Blau, Pink, Entspannt und Hell
- „Licht aus“: schaltet das Licht aus

**Geändert**

- In Programm 10 sagt Elke, dass sich die Luft an den Beinen nicht abschalten lässt.

**Behoben**

- Bernstein, Pink und Entspannt ließen sich nicht einschalten.

### Version 0.14 vom 30.12.2026

**Neu**

- Der Bildschirm geht mit dem Sessel aus und wieder an.
- Begrüßung, sobald der Sessel an und per Bluetooth verbunden ist.

**Sprachbefehle ergänzt**

- „Gesundheitscheck wäre gut“, „Macht Gesundheitscheck“: startet den Gesundheitscheck

**Behoben**

- Die Massage-Ansage hat den Gesundheitscheck unterbrochen.

### Version 0.13 vom 30.12.2026

**Sprachbefehle ergänzt**

- „Wir können einen Gesundheitscheck machen“: startet den Gesundheitscheck

**Behoben**

- Das Mikrofon hört dauerhaft zu, ohne Piepton.

### Version 0.12 vom 30.12.2026

**Geändert**

- Die App prüft beim ersten Start selbst, welche Spracherkennung ohne Piepton geht.

### Version 0.11 vom 30.12.2026

**Geändert**

- Die App heißt jetzt Massagesessel-App.
- Unter „Nicht verstanden“ steht, wie die Sätze in die App kommen.

### Version 0.10 vom 30.12.2026

**Neu**

- „Nicht verstanden“ sammelt Sätze, die die App nicht kennt. Du kannst sie löschen oder als Textdatei teilen.

### Version 0.9.2 vom 30.12.2026

**Neu**

- Sprachassistent in der Einstellung wählen.

**Behoben**

- Die Suche nach Home Assistant schlug Adressen vor, die nicht antworten.

### Version 0.9.1 vom 30.12.2026

**Behoben**

- Die App startete nur mit „Webseite nicht verfügbar“.

### Version 0.9 vom 30.12.2026

**Neu**

- Musik läuft über Apple Music auf dem Tablet.

**Geändert**

- Elke wird einmal geladen und spricht dann ohne Home Assistant. Home Assistant schaltet nur noch Licht und Steckdosen.

### Version 0.8 vom 30.12.2026

**Neu**

- Komplettes Dashboard mit allen Seiten und Sprachbefehlen.
- Elke als Ansagestimme.
- Update-Fenster und Neustart von selbst.

**Geändert**

- Neue Einstellungsseite.
- Das Mikrofon ist offen, solange die App offen ist.
